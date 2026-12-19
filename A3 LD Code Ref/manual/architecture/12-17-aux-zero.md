# Manual MOTION의 AUX ZERO SET

> Ver 12.18.0 · master f5126ea4caf51660a4c20e40aceaacddb32e705d · 메뉴와 가공 시퀀스의 호출을 직접 추적했습니다. 장비 동작은 시험하지 않았습니다.

**AUX는 보조 엔코더의 피드백 값입니다.** 이 메뉴는 지정한 축의 보조 엔코더 값을 0으로 설정하고 확인합니다. Stage를 원점으로 이동하거나 레시피의 Review Offset을 지우는 호출은 이 경로에 없습니다. 가공 준비에 쓰이던 공통 검사에 수동 진입점과 진행 표시가 추가됐습니다.

![Head를 골라 축별로 0을 확인하는 흐름](12-17-aux-zero.svg)

## 1. 어떤 축이 바뀔까?

Manual의 Scanner 작업공간에서 MOTION을 열고 CURRENT POSITION 표를 봅니다.

- **행의 ZERO SET**은 버튼을 누른 행에 적용합니다. 이동 패널에 선택돼 있던 행과 다를 수 있습니다.
- **ALL**은 현재 표에 있는 Head만 대상으로 삼습니다. 선택하지 않아 표에 없는 Head는 요청 목록에 들어가지 않습니다.
- AUX 값 위에 마우스를 올리면 축명이 보입니다. 축 설정은 Hnn_ENCODER_AXIS, Hnn_X_AXIS 순서로 읽습니다. 둘 다 비었거나 축명이 허용 형식과 다르거나 실기 제어기가 끊긴 경우에는 대상 확인이 실패합니다. ALL 중 한 행이라도 이 검사에서 실패하면 아직 어느 축에도 쓰지 않습니다.

