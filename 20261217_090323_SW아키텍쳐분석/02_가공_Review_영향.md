# 02. 가공과 Review에서 서로 다른 값이 보일 때

[분석 목차](README.md) · Ver 12.16.0 · master c685e8b · 정적 소스 대조

**우선 대조할 항목은 실제 실행 파일의 좌표와 검사 화면이 기억하는 담당 Head입니다.** 수동 Shift로 Head 경계를 건너면 설계상 같은 점을 두 메뉴가 서로 다른 Head로 분류할 수 있습니다. 또 AUTO에서 Shift가 0으로 표시되어도 기존 파일을 재사용하는 경우에는 그 파일에 들어 있는 좌표가 기준입니다.

## 1. 복원 전후에 달라진 동작

| Git 순서 | 확인한 내용 |
|---|---|
| 351ef7f → a4dccb6 | 12.15.0에서 PR #20이 합쳐져 수동 Shift 절대·상대 상태와 회차 개념이 들어왔습니다. |
| a4dccb6 → 51df7f2 | PR #20을 되돌렸습니다. 351ef7f와 51df7f2의 Git 트리 해시가 모두 `6727eb3438c63c3cd5bb99a483bae8e5f8dc6888`입니다. Git에 기록된 파일 내용이 같은 상태로 돌아왔습니다. 외부 환경 설정이나 운영 이력의 원복 여부는 이 비교로 알 수 없습니다. |
| 51df7f2 → c685e8b | 12.16.0에서 Shift가 다시 포함됐습니다. PR #20 시점과 비교해 입력과 누적량을 각각 검증하고, MAIN 작업 완료 직후에 회차를 남기는 경로와 보정 인덱스 전달을 확인했습니다. [이중 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L26-L44) · [MAIN 완료](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L714-L735) · [입력 결합](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L1530-L1570) |

