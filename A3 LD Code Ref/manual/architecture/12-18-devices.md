# 레이저·M-BET·XPS와 수동 가공의 확인 기준

> Ver 12.18.0 · master f5126ea4caf51660a4c20e40aceaacddb32e705d · 호출부와 응답 판정을 직접 추적했습니다. 실기 통신은 시험하지 않았습니다.

**Talon에 ON을 보내고 ‘송신 완료’를 봤다면 다음으로 발진 응답을 확인합니다.** 장치가 요청을 받아들이지 않아도 PC의 포트 쓰기는 끝날 수 있기 때문입니다.

![레이저와 M-BET 및 XPS의 단계별 확인 기준](12-18-devices.svg)

## 1. Talon의 명령과 실제 상태

|관찰한 내용|어떻게 해석할까?|
|---|---|
|실기 명령의 TX ONLY|일반 쓰기에 장치의 답을 기다리지 않습니다. 포트 쓰기가 끝나면 내부적으로 OK를 돌려줍니다. 실제 발진·셔터 값은 바꾸지 않습니다. 취소를 감지하기 전에 전송됐을 수 있어 쓰기 경로 종료 시 광학 스냅샷을 무효화합니다. [포트 전송](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L32-L71) · [명령 로그](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L794-L802) · [후처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L998-L1015)|
|발진 응답과 상태 문구|?D의 0과 1을 사용해 발진 상태를 읽습니다. ?F 응답은 상태 문구로 보관합니다. 게이트에는 OPEN·CLOSED·CLOSE·1·0을 허용합니다. 응답 규칙은 명령별로 다릅니다. [명령 생성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L131-L162) · [발진과 상태 반영](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L282-L295) · [검증](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L324-L358)|
|수신 기한 초과|조회 전 입력 버퍼를 비웁니다. CR 또는 LF로 끝나는 응답을 최대 256자의 출력 가능한 ASCII로 받습니다. 50 ms는 취소 확인을 위한 최대 읽기 간격입니다. 전체 기한은 포트에서 가져옵니다. 기한 내 끝 문자가 없으면 도중에 받은 숫자를 버립니다. [읽기 시작과 오류](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L48-L67) · [프레임 완성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L79-L124)|
|EPRF가 소수로 표시됨|조회값은 0~500,000 범위의 유한한 실수로 보존합니다. 반대로 전송 문자열을 만들 때와 모의 설정에서는 여전히 정수로 변환합니다. [설정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L133-L140) · [모의 반영](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L194-L197) · [조회](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L234-L237) · [범위](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L343-L352) · [자료형](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L402-L413)|
|SIMUL 적용 완료|모의 설정은 상태를 직접 갱신합니다. 실기의 응답 지연·거절을 입증하지 않습니다. [모의 장치](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L985-L997) · [사용자 표시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5543-L5549)|

## 2. 같은 Head에서 이전 값과 오류를 함께 볼 수 있는 이유

실기 일괄 조회는 발진, 전류, 온도, 게이트, 셔터 등을 **15개 명령으로 차례로 읽습니다**. 한꺼번에 표시하더라도 측정 시각은 서로 다를 수 있습니다. 예를 들어 앞의 14개가 성공하고 마지막 QMode가 잘못된 값이면 이번에 읽은 앞의 14개도 버립니다. 이전 상태에 오류와 설명을 붙여 저장합니다. 취소가 전파되면 마지막 게시까지 가지 않습니다.

- 수집 서비스는 이 오류를 값 없는 ERROR로 넘깁니다. 성공할 때만 기본 상태와 Talon 상세값을 한 묶음으로 제공합니다. [전체 상태 조회](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1056-L1114) · [광학 수집](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L2130-L2139) · [모니터 소비](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L64-L87)
- Station이 만드는 장치 상태 자료에는 첫 등록 레이저의 발진, 셔터, 게이트, 출력만 들어갑니다. 이 네 항목에는 마지막 수집의 오류와 시각이 없습니다. 표시 차이가 있다면 장치 번호와 마지막 성공 시점부터 대조합니다. [Station 입력](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1402-L1412) · [캐시 조회](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L2152-L2159)

## 3. M-BET의 응답과 위치

INIT·RESET은 전송 뒤 500 ms 동안 독립된 느낌표를 찾습니다. 예를 들어 숫자 123과 느낌표가 같은 응답에 이어져 오면 두 번에 나눠 도착하더라도 초기화 확인으로 쓰지 않습니다. 응답이 없으면 BET_ACK_TIMEOUT을 반환하고 통신 실패와 Timeout을 기록합니다. 반면 이동은 전송 시 응답을 놓쳐도 위치를 다시 묻습니다. **30초 안에 목표와의 차이가 1 step 이내**이면 해당 축의 이동에 성공합니다.

[시간과 허용차](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L16-L21) · [초기화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L182-L193) · [위치 판정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L226-L253) · [분할 응답 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L255-L283) · [통신 상태](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L50-L66) · [오류 변환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L403-L410) · [결과 반환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1452-L1458) · [화면 문구](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5725-L5728)

## 4. XPS의 연결 해제와 정지 경합

XPS는 해제 시작 전 취소를 먼저 확인합니다. 자동 재접속을 차단한 뒤에는 통신 잠금이 풀릴 때까지 기다리고 기본 소켓을 닫습니다. 이 구간은 취소 요청으로 바로 끝나지 않습니다. 우선 정지가 들어오면 정지 요청 번호가 바뀝니다. SERVO_ON·HOME 요청은 그룹 상태를 읽고 나서 취소, 정지 요청 번호, 재접속 차단 상태를 다시 봅니다. 이미 전달한 명령의 물리적 정지까지 보증하는 검사는 아닙니다.

[일괄 해제](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L249-L259) · [장치별 해제](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L647-L664) · [소켓 정리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L75-L90) · [정지 요청 추적](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L92-L137) · [그룹 상태 재검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L211-L244)

## 5. CurPos로 만든 수동 가공 위치

형상과 레이저 동작 모두 선택한 Head의 X·Y를 직접 읽습니다. 전체에 5초를 배정합니다. 축명, 연결, 명령값과 실제 위치의 유효성, 서보, 이동 및 위치 결정 완료를 확인하고 피드백을 기준으로 씁니다. Center를 고르면 (0, 0)에서 출발합니다. 두 경로 모두 Head별로 변환한 Offset을 더한 위치를 mm 단위로 표시합니다.

**검증 예시** — 모의 응답에서 마지막 축만 이동 중으로 두고 새 파일을 만들기 전에 중단하는지 확인합니다. 정상 응답에서는 저장된 프로그램의 기준과 목표를 확인창에 표시된 mm 값과 대조합니다. 기준은 확인창을 열기 전에 정해지므로, 확인을 기다린 동안 위치가 바뀌는 상황을 따로 살펴봅니다.

[위치 수집](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4257-L4325) · [방향 환산](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1374-L1386) · [화면과 스크립트의 기준](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4326-L4362) · [형상 프로그램](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4472-L4512) · [레이저 프로그램](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4761-L4794) · [형상 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4380-L4393) · [레이저 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4724-L4735)
