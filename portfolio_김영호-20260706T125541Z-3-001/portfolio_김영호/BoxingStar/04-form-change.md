# 폼 체인지 (캐릭터 폼 전환)

**프로젝트:** 복싱스타 · **역할:** 폼 체인지 시스템 구현(본인 직접 구현)

게이지를 채우면 캐릭터가 일정 시간 강화 상태로 "변신"하는 폼 체인지를 담당했습니다.
변신 중에는 전용 버프·스킬 세트가 적용되고, 리플레이에서도 동일하게 재현되어야 합니다.

---

## 배경 / 문제

- 전투 중 특정 조건으로 **폼 체인지 게이지**가 차오르고, 만충 시 발동해 일정 시간
  강화 폼으로 전환됩니다.
- 폼 전환 시 **전용 버프 세트와 스킬 구성**이 적용되고, 시간이 끝나면 원래 폼으로
  되돌아가야 합니다.
- 복싱스타는 리플레이 기능이 있어, 폼 전환 시작/종료가 **리플레이에서도 정확히
  재현**되어야 합니다(결정성).

## 설계 개요

폼 체인지를 "게이지 → 발동 → 강화 상태(버프 세트 적용) → 시간 종료 → 복원" 의 상태
전이로 다뤘습니다. 발동/복원 시점에 폼 전용 버프 목록을 일괄 적용/해제하고, 그 시점을
리플레이 이벤트로 기록해 재생 시 동일 시점에 재현합니다.

```
[게이지 충전] ──(만충)──▶ 폼 체인지 발동
      ├─ 폼 전용 버프 세트 적용 (formChangeBuffIDList)
      ├─ 폼 전용 스킬 구성으로 전환
      └─ 리플레이: FormChangeStart 이벤트 기록
              │ (지속시간)
              ▼
   시간 종료 ──▶ 버프 세트 해제 · 원래 폼 복원 · 리플레이 종료 이벤트
```

## 설계 개선 — "시동" 로직의 공통화 (BaseHandler 추출)

폼 체인지를 구현하면서, 발동 순간의 **"시동(activation/startup)"** 흐름이 기존
메가펀치(MegaPunch)의 시동과 상당히 유사하다는 점을 발견했습니다. 두 기능 모두
"게이지/조건 충족 → 발동 시작 → 효과 적용 개시" 라는 같은 골격을 가집니다.

기존 구조에서는 `MegaPunchHandler` 가 다른 클래스에서 파생되어 있었고, 폼 체인지는
별개로 다뤄질 상황이었습니다. 그대로 두면 유사한 시동 로직이 두 곳에 중복되었을
것입니다. 그래서 **`MegaPunchHandler` 의 시동 부분을 공통 베이스인 `BaseHandler` 로
분리**하고, `MegaPunchHandler` 와 `FormChangeHandler` 가 이를 **상속**하도록 리팩토링했습니다.

```
                 (기존)                              (개선)
   OtherBase                              BaseHandler  ← 시동 공통 로직 추출
      └─ MegaPunchHandler                    ├─ MegaPunchHandler   (BaseHandler 상속으로 변경)
   FormChangeHandler (별개)                   └─ FormChangeHandler  (시동 로직 재사용)
```

```csharp
// 공통 시동 로직을 베이스로 추출
abstract class BaseHandler {
    protected abstract void OnActivateStart();  // 각 핸들러가 세부만 구현
    public void Activate() {
        PrepareActivation();     // 공통: 게이지 소모/상태 진입 등 시동 준비
        OnActivateStart();       // 개별: 폼 전환 / 메가펀치 시동
    }
}

class MegaPunchHandler  : BaseHandler { protected override void OnActivateStart() { /* 메가펀치 시동 */ } }
class FormChangeHandler : BaseHandler { protected override void OnActivateStart() { /* 폼 전환 시동 */ } }
```

이로써 시동 흐름이 한 곳(BaseHandler)에 모여 중복이 사라졌고, 두 기능의 발동 처리가
일관되게 유지되며, 이후 유사한 "시동형" 핸들러를 추가할 때도 베이스를 재사용할 수
있게 되었습니다.

## 핵심 로직 (의사코드)

```csharp
// 게이지 충전 → 발동 가능
void AddGauge(float amount) {
    gauge = Min(gauge + amount, maxGauge);
    if (gauge >= maxGauge && reactivatePossible) Activate();
}

void Activate() {
    // 폼 전용 버프 세트를 일괄 적용
    foreach (var buffId in formChangeBuffIdList) ApplyBuff(buffId);
    SwapSkillSet(formChangeSkillAbilities);         // 스킬 구성 전환
    replay.Record(FormChangeStart, time, isPlayer, costumeId); // 리플레이 기록
    remaining = duration;
}

void Tick(float dt) {
    if (!active) return;
    remaining -= dt;
    if (remaining <= 0) Revert();
}

void Revert() {
    foreach (var buffId in formChangeBuffIdList) RemoveBuff(buffId);
    RestoreSkillSet();
    replay.Record(FormChangeEnd, time, isPlayer);
}
```

## 고민한 점 / 트레이드오프

- **버프 세트의 일괄 적용/해제** — 폼 전환 시 여러 버프가 함께 켜지고 꺼져야 하므로,
  개별 처리 대신 폼에 속한 버프 ID 목록을 한 단위로 적용/해제해 상태 누락을 방지했습니다.
- **리플레이 결정성** — 폼 전환은 화면 연출과 스탯 변화를 동반해, 리플레이에서 시점이
  어긋나면 재생이 깨집니다. 발동/종료를 이벤트로 기록해 **재생 시 동일 시점에 재현**되게
  했습니다.
- **재발동 조건 관리** — 폼 중 재발동/게이지 충전 규칙을 플래그로 명확히 관리해, 중복
  발동이나 상태 꼬임을 막았습니다.
- **중복 제거를 위한 베이스 추출** — 폼 체인지와 메가펀치의 시동 유사성을 발견하고,
  `MegaPunchHandler` 의 시동 로직을 `BaseHandler` 로 끌어올려 두 핸들러가 상속하게
  했습니다. 상속 구조를 바꾸는 리팩토링이라 기존 메가펀치 동작이 회귀하지 않는지
  확인하는 것이 관건이었고, 시동 골격만 공통화하고 세부는 각자 오버라이드하도록 경계를
  좁혀 리스크를 줄였습니다.

## 결과 / 배운 점

"일시적 강화 상태"는 적용은 쉬워도 **정확한 복원과 재현**이 어렵습니다. 버프 세트를 한
단위로 다루고 상태 전이 시점을 리플레이 이벤트로 명시한 것이, 복원 누락·재생 불일치
버그를 줄이는 핵심이었습니다.
