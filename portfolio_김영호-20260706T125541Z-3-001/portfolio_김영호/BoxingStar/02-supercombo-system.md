# 02. 슈퍼 콤보 시스템

**프로젝트:** 복싱스타 · **역할:** 슈퍼 콤보 시스템 구현(본인 직접 구현)

캐릭터가 게이지를 채워 발동하는 강력한 특수기(슈퍼 콤보)를 담당했습니다. 발동 시
캐릭터마다 다른 효과(HP/DP 회복·흡수, 스태미너 감소, 데미지 증폭 등)가 적용되어야
했고, 콘텐츠(스킬)가 계속 추가되는 라이브 서비스 특성상 확장성이 중요했습니다.

---

## 배경 / 문제

- 슈퍼 콤보는 **게이지가 충전**되면 발동 가능해지고, 발동 시 **여러 효과**가 한꺼번에
  적용됩니다(예: DP 회복, 상대 스태미너 감소, 특정 대상에 데미지 증가).
- 슈퍼 콤보 스킬은 종류가 많고 계속 추가되므로, 효과를 if 분기로 처리하면 스킬이
  늘 때마다 코드가 비대해집니다.
- 효과 수치는 스킬 데이터/장비 레벨에 따라 달라져야 합니다(데이터 주도).

## 설계 개요

효과를 **"효과 타입 → 처리 함수" 디스패치 테이블**로 관리했습니다. 스킬 데이터에
포함된 효과 타입 목록을 순회하며, 각 타입에 매핑된 핸들러를 호출합니다. 새로운 효과가
생기면 테이블에 항목 하나를 추가하면 되고, 발동 로직 자체는 바뀌지 않습니다.

```
게이지 충전 ──(만충)──▶ 발동 가능
      발동 시:
        for (효과 타입 in 스킬데이터.효과목록)
              dispatch[효과타입] (대상, 공격결과, 스킬데이터)
                     │
        ┌────────────┼───────────────┬───────────────┐
        ▼            ▼               ▼               ▼
   ChargeHp     ChargeDp        DrainStamina    IncreaseDamage ...
   (HP 회복)    (DP 회복)        (스태미너 감소)  (데미지 증폭)
```

## 핵심 로직 (의사코드)

```csharp
// 효과 처리 시그니처
delegate void ProcessSkillAbility(Character target, AttackResult result, SuperComboSkillData data);

// 효과 타입 → 처리 함수 매핑 (초기화 시 1회 등록)
dispatch[AbilityType.ChargeHp]      = OnChargeHp;
dispatch[AbilityType.ChargeDp]      = OnChargeDp;
dispatch[AbilityType.DrainStamina]  = OnDrainStamina;
// ... 새 효과는 여기 한 줄 추가

// 발동
void Execute(SuperComboSkillData data, Character target, AttackResult result) {
    foreach (var ability in data.Abilities)
        if (dispatch.TryGetValue(ability.Type, out var handler))
            handler(target, result, data);
}

// 각 핸들러는 스킬 데이터/장비 레벨에서 수치를 읽어 적용 (데이터 주도)
void OnChargeHp(Character t, AttackResult r, SuperComboSkillData d) {
    float pct = d.GetValue(AbilityType.ChargeHp, gearLevel);
    t.RecoverHp(t.MaxHp * pct);
}
```

## 고민한 점 / 트레이드오프

- **if 분기 vs 디스패치 테이블** — 스킬이 계속 추가되는 라이브 특성상, 분기문 확장은
  유지보수 지옥이 됩니다. 타입→핸들러 매핑으로 **발동 로직과 효과 구현을 분리**해,
  효과 추가가 국소 변경으로 끝나게 했습니다.
- **수치의 데이터 주도** — 효과 수치를 코드 상수로 두지 않고 스킬 데이터·장비 레벨에서
  읽게 해, 기획이 데이터만 바꿔도 밸런싱이 가능하도록 했습니다.
- **게이지와 발동의 분리** — 충전 조건(피격/공격 등으로 게이지 증가)과 발동 시 효과
  적용을 분리해 각각 독립적으로 다루도록 했습니다.

## 결과 / 배운 점

효과를 데이터+디스패치로 다루니 신규 슈퍼 콤보 추가가 "데이터 등록 + (필요 시) 핸들러
한 개 추가" 수준으로 단순해졌습니다. 라이브 서비스에서 콘텐츠 추가 빈도가 높을수록,
분기 대신 **데이터 주도 + 디스패치** 설계의 이점이 커진다는 것을 체감했습니다.
