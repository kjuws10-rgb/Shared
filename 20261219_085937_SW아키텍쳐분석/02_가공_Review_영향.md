# 02. 가공·Review 영향과 확인 순서

[분석 목차](README.md) · Ver 12.18.0 · f5126ea4caf51660a4c20e40aceaacddb32e705d

**수동 형상 가공과 레이저 동작의 CurPos는 선택한 모든 Head의 축 위치를 직접 읽어 기준점을 정합니다.** 레이저에 명령이 전달된 시점과 실제로 상태가 바뀌었다고 확인한 시점도 구별해야 합니다.

## 가공 위치를 정하는 시점

|순서|동작과 판정|
|---|---|
|1. 기준 선택|이전에는 표시용 위치를 읽었습니다. 이번에는 CurPos에서 수동 이동·JOG 정지 처리·스크립트 실행 상태를 먼저 봅니다. 두 모드 모두 실기 제어기의 연결을 확인합니다. Center이면 기준을 (0, 0)으로 두고 직접 위치 조회를 건너뜁니다. [기준 선택](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4257-L4272)|
|2. 축 확인|CurPos에서는 Head 순서대로 X와 Y를 읽습니다. **전체 축에 5초를 공유**합니다. 제어기·축명 일치, 오류 없음, 유한한 명령값·피드백, 서보 켜짐, 이동·위치 결정 완료를 요구합니다. 한 축이라도 실패하면 이번 경로의 프로그램 생성 전에 중단합니다. [시간 제한과 축 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4273-L4325)|
|3. 위치 환산|설계 Offset의 Y에 Stage 진행 방향을 반영하고 Head의 축 변환을 거친 다음 기준 X·Y에 더합니다. CurPos 기준은 피드백 값입니다. 예를 들어 기준 (10, 20) mm에 **이미 변환한** Offset (+1, −2) mm를 더하면 (11, 18) mm입니다. [좌표 변환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1374-L1386) · [계산과 확인창](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4326-L4362)|
|4. 파일 생성|형상은 계산한 위치를 형상의 기준으로 사용합니다. 레이저 동작은 해당 위치로 이동 후 완료를 기다리는 명령을 만듭니다. 모두 선택한 Head의 설정을 읽어 스크립트를 저장합니다. [형상](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4472-L4512) · [레이저 동작](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4761-L4794)|
|5. 사용자 확인|저장 후 사용자 확인을 받습니다. 취소해도 준비 파일이 남을 수 있습니다. 두 경우 모두 확인 전에 정한 좌표로 가공을 요청합니다. [형상 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4374-L4395) · [레이저 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4718-L4736)|

축을 한꺼번에 읽지 않습니다. 첫 축을 읽은 뒤 다른 축을 읽거나 확인창에서 기다리는 동안 위치가 바뀌면 저장 좌표와 실제 위치가 다를 수 있습니다. 5초는 위치 조회 대기 한도입니다. 장치 내부의 작업 종료 시각이나 가공 전체의 제한 시간으로 해석하지 않습니다.

## 통신 결과가 의미하는 것

