# UK 대시보드 소재 매칭 예외

## 2026-12-01 · PCO 파트너십 영상 썸네일 누락

| 항목 | 값 |
| --- | --- |
| Meta 소재명 | `Alwz_PCO_vdo_chxrry-l_yuhann-p` |
| 대시보드 조회 키 | `chxrry-l_yuhann` |
| `meta-ads-list`의 썸네일명 | `광고파트너십_제품랜딩_Alwz_PCO_vdo_l_yuhann-p` |
| 썸네일 URL 열 | M열 |
| 수정 위치 | [index.html](../index.html)의 `getAdImg()` |
| 변경 내역 | [PR #12](https://github.com/phoebeinthehouse/meta-amazon-uk-dashboard/pull/12) |

- **원인** · 썸네일명에서 `chxrry-`가 빠져 기존 이름 매칭으로는 URL을 찾지 못한다.
- **처리** · 기존 매칭 결과가 없을 때 UK PCO 파트너십 영상의 해당 조회 키에만 지정된 썸네일명을 조회한다. 선택 기간에 따른 썸네일 시트 선택과 기존 일치 항목의 우선순위를 유지한다.
- **영향 범위** · By Creative 및 Weekly Trend by Creative의 썸네일 조회. Meta·Amazon 성과 조인과 집계에는 영향이 없다.
- **검증** · JavaScript 문법 검사와 매칭 테스트 9개를 통과했다. 운영 화면의 이미지 표시는 미확인이다.
- **제거 조건** · 원본 썸네일명이 수정되어 기존 매칭 규칙으로 이미지가 표시되는 것을 확인하면 `getAdImg()`에서 이 예외를 제거할 수 있다.
