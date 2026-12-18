# 수동 Shift와 자동 가공에서 실제로 쓰는 좌표

> Ver 12.17.0 · master 543678f2c0c5632cfffefca3a42214eb50f93a8c · 직접 소스를 대조한 해설. 숫자는 계산 예이며 장비 동작은 시험하지 않았습니다.

**수동 가공은 레시피별 마지막 완료값을 기억합니다.** 자동 운전은 새 계획의 Shift를 0으로 고정합니다. 다만 자동 운전에서 DoReady 없이 Process만 요청하면 직전 파일의 좌표를 다시 쓸 수 있습니다. 이때는 계획의 숫자와 실행 파일을 각각 확인해야 합니다.

![수동·자동 진입점과 저장 시점](12-16-process.svg)

## 1. 다음 가공의 이동량을 구하는 법

이전 이력에서 PR #20은 한 차례 되돌려졌습니다. 12.15.0과 되돌린 직후의 Git 트리 값은 모두 `6727eb3438c63c3cd5bb99a483bae8e5f8dc6888`입니다. 아래 내용은 수동 Shift가 다시 포함된 12.16.0의 실제 분기를 따릅니다.

Shift는 원래 계산한 각 좌표에서 얼마나 옮길지를 나타내며 단위는 mm입니다. 입력을 (1, 1)로 유지한 예입니다. 각 행은 별도로 시작합니다.

| 조건 | 첫 완료 | 둘째 완료 | 셋째 완료 |
|---|---|---|---|
| ABS 절대값 | (1, 1) | (1, 1) | (1, 1) |
| REL 상대값, 이전 완료값 (0, 0) | (1, 1) | (2, 2) | (3, 3) |
| REL 상대값, 이전 ABS 완료값 (4, 2) | (5, 3) | (6, 4) | (7, 5) |