- **Talon 레이저** — 일반 명령의 실기 로그에 TX ONLY가 남으면 포트에 쓴 단계입니다. 쓰기 결과만으로 상태를 바꾸지 않고, 쓰기 경로를 벗어날 때 광학 수집값을 무효화합니다. 조회는 기한 내 CR 또는 LF로 끝난 응답을 판독합니다. [송신 로그](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L784-L803) · [실기와 모의 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L981-L1015) · [연결 및 오류 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1016-L1054) · [포트 쓰기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L32-L77) · [수신 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L79-L129)
- **레이저 상태** — 기존 상태 문자열에서 발진을 추정하던 처리를 분리했습니다. 발진은 ?D의 0 또는 1을 사용하고 ?F는 설명 문구로 남깁니다. EPRF는 조회 시 소수값을 보존하며 설정 명령을 만들 때는 정수로 변환합니다. 명령에 맞지 않는 형식은 오류로 처리합니다. [명령과 판정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L131-L182) · [항목별 반영](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L226-L296) · [모의 응답과 검증](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L298-L359) · [상태 자료형](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L401-L420)
- **상태 소비** — 실기 일괄 조회 15개 중 실패하면 이전 수치에 오류를 기록합니다. 광학 수집 경로는 실패를 값 없는 ERROR로 반환합니다. 한편 Station의 인터록 평가 입력은 첫 등록 레이저의 캐시에서 4개 값만 받습니다. 이 입력만으로 마지막 조회 성공을 확인할 수 없습니다. [조회와 게시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1056-L1114) · [광학 수집과 캐시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L2124-L2159) · [평가 호출](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1370-L1378) · [장치 상태 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1402-L1413)
- **M-BET** — INIT·RESET은 500 ms 동안 독립된 느낌표 응답을 기다립니다. 위치 응답 끝의 느낌표만으로 성공하지 않습니다. 시간이 지나면 오류를 반환합니다. 반면 이동 명령은 응답을 놓쳐도 30초 이내 위치가 목표 ±1 step에 들면 성공할 수 있습니다. [한도](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L16-L21) · [초기화와 리셋](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L182-L193) · [이동](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L225-L253) · [수신 판독](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L255-L283) · [오류 분류](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L403-L412) · [호출 결과](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1448-L1458)
- **XPS** — 일괄 해제도 장치별 해제 함수를 거칩니다. XPS는 취소 여부 확인 후 자동 재접속을 막고 진행 중인 통신을 기다려 기본 소켓을 닫습니다. SERVO_ON·HOME은 그룹 상태를 읽은 뒤 정지 요청과 연결 해제 여부를 다시 검사합니다. [일괄 해제](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L249-L261) · [장치별 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L647-L664) · [해제 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L75-L90) · [우선 정지와 명령 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L92-L137) · [재검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L211-L244)

## 검사 화면과 저장 범위

Manual Inspection에서 사용하던 제어기를 교체할 때 이전 읽기를 취소하고 예약된 갱신을 지웁니다. 저장된 보정값을 읽고 나서 레시피·실행 ID·좌표 서명이 같은지 확인한 뒤 받아들입니다. 이미 저장된 보정값을 초기화하는 기능은 아닙니다. [이전 화면 정리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L238-L249) · [반영 직전 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L302-L311) · [저장 후 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1445-L1453)

이번 10개 파일의 변경에는 JHMI·Recipe CSV 형식, Cell·Model·Shot·Beam 설계점, 자동 가공의 Head 배정·Masking, Review Plan·Sampling Rule, Vision 통신 규약, ReviewResult·Correction Offset·Product 저장 형식의 직접 변경이 없습니다.

## 우선 검증할 조건

|순서|격리 환경에서 재현할 조건|확인 기준|
|---|---|---|
|1|앞 Head는 정상, 마지막 Y축은 이동 중 또는 지연|새 파일 생성 전 중단하고 실패 축이 표시되는지 확인합니다. 여러 축의 합산 대기도 시험합니다.|
|2|레이저 쓰기 성공 뒤 발진 조회가 0 또는 시간 초과|송신 완료, 실제 발진 상태, 마지막 성공값과 수집 오류를 구분합니다.|
|3|M-BET 위치 응답과 끝 문자를 나눠 전달|초기화 요청의 확인으로 채택하지 않는지 봅니다. 이동은 위치값으로 따로 판정합니다.|
|4|XPS 그룹 상태를 기다리던 중 우선 정지 요청|기존 요청이 초기화·서보 켜기·원점 검색으로 이어지지 않는지 확인합니다.|
|5|이전 모델의 응답이 새 모델을 연 뒤 도착|새 모델의 보정값과 표시가 유지되는지 확인합니다.|

실기 시험은 실시하지 않았습니다. [광학 장치와 축 통신 상세장](../A3%20LD%20Code%20Ref/manual/architecture/12-18-devices.md)