이 앱에서 REL의 기준은 **동일 레시피에서 마지막으로 완료가 확인된 총량**입니다. 예를 들어 X를 ABS 2 mm로 완료한 뒤 REL 0.5 mm로 변경하면 다음 합계는 2.5 mm입니다. 확인창을 취소한 뒤 다시 열어도 2.5 mm입니다. 이 작업을 완료한 뒤에야 그다음 합계가 3 mm가 됩니다. 미리보기와 실제 예약을 분리하고, 확정할 때 예약 당시 총량을 그대로 사용하기 때문입니다. [예약·취소·확정](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L19-L95) · [실제 완료 대조](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CRootView.cs#L1844-L1883)

## 2. 어떤 메뉴가 무엇을 기준으로 삼는가

| 진입점 | 실행 직전에 결정하는 값 | 종료 후 확인할 근거 |
|---|---|---|
| MAIN START | MANUAL 모드에서 사용자가 확인한 레시피와 회차로 가공을 준비합니다. 모든 Head 대상에 Shift가 0이면 기본 계산 경로입니다. | 대상 스크립트가 있고 해당 작업이 모두 끝난 시점에 완료 이력을 남깁니다. 후속 검사 실패만 보고 가공도 실패했다고 단정하지 않습니다. [확인과 준비](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CRootView.cs#L2083-L2145) · [계획 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L1614-L1641) · [기록 시점](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L714-L735) |
| 수동 MOF | 확인 후 선택 Head와 레시피를 재확인합니다. 선택 범위 적용 전에 이동 전후의 담당을 비교합니다. | Stage 이동과 가공이 끝나고 작업 해제까지 성공한 뒤 완료를 남깁니다. 중단 시 실제 처리된 부분은 별도로 확인해야 합니다. [선택값 대조](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuManual.cs#L3375-L3427) · [선택 경계](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L80-L121) · [완료 시점](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L3593-L3619) |
| Stage AUTO | 준비 사본에서 수동 실행 ID를 지우고 X·Y Shift를 0으로 맞춥니다. DoReady는 새로 만들고 Process 단독 요청은 조건만 다시 읽은 뒤 이전 파일을 올립니다. | 파일 생성 회차, 선택 모드, 좌표 목록과 준비 실행번호를 확인합니다. [두 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L4085-L4124) · [단독 요청](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L5308-L5319) |
| Sample 검사 | 최근 완료 이력이 있으면 해당 Shift를 쓸지 선택합니다. 기록에 레시피 정보가 있으면 대상과 비교합니다. | 가공에 쓴 총량을 적용했는지, 0을 선택했는지 검사 결과의 Shift와 대조합니다. [사용자 선택](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L33-L50) · [이력 구분](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L19-L41) |
| Manual Inspection·Monitor | Manual Inspection은 기판 생성 전의 이력 또는 다른 레시피의 기록을 구분합니다. Monitor는 선택된 레시피의 최신 표시용 보정을 다시 읽습니다. | 잔차, 저장된 설계 보정, 배율과 축 변환을 거친 가공 기여량을 따로 대조합니다. [기판 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1415-L1428) · [표시 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1088-L1131) · [변환과 배율](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L209-L231) |

## 3. 우선순위가 높은 확인 사항

아래는 서로 다른 경로를 연결해 찾은 위험입니다. 실제 설비에서 재현한 장애나 발생 빈도를 뜻하지 않습니다.

### 높음 · 이전 좌표를 포함한 실행 파일

MAIN과 자동 준비는 일반 또는 버퍼 모드별 폴더를 공유할 수 있습니다. 수동 메뉴 전용 MOF는 별도 하위 폴더입니다. Process 단독 로더는 가장 최근 폴더 한 세트를 골라 레시피·Head·제어기·Task·시뮬레이션·준비 ID 등의 일관성을 검사합니다. 파일 목록에 있는 Shift X/Y나 좌표 전체를 새 모델과 대조하는 조건은 이 로더에서 확인되지 않습니다. 조사 설정을 바꾸는 사본을 만들어도 좌표는 유지됩니다.

같은 레시피와 Head 구성이면 수동 MAIN에서 이동시킨 좌표나 보정 갱신 전에 만든 좌표가 남을 수 있습니다. 단독 재사용을 승인하기 전에는 **최신 회차의 실제 좌표와 다시 계산한 좌표가 일치하는지** 확인하는 것이 핵심입니다. [MAIN 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L555-L570) · [생성](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L650-L661) · [별도 폴더](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L3552-L3564) · [로더 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/Script/CAutomation1ScriptFile.cs#L117-L187) · [사본 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/Script/CAutomation1ScriptFile.cs#L190-L228) · [Shift 기록](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/Script/CAutomation1ScriptFile.cs#L419-L429)

### 높음 · Head 경계를 넘은 검사점

수동 계획은 이동 후의 중심으로 담당을 정합니다. Review는 일반 계획에서 Head를 가져오고 검사 목표에 Shift와 Beam 변위를 적용합니다. 예를 들어 설계상 H01이던 Shot을 H02가 가공하면 카메라의 이동 목표가 맞더라도 H01 기준으로 검사를 묶을 가능성이 있습니다. Head별 Rough 표본, 산포 통계, 선택 범위와 보정 대상의 귀속을 함께 확인합니다. [이동 후 담당](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L80-L121) · [일반 계획과 Head 사전](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CReviewManager.cs#L502-L531) · [검사 목표](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CReviewManager.cs#L771-L792) · [Rough 묶음](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L28-L79)

### 높음 · 보정 파일이 같은 이름으로 바뀐 경우

새 CSV 리더는 경로와 시각이 같아도 내용 해시까지 읽습니다. MAIN START 경로에서 Station은 명시적 준비 무효화 여부, 경로 및 SavedAt으로 준비 상태를 검사합니다. 외부에서 같은 이름·시각의 유효한 다른 파일로 교체하면 리더는 변경을 알아도 준비된 모델의 교체까지 보장하지 않습니다. 정상적인 새 버전 저장과 같은 파일 교체를 분리해 시험합니다. [리더의 해시 비교](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L943-L965) · [Station 판정](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L1573-L1607) · [시작 전 호출](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L278-L289)

### 중간 · 저장 실패 뒤의 재시작

앱은 완료 이력을 먼저 메모리에 놓고 JSON 임시 파일을 교체합니다. 권한 또는 입출력 오류가 발생해도 메모리의 완료 이력은 남을 수 있습니다. 재시작 시 JSON을 읽는 반면 레시피별 상대 이동 합계는 앱에 새로 만들어집니다. 최근 완료 JSON, 현재 앱의 누적값, Product에 기록된 기판 진행 상태가 독립적으로 달라질 수 있습니다. [저장 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L3751-L3806) · [시작 시 복원](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L148-L165) · [앱 상태](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L19-L39) · [Product 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L1508-L1516)

## 4. 메뉴를 넘나드는 후속 검증표

모두 **미실시 시험안**입니다. 먼저 합성 데이터와 장비에 전송하지 않는 파일 대조로 검증합니다. 실제 동작과 응답 시간은 별도 확인이 필요합니다.

| 시험 | 대조 경로와 입력 | 판정 기준 |
|---|---|---|
| 상대 누적·취소 | MAIN → 수동 MOF → MAIN, 레시피 A·B 교차 | 회차 중복 반영 0건, 취소 전후 총량 동일, 레시피별 합계 독립 |
| 범위와 표시 | Setting → 확인창, 한도 항목 없음·0·USE 해제 | 기본 ±10 mm, 0만 허용, 범위 비활성의 세 경우를 구분합니다. AUTO 조사 옵션의 USE 해제는 실행값 ON입니다. [범위](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L7-L68) · [설정 해석](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/JHMI/CSettingFile.cs#L172-L181) |
| Head 경계·제외 | Recipe 미리보기 → 수동 계획 → Sample Rough, 필드 경계 양쪽에 한 점씩 배치 | 같은 Cell·Shot별 담당 변경과 선택 제외 수를 대조합니다. 기판 밖·체스·마스킹 제외 수를 합쳐서 판단하지 않습니다. [미리보기 집계](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs#L18-L57) |
| 일반 Fine과 0선 | Sample 3줄 → 일반 Fine → 0선 후속, 유효 행이 두 개인 Cell | 배정점이 있는 일반 Fine은 부족 사유를 표시합니다. 0선 후속은 별도 규칙으로 검증합니다. [분기](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L5-L22) · [부족 사유](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L343-L378) · [0선 기준 계획](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L21-L38) |
| Vision 응답 분리 | 같은 UID의 수동 패킷과 일반 응답, 잘못된 수동 본문 길이 | 정상 수동 요청은 별도 응답으로 처리합니다. 잘못된 길이에는 ACK를 보내지 않으며 일반 검사 대기를 완료시키지 않습니다. [패킷 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Vision/CVisionComm.cs#L197-L224) |
| 보정·지도 | 측정 편차 → Manual 보정 저장 → Monitor → 다음 DoReady | 동일 키로 µm와 mm, DESIGN과 SCANNER, 배율 적용 전후를 맞춥니다. 초기화한 행과 0을 측정한 행을 구분합니다. [단위와 방향](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L15-L50) · [상태 키](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L37-L65) |
| 회차 파일 재사용 | MAIN의 0이 아닌 Shift와 AUTO 새 계획을 같은 레시피로 비교 | 각 Head의 Shot 수·좌표·대기 위치가 승인된 회차와 다르면 원인이 해소될 때까지 해당 파일을 재사용하지 않습니다. |
| 실패 후 복원 | JSON 저장 실패, 검사 결과 CSV만 성공, Product 미연결을 각각 모의 | 메모리·JSON·검사 결과·기판 상태별로 무엇이 남았는지 분리합니다. 파일 한 개로 전체 성공을 판정하지 않습니다. [결과 선저장과 Product 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CReviewManager.cs#L1662-L1680) |