- 미리보기는 다음 합계만 계산합니다. 시작할 때만 실행 ID를 발급하고 입력·이전값·이번 합계를 고정합니다. 동시에 대기할 수 있는 요청은 앱 전체에서 1건입니다. 레시피 ID 앞뒤 공백과 영문 대소문자를 무시합니다. 합계는 소수 여섯 자리로 맞춥니다. [상태와 예약](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L19-L58) · [합계와 일치 판정](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L86-L126)
- 수동 MAIN START와 Manual MOF는 확인창에 이전값과 이번 합계를 보여줍니다. Manual MOF는 확인 뒤 레시피 및 선택 헤드가 그대로인지 다시 봅니다. 입력과 합계 모두 축별 한도 검사를 받습니다. 기본 한도는 설정 키가 없을 때 ±10 mm입니다. 한도 0은 양쪽 축의 0만 허용하고, 설정 양식의 USE=0은 한도 검사를 끕니다. 유한한 수인지 확인하는 검사는 유지됩니다. [MAIN START](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L2090-L2152) · [선택 헤드 요청](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L3381-L3412) · [한도 해석](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CManualMofShiftOffset.cs#L7-L68) · [양식 사용 여부](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/JHMI/CSettingFile.cs#L172-L181)
- 예를 들어 이전 합계 X가 9.5이고 추가량이 1이면 합계 10.5가 기본 한도를 넘습니다. 확인 취소나 사전 검사 실패 시 예약만 풀리므로 다음 REL의 기준은 9.5입니다. [확정과 취소](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L61-L84) · [시작과 종료](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L1851-L1883)

## 2. 같은 샷이 다른 헤드로 넘어가는 경우

레시피에 Option·Motor 설정을 합치고 요청의 Shift X/Y와 실행 ID를 복원합니다. 최신 Review Offset을 인덱스로 연결합니다. 새 수동 계획은 선택 헤드가 지정됐거나 Shift가 0이 아닐 때 수동 전용 계산을 거칩니다. MAIN START에서 선택 헤드가 없고 합계까지 0이면 기본 계산으로 들어갑니다. [입력 동결](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L1530-L1570) · [계획 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L1614-L1641)

| 순서 | 계산 또는 판단 | 주의할 점 |
|---|---|---|
| 1. 기판에서 위치 찾기 | 설계 중심 (X, Y)에 대해 수동 기판 중심은 (X + 합계X, Y − 합계Y) | 예를 들어 (20, 40)에 (1, 2)를 적용하면 (21, 38)입니다. |
| 2. 헤드 배정 | 이동한 X에 스캐너 참조 X를 더해 헤드 필드와 비교 | 경계는 포함합니다. 중심에 가까운 헤드, 누적 배정 수가 적은 헤드, 작은 헤드 번호 순입니다. |
| 3. 경계와 선택 검사 | 이동 전 또는 후의 담당이 이번 가공 대상이고 조사할 샷이면 기판 이탈을 검사 | 중심 허용차는 0.000001 mm입니다. 설계 마스킹으로 조사하지 않는 샷은 이탈 오류에서 제외합니다. |
| 4. 가공 좌표 계산 | 대기 거리 = 기존 대기 거리 − 합계Y. 스캐너에는 X 이동량을 축 변환해 한 번만 합산 | 헤드 배정에서 쓴 X 이동을 기존 샷 기준 X에 미리 더하면 중복됩니다. 실제 GX/GY 부호는 축 변환에 따릅니다. |

전체 필드에서 배정한 뒤 비활성 헤드 또는 선택 범위 밖의 샷을 제외합니다. 선택된 이웃 헤드로 자동 재배정하는 동작은 확인되지 않습니다. 설계상 조사 대상이 기판 안에 있어도 이동 후 담당이 바뀌면 **선택 헤드의 실제 샷 수**를 확인해야 합니다. [기판과 선택 범위](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L80-L155) · [동점 판정](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L456-L472) · [Y 대기와 X 합산](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L183-L225)

화면은 셀 정의·기판 크기·참조 X·Shift·활성 헤드·필드·이전 셀까지의 배정 수가 같을 때 집계를 재사용합니다. 수동 미리보기는 중심, 일반 미리보기는 빔 반폭과 픽셀 반폭을 더한 외곽을 봅니다. 표시용 전체 수에는 기판 밖 중심도 포함될 수 있습니다. 실행 시에는 좌표를 다시 계산하고 체스 제외점을 거릅니다. [셀 집계 캐시](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs#L5-L57) · [미리보기 소비](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L121-L169) · [레시피 화면](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L4764-L4779) · [수동 화면](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L7123-L7131) · [실행용 계획](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L1624-L1644)

## 3. 언제 완료로 인정하는가

| 경로 | 완료 증거를 남기는 시점 | 별도로 확인할 상태 |
|---|---|---|
| 수동 MAIN START | 대상 스크립트가 있고 모든 작업이 완료된 직후 | 뒤의 검사나 화면 처리에서 실패하더라도 이번 가공이 이미 끝났을 수 있습니다. |
| 선택 헤드 Manual MOF | 스테이지 이동과 가공이 모두 끝나고 작업 해제까지 성공한 뒤 | 가공 도중 실패하면 이미 이동한 거리나 일부 처리된 샷은 되돌릴 수 없습니다. |
| Stage 요청 AUTO | 수동 실행 ID를 제거하고 Shift 두 축을 0으로 설정 | 자동 실행의 작업 완료와 Product 기록은 레시피별 상대 이동의 근거로 쓰지 않습니다. |

[MAIN 작업 완료](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L714-L735) · [Manual MOF 완료](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L3593-L3619) · [AUTO 준비](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L4085-L4104)

화면은 마지막 완료 이력의 실행 ID, 레시피 ID, X/Y 합계가 요청과 일치하면 합계를 확정합니다. 단순히 창이 닫히거나 전체 사이클이 성공했다는 이유로 합산하지 않습니다. 동일 실행 ID의 재기록도 차단합니다. [화면 확정](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L1873-L1890) · [완료 이력과 중복 방지](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L3733-L3768)

- **앱 메모리**에는 레시피별 합계가 있습니다. 앱을 다시 시작하면 새 사전에서 시작합니다. [상태 생성](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L103-L108) · [초기 기준](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L19-L38)
- **완료 이력 파일**은 데이터 폴더 아래 `ManualMof/LastSuccessfulMof.json` 한 건입니다. 메모리를 먼저 갱신하고 임시 파일을 교체합니다. I/O 또는 권한 오류는 경고로 남으며 앱 안의 확정값과 디스크가 달라질 수 있습니다. 시작 때 이 파일을 읽어도 레시피별 REL 사전을 복원하는 경로는 확인되지 않습니다. [시작 시 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L148-L165) · [저장 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L3751-L3806)
- **리뷰**에서 Sample 검사는 완료값 사용 여부를 묻습니다. 기록과 대상의 레시피가 둘 다 알려져 있고 서로 다르면 적용이 차단됩니다. 예전 기록에 레시피가 없으면 경고가 표시됩니다. Manual Inspection은 Product 생성 시각보다 오래된 완료값을 제외합니다. [Sample 기준](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L35-L47) · [확인창](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L19-L41) · [검사 이력 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1415-L1428)
- **Product**는 현재 제품의 Process ID와 준비 모델이 맞아야 해당 Glass ID를 사용합니다. Stage 결과 파일 작성, 제품 완료, 결과 보고 순서입니다. 파일만 생겼다고 후속 보고까지 성공한 것은 아닙니다. [제품 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L1508-L1516) · [완료 호출](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L1415-L1425) · [결과 기록](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L3910-L3932)

## 4. 자동 가공의 새 생성과 재사용

DoReady는 실행용 파일을 만들고 전송합니다. 체스 제외점은 대상에서 빠지며 마스킹으로 건너뛴 샷은 별도 조사 시작 구간을 만들지 않습니다. Stage AUTO에서만 자동 조사 설정을 읽습니다. 이 설정이 꺼지면 조사 시작 위치를 목록에 기록하고 해당 명령은 OFF로 생성합니다. 양식의 USE=0은 실행값 ON으로 전달되므로 설정값 OFF와 구분해야 합니다. 시뮬레이터는 별도 대기 분기를 사용합니다. [실행값 선택](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/JHMI/CSettingFile.cs#L172-L181) · [AUTO 구분](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L450-L453) · [생성 대상](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L59-L105) · [조사와 마스킹](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L602-L625)

**우선 검토할 위험은 저장된 좌표의 재사용입니다.** MAIN START와 AUTO DoReady는 같은 Standard 또는 BufferedRun 경로를 사용합니다. 선택 헤드 Manual MOF는 ManualMOF 하위로 분리됩니다. AUTO Process 단독 요청은 같은 실행 방식의 최신 폴더 한 개를 고릅니다. 레시피 ID, 헤드·제어기·작업 번호, 시뮬레이터 여부, 준비 실행번호의 일관성을 검사합니다. 그러나 목록에 기록된 Shift 총량이나 당시 좌표를 현재 계획과 직접 비교하는 검사는 해당 로더에서 찾지 못했습니다. 조사 설정에 따라 사본을 만들더라도 좌표는 유지됩니다.

따라서 **동일한 레시피와 헤드 구성**으로 수동 MAIN START 후 AUTO가 단독 재생되거나, 마지막 파일 생성 후 보정값만 바뀌었을 때 다른 회차의 좌표가 남을 가능성이 있습니다. 실제 설비에서 발생했다는 판정은 아닙니다. [공통 생성 폴더](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L655-L662) · [수동 전용 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L3554-L3561) · [단독 요청](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5311-L5319) · [최신 파일 선택](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L4116-L4124) · [세트 대조](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L117-L187) · [목록 항목](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L422-L443) · [사본 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L190-L228)

## 5. 다음 검증에 쓸 사례

1. REL 두 번째 확인을 취소한 뒤 다시 열어 이전 합계와 이번 합계를 확인합니다. 앱 재시작과 레시피 A → B → A 전환을 별도로 비교합니다.
2. 두 필드의 공통 경계에 샷을 놓은 가상 표에서 이동 전후 헤드 번호, 선택 밖으로 빠진 샷 수, 체스 제외 수, 마스킹 수를 따로 대조합니다.
3. 완료 이력의 저장 실패를 모의한 시험 자료로 화면 합계, 디스크 시각, 검사에 채택된 이력을 비교합니다. 재처리 전에 실제 완료 범위를 확인합니다.
4. 동일 레시피에서 Shift 또는 Review Offset만 다른 두 회차를 준비한 시험 자료로 최신 파일 좌표와 새 계산 좌표를 비교합니다. 판정 기준은 각 샷의 헤드·GX·GY·대기 위치가 승인된 회차와 일치하는지입니다.

[기본 좌표 흐름](03-coordinate-script-and-mof.md) · [Product 수명](04-product-and-station-lifecycle.md) · [Manual Inspection](11-manual-inspection-ui-and-offset-flow.md)
