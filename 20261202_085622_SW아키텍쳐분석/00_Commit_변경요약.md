# Commit 변경 요약

`0219666f9053b907d96d7e0aa7d0c6c1be3a73d4` → `20f78e62955134bfb69f97bca39bf93ccfaaa30f`, 1 Commit입니다. 신규 Commit의 제목은 `Ver. 2026.11.30.0 (#19)`입니다. 총 1,381개 경로가 달라졌으며, 파일 수 증가는 구현 코드 외에 결과·세션·검증 이력도 포함합니다.

| 영역 | 변경 파일 수 |
| --- | ---: |
| Config | 36 |
| Data | 694 |
| Drilling.Common | 12 |
| Drilling.File | 3 |
| Drilling.UI | 49 |
| docs | 457 |
| tests | 130 |

1. **새 Manual Inspection 계층**: Workspace/Models/OffsetBundle, Controller/Backend/UpdateMonitor, 2D 지도·산포도·브라우저·SAMPLE 화면과 팝업을 추가합니다. UI만 독립적으로 그린 것이 아니라 기존 Review/파일/Station에 연결합니다.
2. **Review Offset 의미 보강**: 저장 좌표계와 초기화 상태를 구분하고, Stage 측정 편차를 DESIGN으로 변환하는 공통 경계를 추가합니다. source 적용 이력과 기준 파일 일치 검사를 사용하며, 현행 공통 APPLY는 중복 출처를 사용자 확인 후 재적용할 수 있습니다. 별도 Controller 코어의 raw 소비 방어와 혼동하지 않습니다.
3. **최종값 공유**: Monitor·Recipe는 저장 CSV의 overlay를 복사된 Parameter에 적용합니다. 초기 앱 준비 후 Manual 화면도 같은 모델의 마지막 파일을 읽습니다. Station은 준비 이후 변경을 감지하면 DoReady를 다시 요구합니다.
4. **결과 형식·분류**: Stage/Vision simulation 열, 혼합 Glass/Shift 거부, 판정만 수정한 Revision, SELECT/ROUGH/FINE 카테고리의 구형 읽기 호환이 추가됩니다.
5. **문서·시험 자료 증가**: 테스트 하네스·Python 검사와 docs 검증 보고서가 추가됐습니다. 저장된 과거 PASS를 이번 실행의 PASS로 합산하지 않습니다.

JHMI 정의, Recipe 본체의 Cell/Model/Shot/Beam 설계식, Masking·체스 선택의 기본 계약이 모두 새로 바뀐 Commit이라는 뜻은 아닙니다. 가공 좌표의 **저장 Review 값을 읽는 상태/단위 경계**와 화면 소비자가 주요 영향 지점입니다. Config 변경36개는 최종 Review CSV32개와 적용 이력4개이며, 실제 값을 보고서로 옮기지 않습니다.

근거: [저장 상태의 Parameter 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1170-L1235), [최신 모델의 초기 표시](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/CRootView.cs#L1624-L1656), [분류 호환](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CReviewResultCategory.cs#L1-L20).
