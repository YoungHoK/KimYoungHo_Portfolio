# 상점 · 재화 · 수익화 시스템

**프로젝트:** Box3Match(매치3 퍼즐) · **역할:** 상점/재화/수익화 구현(본인 직접 구현)

여러 재화(캐시·골드)와 다양한 상품(캐릭터·코스튬·글러브 등), 그리고 로테이션/한정 상점을
포함한 상점 시스템을 담당했습니다. 결제가 얽혀 있어 정합성과 예외 처리가 특히 중요했습니다.

---

## 배경 / 문제

- 상품 구매에 **재화가 여러 종류**입니다(현금 결제 캐시, 게임 내 골드 등). 재화별로
  구매 흐름과 검증이 다릅니다.
- 상품 **종류가 다양**하고(캐릭터/코스튬/글러브/성장 상품 등), **로테이션·한정 상점**처럼
  구성이 수시로 바뀝니다.
- 결제는 실패·취소·중복이 발생할 수 있어 **서버 확정 우선 + 명확한 결과 처리**가
  필수입니다.

## 설계 개요

구매 흐름을 "상품 + 결제 수단"의 조합으로 일반화하고, 민감한 구매는 서버 확정 후 결과를
콜백으로 돌려주도록 통일했습니다. 상품의 표시 상태(보유/구매가능/재화부족/한정마감)는
데이터에서 계산해 UI 가 그대로 표시하게 했습니다.

```
[상점 데이터] 상품 목록 · 가격 · 재화 종류 · 로테이션/한정
      │  각 상품 상태 계산
      ▼
  상태 ∈ {구매가능, 보유중, 재화부족, 한정마감}
      │  구매 요청(상품, 결제수단)
      ▼
  ├─ 골드 구매  ─▶ 서버 확정 ─▶ 결과 콜백(성공/실패)
  └─ 캐시 결제  ─▶ 스토어 결제 → 영수증 검증(서버) ─▶ 결과 콜백
```

## 핵심 로직 (의사코드)

```csharp
// 결제 수단에 따라 흐름 분기, 결과는 콜백으로 통일
void Purchase(Product p, PayMethod method, Action<bool> onResult) {
    switch (method) {
        case PayMethod.Gold:
            Network.Request(new BuyByGoldReq(p.Id), res => Finish(res, onResult));
            break;
        case PayMethod.Cash:
            store.Purchase(p.StoreId, receipt =>            // 스토어 결제
                Network.Request(new VerifyReceiptReq(p.Id, receipt), // 서버 영수증 검증
                    res => Finish(res, onResult)));
            break;
    }
}

void Finish(Response res, Action<bool> onResult) {
    if (res.ok) { inventory.ApplyServerState(res.state); }  // 서버 확정 반영
    onResult(res.ok);                                       // 성공/실패 통지
}

// 상품 상태는 데이터에서 계산해 UI 가 표시
ProductState Evaluate(Product p) {
    if (p.IsOwned)            return ProductState.Owned;
    if (p.SoldOutOrExpired)   return ProductState.LimitedClosed;
    if (!Wallet.CanAfford(p)) return ProductState.NotEnough;
    return ProductState.Buyable;
}
```

## 고민한 점 / 트레이드오프

- **서버 확정 우선** — 재화·아이템 지급을 클라이언트가 먼저 반영하면 부정·불일치 위험이
  큽니다. 특히 캐시 결제는 **스토어 결제 → 서버 영수증 검증** 후에만 지급하도록 했습니다.
- **결제 예외 처리** — 취소·중복·네트워크 실패 등 경로가 많아, 결과를 콜백 하나로 모으고
  실패 시 안내·롤백을 일관되게 처리했습니다.
- **상태 계산의 단일화** — "구매가능/보유/부족/마감"을 곳곳에서 판단하지 않고 단일 계산
  함수로 도출해 표시 불일치를 줄였습니다.
- **로테이션/한정 상점** — 구성이 자주 바뀌므로 상품을 데이터 주도로 다뤄, 상점 개편 시
  코드 변경을 최소화했습니다.

## 결과 / 배운 점

상점은 재미보다 **정합성·신뢰성**이 우선인 영역입니다. 결제를 서버 확정 우선으로 처리하고
결과 흐름을 통일한 것이, 지급 불일치·중복 결제 같은 치명적 버그를 막는 핵심이었습니다.
