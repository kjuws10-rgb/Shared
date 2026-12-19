# 시작 화면부터 파워 보정 기록까지

Ver 12.16.0에서 도입된 경로를 Ver 12.18.0의 호출과 저장 순서에 맞춰 대조했습니다. 아래 계산은 설명용입니다.

![화면 준비와 파워 측정의 단계](12-16-runtime.svg)

## 주 화면이 보이면 장치도 준비됐을까?

시작 창이 설정과 관리자를 준비하고 장치 초기화를 별도 작업으로 예약합니다. 화면의 장치 단계가 끝나도 백그라운드 작업은 이어질 수 있습니다. Root는 Recipe와 Shot 준비 결과를 전달합니다. 주 화면을 표시할 때는 그 준비와 렌더링을 기다립니다. 장치마다 Online, 초기화 오류 및 실제 응답을 별도로 확인해야 합니다. 시작 예외로 종료하는 경로와 장치가 Offline으로 남는 경우도 다릅니다.

[시작 창과 화면 인계](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L28-L93) · [준비와 장치 작업 예약](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L21-L109) · [Recipe와 Shot 준비](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1680-L1772)

## 장치의 응답이 뜻하는 것

|대상|확인할 상태|
|---|---|
|수동 Stage·Review|연속 Jog와 상대 Step을 나눕니다. 네 방향의 Step은 공통 거리(mm)와 속도(mm/s)를 쓰고 방향 부호를 붙입니다. 입력 오류·작업 중 중복 입력·취소 후 상태를 각각 봅니다. [방향과 실행 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L271-L365)|
|Tilt·XPS|화면의 조작 허용과 실제 연결은 별개입니다. 다시 잠글 때 정지 실패가 표시된다면 실제 정지 상태를 확인합니다. [잠금과 정지](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L28-L97) · [정지 우선 처리와 연결 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L92-L118) · [수동 연결 해제](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L608-L658)|
|Beam Expander|[INIT·RESET](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L186-L192)은 500 ms 안에 단독 ! 응답이 필요합니다. 이동은 ACK가 누락돼도 실제 축 위치가 목표 ±1 step 이내이면 성공합니다. 위치 대기 30초, 취소와 오류는 따로 확인합니다. [시간 설정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L16-L21) · [위치 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L225-L252)|
|MELSEC|요청 완료를 20 ms 간격으로 기다리는 코드와 실제 통신 결과를 구분합니다. [대기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Melsec/CMelsec.cs#L626-L638) · [처리 흐름](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Melsec/CMelsec.cs#L2274-L2312)|

## 목표 파워에 맞는 각도는 어떻게 찾을까?

1. PowerTable에 시작 각도가 있으면 이동 후 실제 각도를 읽습니다. 없으면 현재 ATT 각도를 읽고 첫 회에는 각도를 옮기지 않고 측정합니다. 센서 측정 평균에서 목표 W를 빼서 오차를 구합니다. 허용 이내면 해당 측정을 OK로 판정하고 그렇지 않으면 시도 한도와 다음 각도를 확인합니다. [측정, 판정과 반복](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureService.cs#L111-L201)
2. 목표보다 낮은 점과 높은 점이 모두 있으면 두 점 사이에서 보간합니다(BRACKET). 한쪽만 있으면 오차가 가장 작은 점과 그 근처의 다른 유효한 점으로 기울기를 계산합니다(SECANT). 각도가 증가할 때 파워가 감소할 수도 있어 부호를 유지합니다.
3. 기울기 = (두 번째 W − 첫 번째 W) ÷ (두 번째 각도 − 첫 번째 각도)입니다. 예를 들어 100°에서 0.80 W, 110°에서 0.90 W이면 +0.01 W/°입니다. 목표 1.00 W라면 110° + (1.00 − 0.90) ÷ 0.01 = 120°를 요청합니다. 최종 판정은 다시 측정한 값으로 합니다.
4. 예측값은 0~360° 범위로 제한합니다. 한 점만 있거나 같은 값이 반복되어 새 각도가 나오지 않으면 PROBE에서 10° 단위로 시작해 탐색 폭을 늘립니다. 새 각도를 구하지 못한 경우와 시도 한도 초과는 구분합니다. [계산과 탐색](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureService.cs#L272-L318)

## 한 파일에서 저장 결과까지 읽기

Config와 같은 상위 폴더의 **Log/PowerMeasure/PowerCorrection.log**를 확인합니다. 줄 앞의 16자리 표시는 전체 실행 ID를 SHA-256으로 변환한 앞부분입니다. 같은 실행을 모아 보는 데 쓰고, 정확한 대조에는 전체 ID를 사용합니다. 간략 형식은 줄당 최대 160자입니다. [경로와 실행 표시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L12-L36)

- 수동 패널과 자동 시퀀스는 실행 방식과 호출 출처를 남깁니다. Head마다 측정, 계산, 결과를 보고 실행 단위에서 Recipe 저장과 자원 해제를 확인합니다. 한 Head의 표를 갱신한 다음 다른 Head가 실패하면 전체 Recipe 저장까지 성공한 것으로 해석할 수 없습니다. [실행 구분](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L14-L30) · [Head별 표 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureService.cs#L214-L255) · [전체 처리와 저장](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L73-L148)
- Monitor 조정은 별도 경로입니다. 요청 각도 기반 추정임을 표시하고 표와 Recipe 저장 항목은 해당 없음으로 기록합니다. [Monitor 기록](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L32-L113)
- 쓰기 잠금과 실패 시 길이 복구를 시도합니다. 전원 중단 시 전체 기록을 보장하지 않습니다. 기존 파일 형식이나 끝 줄이 맞지 않으면 임의로 수정하지 않습니다. 증거 누락과 정리 실패도 별개로 확인합니다. [쓰기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L33-L89) · [기존 파일 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L312-L331) · [실행 종료](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L150-L218)

## 검증 시나리오

장치가 늦게 연결되는 경우, 각도 요청과 확인값이 다른 경우, 기울기가 음수·0인 경우, Head 일부만 성공한 경우, 저장과 로그 중 하나만 실패한 경우에 각각 화면·실제 응답·표·Recipe·로그의 결과를 대조합니다. 이번 작업에서는 장치와 제어 프로그램을 실행하지 않았습니다.
