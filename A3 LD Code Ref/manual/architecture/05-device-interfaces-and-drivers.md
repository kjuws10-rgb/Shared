# 05. Device Interface·Automation1·Motion·MELSEC의 경계

## 문서 12.19.0 · Ver 12.18.0

Talon의 송신 성공은 포트에 명령을 쓴 결과입니다. 실제 발진 응답과 읽기 오류는 따로 확인합니다. BET에서는 초기화 응답과 이동 후 위치 검사의 기준이 다릅니다. [송신과 상태 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L971-L1054) · [초기화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L186-L192) · [위치 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L225-L252)

[장치 송신과 실제 응답](12-18-devices.md) · [Monitor와 검사 화면 갱신](12-18-monitor.md)

## 이전 문서 12.18.0 · Ver 12.17.0

Monitor는 탭 진입·수동 갱신에서 일반 블록과 추가 블록을 읽고 화면 갱신에서는 추가 블록 중 읽기·쓰기 겸용만 요청합니다. 단발 오류는 해당 블록에 기록합니다. 통신 계층이 연결을 끊으면 공용 장치 상태에도 영향이 있습니다. [갱신 대상](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Melsec/CMelsec.cs#L2817-L2869) · [블록 오류](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Melsec/CMelsec.cs#L3117-L3136) · [통신 상태](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Melsec/CMelsec.cs#L1690-L1763)

[수동 보조축 0 확인](12-17-aux-zero.md) · [MELSEC 현재값과 재조회](12-17-monitor.md)

## 이전 문서 12.17.0 · Ver 12.16.0

XPS의 수동 연결 해제 상태와 재접속 대기 시간을 먼저 확인합니다. Beam Expander의 수신 응답 뒤에는 목표 위치 도달 확인이 따릅니다.

[시작과 파워 보정](12-16-runtime.md) · [가공과 Head 배정](12-16-process.md) · [Review와 저장](../review/12-16-review.md)

> 최신 원본 기준: **2026-12-19 · master Ver12.18.0 · `f5126ea4caf51660a4c20e40aceaacddb32e705d`**. 아래 수동 소스 추적과 자동 구문 설명을 구분합니다.

## 12.11.1 변경 이력 · 축 이름 검사와 TCP peer

Setting Option→Manager delegate→InterfaceManager의 기존/신규 장치→Automation1 AxisValidator로 전달됩니다. USE Head의 사용 축 중 해당 controller 배정만 실제 Runtime.Axes와 Ordinal(대소문자 구분) 대조합니다. ConfigurationError 또는 없는 축이면 close·SetError·Offline입니다. [검증 delegate 주입](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L100-L106) [축 이름 Ordinal 대조](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L9-L28) [Connect/Start 뒤 검증](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L621-L656)

Connect는 잠금을 가진 채 SDK 작업을 Task.Run으로 넘깁니다. 명령은 controller가 없거나 Offline이면 재연결하며, 축 검증 false면 AXIS_CONFIGURATION 응답을 반환하고 그 명령을 진행하지 않습니다. 이미 Online인 정상 명령마다 재검하는 것은 아닙니다. controller.Start가 검사보다 먼저이므로 물리 무동작/안전 정지 보장으로 확대하지 않습니다. [worker 연결·재연결 명령 거부](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L27-L99)

| 조건 | 정적 결과/검증 |
|---|---|
| 이름 일치 | 정상 Online 경로·사용/미사용 Head 조합 확인 |
| 대소문자·축 누락·구성 오류 | Offline·경고·명령 미전달 확인 |
| Online 중 Option 수정 | 즉시 전 controller 재검 아님·재연결 전후 비교 |
| Simulation | 실제 SDK 축 목록 검증과 구분 |

SocketServer peer는 client 집합이 비어 있지 않은지입니다. 새 heartbeat·정상 응답·Ready 검사가 아닙니다. 상태 객체는 실 Vision/일반 SocketServer peer를 주고 SIM은 null입니다. 모듈 집계는 어느 Offline 우선→어느 SIM→ONLINE이며, SocketServer가 모두 실기·Online·peer=true여야 CONNECT입니다. 그 외 NOT CONNECT, server가 없으면 보조 문구가 없습니다. 개별 팝업 상세 상태는 유지됩니다. [연결 집합](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L9-L19) [TCP peer 공급](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L3191-L3207) [모듈·server 상태 집계](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuBase.cs#L337-L361)

시험은 listener만Online/client0·다중server하나끊김·SIM혼합·cleanup지연·응답실패/Ready를 분리합니다. 수신 프레임/좌표 패킷 schema는 이 peer 속성으로 바뀌지 않았습니다.

---


## 12/08 도입 · 현재 유지 계약: 연결 상태·수신 품질·실측값을 나누기

이전 인터페이스/SDK 래퍼 경계는 유지하며 이번에는 재연결 조작과 Offline 상태 처리가 바뀌었습니다. **온라인 통신, 유효한 응답, 새 측정값, 운전 허용**은 서로 다른 판단입니다. 벤더 DLL을 로드하거나 장치를 연결해 확인한 결과가 아닙니다.

### ALL CONNECT와 저장 시 재연결

Setting의 ALL CONNECT는 수정 중인 Interface 행이 있으면 먼저 저장하라고 알립니다. Manager는 `_reloadLock` 안에서 실기이면서 Offline인 장치만 최초 목록으로 만들고 Device/Number 순서로 하나씩 연결합니다. 각 시도 직전 상태를 다시 검사하고, 도중 이미 연결/시뮬레이션으로 바뀐 대상은 건너뜁니다. 처음부터 Online인 장치를 강제로 끊었다 붙이지 않습니다. 성공·실패·건너뜀·미시도 수를 별도로 표시합니다. [사용자 진입과 미저장 변경 차단](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuSetting.cs#L398-L412) · [일괄 연결의 대상·직렬화·결과](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L263-L314)

팝업은 작업을 Task.Run으로 넘겨 UI 스레드와 분리합니다. 중지는 **현재 장치 연결 호출이 끝난 뒤 다음 대상을 시작하지 않는** 토큰입니다. 진행 중 연결에 전달되는 cancellationToken과 다른 변수이므로 즉시 소켓/SDK를 중단한다고 설명하면 안 됩니다. 실행 중 창 닫기도 보류합니다. 각 드라이버의 연결 제한시간과 취소 협조 여부에 따라 대기시간이 달라지므로 실기 전 모의 지연/무응답 시험이 필요합니다. [진행 표시·중지·닫기 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L21-L82)

Interface SAVE는 파일을 먼저 저장하고 변경 장치만 Reload하며 AutoConnection ON인 실기 장치는 재연결합니다. ALL CONNECT는 저장하지 않은 값을 임시로 적용하는 기능이 아닙니다. 실패 상태·수정 파일·새 연결 상태가 서로 같다고 가정하지 않습니다. [저장 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CSettingManager.cs#L169-L185) · [교체와 실기 자동 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L2164-L2228)

### PowerMeter 수신과 측정 시각

| 경계 | 현재 동작 | 해석 제한 |
|---|---|---|
| 재전송 | pw?·*ind·msn?·wv?·pos 읽기만 최대3회 | Reset·stream 시작/종료·설정 쓰기는 자동 재전송하지 않음 |
| 수신 복구 | 실패/취소 다음 송신 전 지연 후 input buffer 폐기 | SerialLock 안의 순서 보장이며, 장치가 멱등 동작함을 새로 입증한 것은 아님 |
| 일반 응답 | 인쇄 가능한 ASCII·CR 종료·최대512글자 | LF만/부분문자/단위 붙은 숫자를 유효 power로 간주하지 않음 |
| 비동기 stream | 상위 bit가 표시된 CR/LF stream을 별도로 추적해 응답과 분리 | 그 프레이밍은 현재 소스 전제이며 모든 PowerMeter 제품의 사양이라고 일반화하지 않음 |
| 진단 | 마지막32byte hex·수신/응답/stream 길이·attempt를 남김 | 공백 응답을 실제0W로 바꾸지 않음 |
| RX timeout | 오류와 복구 필요 상태를 남기고 열린 포트는 유지 | 연결 Online이어도 이번 측정은 실패일 수 있음 |
| 실제 I/O 오류 | 포트를 닫고 Error 처리 | 단순 RX timeout과 구분 |

근거: [명령·재시도·복구·취소](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CPowerMeter.cs#L40-L137) · [수신 deadline과 byte frame](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CPowerMeter.cs#L139-L257) · [명령 매핑과 무응답 명령](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CPowerMeter.cs#L259-L283)

응답을 받았다는 사실은 명령별 의미 검증 통과와 다릅니다. Power는 전체 문자열을 invariant 숫자로 읽어 유한·0이상일 때만 반영하며, 모델/시리얼 문자열도 별도 형태 검사를 합니다. 정상 power만 SampleCount·평균/최소/최대·MeasuredAt을 함께 갱신합니다. 일반 Query/설정/실패/Offline은 기존 power 시각을 새 측정처럼 갱신하지 않습니다. **Reset은 예외로 Empty 상태와 Reset 시각을 기록하므로, 시각만 보고 실제 power sample이 존재한다고 판단하지 말고 SampleCount·LastCommand·LastError를 같이 봅니다.** [명령별 상태와 시각](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CPowerMeter.cs#L286-L350) · [엄격한 전체 숫자 변환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CPowerMeter.cs#L399-L402) · [Offline·오류 결과의 상위 전달](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1564-L1585)

### Motion·PicoMotor·MELSEC·ATT의 Offline

Motion status reader는 미연결이면 null을 반환하고, snapshot은 실기 offline축을 `IsOffline=true`, AlarmOn=true, Servo/Home=false, 속도/가속도0으로 공개합니다. UI는 실제 위치0으로 보이지 않도록 위치·속도를 `-`, 상태를 OFFLINE으로 표시합니다. 비 BET축의 정상 위치는 F6으로 늘지만 이는 표시 정밀도이며 이동 분해능/가공 정밀도 향상이 아닙니다. 기존 Interlock은 AlarmOn을 통해 Auto/수동이동 허용을 차단합니다. [Offline snapshot](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/CMotionManager.cs#L192-L211) · [수집 반영과 복구](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/CMotionManager.cs#L597-L627) · [미연결 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/CMotionManager.cs#L1485-L1514) · [허용 판정의 소비](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L53-L84) · [화면의 Offline 표기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L6726-L6751)

PicoMotor Refresh는 연결 session이 없으면 Offline=-3 결과를 반환하고 Monitor는 수치를 `-`로 표시합니다. Refresh 명령도 비동기 Refresh 결과를 기다리며 CommOk=false를 실패로 돌려줍니다. XPS는 우선 정지를 따로 처리합니다. AXIS READ 등 일반 명령은 Offline이면 연결을 시도한 다음 억제 여부와 Online 상태를 다시 검사합니다. 수동 해제와 5초 대기 조건 때문에 곧바로 연결되지 않을 수 있습니다. [접속 억제와 대기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L36-L65) MELSEC poll은 등록 장치가 없는 route를 Offline cache로 마칩니다. ATT는 조회 도중 단절을 null frame으로 돌려 Offline snapshot으로 게시합니다. [Pico Offline 반환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L425-L470) · [Refresh 실행 결과](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L520-L531) · [READ와 다른 명령의 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L92-L165) · [미등록/미연결 cache](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Melsec/CMelsec.cs#L3058-L3076) · [ATT 단절 게시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L2814-L2826)

새 파서의 정상/부분/오염/긴 프레임·취소·재시도, 연결 중 중지, Offline→Online 전환, 실제 설정별 단위와 장치 timeout을 나눠 검증해야 합니다. 이번 소스 추적만으로 통신 안정성·물리 안전정지·장비 성능 합격을 판정하지 않습니다.

> 기준: `A3Drilling/master` · `f5126ea4caf51660a4c20e40aceaacddb32e705d`. 본 장은 해당 Commit의 소스를 정적으로 읽어 설명합니다. 정식 설비 빌드·장비 연결·가공을 실행한 결과가 아닙니다.

화면 버튼에서 DLL을 직접 호출한다고 생각하면 추적이 어렵습니다. 이 프로그램은 통신 등록, 장치 명령, Motion 축 제어, MELSEC typed I/O를 나누어 다룹니다. 오류가 났을 때 **어느 대상/번호의 어느 경로**였는지 먼저 정해야 합니다.

![연결·수신 품질·측정 시각·Offline의 분리](diagrams/05-device.svg)

```mermaid
flowchart TD
 A[Station·Manual·Monitor] --> B[CAutomationManager]
 A --> C[CMotionManager]
 A --> D[CMelsec typed read/write]
 B --> E[CInterfaceManager → CInterfaceDevice]
 E --> F[CComm 등록표 → 장치별 Comm]
 F --> G[Automation1/Socket/Serial 등]
 C --> H[등록된 Motion Controller]
 D --> I[Map·Queue·Read Cache]
```

## 1. InterfaceManager의 책임

`CInterfaceManager`는 장치 정의를 바탕으로 `CInterfaceDevice`를 만들고, 모듈+번호 또는 NickName으로 장치를 찾으며, 연결/명령/통신 상태를 묶습니다. 등록되지 않은 모듈/번호는 KeyNotFoundException, 중복 NickName은 명시적 InvalidOperationException이 될 수 있습니다. 번호가 있는 장치에서는 이름만으로 호출하는 코드를 새로 넣을 때 중복 가능성을 확인해야 합니다. [장치 찾기와 중복 이름 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L723-L760).

`ExecuteDeviceFunction`은 device.ExecuteFunction을 호출하고 명령/응답 로그를 남깁니다. Vision line count 초과 예외는 알람 callback도 시도한 뒤 다시 던집니다. 통신 예외를 단순히 빈 문자열로 바꿔 UI에서 OK처럼 보이게 처리하는 변경은 원래 오류 경계를 약화시킬 수 있습니다. [명령 로그·예외·Vision 용량 알람](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L695-L720).

## 2. 장치별 Comm은 어떻게 선택되는가

`CInterfaceDevice`는 연결 옵션을 파싱하고 `CComm.Create(Data, ConnectOption)`으로 실제 Comm을 구성합니다. Comm 팩토리는 같은 Assembly에서 `CCommBase` 하위 타입과 `CCommTypeAttribute`를 찾아 InterfaceType/DeviceName 매칭으로 선택합니다. DeviceNames가 구체적인 등록을 먼저 고릅니다. 맞는 타입이 없으면 `CReadyOnlyComm`을 반환합니다. [장치 Comm 생성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L3113-L3132), [Attribute 기반 Comm 등록](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CComm.cs#L12-L60).

| 단계 | 확인 내용 |
|---|---|
| 정의 | JHMI Interface에 모듈·번호·InterfaceType·옵션이 올바른지 |
| 파싱 | `CInterfaceConnectOption.Parse` 결과가 의도한 대상인지 |
| 등록 | 해당 Comm 클래스의 Attribute와 Device enum 문자열이 맞는지 |
| 생성 | CReadyOnlyComm으로 fallback하지 않았는지 |
| 연결 | Online/Offline/Simulation과 마지막 오류를 별도로 확인 |
| 응답 | Execute 반환값이 장치별 성공 계약과 일치하는지 |

`CReadyOnlyComm`은 Connect/Execute 때 “Live ... not ready” 오류 상태를 설정합니다. 타입 생성에 성공했다는 사실만으로 실제 통신 드라이버가 지원된다고 설명하면 안 됩니다. [fallback 동작](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CComm.cs#L138-L153).

## 3. Simulation은 통신/모션/Script 조건이 분리되어 있다

| 계층 | 확인되는 처리 | 해석상 주의 |
|---|---|---|
| `CInterfaceDevice` | simulation이면 `SIM:...:OK` 응답 생성 | 장비가 실행된 성공이 아닙니다. |
| `CInterfaceManager.IsSimulation` | 등록 장치 전부의 simulation 상태를 집계 | 장치별 혼합 구성과 전체 boolean의 차이 |
| `CMotionManager` | global 및 controller/axis simulation을 고려 | 축의 상태 갱신과 실제 모션 실행을 구분 |
| `CAutomationManager.RunScript` | simulation이면 합성 Task status 반환 | Controller compiler·queue·가공 결과를 검증하지 않습니다. |
| Script generator | `AUTOMATION1_SIMULATOR_USE`로 Y 출력 선택 | 통신 Simulation과 Script Simulator 조건이 동일하다고 가정하지 않습니다. |

근거: [Interface Simulation 집계](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L107-L117), [SIM 응답](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L3284-L3301), [모션 Simulation과 실제 실행 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/CMotionManager.cs#L386-L406), [RunScript Simulation](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationManager.cs#L324-L334), [Script simulator Y](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L782-L784).

## 4. AutomationManager와 Automation1Comm의 분업

`CAutomationManager.UploadScript`는 로컬 경로와 Controller 파일명을 정규화한 뒤 `AUTOMATION1:SCRIPT|UPLOAD|...` 내부 명령을 만듭니다. `RunScript`는 TaskIndex와 파일명을 검증하고 내부 RUN 명령으로 전달합니다. 이 문자열은 모든 외부 장비가 그대로 이해하는 공통 프로토콜이 아니라 A3 내부 Comm 계층으로 내려가는 표현입니다. [Script API와 내부 명령](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationManager.cs#L301-L344).

| API | 중요한 인자 | 호출 의미 |
|---|---|---|
| `UploadScript` | localScriptPath, scriptFileName, number, token | PC 파일을 특정 Automation 대상으로 전송 |
| `RunScript` | scriptFileName, taskIndex, number, token | Controller에 존재하는 파일 실행 요청 |
| `RunBufferedScripts` | scripts 목록, number, queueSize, linesPerCommand, timeoutMs, token | 업로드와 queue 기반 실행 경로 |
| `RunStagePreparedBufferedScripts` | 준비된 scripts, queue 조건 | 준비 때 올린 정확한 파일을 재업로드 없이 실행하는 stageSession 경로 |

`RunStagePreparedBufferedScripts`의 주석은 LocalScriptPath가 이 경로에서 쓰이지 않으며 큐를 완료/취소까지 소유한다고 명시합니다. 준비된 파일을 실행 시점의 임의 최신 파일로 대체하면 같은 회차라는 보장이 깨집니다. [Buffered API와 준비 파일 소유권](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationManager.cs#L347-L370).

`CAutomation1Comm`은 `_commLock → _statusReadLock` 순서를 명시합니다. 일반 명령과 연결/해제는 두 잠금을 통해 충돌을 막고, Buffered feed는 comm lock을 유지하되 read-only status lane을 열어 준비/피드백 조회를 허용합니다. 이 분리 경로에서 잠금 순서를 반대로 추가하면 교착을 만들 수 있습니다. [잠금과 실행상태 필드](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L13-L25), [일반/Buffered 실행과 finally 해제](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L77-L161).

Automation1 SDK ControllerOperationException은 연결 자체를 Offline으로 바꾸지 않고 명령 오류 응답을 돌려주는 분기가 있습니다. 다른 예외는 SetError를 통해 Offline 상태가 될 수 있습니다. **Task가 Fault인 것과 통신이 끊긴 것**을 같은 화면 문구로 합치지 않는 것이 좋습니다. [명령오류와 연결오류 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L127-L147).

## 5. MotionManager는 논리 축과 실제 Controller를 연결한다

`ExecuteAxisCommand(axisId, command, parameter, token, parameter2)`는 AxisId를 정규화하고 등록 정보를 찾습니다. 정의나 축 상태가 없으면 예외를 내고, ValidateAxisCommand를 거쳐 해당 Controller에 명령을 보낸 뒤 내부 상태에 반영합니다. AxisId, DevType, DevNo, 물리 축 식별자를 혼동하면 다른 장치로 명령이 갈 수 있습니다. [축 명령 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/CMotionManager.cs#L372-L406).

초기화에서는 정의된 축을 Controller 단위로 묶어 각 Controller.Initialize에 전달합니다. 전체 Simulation 또는 개별 Controller Simulation이면 실제 초기화를 건너뜁니다. `Initialize` 반환만으로 모든 물리 축의 원점 완료를 의미한다고 설명하지 않습니다. [Controller별 초기화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/CMotionManager.cs#L96-L123).

## 6. MELSEC은 일반 문자열 Execute가 아니라 별도 typed I/O다

`CreateDevice`에서 MELSEC은 외부 통신 상태 경로로 표시됩니다. 해당 Device의 `ExecuteFunction`을 직접 호출하면 `MELSEC commands must use CMelsec typed read/write functions` 예외를 냅니다. 따라서 새 Stage 인터페이스를 일반 Socket처럼 `ExecuteFunction("...")`로 추가하면 안 됩니다. [MELSEC external 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L178-L192), [typed I/O 강제](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L3284-L3289).

`CMelsec`에는 Map, 요청 Queue, Write Queue/상태, Read Snapshot, CachedValue, polling/backoff를 위한 상태가 분리되어 있습니다. 이는 소스 필드에서 확인되는 구조이며, 본 장이 모든 고객 주소와 신호 순서를 검증했다는 뜻은 아닙니다. [MELSEC 큐·맵·캐시·poll 상태](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Melsec/CMelsec.cs#L15-L60).

새 I/F 항목은 **맵 정의 → 타입·주소·권한 → 읽기 fresh/cache 기준 → 쓰기완료/상대응답 → timeout/reset → 로그**까지 연결해서 검토해야 합니다. 주소가 보인다는 이유만으로 고객 승인된 신호 계약이라고 확정하지 않습니다. Heartbeat, RunEnable, Auto 상태처럼 시간 의미가 있는 신호는 현재값 1만 확인하는 것과 갱신이 살아있다는 것을 구분하여 계약해야 합니다.

## 7. DLL이 보일 때 읽을 수 있는 것과 없는 것

SDK DLL은 C# 소스와 다릅니다. 이 문서에서는 Automation1/PicoMotor/ACS/XPS 등의 파일명·프로젝트 참조와 **공개된 래퍼 소스의 호출**을 분석 대상으로 삼습니다. DLL 본문 역컴파일·실행·장치 호출로 내부 동작을 확인하지 않았습니다. BinaryReference가 표시되는 것 자체가 “프로젝트 코드 전체가 인식되지 않았다”는 증거는 아닙니다. C# 래퍼 파일·설정·호출자까지 검색 결과에 연결되어야 실제 코드 이해에 도움이 됩니다.

Offline Studio에서 SDK 내부 동작을 답변해야 할 경우, 공식 API 문서와 사용자가 승인한 SDK 설명자료를 별도 지식 출처로 연결하고 그 버전을 남겨야 합니다. 래퍼에 없는 사양을 파일명만으로 만들어내면 안 됩니다.

## 8. 변경·오류별 검증 계획

| 조건 | 정적/격리 검증 | 장비 연결 전에 결정할 것 |
|---|---|---|
| 새 장치 타입 | Attribute 등록과 매칭/fallback 테스트 | 대상 프로토콜·응답 오류 코드 |
| 중복 NickName | 이름 호출 거부·모듈번호 호출 성공 | 운영 화면의 유일 식별 방식 |
| Buffered 중 status poll | 잠금 순서·취소·Disconnect 경합 | SDK 허용 동시 호출 범위 |
| 명령 Fault | 연결 Online 유지와 Task 오류 구분 | 사용자 복구/재시도 허용 여부 |
| MELSEC 캐시 stale | 마지막 성공시각·fresh 조회·timeout 구분 | 신호별 최대 허용 지연과 heartbeat 기준 |
| Simulation PASS | 실제 호출 횟수 0인지 확인 | 실장비 평가와 분리한 승인 절차 |

## 9. 11.13.0에서 바뀌어 현재 유지되는 통신 경계

Distortion의 Stage ABLE/COMPLETE 수신 정의는 `UNASSIGNED·Use=false`에서 지정 주소·활성 입력으로 바뀌었습니다. `CMelsecMapFile`의 기본행 생성기도 같은 방향으로 고쳤습니다. 타입은 DWord, 방향 IN, 접근 R, 길이 2 Word, ReadScale `0.0001`, WriteScale `10000`인 정의입니다. 설명의 raw Int32 0/10000을 논리 0/1로 변환한다는 의도와, 실제 PLC가 같은 단위·주소를 쓰는지는 구분합니다. 현장 IP·접속 옵션 원문은 이 장에 공개하지 않습니다. [Stage Distortion 기본 맵 생성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMelsecMapFile.cs#L1680-L1691).

```mermaid
flowchart LR
 S[Stage Distortion ABLE / COMPLETE] --> M[활성 IN DWord 맵]
 M --> C[중앙 MELSEC 읽기·Scale·Snapshot]
 C --> Q[StageReviewSequences의 대기·판정]
 P[보호윈도우 Retry 상태기계] --> W[기존 typed WriteWord·읽기 확인]
 W --> C
 C --> A[Alarm 분석은 저장된 통신 로그를 읽음]
```

보호윈도우 추가 요청은 새 직접 PLC 접속을 만들지 않습니다. 기존 `PublishIfChanged`가 typed WriteWord를 전달하고, 중앙 Snapshot에서 **쓰기 시작 이후의 readback**을 확인합니다. Stage Tray Count도 기존 통신 소유자의 `RefreshCachedValueAsync`로 새 값을 읽습니다. 값이 유효한 1 Word 비음수 정수인지 검사하며 별도 5초 한도를 둡니다. 추가 요청 정책의 0~3회와 통신 쓰기/읽기 timeout을 같은 '재시도 횟수'로 묶지 않습니다. [출력과 갱신시각 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L4512-L4556), [Tray Count fresh 취득](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L4867-L4888).

검증은 raw 0/10000의 논리 0/1 변환, ABLE/COMPLETE ON→OFF 순서, 오래된 정상 캐시와 새 오류 응답, DWord 인접 두 Word의 계약을 나눕니다. JHMI Interface 정의와 현장용 복사본도 변경됐지만 현재 `CInterfaceFile.GetInterfacePath`는 `JHMI_INTERFACE.csv`라는 고정 이름을 반환합니다. 현장용 복사본 추가만으로 실행 시 자동 선택된다고 설명하지 않습니다. [실제 Interface 정의 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CInterfaceFile.cs#L107-L110). 이 분석은 구성 파일·래퍼 소스 검토이며 실제 통신·벤더 DLL 로드·실행·역컴파일은 수행하지 않았습니다.

## 10. 이전 11.17의 장치 변경 범위

11.17.0 diff에는 새로운 Comm·SDK 래퍼·MELSEC 맵 변경이 없었습니다. 당시 구조 변화는 Default의 Head별 검사점 수, Review의 Shot별 Beam 할당, 화면/설정 소비에 있습니다. 이전 절의 Distortion 맵·typed I/O·스냅샷 한계는 현재 소스에서 유지됩니다. 새 DOE_EXIST를 설정했다고 일반 공정의 Laser 발진 횟수나 외부 장치 프로토콜이 자동 변경되는 것으로 설명하지 않습니다.

Default OFF Head는 `grid=1,pitch=0,angle=0`으로 기존 Capture API를 한 번 호출하고, 같은 기존 Stage/Vision 세션을 사용합니다. Shot별 Beam 할당은 정규화한 ShotKey마다 Beam 목록을 합쳐 기존 대상 좌표 생성기로 전달합니다. 이 검사는 전역 Beam 유효범위와 Shot의 Head/제외조건을 확인하며 DOE_EXIST로 일반 Review의 Beam을 자동 치환하지 않습니다. [Default의 기존 Capture 소비](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L4001-L4023), [할당 정규화·Beam 검증·좌표 대상](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L1425-L1469).

```mermaid
flowchart LR
 D[Head별 DOE_EXIST] --> N[Default 검사점1 또는 옵션격자]
 N --> C[기존 Default Capture·Stage/Vision 세션]
 B[ShotKey별 Beam 목록] --> V[정규화·유효범위·제외조건 검증]
 V --> E[기존 Review 좌표·검사 실행]
```

후속 연동 검증에서는 실제 광학 DOE/원빔 Head 구성, 사용 Beam 번호, 1회/16회 Capture 요청 수와 측정 좌표를 확인해야 합니다. 이 문서에서는 장치 호출·Vendor DLL 로드·실행·역컴파일을 하지 않았습니다.

다음 읽기: [06. 동시성과 로그](06-threading-snapshots-and-logs.md).

## 11. Ver11.19.0의 새 상태 API와 기존 통신 계약

새 GetCachedTalonStatus(number)는 Talon 상태 딕셔너리를 반환하며 통신 명령을 보내지 않습니다. PM은 이 API의 ThgHour를 소비합니다. 수집기의 최신성 판정과 캐시의 마지막 숫자는 다른 정보이므로, PM 화면에 수치가 있다는 이유로 지금 장치와 통신했다고 설명하지 않습니다. [Talon 상태 사전](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1771-L1779), [새 cached API](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L2152-L2161), [PM 소비자](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuPm.cs#L93-L108)

| 변경 파일 | 이번 실제 코드 변화 | 유지되는 경계 |
|---|---|---|
| CMelsec | 확인한 diff는 설명 주석 보강 | Direct I/O queue 직렬화·Scalar2Word·poll 우선순위·simulation 메모리 경계 유지 |
| CVisionComm | 확인한 diff는 설명 주석 보강 | UniqueId pending 매칭·프레임 전체 수신·연결 종료 실패 전파 유지 |
| CAutomationManager | ManualMotionSession IsActive 집계 추가 | SDK/Task/Controller 통신 경계와 준비된 파일 실행은 유지 |
| CStageReviewSequences | 확인한 diff는 설명 주석 보강 | Process Move/IOF 소유권·상대 신호·도착 판정·cleanup은 새 기능으로 세지 않음 |
| CStationProcess | AUTO INIT와 MachiningComplete 강제 초기화 추가 | Write 성공만으로 상대 의미·실기 동작을 확정하지 않음 |

근거: [Direct I/O 직렬화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Melsec/CMelsec.cs#L615-L632), [Scalar2Word](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Melsec/CMelsec.cs#L548-L579), [Vision pending](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Vision/CVisionComm.cs#L274-L303), [Manual 상태 집계](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationManager.cs#L1723-L1778), [기존 도착·cleanup](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStageReviewSequences.cs#L666-L714), [새 AUTO INIT](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L3953-L3999)

ManualMotionSession은 gate를 기다리는 요청부터 activeOperations를 증가시키고 finally에서 감소시킵니다. JOG 시작 callback을 보관하면 jogActive를 세우며 성공적으로 StopJog/StopAll이 해당 callback을 끝내야 내립니다. PM의 진행동작 차단이 대기 요청과 미확인 JOG까지 볼 수 있게 한 변화입니다. IsActive는 장치 encoder/Busy의 물리 정지 증명과 같지 않습니다. [대기·JOG·실패 상태 수명](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationManager.cs#L1723-L1817), [PM의 소유권 소비](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1411-L1441)

검증 우선순위는 INIT의 실제 출력 readback, 장치 단절/STALE, JOG 시작 전후 PM 진입·정지 실패, Talon 번호 매핑입니다. 이번 문서 작업에서는 vendor DLL 로드·역컴파일·SDK 호출·장비 연결을 수행하지 않았습니다.

## 12. Ver11.23.0: Stage Glass Data의 수신·SIM·표시 경계

새 `CStageGlassDataMap`은 장치 실행 클래스가 아니라 WF600부터 시작하는 필드·주소 정의와 캐시 조립 helper다. 기본 JHMI는 44개 수신 항목을 MELSEC 0 / IN / R / Scale1 / Poll1000ms로 만든다. `ReadAsync`는 첫 항목의 새 Poll을 기다린 뒤 필요한 ID들을 캐시 사전으로 받고 누락·invalid·null·빈 H_GLASSID를 거절한다. GLASS_SIZE는 두 raw WORD를 쉼표 문자열로 합칠 뿐, mm 단위나 기판 방향으로 변환하지 않는다. [정의·새 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Melsec/CStageGlassDataMap.cs#L26-L123), [기본 맵](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMelsecMapFile.cs#L322-L343)

SIM 입력은 ASCII/길이 또는 WORD0~65535를 검사하고 해당 장치가 SIMULATION인 때만 값을 바꾼다. 이 경로를 신규 실 PLC 쓰기 기능이라고 설명하면 안 된다. Monitor GROUP 선택 대기 값과 REFRESH로 적용된 필터도 별도다. [SIM 전용 가드](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Melsec/CMelsec.cs#L3224-L3261), [그룹 적용](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3153-L3188)

동일 Poll Block 읽기와 물류 PC 업무 트랜잭션의 일관성은 다르다. 사용자 맵을 분산시키거나 Glass 갱신 중 읽으면 별도 현장 검증이 필요하다. 구체적인 생산자/소비자·오류·기본 주소·검증 시나리오는 [Stage Glass Data 상세장](10-stage-glass-data-and-product-fields.md)에 있다. 장치·벤더 DLL을 실행하지 않고 확인한 구조다.
