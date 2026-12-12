# 강원 통합생활정보 (gangwon)

https://seosan-info.github.io/gangwon/

원주 · 춘천 · 강릉 · 동해·삼척 · 속초·양양 · 평창·정선 6개 권역의 생활정보 사이트로 가는 통합 허브입니다.
허브는 지역 카드만 두고, 실제 수록 내용은 각 지역 저장소(`wonju`, `chuncheon`, `gangneung`,
`donghae-samcheok`, `sokcho-yangyang`, `pyeongchang-jeongseon`)에 있습니다.

- `index.html` — 지역 카드 · 권역 이동(충남·세종 / 전북 / 전남·광주 / 충북 / 강원) · 홈 화면 추가
- `guide/index.html` — 지역별·주제별 전체 목록 색인(검색 유입용)
- `?me=1` 은 지역 카드와 권역 이동 링크로 그대로 이어집니다(조회수 집계 제외).
- 통계: Firebase RTDB `site_stats/gangwon`
