# Monitor와 Manual에서 값을 확인하는 네 가지 기준

Ver 12.18.0 · master f5126ea4caf51660a4c20e40aceaacddb32e705d · 호출 경로와 화면 연결을 직접 확인했습니다. 실기 시험은 수행하지 않았습니다.

**레이저 송신 완료는 설정을 보냈다는 뜻입니다.** 장치가 실제로 어떤 상태인지 알려면 선택한 Head의 응답이 유효한지, 표시값이 새로 바뀌었는지를 확인해야 합니다.

![레이저 응답·수동 위치·검사 화면·PICO 정지를 읽는 기준](12-18-monitor.svg)

## 1. LASER 탭에서 숫자와 표시등 읽기

실장비는 공용 광학 상태 수집기가 읽은 Head별 자료를 씁니다. Monitor가 각 항목을 따로 덧붙이지 않습니다. 15개 항목을 순서대로 읽으므로 한 묶음 안에서도 항목별 수신 시각에는 차이가 있습니다. SIMUL은 내부 저장 상태를 사용합니다. [순차 수집](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1070-L1114) · [유효성 분류](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L2130-L2139) · [화면용 자료](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L54-L90)

```mermaid
flowchart TD
  A["Head와 정수 입력 확인"] --> B["확인 직후 탭과 Head 사용 여부 재검사"]
  B -->|변경| C["송신 중지"]
  B -->|유지| D["기억해 둔 값으로 명령 송신"]
  D --> E["명령 처리 결과 표시"]
  F["실장비의 공용 광학 자료"] --> G{"선택한 Head의 자료 유효"}
  G -->|예| H["출력과 온도 및 상태 표시"]
  G -->|아니요| I["조회 상태 표시와 현재값 숨김"]
  J["SIMUL 내부 상태"] --> K["SIMUL 표시"]
```

|화면|해석|
|---|---|
|제어 표와 상단 설명|측정 출력 W, 다이오드 온도 °C, 주파수 QSW는 Hz로 표시합니다. 입력 칸과 현재값은 서로 다른 값입니다. [항목](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L2274-L2286) · [제어 표](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L6982-L6999)|
|조회 대기·통신 오류·오래된 자료|유효한 표본이 없으면 현재값을 대시로 바꾸고 양쪽 상태등을 어둡게 합니다. OFF 판정으로 사용하지 않습니다. 긴 설명은 툴팁으로 봅니다. [시간 경과 판정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L3641-L3654) · [표시등](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L6782-L6804) · [제목](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CMonitorView.xaml#L1079-L1088)|
|수동 REFRESH|조회 호출의 응답으로 결과 문구를 만듭니다. 실장비 표의 원천은 별도의 공용 광학 자료이므로 문구와 표의 갱신 순간은 다를 수 있습니다. [조회 및 송신](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5510-L5549) · [공용 수집기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L3517-L3561)|

QSW는 0~2,000,000 Hz, EPRF는 1~500,000 Hz, SHG Count는 20,000~65,535, Q Mode는 0~2 범위의 정수를 받습니다. 이 범위는 프로그램의 입력 검사 기준입니다. EPRF의 모델별 하한을 확인해야 합니다. 저장한 입력이 없을 때 SHG Count의 기본값 0은 범위 밖입니다. [초기 입력](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L2502-L2507) · [정수 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5486-L5508) · [확인 직후 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1459-L1497)

## 2. CurPos에서 수동 가공 좌표 만들기

Center 기준은 (0, 0) mm입니다. CurPos는 선택한 Head마다 X와 Y를 직접 읽되, 모든 축을 합해 5초 안에 끝나야 합니다. 제어기와 축 식별, 유한한 지령·피드백, 서보, 이동 완료와 위치 결정이 모두 확인돼야 합니다. 화면의 이전 위치를 대신 쓰지 않습니다. [기준 선택](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4257-L4286) · [검증](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4288-L4325)

예를 들어 피드백이 (10, 20) mm이고 **축 변환을 마친** Offset이 (+1, −2) mm이면 목표는 (11, 18) mm입니다. 설계 Y 주행 방향과 Head 축 변환은 더하기 전에 적용합니다. 형상 가공은 이 점을 중심으로 사용하고 레이저 동작은 이 점으로 이동하도록 명령을 만듭니다. 확인창에서는 소수점 셋째 자리까지 표시합니다. [축 변환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1374-L1386) · [목표와 표시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4326-L4362) · [형상](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4493-L4508) · [위치 이동](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4773-L4789)

## 3. 이전 검사 화면의 자료가 늦게 도착할 때

같은 레시피에서 단순 탭 전환을 하면 검사 객체를 유지합니다. 적용 레시피가 바뀌고 메뉴 전환을 막는 작업이 없으면 이전 검사 객체를 종료하고 새 객체를 만듭니다. 기존 객체는 대기 중인 갱신을 비우고 각 작업에 취소를 요청합니다. [변경 통지](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L2834-L2842) · [교체 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L23-L41) · [종료 관리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L211-L249)

최종 보정표를 읽고 돌아왔을 때는 검사 객체, 자료 공급자, 레시피 ID, 실행 ID, 좌표 구성을 대조합니다. 종료된 화면의 게시도 차단합니다. 이미 저장한 파일은 보정 적용 또는 되돌리기 후 다시 읽어 확인합니다. 취소 요청은 파일 복원이나 장치 정지를 보장하지 않습니다. [최종 보정표 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L288-L333) · [저장 및 복원](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1430-L1477) · [작업 중지](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1480-L1494) · [게시 차단](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1866-L1875)

## 4. DOE TILT 정지와 확인 시험

개별 STOP은 해당 모터를, 전체 STOP은 모든 모터를 대상으로 합니다. JOG 해제와 재잠금이 겹치면 같은 작업의 중복 정지 요청을 걸러냅니다. 전송 실패 시 대상 번호를 남기고 경고창을 표시합니다. 연결 끊김 상태의 수동 명령은 공통 정지 처리 전에 거절될 수 있습니다. [연결 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5847-L5855) · [JOG 시작](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5883-L5918) · [정지 결과](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5920-L5973)

|우선순위|격리한 모의 환경에서 확인할 조건|판정 기준|
|---|---|---|
|높음|JOG 해제와 재잠금이 겹치고 첫 정지 요청 실패|실패한 대상에 대한 경고와 재시도 정보를 보존합니다. 실제 정지는 별도 피드백으로 검증합니다.|
|높음|여러 Head의 마지막 Y 응답 지연 또는 위치 결정 실패|한 축이라도 기준 수집에 실패하면 해당 요청의 스크립트 준비를 진행하지 않습니다.|
|높음|검사 화면 A가 최종 보정값을 읽는 중 레시피 B로 전환|A의 응답이 나중에 도착해도 B 화면의 값이 바뀌지 않아야 합니다.|
|중간|레이저 설정 확인 중 사용 Head 변경 또는 일부 응답 누락|변경된 대상에 명령을 보내지 않습니다. 수집 오류 시 정상으로 보이던 이전 수치를 감춥니다.|

[함께 읽기 · Monitor의 MELSEC 자료 갱신](12-17-monitor.md)
