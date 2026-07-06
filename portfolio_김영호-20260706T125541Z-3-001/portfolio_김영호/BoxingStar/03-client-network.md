# 03. 클라이언트 네트워크 계층

**프로젝트:** BoxingStar / Box3Match(매치3 퍼즐) 공통 · **역할:** 클라이언트 네트워크 코어 담당(본인 직접 구현)

프로젝트에서 가장 많이 다룬 모듈로, 서버와의 통신을 담당하는 클라이언트 네트워크
계층입니다. 로비·상점·클랜·패스 등 거의 모든 기능이 이 계층 위에서 서버와 데이터를
주고받았습니다.

---

## 배경 / 문제

- 수많은 기능이 각자 서버 요청을 보내는데, 각 화면이 직접 통신 코드를 작성하면
  중복·불일치가 생깁니다.
- 모바일 환경 특성상 **일시적 연결 끊김/타임아웃/재접속**이 잦아, 개별 화면이 이를
  매번 처리하는 것은 비현실적입니다.
- 요청은 대부분 **비동기**이며, 응답이 온 뒤 UI 를 갱신해야 합니다.

## 설계 개요

기능 코드는 "무엇을 요청하고 응답을 어떻게 쓸지"만 알면 되도록, 통신 세부(전송·대기·
재시도·에러 처리)를 네트워크 계층으로 모았습니다. 요청은 콜백 기반 비동기로 제공하고,
공통 실패 처리(타임아웃/재접속/로딩 표시)를 한곳에서 담당했습니다.

```
[기능 코드] Request(파라미터, onResult)         ← 기능은 이것만 안다
      │
      ▼
[네트워크 계층]
   ├─ 로딩 표시 / 중복요청 방지
   ├─ 전송 → 응답 대기(코루틴/비동기)
   ├─ 타임아웃 · 실패 → 재시도 / 재접속 플로우
   └─ 성공 → onResult(데이터)  → 기능 코드가 UI 갱신
```

## 핵심 로직 (의사코드)

```csharp
// 기능 코드 관점: 통신 세부를 몰라도 됨
Network.Request(new DailyRewardReq(rewardId), onResult: res => {
    if (res.ok) ui.ShowReward(res.reward);
});

// 네트워크 계층 관점
IEnumerator Send<TReq, TRes>(TReq req, Action<Result<TRes>> onResult) {
    ShowLoadingIfNeeded(req);
    for (int attempt = 0; attempt <= maxRetry; attempt++) {
        var op = transport.SendAsync(req);
        yield return WaitWithTimeout(op, timeout);

        if (op.TimedOut)         { if (attempt < maxRetry) continue; }   // 재시도
        else if (op.Disconnected){ yield return ReconnectFlow(); continue; }
        else { onResult(Result.Success(op.Response)); HideLoading(); yield break; }
    }
    onResult(Result.Fail());  // 공통 실패 처리
    HideLoading();
}
```

## 고민한 점 / 트레이드오프

- **공통 처리의 집중** — 타임아웃·재접속·로딩 표시·중복요청 방지를 네트워크 계층에
  모아, 기능 코드가 통신 예외를 신경 쓰지 않게 했습니다. 대신 계층이 비대해지지 않도록
  요청/응답 규약을 단순하게 유지했습니다.
- **콜백 기반 비동기** — 응답 후 UI 갱신을 콜백으로 연결했습니다(프로젝트 환경에 맞춰).
  콜백 중첩이 깊어질 수 있어, 요청 단위를 작게 나누고 화면별로 응답 핸들러를 명확히
  분리했습니다.
- **재접속 중 사용자 경험** — 끊김 시 즉시 실패시키기보다 재접속 플로우를 태워, 일시적
  네트워크 문제로 진행이 끊기지 않도록 했습니다.

## 결과 / 배운 점

통신 예외 처리를 한곳에 모으니, 신규 기능은 "요청을 정의하고 응답을 쓰는" 데만 집중할
수 있었습니다. 라이브 서비스에서 네트워크 안정성은 곧 체감 품질이라, 공통 계층에서의
견고한 실패·재접속 처리가 전체 완성도에 크게 기여한다는 것을 배웠습니다.
