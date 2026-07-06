# 05. 성장·보상 라이브 시스템 (미션 CRM · 시즌/미션 패스)

**프로젝트:** Box3Match(매치3 퍼즐) · **역할:** 성장·보상·수익화 시스템 구현(본인 직접 구현)

유저의 지속 플레이를 유도하는 성장·보상 시스템을 담당했습니다. 미션 진행도(CRM)와
시즌/미션 패스가 대표적이며, 재화 소비·보상 수령 등 서버 검증이 얽힌 흐름이 많았습니다.

---

## 배경 / 문제

- **미션 CRM** — 유저가 미션을 진행해 경험치를 쌓고 보상을 받는 시스템. 재화를 소비해
  경험치를 즉시 올리는 등의 흐름이 있어, 클라이언트가 임의로 처리하면 안 되고 **서버
  검증 후 결과를 반영**해야 합니다.
- **시즌/미션 패스** — 무료/유료 트랙의 보상, 구매 여부, 수령 가능/완료 상태를 정확히
  표시하고, 구매·수령 시 서버와 동기화해야 합니다.
- 공통적으로 "표시 상태 = 서버 상태" 를 어긋나지 않게 유지하는 것이 관건입니다.

## 설계 개요

보상류 흐름은 **낙관적 표시 대신 서버 확정 우선**으로 처리했습니다. 즉 재화 소비·보상
수령 같은 민감한 액션은 서버 요청 → 결과 수신 → 상태·UI 반영 순서로 진행하고,
"수령 가능/이미 수령/미달성" 같은 상태는 데이터에서 계산해 UI 가 그대로 표시하게 했습니다.

```
[미션 CRM]
  경험치 소비 요청(재화, 증가량) ─▶ 서버 검증 ─▶ RewardResult
        │(성공)                                   │
        └─▶ 진행도/보상 상태 갱신 ◀───────────────┘ ─▶ UI 반영

[시즌/미션 패스]
  패스 데이터(레벨·트랙·구매여부) ─▶ 각 보상의 상태 계산
        상태 ∈ {수령가능, 이미수령, 미달성, 유료전용}
  구매/수령 요청 ─▶ 서버 확정 ─▶ 상태 갱신 ─▶ UI 반영
```

## 핵심 로직 (의사코드)

```csharp
// 미션 CRM: 재화를 소비해 경험치를 올리는 민감 액션 → 서버 확정 우선
void RequestExpConsume(MissionCRMData target, int increaseExp, long consumeFinance,
                       Action<bool, RewardResult> onResult) {
    Network.Request(new ExpConsumeReq(target.Id, increaseExp, consumeFinance), res => {
        if (res.ok) {
            target.ApplyServerState(res.state);  // 서버 확정 상태로 반영
            onResult(true, res.reward);
        } else {
            onResult(false, null);               // 실패 시 롤백/안내
        }
    });
}

// 패스: 보상 상태는 데이터에서 "계산"해 UI 가 그대로 표시
RewardState Evaluate(PassRewardData r, PassProgress p) {
    if (r.IsPaidOnly && !p.HasPaidPass) return RewardState.PaidLocked;
    if (p.Level < r.RequiredLevel)      return RewardState.Locked;
    if (p.IsClaimed(r.Id))              return RewardState.Claimed;
    return RewardState.Claimable;
}
```

## 고민한 점 / 트레이드오프

- **서버 확정 우선 vs 낙관적 반영** — 재화·보상은 클라이언트가 먼저 반영하면 부정·불일치
  위험이 큽니다. 응답을 기다렸다 반영하는 대신 로딩·중복요청 방지로 체감 지연을 관리했습니다.
- **상태를 계산으로 도출** — "수령 가능/완료/잠김"을 곳곳에서 개별 판단하지 않고 데이터
  기반 단일 계산 함수로 도출해, 표시 불일치와 중복 수령 버그를 줄였습니다.
- **수익화 흐름의 신중함** — 구매/유료 트랙은 실패·취소·중복 결제 등 예외가 많아, 상태
  전이를 명확히 하고 서버 응답을 신뢰 원천으로 삼았습니다.

## 결과 / 배운 점

성장·수익화 시스템은 "표시 상태와 서버 상태의 일치"가 신뢰성의 핵심입니다. 민감한
액션을 서버 확정 우선으로 처리하고, 표시 상태를 데이터에서 계산하도록 통일한 것이
불일치성 버그를 크게 줄였습니다.
