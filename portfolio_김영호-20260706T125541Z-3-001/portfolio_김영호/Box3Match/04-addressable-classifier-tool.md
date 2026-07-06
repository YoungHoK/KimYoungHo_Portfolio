# Addressable 자동 분류 에디터 툴

**프로젝트:** Box3Match(매치3 퍼즐) · **역할:** 에셋 파이프라인 툴 구현(본인 직접 구현)

프리팹 등 에셋을 Addressable 시스템에 자동으로 분류·등록하는 커스텀 에디터 툴을
만들었습니다. 수작업 등록의 실수와 반복을 없애기 위한 워크플로 자동화입니다.
일반화한 재구현 코드와 테스트는 별도 폴더 [`AddressableClassifier/`](../AddressableClassifier/)
에 있습니다.

---

## 배경 / 문제

- 프로젝트에는 자동 등록 대상 에셋(예: 캐릭터/코스튬 파츠 프리팹 등)이 많았고, 이를
  Addressable 그룹에 **일일이 수동 등록**하면 실수·누락이 잦고 시간이 많이 듭니다.
- 새 에셋이 추가될 때마다 같은 작업을 반복해야 하고, 규칙(어떤 폴더의 무엇을 어느
  그룹에)을 사람이 기억해 적용하면 일관성이 깨집니다.
- 잘못 등록하면 런타임 로딩 실패로 이어질 수 있어, **적용 전 확인**이 필요합니다.

## 설계 개요

"대상 에셋을 스캔 → 규칙으로 분류(그룹·주소·라벨 결정) → 미리보기 → Addressable 세팅에
일괄 등록" 파이프라인으로 만들었습니다. 핵심은 **판단(분류 계산)과 부작용(세팅 반영)의
분리**입니다. 분류 로직은 Addressables API 에 의존하지 않는 순수 로직으로 두어 검증이
쉽고, 실제 등록만 얇은 계층이 담당합니다.

```
[대상 폴더/에셋] ─▶ 스캔 ─▶ 규칙 매칭(그룹/주소/라벨 계산)  ← 순수 로직(테스트 가능)
                                     │
                              미리보기(적용 대상/미매칭/주소 충돌)  ← 적용 전 확인
                                     │ 확인 후
                                     ▼
                      Addressable 세팅에 일괄 등록  ← Addressables API(부작용)
```

## 핵심 로직 (의사코드)

```csharp
// 1) 판단: 규칙으로 계획 수립 (순수 로직 — 패키지/에디터 없이 테스트 가능)
Plan BuildPlan(assetPaths, rules) {
    foreach (path in assetPaths) {
        rule = FirstMatch(path, rules);          // 폴더/확장자 등으로 첫 매칭
        if (rule == null) { plan.Unmatched.Add(path); continue; }
        address = ComputeAddress(path, rule);    // 파일명/상대경로 등
        if (이미_사용된_주소) plan.Conflicts.Add(...);  // 충돌 사전 감지
        plan.Entries.Add(new Entry(path, address, rule.Group, rule.Labels));
    }
}

// 2) 부작용: 계획을 실제 세팅에 반영 (Addressables API)
void Apply(Plan plan) {
    foreach (e in plan.Entries) {
        var group = GetOrCreateGroup(e.Group);
        var entry = settings.CreateOrMoveEntry(guidOf(e.Path), group);
        entry.address = e.Address;
        foreach (label in e.Labels) entry.SetLabel(label, true);
    }
}
```

## 고민한 점 / 트레이드오프

- **판단과 부작용 분리** — 분류 계산을 Addressables API 와 떼어내 순수 로직으로 두었기에,
  규칙 매칭·주소 계산·충돌 감지를 단위 테스트할 수 있었습니다. 세팅을 실제로 바꾸는
  위험한 부분은 얇은 계층에 격리했습니다.
- **적용 전 미리보기** — 대량 등록은 되돌리기 어려우므로, 적용 대상뿐 아니라 **미매칭
  에셋과 주소 충돌**을 먼저 보여줘 사고를 예방했습니다.
- **규칙화 vs 하드코딩** — 특정 에셋만 처리하도록 박아두면 확장이 어렵습니다. "폴더/확장자
  → 그룹/주소/라벨" 규칙으로 일반화해, 대상이 늘어도 규칙만 추가하면 되도록 했습니다.
- **일관성 확보** — 사람이 기억해 적용하던 규칙을 툴이 강제하니, 등록 누락·오등록이
  크게 줄었습니다.

## 결과 / 배운 점

반복되는 수작업을 툴로 자동화하면서, "문제를 발견하고 도구로 해결한" 경험을 얻었습니다.
특히 판단 로직을 부작용에서 분리한 설계 덕분에 **에디터 툴도 테스트 가능**하게 만들 수
있었고, 미리보기 같은 안전장치가 대량 작업의 신뢰성을 좌우한다는 것을 배웠습니다.
