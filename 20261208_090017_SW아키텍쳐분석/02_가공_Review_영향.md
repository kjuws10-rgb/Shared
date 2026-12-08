# 가공·Review 영향

| 영역 | 이번 영향 | 확인할 조건 |
| --- | --- | --- |
| 가공/Review 레시피·JHMI·CSV | reader와 모델은 남고 실제 Config 자료는 외부화 | 필수 정의, 레시피 ID, final Review 개정, 장치 매핑이 같은 환경인지 |
| Cell/Model/Shot/Beam·Head 배정 | 공통 설계/Head/스캐너 산식은 이번 diff에 변경 없음 | 다른 외부 Recipe를 넣으면 결과 좌표도 달라짐 |
| Masking·체스·laser on/off | 공통 가공 판정식 변경 없음 | Fine이 마스킹 행을 피하는 정책 변화와 가공 판정식 변화를 구분 |
| Review Plan·Sampling | 일반 Fine의 깨끗한 행 선택·줄 수 부족 거부 | Masking 줄/Chess 점/Cell별 부족·ZeroLine 경로 |
| Vision 측정 | 논리 열을 보간 입력에 추가 | 축 반전/단위·회전 Cell의 global Y 중복 |
| Fine 보정 | 구간 안 Lagrange 유지, 양 끝 밖은 최근 끝점 값 유지 | 끝점 밖으로 오차 추세가 이어지는 실제 기판 조건 |
| ReviewResult·Correction Offset | 저장/누적/중복가드 경로 자체는 유지 | UI 표시·후보·CSV·Monitor·가공 script를 같은 시점으로 대조 |
| Product·Station | 외부 Data 출력 루트 전달·장치 상태 소비 영향 | 운영 환경 교체 후 Product/이력/측정 저장 경로 |

## Fine 숫자 예시

합성 기준점 Y=0,10,20에 X편차=0,10,0을 넣으면 Y=5는 **7.5**로 Lagrange 보간합니다. Y=−5는 첫 값0, Y=25는 마지막 값0을 사용합니다. 두 기준점이면 구간 안은 선형이고 한 기준점은 일정값입니다. **3줄이라고 모두 선형 보정하는 것은 아닙니다.** 입력·출력 편차의 단위는 같으며 실제 CReviewManager는 변환된 mm를, 별도 Workspace는 µm를 전달합니다. [현재 수학](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L20-L90)

논리 열은 회전으로 DesignX가 달라지는 같은 열을 묶는 데 도움이 됩니다. 그러나 독립 변수가 global DesignY인 것은 유지돼90도 회전에서 같은 열의 Y가 같아지면 중복 기준점 오류로 거부됩니다. 별도 순수 계산20사례에서 이 조건을 재현했습니다. 물리 장비 전체 장애를 재현한 것은 아닙니다.

장치 연결 OFFLINE/오류 스냅샷은 화면 표시뿐 아니라 Alarm/Interlock 소비에도 영향을 줍니다. ALL CONNECT는 장치를 차례로 연결하고 중단 요청은 현재 연결 종료 후 적용합니다. 보호윈도우 교체 재시도 종료의 실제 경고/중정지 구분은 외부 Alarm CSV LEVEL을 확인해야 합니다. 이번 변경은 Offline 중 완료 처리를 보류하는 경계이며 재시도 소진 알람 자체의 신규 구현은 아닙니다.