[표와 ALL](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualView.xaml#L935-L947) · [행 버튼과 축명](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualView.xaml#L979-L982) · [선택된 Head의 표 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L1722-L1757) · [설정 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L1277-L1295) · [대상 검증](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L75-L98)

### 확인창의 Head 수와 진행창의 축 수가 다른 이유

예를 들어 H01과 H02가 같은 제어기의 같은 축을 가리키면 확인창은 **2 HEAD**, 진행창은 **1축**입니다. 제어기 번호와 대문자로 바꾼 축명을 조합해 중복을 제거합니다. Task가 달라도 같은 축이면 첫 번째 대상의 Task만 남습니다. 두 Head가 독립된 축이어야 하는 설비라면 축 배정부터 확인해야 합니다.

기본 제어기 번호는 H01~04가 0, H05~08이 1입니다. Task 기본값은 1~4가 반복되며 1보다 작은 Task 입력은 1로 보정됩니다. 확인창에는 Head와 축명이 표시됩니다. 제어기와 Task는 설정에서 대조해야 합니다.

[번호 기본값](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L1484-L1493) · [대상 표기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L12-L24) · [확인과 중복 제거](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L118-L151) · [공통 연산의 중복 제거](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationManager.cs#L1487-L1498)

## 2. 누른 시점과 확인한 시점에 검사하는 조건

|시점|조건과 처리|
|---|---|
|버튼 활성화|수동 모드, PM 잠금 해제, Scanner의 MOTION 탭, 표시할 Head가 있어야 합니다. 다른 동작·확인창·DIO 처리·축 오류 해제 등의 진행 상태를 봅니다.|
|확인 전후|MAIN 주기, Stage·Review 동작이나 정리, MOF 정지 확인, 파워 작업 등과 겹치지 않는지 검사합니다. 중대 알람과 자동 가공 여부도 별도로 봅니다.|
|확인 직후|이동 세션 번호가 달라지면 거부합니다. 처음 요청한 Head·제어기·Task·축 목록을 현재 Option과 디스크의 Option에서 각각 다시 만들어 순서까지 비교합니다. 저장 파일을 읽을 때는 저장과 같은 잠금을 씁니다.|
|실행 중|실행 토큰을 보관하고 Head 선택과 수동 탭·작업공간 전환을 제한합니다. AUTO 전환과 MAIN START도 이 상태를 확인합니다. STOP 등 복구 명령은 일반 명령과 다른 검사를 받습니다.|

[활성 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L27-L44) · [권한 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L2815-L2822) · [공통 차단 사유](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1395-L1447) · [알람과 복구 명령](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L1298-L1357) · [이중 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L109-L146) · [적용값과 저장값](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CSettingManager.cs#L31-L50) · [Head·탭 제한](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L217-L220) · [작업공간 제한](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L384-L384) · [시작 차단](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L882-L907)

이 대조는 명령 전 설정의 일치 여부를 확인합니다. 저장 잠금을 장치 처리 전체에 걸쳐 유지하지는 않습니다.

## 3. 화면에 0.000이 보이면 끝난 것일까?

X/Y와 같은 축은 스캐너 상태 표의 값을 재사용합니다. 전용 축 또는 실행을 성공적으로 마친 직후에는 보조 피드백 조회값도 확인합니다. 표시는 소수 셋째 자리까지이며 AUX 열에는 mm 단위가 명시돼 있지 않습니다. X/Y/Z의 CUR(mm)와 구분합니다. 예를 들어 원값이 0.0004라면 화면에는 0.000으로 보여도 검사에서는 0과 다릅니다.

[표시 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L46-L65) · [스캐너 상태](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L7838-L7852) · [표시 형식](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L7890-L7903) · [단위와 머리글](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualView.xaml#L928-L935)

|단계|실제로 확인하는 내용|
|---|---|
|Reading|모든 대상 축을 공통 수집기에 먼저 등록합니다. 작업 시작 이후 수집을 시작한 표본 중 상태가 OK이고 5초 이내의 유한한 값을 기다립니다. 원값이 정확히 0이면 쓰기를 생략합니다.|
|Setting|0이 아닌 경우에만 해당 제어기의 지정 축·Task로 보조 엔코더 설정을 요청합니다. 응답 성공 뒤 기존 보조 피드백을 무효화합니다.|
|Verifying|명령 완료 이후 수집을 시작한 표본을 기다립니다. 이전보다 버전이 높고 원값이 정확히 0이어야 합니다. 대기 중에는 50 ms 간격으로 캐시를 확인합니다.|
|Verified|처음부터 0인 축과 쓰기 후 0이 확인된 축 모두 완료 수에 넣습니다. 완료 수는 쓰기 명령 횟수와 다를 수 있습니다.|

[진행 단계와 판정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationManager.cs#L1477-L1552) · [실기와 시뮬레이션](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationManager.cs#L1134-L1167) · [장치 호출 래퍼](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L711-L729) · [늦게 도착한 표본 차단](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationStatusSnapshotService.cs#L147-L160) · [축별 무효화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationStatusSnapshotService.cs#L354-L383) · [신선도 판정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationStatusSnapshotService.cs#L395-L405)

시뮬레이션의 보조 피드백 읽기는 0을 반환합니다. 기본 시뮬레이션 성공으로는 실기의 초기 비영점, 쓰기 오류, 쓰기 후 0이 되지 않는 경우까지 검증할 수 없습니다.

## 4. 시간 초과와 중단은 어떻게 구분할까?

- **축별 시간 제한**은 10초입니다. 한 축의 최초 읽기, 필요한 쓰기, 사후 확인에 같은 제한을 씁니다. 각 단계마다 10초를 새로 주지 않습니다. ERROR·OFFLINE·STOPPED이면 표본 대기를 실패로 종료합니다.
- **MOVE STOP**은 실행 토큰에 취소를 요청합니다. 중대 알람 정지와 메뉴 비활성화도 취소 경로입니다. 진행창은 주 창을 잠그지 않으며 실행 중 직접 닫을 수 없습니다.
- **부분 적용**이 가능합니다. 축을 차례대로 처리하므로 두 번째 축에서 멈추면 첫 번째 축은 이미 0일 수 있습니다. 보낸 명령을 원복하거나 모든 축을 이전 값으로 돌리는 단계는 없습니다. 중단 후에는 확인된 축, 명령만 전달됐을 수 있는 축, 아직 처리하지 않은 축을 나누어 확인합니다.
- 완료 수가 0인 동안 진행 막대는 대기 상태입니다. UI는 모든 대상이 끝난 뒤 완료를 표시합니다. 중단은 상태 문구로, 실패는 상태 문구와 경고창으로 알립니다.

[진행창](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml#L4-L19) · [표시와 닫기 제한](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs#L11-L45) · [MOVE STOP](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualView.xaml#L1050-L1050) · [정지 명령 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L8826-L8826) · [취소 요청](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L3633-L3645) · [중대 알람](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L6423-L6431) · [메뉴 비활성화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L1082-L1090) · [종료와 예외 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L145-L186)

## 5. 수동으로 설정해 두면 다음 가공에서 생략할까?

Manual MOF와 Stage AUTO의 Process 준비는 각각 당시 Head 계획으로 공통 검사를 다시 호출합니다. 직전 수동 성공 표시는 다음 회차의 확인을 대신하지 않습니다. 이때 0이 유지된 축은 새 값을 읽고 쓰기만 건너뜁니다. 공통 연산은 같지만 가공 시퀀스에서는 수동 진행창을 넘기지 않습니다.

[Manual MOF](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L3554-L3579) · [Stage AUTO](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L4096-L4114) · [Process 준비 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L5724-L5740) · [공통 연산 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationManager.cs#L1160-L1167)
