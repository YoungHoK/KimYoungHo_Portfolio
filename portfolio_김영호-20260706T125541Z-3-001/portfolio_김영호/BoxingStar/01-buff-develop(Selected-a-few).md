# 전투 버프 시스템 케이스 스터디 — CustomStackBuff · BulletTimeBuff

복싱스타(Unity/C#) 클라이언트에서 담당한 전투 버프 시스템 중, 대표적인 두 가지를
설계 관점에서 정리한 문서입니다. 실제 구현 코드 대신 **문제 → 설계 → 핵심 로직(의사코드)
→ 고민한 점** 순서로 서술합니다.

> 본 문서의 코드 블록은 설명을 위한 **의사코드**이며, 회사의 실제 소스가 아닙니다.
> 사내 자산 보호를 위해 구조·개념 수준으로만 기술했습니다.

---

## 1. CustomStackBuff — 스택형 증폭 버프

### 배경 / 문제

전투에는 "조건을 만족할수록 점점 강해지는" 버프가 많습니다. 예를 들어 치명타를
적중시킬 때마다 치명타 데미지가 누적 증가하거나, 특정 공격을 반복할수록 방어 관통이
쌓이는 식입니다. 이런 버프들은 공통적으로 아래 요구를 가집니다.

- 스택마다 효과 퍼센트가 커진다(선형 누적).
- 스택에는 **최대치**가 있고, 다단 히트로 한꺼번에 폭증하지 않도록 **스택 간 쿨다운**이
  필요하다.
- 스택이 오르는 **조건**이 버프마다 다르다(치명타 적중, 특정 스킬 사용, 다른 버프 변화 등).
- UI(버프 아이콘의 "+15%" 표기)와 데미지 계산이 **같은 효과값**을 봐야 한다.

이 요구를 버프마다 개별 구현하면 중복과 버그가 늘어나므로, 공통 베이스로 추상화하는
것이 목표였습니다.

### 설계 개요

```
             ┌───────────────────────────────────────────┐
             │              CustomStackBuff               │
             │  - percentPerStack (스택당 효과)           │
             │  - maxStack / stackCooldown (스택 규칙)     │
             │  - currentStack                             │
             │  - stackCondition (조건 주입)  ◀── 버프별로 다름
             │                                             │
             │  PercentValue = percentPerStack * stack ───┼──▶ UI 표기 / 데미지 계산
             └───────────────────────────────────────────┘
                        ▲                     ▲
             OnHit(공격 이벤트)      TryAddStack (최대치·쿨다운 확인)
```

핵심은 **"스택을 언제 올릴지(조건)" 와 "효과가 얼마인지(계산)" 를 분리**한 점입니다.
효과 계산은 `percentPerStack × currentStack` 하나로 고정하고, 스택 상승 조건만 버프별로
주입받게 했습니다.

### 핵심 개념 세 가지

1. **스택 규칙의 내장 (최대치 + 쿨다운)**
   스택 증가를 `TryAddStack()` 하나로 통일하고, 최대치 도달·쿨다운 중이면 실패시킵니다.
   덕분에 개별 버프가 "언제 스택이 가능한지" 를 다시 구현할 필요가 없습니다.

2. **조건부 스택업 (트리거 분리)**
   "치명타일 때만", "특정 공격 타입일 때만" 같은 조건을 함수로 주입받습니다. 전투
   이벤트가 발생하면 조건을 평가하고, 통과 시에만 스택을 시도합니다.

3. **효과값의 단일 노출 (IPercentExpression)**
   현재 효과 퍼센트를 프로퍼티 하나로 노출합니다. UI 표기와 데미지 계산이 같은 값을
   참조하므로, 표시와 실제 효과가 어긋나는 버그를 원천 차단합니다.

### 핵심 로직 (의사코드)

```csharp
// 공격 이벤트 정보 (스택 조건 판정용)
struct HitEvent { bool isHit; bool isCritical; float damage; ... }

class CustomStackBuff : TimedBuff, IPercentExpression
{
    float percentPerStack;      // 예: 0.05 = 스택당 +5%
    int   maxStack;
    float stackCooldown;        // 스택 간 최소 간격
    int   currentStack;
    Func<HitEvent, bool> condition;   // 버프별 스택 조건(주입)

    float cooldownTimer;

    // UI/계산이 공유하는 현재 효과값
    float PercentValue => percentPerStack * currentStack;

    // 전투 이벤트가 들어오면 조건을 확인하고 스택 시도
    bool OnHit(HitEvent e)
    {
        if (condition != null && !condition(e)) return false;
        return TryAddStack();
    }

    bool TryAddStack()
    {
        if (currentStack >= maxStack) return false;   // 최대치
        if (cooldownTimer > 0)         return false;   // 쿨다운 중
        currentStack++;
        cooldownTimer = stackCooldown;
        OnStackChanged();                              // UI 갱신 훅
        return true;
    }

    void OnTick(float dt) { if (cooldownTimer > 0) cooldownTimer -= dt; }
}
```

사용 예:

```csharp
// "치명타 적중 시에만" 스택되는 치명타 증폭 버프
var critAmp = new CustomStackBuff(
    percentPerStack: 0.05f, maxStack: 5, stackCooldown: 0.5f,
    condition: e => e.isHit && e.isCritical);

// 전투 중 공격 판정마다
critAmp.OnHit(hitEvent);

// 데미지 계산에서
float bonus = critAmp.PercentValue;   // 스택 수에 비례
```

### 고민한 점 / 트레이드오프

- **다단 히트로 인한 스택 폭증** — 슈퍼콤보처럼 짧은 시간에 여러 번 타격이 들어가면
  한 번의 스킬로 최대 스택까지 도달해 밸런스가 무너질 수 있었습니다. **스택 간 쿨다운**을
  두어 "일정 시간에 한 번만" 오르도록 제한했습니다.
- **표시값과 실제값 불일치** — 초기에 UI 표기와 데미지 계산이 각각 값을 계산하면
  어긋날 위험이 있었습니다. `PercentValue` 하나로 노출해 **단일 진실 원천**을 만들었습니다.
- **조건을 상속 vs 주입** — 버프마다 서브클래스로 조건을 오버라이드하는 방법도 있었지만,
  클래스 폭증을 피하고 재사용성을 높이기 위해 **조건을 주입**하는 방식을 택했습니다.

### 결과 / 배운 점

효과 계산을 고정하고 조건만 주입하는 구조로, 새로운 증폭 버프를 추가할 때 계산 로직을
건드리지 않고 조건과 수치만 지정하면 되었습니다. "언제(조건)" 와 "얼마나(효과)" 를
분리하는 것이 확장성과 밸런싱 대응 속도에 크게 기여한다는 점을 체감했습니다.

---

## 2. BulletTimeBuff — 슬로모션 연출 버프

## 배경 / 문제

특정 스킬이 발동되면 일정 시간 동안 **상대만 느려지고 버프 소유자는 정상 속도로
움직이는** 불릿타임 연출이 필요했습니다. 단순해 보이지만 요구사항을 뜯어보면
전형적인 `Time.timeScale` 슬로모션으로는 풀리지 않습니다.

- **선택적 감속** — `Time.timeScale`은 전역이라 양쪽 모두 느려집니다. 버프 소유자는
  정상 속도여야 하므로, 캐릭터 단위로 시간을 다르게 흘려야 합니다.
- **연출 이상의 게임플레이 효과** — 불릿타임 중에는 최종 데미지 보정 옵션이 함께
  적용되어야 합니다. 즉 연출 상태를 데미지 계산 파이프라인도 알아야 합니다.
- **여러 시스템의 동시 반응** — 캐릭터 애니메이션 속도, 전용 카메라 전환, 데미지
  보정, 리플레이 기록이 한 버프의 시작/종료에 맞춰 함께 움직여야 합니다.
- **리플레이 재현** — 전투 리플레이 시스템이 있어, 불릿타임의 시작/종료 시점이
  기록되지 않으면 리플레이가 실제 전투와 달라집니다.
- **중첩 금지** — 불릿타임이 겹치면 시간 배율과 복원 로직이 꼬이므로, 동시에
  하나만 존재해야 합니다.

## 설계 개요 — "버프는 선언만, 적용은 구독자가"

핵심 결정은 **버프가 시간을 직접 만지지 않는 것**입니다. 버프는 라이프사이클
(시작/종료) 시점에 이벤트를 발행하고 리플레이에 기록하는 일만 하며, 실제 감속·
카메라·데미지 반응은 각 시스템이 이벤트를 구독해 처리합니다.

```
BulletTimeBuff : Buff
  │ OnEnter ──▶ eventBus.Fire(BulletTimeStarted, owner, ratio)
  │             replay.Record(BulletTimeMark(time, on: true))
  │ OnExit  ──▶ eventBus.Fire(BulletTimeEnded, owner, ratio)
  │             replay.Record(BulletTimeMark(time, on: false))
  ▼
CombatEventBus (전투 이벤트 버스)
  │
  ├─▶ 상대 측 CombatListener ──▶ battleState.EnterBulletTime(owner, ratio)
  │                               │  IsActive / Owner / Ratio 보관
  │                               │  camera.SetBulletTimeMode(true)
  │                               └▶ 상대 캐릭터.ScaleAnimationTime(ratio, on: true)
  │
  └─▶ (종료 시) battleState.ExitBulletTime() + 애니메이션 속도 복원
```

버프 클래스 자체는 다음이 전부입니다.

```csharp
class BulletTimeBuff : Buff
{
    public override void OnEnter()
    {
        base.OnEnter();
        float ratio = abilityData.Get(AbilityKey.BulletTimeRatio); // 데이터 주도
        eventBus.Fire(CombatEvent.BulletTimeStarted, this, ratio);
        replay.Record(new BulletTimeMark(clock.TotalTime, active: true));
    }

    public override void OnExit()
    {
        base.OnExit();
        float ratio = abilityData.Get(AbilityKey.BulletTimeRatio);
        eventBus.Fire(CombatEvent.BulletTimeEnded, this, ratio);
        replay.Record(new BulletTimeMark(clock.TotalTime, active: false));
    }
}
```

감속 비율조차 하드코딩이 아니라 스킬 어빌리티 데이터에서 읽습니다. 버프 생성도
버프 팩토리에서 어빌리티 타입에 따라 만들어지는 **데이터 주도** 구조라, 기획이
테이블에서 감속 비율과 지속시간을 조정할 수 있습니다.

## 동작 흐름의 디테일

### 1). "상대만 느려지게" 만드는 구독자 측 가드

각 캐릭터의 전투 리스너가 같은 이벤트를 구독하지만, 핸들러 첫 줄의 가드가 처리
주체를 결정합니다.

```csharp
void OnBulletTimeStarted(Buff buff, float ratio)
{
    // 버프 소유자 자신의 리스너는 무시 → 상대 측에서만 처리
    if (self == null || buff.Owner == null || buff.Owner == self) return;
    if (ratio <= 0) return;                      // 데이터 오류 방어

    battleState.EnterBulletTime(buff.Owner, ratio);
    buff.Owner.Opponent?.ScaleAnimationTime(ratio, on: true);   // 상대 감속
}
```

`buff.Owner == self`이면 리턴하므로 **버프 소유자가 아닌 쪽의 리스너**가 이벤트를
소비합니다. 감속 대상은 버프를 걸지 않은 캐릭터이고, `Time.timeScale`은 전혀
건드리지 않으므로 버프 소유자는 정상 속도를 유지합니다. 누가 느려질지를
이벤트 수신자 스스로 판정하게 해, 발행자(버프)는 대상 목록을 알 필요가 없습니다.

### 2). 상태별 애니메이션 속도 스케일과 복원

감속은 캐릭터의 현재 상태에 맞춰 적용됩니다. 중요한 것은 복원 로직입니다 —
무조건 `1f`로 되돌리는 게 아니라, **그 시점의 "원래 속도"를 다시 계산해서**
복원합니다.

```csharp
void ScaleAnimationTime(float ratio, bool on)
{
    if (IsAttacking)                  // 공격 중이면 공격 속도 체계로 감속
        SetAttackSpeed(currentAttack, on, ratio);
    else if (IsHitOrEvading)          // 피격/회피 중이면 상태별 원래 속도 계산
    {
        float origin = state switch
        {
            State.Hit   => CalcHitAnimSpeed(opponent),      // 상대 공격에 의존
            State.Evade => CalcEvadeSpeed(self, stamina),   // 스태미나에 의존
            _           => currentSpeed
        };
        animSpeed = on ? origin * ratio : origin;   // 켤 때 곱, 끌 때 원래 값
    }
    else
        animSpeed = on ? 1f * ratio : 1f;
}
```

피격 애니메이션 속도는 상대 공격에, 회피 속도는 스태미나에 의존하기 때문에
"1f 복원"은 오답입니다. 불릿타임이 풀리는 순간의 문맥에서 원래 속도를 재산출하는
것이 "슬로모션이 안 풀리는" 혹은 "풀렸는데 속도가 이상한" 버그를 막는 핵심입니다.

### 3). 전역 상태 = 다른 시스템을 위한 단일 진실 원천

전투 상태 객체가 `IsActive / Owner / Ratio`를 보관하고 전용 카메라를 켭니다.
이 상태는 연출용이 아니라 **게임플레이 계산의 참조점**입니다. 데미지 파이프라인이
이렇게 씁니다.

```csharp
// 불릿타임 중이고, 때린 쪽이 불릿타임 소유자라면 최종 데미지 보정
if (battleState.BulletTime.IsActive &&
    battleState.BulletTime.Owner == hitter)
{
    var buff = hitter.FindActiveBuff(AbilityType.BulletTime);
    finalDamageModifier += buff?.Get(AbilityKey.FinalDamageAlter) ?? 0;
}
```

연출 상태와 데미지 보정이 서로 다른 값을 보고 어긋나지 않도록, "지금 불릿타임인가
/ 누구의 것인가"를 한 곳에서만 판정합니다.

### 4). 유일 버프 규칙과 리플레이

- **중첩 차단** — 버프 시스템의 유일 버프 목록에 불릿타임 타입을 등록해 동시에
  하나만 존재하게 합니다. `OnExit`이 `ExitBulletTime()`을 조건 없이 호출해도
  안전한 것은 이 유일성 보장 덕분입니다. 또한 라운드 전환 같은 특정 시점에는
  양측 모두에게 강제 해제를 걸어 상태가 다음 국면으로 새지 않게 정리합니다.
- **리플레이 결정성** — 시작/종료 시점에 타임스탬프와 on/off를 리플레이 스트림에
  기록합니다. 불릿타임은 애니메이션 속도와 데미지에 영향을 주므로, 기록하지
  않으면 리플레이가 실제 전투와 달라집니다. "연출도 게임 상태다"라는 관점이
  반영된 부분입니다.

## 고민한 점 / 트레이드오프

- **Time.timeScale vs 캐릭터별 속도 스케일** — 전역 timeScale은 구현이 쉽지만
  선택적 감속이 불가능하고, 물리·UI·타이머가 한꺼번에 영향을 받습니다. 캐릭터별
  애니메이션 속도 스케일은 상태(공격/피격/회피)마다 속도 체계가 달라 복원 로직이
  복잡해지는 대신, "누구를 얼마나 느리게"를 정밀하게 제어할 수 있습니다.
- **이벤트 버스의 양면** — 버프와 반응 시스템(카메라·데미지·애니메이션·리플레이)의
  결합을 끊어, 새 반응을 추가할 때 버프 코드를 수정하지 않아도 됩니다. 대신
  발행-구독 연결이 암묵적이라 흐름 추적이 어렵고, 느슨한 타입의 이벤트 페이로드는
  캐스팅 실수를 컴파일 타임에 잡지 못합니다. 구독자 측 방어 가드(널 체크,
  `ratio <= 0` 체크)로 런타임 안전을 보강했습니다.
- **무조건 리셋 vs 참조 카운트** — 종료 시 참조 카운트 없이 전역 상태를 끕니다.
  유일 버프 규칙이 전제이므로 올바르지만, 이 전제가 깨지면(예: 양측이 동시에
  불릿타임 스킬을 갖는 기획) 먼저 끝난 버프가 남은 버프의 상태까지 지우는 버그가
  됩니다. 규칙(유일성)과 구현(무조건 리셋)이 한 쌍으로 묶여 있다는 점을
  명시적으로 관리해야 합니다.
- **처리 주체의 가드 규약** — "소유자 측은 무시하고 상대 측이 처리"라는 규약은
  가드 한 줄에 담겨 있어 미묘합니다. 대신 발행자가 수신자를 몰라도 되는 대칭적인
  구독 구조를 유지할 수 있었습니다.

## 결과 / 배운 점

- 연출 버프라도 **데미지·리플레이·카메라와 얽히는 순간 게임 상태**가 됩니다.
  상태를 한 곳에 모으고, 시작/종료를 이벤트로 방송하고, 리플레이에 기록하는
  세 가지가 갖춰져야 "가끔 안 풀리는 슬로모션" 류의 버그가 사라집니다.
- **복원은 저장이 아니라 재계산일 수 있습니다.** 원래 속도가 문맥(상대 공격,
  스태미나)에 의존하면, 켤 때 값을 저장했다가 되돌리는 방식보다 풀리는 시점의
  문맥으로 재산출하는 편이 안전했습니다.
- 버프의 역할을 "효과 선언"으로 좁히고 부작용을 구독자에게 넘기는 구조는, 이후
  유사한 전장 단위 상태 버프를 추가할 때 버프 클래스를 수 줄 수준으로 유지하는 데
  그대로 재사용되었습니다.

## 공통 설계 원칙 (두 버프에서 반복된 것)

1. **트리거/부작용을 로직에서 분리한다.**
   - CustomStackBuff: "스택 조건" 을 계산에서 분리해 주입.
   - BulletTimeBuff: "시간 제어(부작용)" 를 인터페이스로 분리.
2. **단일 진실 원천을 만든다.**
   - 효과값(PercentValue)을 한 곳에서 노출해 UI/계산 불일치를 차단.
3. **상태 전이를 명확히 한다.**
   - 최대치·쿨다운·멱등 제거처럼 경계 조건을 베이스에서 규칙화.

이 원칙들은 이후 다른 버프를 추가할 때도 그대로 재사용되어, 기능 추가 속도와 밸런싱
대응 속도를 높이는 데 도움이 되었습니다.

---

### 부록 — 실제 담당 범위 (요약)

- 스택형 증폭 버프 계열(치명타 데미지/관통 증폭 등)의 공통 베이스와 개별 버프 구현
- 조건부 스택업(공격 결과·버프 변화 트리거) 및 스택 쿨다운 처리
- 불릿 타임(연출용 시간 감속) 버프와 관련 시간 제어 연동
- (참고) 위 버프들이 물리는 데미지 계산과의 연동

> 구체 수치(스택당 %, 쿨다운, 감속 비율 등)와 명칭은 회사 자산이라 본 문서에는 예시로만
> 표기했습니다. 면접 등에서 필요한 경우 기억에 근거해 구두로 보완하시면 됩니다.
