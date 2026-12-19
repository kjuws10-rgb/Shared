# 06. 스레드·스냅샷·취소·로그를 이용해 멈춤과 오동작 찾기

## 문서 12.19.0 · Ver 12.18.0

실기 LASER 탭의 주기 표시는 광학 수집기가 공개한 한 묶음의 값을 씁니다. SIMUL은 해당 번호의 캐시를 읽습니다. [선택 Head의 표본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L55-L89) · [수집 오류 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L2130-L2139)

[장치 송신과 실제 응답](12-18-devices.md) · [Monitor와 검사 화면 갱신](12-18-monitor.md)

## 이전 문서 12.18.0 · Ver 12.17.0

화면 갱신, MELSEC 읽기 작업, 화면에 넘길 값 묶음의 갱신은 각각 다른 단계입니다. 선택 그룹 변경과 WRITE 직후 게시가 겹칠 때 이전 값이 화면을 덮지 않도록 공통 잠금 안에서 최신 그룹을 읽습니다. [화면 값 게시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L287-L314) · [요청 취소와 마지막 표시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3189-L3223)

[수동 보조축 0 확인](12-17-aux-zero.md) · [MELSEC 현재값과 재조회](12-17-monitor.md)

## 이전 문서 12.17.0 · Ver 12.16.0

화면 준비 작업, 별도 장치 초기화, 파워 로그의 쓰기 종료 시점이 다릅니다. 하나의 완료 표시만으로 다른 작업의 성공을 판단할 수 없습니다.

[시작과 파워 보정](12-16-runtime.md) · [가공과 Head 배정](12-16-process.md) · [Review와 저장](../review/12-16-review.md)

> 최신 원본 기준: **2026-12-19 · master Ver12.18.0 · `f5126ea4caf51660a4c20e40aceaacddb32e705d`**. 아래 수동 소스 추적과 자동 구문 설명을 구분합니다.

## 12.11.1 변경 이력 · worker·frame·modal 수명

SDK 연결은 잠금을 가진 worker 작업으로 바뀌지만 native 호출 중 취소가 반드시 즉시 중단된다는 보장은 없습니다. 자동 preview는 Task.Run/취소와 provider·frame 동일성/Loaded/모드를 검사한 뒤 게시합니다. 같은 frame+method 시도를 기억하므로 실패 뒤 같은 객체에서 무조건 재시도하지 않습니다. live는 결과 지도 전용이고 저장 후보가 아닙니다. [worker 연결·재연결 명령 거부](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L27-L99) [계산 사본·취소·게시 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L9-L101) [저장/live 프레임 식별](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1190-L1206)

진행창은 ContentRendered 뒤 UI context에서 callback을 await하고 중복 적용 확인 Owner가 됩니다. indeterminate는 실제 진행률이 아니며 작업 중 닫기를 막습니다. 새 전체 timeout/취소 버튼은 없으므로 긴 I/O·중복창·오류 뒤 busy/포커스 복구를 따로 검증합니다. [UI await·진행창 닫기 제한](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L7-L52) [갱신/누적 확인 문구](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CRecipeConfirmDialog.xaml.cs#L228-L256)

Dispatcher 예외는 Handled로 흡수하지 않습니다. 잡힌 적용 오류와 전역 미처리 예외 종료 가능을 나눠 읽습니다. [Dispatcher 예외 관찰](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L170-L188)

---


## 12/08 도입 · 현재 유지 계약: 중복 취득을 줄여도 안전정지와는 별개

여기서 제거된 것은 Manager의 이중 snapshot 계층입니다. 실기 LASER 탭은 [공유 광학 표본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L55-L89)을 사용합니다. BET 탭은 연결 확인 후 별도로 위치를 읽거나 연결 실패 상태를 만듭니다. 전체 프로그램의 장치 poll이 하나뿐이라고 일반화하지 않습니다. [Monitor poll의 현재 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L214-L250)

Manager의 Laser/BET 일반 snapshot worker 두 개가 제거되고 Interface의 OpticSnapshots를 바로 읽습니다. Motor 일반 snapshot은 유지됩니다. 장치 조회는 장치별 취득기가 소유하며, 알람 worker는 메모리만 읽고 `SnapshotError`를 합칩니다. `GetAlarmLaserSnapshot/GetAlarmBetSnapshot`은 등록 장치가 없으면 default 값/OK를 주므로, 장치 등록 누락과 실제 장치 정상 연결을 혼동하지 않습니다. [현재 감시 시작·중지·알람 입력](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L265-L308) · [등록/Offline/실제 읽기 경계](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L2108-L2149)

Optic reader는 값만 반환하던 방식에서 `Value·State·Detail·UpdatedAt` 묶음을 반환하도록 바뀌었습니다. 불연결은 OFFLINE, 유효하지 않은 수신은 ERROR를 값 없이 전달합니다. 연결 변경 버전과 일치한 결과만 사용하며, 일반 취득기의 timeout/blocked/stale에서 Value가 없으면 그 외부 상태를 전달합니다. 과거 OK값을 무조건 최근 정상으로 바꾸는 변경은 아닙니다. [버전 확인과 inner snapshot](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L3517-L3561) · [오래된 값의 무효화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L3641-L3652) · [deadline과 게시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L3738-L3763)

알람 검사 함수는 문자열 사유를 반환할 수 있습니다. 같은 사유는 반복 오류 callback을 억제하고, 정상 회복 때 지운 뒤 새 사유가 생기면 다시 기록합니다. 반환 사유도 `MonitoringError`에 남으며 예외와 같은 관측 경계로 취급합니다. **사유 표시가 곧 Hard Stop 호출은 아닙니다.** 실제 운전 허용은 Station의 `EvaluateInterlocks`와 Head별 optics·DOE 조건을 별도로 따라야 합니다. 또한 알람 catalog 초기화가 실패하면 worker는 나머지 검사 전에 재시도/대기하므로 외부 JHMI 배포가 중요합니다. [반환형 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Alarm/CAlarmManager.cs#L440-L476) · [중복 억제·정의 실패 대기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Alarm/CAlarmManager.cs#L519-L591) · [운전 허용 소비자](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1364-L1383)

```mermaid
flowchart LR
 A[장치별 취득] --> B[Optic 상태와 시각]
 B --> C[버전·시간 유효성 확인]
 C --> D[알람 입력은 메모리 읽기]
 D --> E[MonitoringError·변경시 로그]
 C --> F[Station Interlock 허용 판정]
 F --> G[실제 동작 시퀀스의 별도 경계]
```

ALL CONNECT는 UI Task.Run + reload gate + 순차 연결이며 stopAfterCurrent는 현재 작업 다음의 반복을 멈춥니다. 공유 취득기의 `ReadAsTask`는 동기 delegate가 즉시 던진 예외도 faulted Task로 바꾸어 worker의 공통 예외 경계로 보냅니다. 어느 변경도 응답 없는 vendor SDK의 작업을 강제 종료한다는 보장은 아닙니다. [일괄 연결 직렬화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L263-L314) · [동기 예외의 Task 전달](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L3774-L3785)

12/04에 도입한 표시 캐시·worker motor poll·retained overlay와 UI 행 강조 후보는 아래에 이력/기존 한계로 보존합니다. 현재 미처리 UI 예외는 Handled로 흡수하지 않으며 로그가 상태 복구를 대신하지 않습니다. 정식 빌드·WPF 전체 시나리오·장비·드라이버 강제 정지 시험은 이번에 수행하지 않았습니다.

## 2026-12-04 추가: 통지·worker·파일 캐시·그리기 캐시는 다른 층입니다

| 층 | 새 변경 또는 유지 동작 | 보장하지 않는 것 |
|---|---|---|
| CBindingBase | 좌표 상세·지도 크기·배치 등의 typed Changed 이벤트와 switch 보완 | 새 Dispatcher·트랜잭션·ThreadStatic cache를 만든 변경이 아님 |
| Monitor 중복 통지 | 기존 PropertyInfo 캐시 + 이전 값 비교 유지 | 임의로 바뀐 목록 내부의 모든 변경 자동 감지 |
| Monitor 계산 | 새 파라미터/OffsetVersion 계획·선택 문맥 캐시 | 가공 준비 모델이나 장비 실제 위치의 실시간 snapshot |
| XPS 명령 뒤 상태 읽기 | Task.Run으로 강제 motor poll, 기존 semaphore로 직렬화 | 드라이버 취소 즉시 완료·전체 I/O timeout 보장 |
| Sample Changed | worker 알림 Dispatcher 병합, 비가시 표시 생략 | 측정 응답·저장 데이터 자체를 버리는 정책 |
| 지도 | 선택/포인터 overlay와 타일 바탕 분리 | 데이터 전체 가상화·계측된 FPS 보증 |

[새 이벤트 선언](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/CBindingBase.cs#L100-L166), [기존 동일값 억제](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/CBindingBase.cs#L795-L825), [새 통지 switch](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/CBindingBase.cs#L1104-L1159), [좌표 통지 switch](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/CBindingBase.cs#L1234-L1299), [기존 Monitor 값 비교](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L2082-L2134).

새 XPS caller는 `RefreshMotorNowAsync`를 await하므로 UI가 직접 동기 poll을 기다리는 부담을 줄이되 명령 완료 뒤 상태 취득 순서를 유지합니다. Task.Run token은 예약·lock 대기와 내부 함수가 확인하는 범위에 적용됩니다. 실제 vendor 호출의 취소 성질은 해당 드라이버 계약을 따르며 이번 문서에서는 실행하지 않았습니다. [worker 진입점](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L91-L98), [기존 poll 직렬화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L184-L208), [명령 후 await](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1483-L1508).

현재 caller는 token 인수 없이 호출하므로 기본 CancellationToken.None을 사용합니다. 메뉴를 벗어났다는 이유만으로 이 강제 poll이 취소되는 구조로 설명하면 안 됩니다. 주기 poll과 겹칠 때 기존 semaphore 대기·드라이버 반환·명령 상태의 수명을 함께 확인합니다.

### 타일 바탕·선택 테두리·마우스 테두리

전체 OnRender는 기존처럼 layout·보이는 타일·Hit 인덱스를 만듭니다. 화면 밖 타일의 실제 Draw는 생략하지만 슬롯 목록 전체 순회는 남습니다. 새 `_hitByKey`는 현재 그려진 점을 키로 찾습니다. 선택/focus만 바뀌면 selection overlay, hover/드래그 사각형만 바뀌면 pointer overlay를 다시 열어 그립니다. Pan·Zoom·점/형상/색/검사대상·blink 변경은 여전히 전체 InvalidateVisual 분기로 들어갈 수 있습니다. [Configure 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionMapControl.cs#L231-L347), [viewport와 타일 순회](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionMapControl.cs#L817-L901), [별도 overlay](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionMapControl.cs#L1013-L1072), [Hit 인덱스](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionMapControl.cs#L1357-L1380).

mutable DrawingGroup overlay를 retained drawing에 얹으므로 해당 Control의 UI 스레드에서 변경하는 전제를 확인해야 합니다. 선택 수가 아주 많으면 선택 overlay도 그 수만큼 그립니다. 가시성 전환·DPI·스크롤·rotation polygon·대형 선택에서 CPU/렌더 시간과 Hit 결과를 계측해야 하며 ‘버벅임 완전 해결’로 보고하지 않습니다.

```mermaid
flowchart LR
 A[점과 형상 또는 화면 위치 변경] --> B[전체 OnRender]
 B --> C[타일 바탕과 Hit 인덱스]
 C --> D[retained 그림]
 E[선택 또는 focus만 변경] --> F[선택 overlay 갱신]
 G[hover 또는 드래그 사각형] --> H[포인터 overlay 갱신]
 F --> D
 H --> D
 I[측정과 파일 저장] --> J[별도 provider와 Controller 및 writer]
```

> 기준: `A3Drilling/master` · `f5126ea4caf51660a4c20e40aceaacddb32e705d`. 본 장은 해당 Commit의 소스를 정적으로 읽어 설명합니다. 정식 설비 빌드·장비 연결·가공을 실행한 결과가 아닙니다.

현장에서는 “버튼을 눌렀는데 멈췄다”만으로 원인을 알기 어렵습니다. **UI 스레드, Station 주기 스레드, 비동기 통신, 캐시된 상태, 파일 저장** 중 어디가 기다리는지 나눠야 합니다.

![공유 스냅샷·알람 진단·운전 허용의 경계](diagrams/06-thread.svg)

```mermaid
flowchart TD
 A[UI Dispatcher·버튼] --> B[Manager 요청]
 B --> C[Station CtrlThread]
 B --> D[장치 비동기 명령]
 E[공유 상태 취득 서비스] --> F[메모리 Snapshot]
 F --> A
 F --> G[Alarm 평가]
 C --> H[시퀀스·통신·제품 로그]
 D --> H
 A --> H
```

## 1. CtrlThread는 Task.Run 한 번과 다르다

`CtrlThread`는 자체 Thread, pause/stop event, stopRequested, state, LastThreadError를 갖는 반복 실행 기반 클래스입니다. `ThreadProcess`는 stop까지 Run을 반복하고 delay 동안 stop event를 기다립니다. Run에서 예외가 나면 LastThreadError를 저장하고 OnThreadError를 호출합니다. 소스상 이 catch 자체가 즉시 while을 종료하지는 않습니다. [스레드 기본 필드](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Threading/CtrlThread.cs#L4-L15), [반복 실행과 예외 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Threading/CtrlThread.cs#L232-L281).

| 상태 | 뜻 | 주의 |
|---|---|---|
| Stopped | 실행 스레드 정지 | 장치의 Motion 정지와 별개 |
| Running | 반복 Run 동작 | 내부 시퀀스가 Ready일 수도 있음 |
| Paused | 반복 스레드 일시정지 | 이미 보낸 하드웨어 명령을 자동 취소하는 뜻 아님 |
| Stopping | stop 요청 중 | 현재 SDK 호출이 끝나지 않으면 기다릴 수 있음 |
| Error | stop timeout 등 오류 상태 | LastThreadError와 상위 Station 상태를 같이 봄 |

근거: [CtrlThread 상태 enum](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Threading/CtrlThread.cs#L286-L293).

`Stop`은 stopRequested와 event를 설정하고 외부 스레드에서 호출했다면 최대 3초 Join합니다. 멈추지 못하면 TimeoutException과 Error 상태를 남깁니다. 현재 스레드 자신이 Stop을 호출한 경우 Join하지 않습니다. 따라서 “Stop 버튼은 즉시 모든 장비 작업을 취소한다”는 설명은 이 구현만으로 성립하지 않습니다. [Stop의 Join과 timeout](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Threading/CtrlThread.cs#L128-L186).

## 2. Station의 취소와 Thread의 정지는 다른 층이다

Station Start는 요청 token에 linked CancellationTokenSource를 만들고 sequence를 PowerCheck로 바꾼 다음 CtrlThread를 시작합니다. RunSequenceStep은 해당 token을 전달하며 OperationCanceledException은 Station Stop 전이로 이어집니다. [sequence CTS 생성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L291-L315), [취소와 단계 token](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L367-L399).

취소를 지원하는 함수라도 이미 시작한 외부 SDK의 동기 호출을 즉시 중단할 수 있는지는 그 래퍼의 구현을 확인해야 합니다. 이 문장은 일반적 한계를 지적하는 검토 지침이며 이 소스의 특정 SDK가 반드시 중단 불가능하다고 단정하는 것은 아닙니다.

## 3. 잠금은 무엇을 보호하는가

| 소유자 | 동기화 장치 | 보호하는 데이터/작업 | 변경 시 위험 |
|---|---|---|---|
| CRecipeManager | Recipe operation SemaphoreSlim, cache lock, history gate | 파일 기반 작업·캐시·이력 순서 | 파일 저장 뒤 오래된 캐시를 다시 덮음 |
| CSettingManager | save lock, cache lock | section 저장과 캐시 publish | 저장 실패인데 UI만 새 값 |
| CProductManager | update gate | 한 Product의 전이·영속화 | 두 갱신이 이전 상태에서 출발하여 결과 유실 |
| CStationProcess | sequence lock | 시작/준비/수동 MOF와 sequence 상태 | 같은 모델의 이중 실행 |
| Automation1Comm | comm lock → status lock | Controller 수명·명령과 상태 조회 | 반대 순서 잠금으로 deadlock |
| Monitor polling | context/snapshot lock, motor poll gate | 선택 화면과 결과 사본 | 화면 전환과 이전 응답 혼합 |

근거: [Recipe gate](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CRecipeManager.cs#L11-L32), [Setting cache/save lock](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CSettingManager.cs#L25-L59), [Product gate](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Product/CProductManager.cs#L25-L45), [Station prepare lock](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L221-L225), [Automation1 lock 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L16-L25), [Monitor 동기화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L17-L31).

설명용 주석을 추가할 때는 “스레드 안전”이라는 한 줄보다 **어떤 필드/시점/잠금 순서/잠금 밖 I/O**를 보호하는지 구체적으로 써야 합니다. lock이 있다는 사실만으로 객체 전체가 thread safe라고 표현하지 않습니다.

## 4. 상태 취득과 화면 표시를 분리하는 구조

`CManager.StartBackgroundMonitoring`은 Motor 상태 스냅샷과 알람 감시를 시작합니다. Laser/BET는 Interface의 OpticSnapshots를 직접 공유하며 알람 평가에 `ReadAlarmDeviceSnapshot`을 공급합니다. 해당 함수는 “memory-only” 의도로 공유 Snapshot을 읽고 SnapshotError를 모읍니다. 느린 장치 SDK 호출이 알람 워커를 직접 붙잡지 않도록 분리한 구조입니다. [공유 취득과 알람 감시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L265-L272), [메모리 Snapshot을 이용한 알람 입력](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L284-L308).

이 구조에서 표시한 값은 **현재 메모리에서 마지막으로 확인한 결과**일 수 있습니다. 값이 정상 범위여도 오래된 결과라면 안전 판단에 그대로 쓰면 안 되므로, 새 검증에서는 성공시각/오류/갱신 여부를 함께 확인합니다. 소스의 SnapshotError와 실제 서비스의 stale 규칙을 같이 읽어야 합니다.

`CMonitorStatusPollingService`는 LoopInterval 250 ms, ActiveInterval 0.5초, CommunicationInterval 1초 등의 주기를 정의하고 활성 화면 context에 따라 대상을 달리 선택합니다. `UpdateContext`는 선택 Tab/장치 번호/MELSEC group을 새 context로 저장하고 `GetSnapshot`은 lock 아래 결과를 반환합니다. [Monitor 주기·context·snapshot](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L9-L89).

주의할 실제 코드가 있습니다. PowerMeter의 두 Poll 호출은 확인한 범위에서 주석 처리되어 있습니다. 따라서 상수명이 `ActivePowerMeterMeasureInterval`이라고 모든 화면에서 PowerMeter를 그 주기로 실제 측정한다고 설명하면 틀립니다. [Tab별 실제 polling 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L126-L151).

## 5. UI 변경 통지는 자동으로 모든 스레드를 보정해 주지 않는다

`CBindingBase`의 SetProperty는 값이 같으면 알리지 않고, SetSequenceProperty는 ReferenceEquals/SequenceEqual로 같은 목록 갱신을 피합니다. OnPropertyChanged는 속성명별 이벤트를 호출하는 switch입니다. 이 함수 자체가 Dispatcher로 이동하는 것은 아닙니다. [동일값 억제와 Property 이벤트](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/CBindingBase.cs#L795-L921).

새 비동기 작업이 UI 속성이나 ObservableCollection을 바꾸는 경우 해당 경로의 Dispatcher 사용 여부를 확인해야 합니다. 한곳의 Dispatcher를 발견했다고 모든 await 이후 UI 접근이 안전하다고 판단하지 않습니다. RootView는 알람 갱신에 전용 Dispatcher를 보유하고 큐잉하는 경로가 있으므로, 유사 작업도 같은 패턴을 검토할 수 있습니다. (이 장은 전 UI 스레드 접근의 무결성을 검증한 보고서가 아닙니다.)

## 6. 로그는 사용자의 클릭·의도·실제 결과를 따로 연결해야 한다

`CUiLogService.Configure`는 WPF ButtonBase.ClickEvent의 class handler를 등록합니다. OnButtonClicked는 화면·Control·CommandParameter·Detail을 얻어 WriteClick에 넘깁니다. **클릭 로그가 있다는 것과 명령이 허용·실행·완료됐다는 것은 다릅니다.** 실제 명령/시퀀스/통신 결과 로그와 시간·식별자를 연결해야 합니다. [UI 클릭 로그 등록과 기록](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CUiLogService.cs#L17-L69).

키 입력 dialog와 password dialog의 일부 글자 버튼은 ShouldSkipButton에서 제외합니다. 따라서 모든 키 입력이 그대로 텍스트 로그에 남는다고 설명해서는 안 됩니다. 진단용 로그를 확장할 때도 비밀번호·키·민감한 원문을 추가하지 않습니다. [입력 버튼 로그 제외](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CUiLogService.cs#L72-L92).

| 진단 질문 | 우선 확인할 근거 |
|---|---|
| 사용자가 뭘 눌렀는가 | UI click의 화면·Control·parameter·시각 |
| 명령이 수락됐는가 | Station 전이/Interlock 판단/명령 accept |
| 어떤 파일·조건이었는가 | RecipeId/Product snapshot/Script manifest·RunId |
| 외부 장비가 뭘 응답했는가 | Interface command/response·MELSEC write/read 상태 |
| 실제 완료됐는가 | Task completion·Review 저장·Product 결과 |
| 완료 뒤 로그만 실패했는가 | commit 이후 History/Log error와 Active 파일 |

공통 로그의 의미는 각 호출부와 연결해 읽습니다. 예를 들어 Product는 Active 저장 이후 로그 실패가 상태 전이를 실패로 바꾸지 않도록 처리합니다. 클릭 로그가 없거나 이력이 실패했다고 실제 실행도 없었다고 단정하지 않습니다. [Product의 상태와 이력 분리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Product/CProductManager.cs#L790-L820).

## 7. 현장 디버깅을 위한 검증 계획

1. **연속 클릭/교차 요청**: Start 두 번, Prepare 중 다른 Recipe 선택, Stop/Reset 동시 요청을 격리 테스트합니다. 실제 명령 수와 최종 상태를 기록합니다.
2. **응답 지연**: 가짜 SDK/파일 어댑터를 지연시켜 UI 응답성·snapshot 오류·Stop timeout을 각각 확인합니다.
3. **취소 시점 분리**: 파일 쓰기 전/후, upload 전/후, queue feeding 중의 취소를 나눠 부분 완료와 중복 재시도를 확인합니다.
4. **메모리/파일 불일치**: 저장 성공 후 이력 실패를 주입하고 새로고침/재시작이 올바른 현재값을 보여주는지 확인합니다.
5. **실행 식별자 연결**: 같은 Recipe를 연속 실행해도 Product/Glass/Script directory/RunId가 섞이지 않는지 확인합니다.
6. **원인 분석용 수집**: 알람 앞뒤의 UI/Station/Interface/Product/Script 상태를 같은 시간축으로 묶되 로그 반출 범위는 고객의 승인 조건을 따릅니다.

## 8. 11.13.0의 분석 작업과 미리보기는 다른 성능 경계를 갖습니다

Alarm 원인 분석의 파일 읽기·분류는 `Task.Run`에서 실행하고, 창을 닫으면 load CTS를 취소합니다. `IsBusy`일 때 중복 로드는 반환합니다. 반면 Monitor의 `BuildCoordinateViewerScreen`은 `BuildCoordinateViewerData`를 await하고 그 함수 안에서 좌표 계획·선택 Cell의 전체 Shot 계산행·그림을 만듭니다. 이 경로에 독립적인 `Task.Run`이 있다고 설명할 근거는 없습니다. 호출자의 실제 SynchronizationContext와 입력 크기를 확인해야 합니다. [Alarm 로드·취소](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CAlarmCauseAnalysis.cs#L209-L271), [Monitor 화면 조립](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L2889-L2900), [선택 Cell 전체 Shot 계산](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3493-L3550).

```mermaid
flowchart TD
 A[Alarm 창 Load·IsBusy] --> B[Task.Run: 로그 읽기·규칙 분류]
 B --> C[UI 결과·최대 1200행씩 표시]
 A --> X[창 닫기: CTS 취소]
 M[Monitor 새로고침·Shot/Offset 선택] --> P[좌표 계획·Cell 전체 행 계산]
 P --> D[StreamGeometry·DrawingImage Freeze]
 D --> U[그림과 목록 표시]
```

Shot 지도는 Shot마다 WPF 버튼을 생성하는 대신 상태별 `StreamGeometry`에 사각형을 모아 그립니다. 그림·Geometry를 Freeze하고, 촘촘한 격자는 그리드 간격을 넓혀 그립니다. 이것은 표시 객체 수를 줄이려는 구조상 변화이며 FPS·메모리 개선 수치를 측정한 결과가 아닙니다. 여전히 전체 Shot 목록을 순회하고 좌표표를 만들기 때문에 무제한 데이터 크기를 보장하지 않습니다. [Geometry 묶음과 Freeze](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CCoordinateShotMapPreviewDrawing.cs#L41-L136), [격자 간격 조정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CCoordinateShotMapPreviewDrawing.cs#L172-L188).

Alarm의 1200행 제한은 **파일 읽기 이후 표시 선택**에 적용됩니다. 파일은 앞에서부터 읽고 메모리 목록에 모으며, 최대 8개의 이전 비교 구간을 추가 탐색할 수 있습니다. 큰 로그·넓은 시간창·여러 분석창을 동시에 열 때 총 I/O·메모리는 따로 계측해야 합니다. 날짜별 로그가 시간순이라는 가정도 중요합니다. 파서는 범위 끝보다 늦은 첫 시각을 만나면 그 파일을 더 읽지 않습니다. [표시행 제한](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CAlarmCauseAnalysis.cs#L485-L518), [비교구간 탐색](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CAlarmCauseAnalysis.cs#L545-L568), [파일 순차 읽기와 break](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CAlarmCauseAnalysis.cs#L852-L887).

보호윈도우의 `_gate`는 Update와 완료 감시를 직렬화하며, readback·파일 저장까지 gate 안에서 기다립니다. 느린 저장/통신은 다음 완료 점검을 늦출 수 있습니다. 재시도 소진 callback은 로그 쓰기 다음 SetAlarm 순서이고 상위가 예외를 잡으므로, **로그 sink가 throw하면 알람 요청까지 건너뛸 수 있는지** 장애 주입으로 확인해야 합니다. 이는 조건부 위험이며 이번 분석에서 로그 장애를 실제 재현한 것은 아닙니다. [완료 처리 gate](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L4680-L4709), [로그 다음 알람 호출](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L144-L149), [callback 예외 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L4855-L4865).

검증은 합성 로그의 10³/10⁵/10⁶행·전후 0/60/3600초, 창 닫기 중 취소, 2개 분석창, 시간 역전·손상 행·동시 append로 나눕니다. Monitor는 작은/큰 Cell, 세로·가로 지도, 빠른 Shot/Offset 전환에서 UI 지연·최대 메모리·이전 선택 잔류를 측정합니다. 아직 측정 결과는 없습니다.

## 9. Ver11.17.0의 단일 Shot 지도와 속성 알림 경계

새 `CReviewShotMapControl`은 여러 WPF Button 대신 FrameworkElement 하나의 OnRender에서 Shot 사각형을 그립니다. Rows 교체 때 기존 행 이벤트를 떼고 새 행 이벤트를 붙이며, Loaded/Unloaded에서 400ms blink timer와 구독을 시작/중지합니다. 행 변화가 UI 스레드 밖에서 오면 Dispatcher.Render로 그림 무효화를 예약합니다. **Freeze된 그림을 한 번 보여 주는 Monitor DrawingImage와, 상태 변화를 직접 다시 그리는 이 Control은 다른 방식**입니다. [Control·Rows·수명](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CReviewShotMapControl.cs#L13-L111), [Rows 구독 교체·Dispatcher·timer](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CReviewShotMapControl.cs#L179-L241).

```mermaid
flowchart TD
 R[Rows 교체] --> U[이전 행 이벤트 해제·새 행 구독]
 U --> P[Background/Border/Detail Changed]
 P --> D[Dispatcher에서 InvalidateVisual]
 T[Loaded:400ms timer] --> B[현재점 blink·전체 OnRender]
 D --> O[하나의 FrameworkElement에 Shot 그리기]
 B --> O
 X[Unloaded] --> E[timer 정지·행 구독 해제]
 C[Setting Value 변경] --> N[ColorBrush 알림 요청]
 N -. 전용 이벤트/case 누락 후보 .-> W[색상 swatch 갱신 검증]
```

클릭은 가공 mm가 아닌 WPF 화면좌표 19(점 크기18+양쪽 여백0.5)의 행·열 격자로 역산하고 명령의 CanExecute를 확인합니다. 이 방식은 개별 Button 수를 줄이지만 OnRender는 전체 Shot을 순회하고 blink 검사도 전체 Rows에서 현재점을 찾습니다. 가상화·일정 FPS·무제한 점수 지원을 의미하지 않습니다. Row 재할당·메뉴 재진입·빠른 상태변화에서 구독 중복·해제·CPU·메모리를 별도 측정해야 합니다. [전체 그리기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CReviewShotMapControl.cs#L114-L132), [명령과 클릭](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CReviewShotMapControl.cs#L156-L177), [좌표 역산·Pen 캐시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CReviewShotMapControl.cs#L324-L356).

**11.17부터 유지된 정적 확인 후보**: Setting 행 Value setter는 `OnPropertyChanged(nameof(ColorBrush))`를 호출하지만, `CBindingBase` 전체 이벤트 선언·switch에는 `ColorBrushChanged`와 `case "ColorBrush"`가 없습니다. 이 구조는 일반 INotifyPropertyChanged 자동 통지가 아니므로 텍스트 Value만 바뀌고 옆 swatch가 즉시 바뀌지 않는지 확인해야 합니다. 같은 파일의 기존 `LevelBrushChanged`는 다른 속성이므로 이를 대신하지 않습니다. 저장 자체 실패로 단정하지 않으며 WPF UI 재현은 미수행입니다. [Value setter](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuSetting.cs#L1204-L1223), [swatch 계산 속성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuSetting.cs#L1250-L1274), [알림 진입 구조](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/CBindingBase.cs#L795-L823), [swatch 바인딩](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CSettingView.xaml#L564-L578).

## 10. Level 설정의 오류 경로도 화면마다 다릅니다

Live Review는 Level 설정 파싱이 InvalidDataException이면 기본 Level로 fallback합니다. 반면 Review Data의 BuildDisplayModel은 같은 오류를 상위 로드 실패로 전달합니다. Live에는 기본 색이 보이는데 저장 결과의 DATA LOAD는 실패하는 상태가 가능한지 검증해야 합니다. [Live fallback](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L4753-L4773), [결과 표시 모델의 직접 파싱](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L241-L253), [로드 실패 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L223-L237).

색상 picker 생성자는 현재 Value를 즉시 NormalizeColor합니다. 외부 파일 수정 등으로 이미 잘못된 색이 로드됐다면 picker를 열기 전에 예외가 날 수 있으므로 잘못된 설정을 UI에서 복구할 수 있는지도 확인합니다. picker의 APPLY는 편집값이고 CANCEL은 저장이 아니며, Setting 저장 검증과 혼동하지 않습니다. [picker 생성·정규화](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CColorPickerDialog.xaml.cs#L11-L24), [Setting의 picker 진입](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CSettingView.xaml.cs#L49-L69).

검증은 정상·누락·손상 Level, 잘못된 기존 색, picker APPLY 뒤 swatch·SAVE·재시작, 10³/10⁵ Shot의 blink·행 교체·Unload/Reload·빠른 탭 전환으로 나눕니다. 이 장은 문서·정적 흐름 검증이며 설비 빌드·UI 실기·성능 시험을 수행했다는 뜻이 아닙니다.

다음 읽기: [07. 변경 영향과 Offline Studio](07-change-impact-and-offline-reference.md), [08. 알람 원인 분석](08-alarm-cause-analysis.md).

## 11. Ver11.19.0 메뉴 Build 취소는 게시 경계까지 확인합니다

RootView는 메뉴 전환 때 CTS를 교체하고 이전 Build를 취소합니다. RefreshCurrentScreen의 단일 실행/대기 플래그 루프 안에서 Render에 양보→Build(token)→취소 재확인→현재 메뉴 확인→캐시/화면 게시를 수행합니다. 메뉴 전환 취소는 새 Build 요청을 같은 루프에서 우선 처리하는 방향입니다. 이것이 모든 내부 계산을 background thread로 옮기거나 CPU 계산을 즉시 중단한다는 뜻은 아닙니다. token을 확인하지 않는 동기 계산과 Build 안에서 이미 바뀐 공유 메뉴 필드는 별도 검토해야 합니다. [Build·취소·게시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L599-L708)

```mermaid
flowchart LR
 M[메뉴 선택] --> C[이전 CTS 취소]
 C --> V[캐시 또는 Loading 먼저 표시]
 V --> B[Render 양보·Build token 전달]
 B --> K[취소·선택 메뉴 재확인]
 K --> P[캐시·CurrentScreen 게시]
 K -->|전환 취소| M
```

캐시에는 CScreenViewModel이 참조하는 기존 메뉴 객체도 포함됩니다. 화면 재생성/재바인딩 시 보일 수 있는 값과 속성 Changed 이벤트로 즉시 갱신되는 값을 구분해야 합니다. 새 Recipe의 AkMarginXText/YText setter 통지는 요청되지만 CBindingBase의 대응 이벤트·switch case는 확인되지 않았습니다. 기존 ColorBrush swatch 잔건과 같은 **즉시 갱신 누락의 정적 후보**이며, UI가 반드시 오래된 값을 보인다고 재현한 것은 아닙니다. [새 표시 속성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L340-L344), [통지 요청](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L1469-L1478), [표시 바인딩](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CRecipeView.xaml#L753-L780), [명시 이벤트 통지 구조](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/CBindingBase.cs#L795-L831)

## 12. INIT·PM·공통 Setting은 같은 Lock의 보호 대상이 아닙니다

INIT gate는 시퀀스 정리를, ManualMotionSession gate는 수동 시작/정지를, Setting save lock은 파일 저장과 캐시 게시를 보호합니다. 이 세 가지를 얻었다고 Recipe·Setting·보정파일이 하나의 트랜잭션으로 고정되는 것은 아닙니다. Distortion이 동결한 Margin을 저장 직전에 Setting과 대조하는 검사는 찾지 못했으며, Recipe 동시변경 검사가 공통 Setting 변경까지 감지하지는 않습니다. [INIT gate](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L3953-L3999), [Manual gate](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationManager.cs#L1733-L1778), [Setting save lock](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CSettingManager.cs#L121-L157), [Recipe 비교 경계](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CRecipeManager.cs#L94-L109)

새 AUTO_INIT 로그는 시작/완료/실패와 각 통신 결과를 연결하는 단서입니다. PM은 Start/Complete 저장 성공 뒤 상태를 바꿉니다. 이번 tracked 구현에서 UTF-8 JSON 임시 파일→교체와 인스턴스 캐시를 확인했지만, 미완료 세션의 앱 재시작 복구는 별도이며 구현되지 않았습니다. 클릭 로그만으로 INIT 성공·PM 잠금 복원·장치 정지를 판정하지 않습니다. Alarm 상태/이력 큐 분리는 이번에 주석이 보강됐을 뿐 새 I/O 구조로 도입된 것은 아닙니다. [Alarm 상태·이력 분리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Alarm/CAlarmManager.cs#L261-L294), [상태 lock 안에서 queue만 등록](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Alarm/CAlarmManager.cs#L349-L366)

후속 검증은 느린 Build 중 메뉴 연속전환·종료·예외, 캐시 화면의 표시시각, 같은 객체 재사용 후 Margin/swatch 갱신, INIT 중 다른 명령, PM 진입과 대기 JOG 경쟁, Setting 저장과 보정 저장 경쟁입니다. 모든 UI 성능·경쟁 시나리오는 실행 미검증으로 남깁니다.

## 11. 로그 서비스 구현을 확인한 뒤의 동시성 경계

> 2026-11-21 갱신: `28764c9` → `334b359`의 유일한 소스 변경은 `CLogManager.cs` 1,562행 추가입니다. 이전의 “로그 서비스 선언·PM 저장 형식 미확인”은 아래 새 근거로 대체합니다. Recipe·좌표·ReviewResult·Offset 계산과 저장 코드는 이 범위에서 바뀌지 않았습니다.

Station·Recipe·Setting·Product·UI 텍스트는 경로별 static lock을 잡고 호출 스레드에서 UTF-16 append합니다. Interface는 **파일별 16,384항목/텍스트 16MiB 한도 큐**, Sequence는 **Manager 인스턴스별 16,384항목 큐**로 파일 쓰기를 미룹니다. Sequence는 항목 수만 제한하므로 두 큐의 총 메모리 보장을 같은 것으로 설명하지 않습니다. 개별 파일 잠금은 동시 프로세스 잠금이 아니고, PM lock/캐시도 인스턴스별입니다. [CLogManager.cs:29–51](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Log/CLogManager.cs#L29-L51) [CLogManager.cs:412–537](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Log/CLogManager.cs#L412-L537) [CLogManager.cs:801–941](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Log/CLogManager.cs#L801-L941)

Flush는 barrier 이전 작업을 기다리고 sticky 오류가 있으면 예외를 냅니다. 취소는 기다림을 중단할 수 있지만 이미 실행 중인 worker의 append를 취소·원복하지 않습니다. Manager 종료는 Interface/Sequence에 각각 최대 5초를 기다린 뒤 실패를 ProgramOpen에 기록하려고 합니다. 정전 내구성 보장이나 Motion Stop을 뜻하지 않습니다. [CManager.cs:226–262](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L226-L262)

PM JSON·보기 범위·BOM 판별·Review Glass 상관키·실패 전파의 모든 멤버 계약과 검증 계획은 [09장](09_Log_PM_큐와_이력추적.md)에 있습니다.

2026-11-21 별도 순수 로그 회귀는 정상 27/27 및 결함 조건 5/5 재현으로 나눕니다. 빈 old 값/Recipe batch 빈 메타/기본 overload 줄바꿈의 실제 차이는 [09장](09_Log_PM_큐와_이력추적.md)에 정리했습니다. 이는 로그 저장/파싱 결함 재현이며 정식 프로그램 정상 합격이나 실기 검증을 뜻하지 않습니다.

## 13. 2026-12-02: 현행 Sample UI와 기존 Controller 실행 API의 동시성 경계

현행 SampleView는 Controller Snapshot을 읽고 CMenuReview provider에 검사·결과 편집·보정을 위임합니다. 반면 아래 직접 실행 guard/진행·보관 설명은 기존 Controller.ExecuteAsync/Backend 경로입니다. 현행 버튼이 같은 경로를 모두 호출하는 것으로 확대하지 않습니다.

Controller는 Dispatcher에서 엔진을 변경하고 `SemaphoreSlim`으로 명령 한 건만 받습니다. 사용자 확인창을 연 뒤에도 ExpectedVersion·선택 Cell 범위·현재 Controller가 같은지 다시 확인합니다. STOP은 명령 gate를 기다리지 않고 취소를 요청하되, 실제 cleanup이 끝날 때까지 장비 동작/저장 보호를 유지합니다. 단순 설명창이 열려 있다는 이유로 장비 정지 완료를 기다리는 상태와 같아지는 것은 아닙니다. [명령·버전·cleanup 소유권](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L466-L517), [확인 전후 선택 범위·세대 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionView.xaml.cs#L969-L1033)

| 경계 | 현재 처리 | 잘못 확대하면 안 되는 해석 |
|---|---|---|
| 장치 응답 | `OnUi`에서 응답을 기록한 뒤 측정 완료·마지막 응답 위치 게시 | 마지막 응답 점이 아직 이동 중인 현재 타깃이라는 뜻은 아님 |
| 측정 중 표시 | 활성 타깃은 응답 전 별도로 게시, 0.5초 blink | 화면 타이머가 실제 장치 타이밍을 제어하지 않음 |
| 대량 응답 | 모든 응답은 기록, 표시 Publish만 기본 80ms로 묶음 | 응답 수신/토큰 검사/파일 저장을 80ms마다 생략하는 뜻은 아님 |
| 파일 I/O | Recipe/최신 Offset 로드·계획 계산·JSON 직렬화/원자 쓰기는 worker에서 처리 | 모든 helper와 대용량 원본 캡처가 무조건 UI 밖이라는 보장은 아님 |
| 화면 데이터 | 불변 사본, 후보/point projection 캐시·동일 목록 재사용 | 캐시 자체가 최신 기판·Recipe의 증거가 되지 않음 |

[응답·진행·현재 타깃 게시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1138-L1210), [자동 보관과 표시 빈도](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1809-L1863), [투영 캐시와 목록 identity](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1903-L1980), [500ms 표시 타이머와 숨김 시 해제](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionMapControl.cs#L193-L223)

### 자동 갱신과 빠른 현위치 측정을 함께 유지하는 방법

FileSystemWatcher는 기본 650ms로 이벤트를 묶은 뒤 invalidation만 전달합니다. callback에서 CSV를 읽거나 장비를 움직이지 않습니다. `NotifyFilesChanged`는 변경 세대만 올립니다. 실제 결과 목록·전체 계획 갱신은 탭 재진입/명시 새로고침에 남겨 두어, 매번 현위치 측정 끝에 “최근 결과 확인” 전체 검색이 붙지 않게 합니다. [파일 감시·debounce](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L18-L61), [변경 표식](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L251-L263), [동작 후 전체 reload를 붙이지 않는 경계](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L695-L706)

다른 Review의 완료는 별도의 `NotifyExternalReviewChangedAsync`를 호출합니다. 엔진이 idle이면 새 최종 파일과 결과를 읽지만, 미완료 측정/미적용 후보/명시적으로 연 파일이 있으면 현재 작업을 지키고 갱신을 대기시킵니다. 따라서 **파일이 바뀌는 매 순간 모든 화면의 작업 결과가 강제로 대체되는 구조가 아닙니다.** [기존 Review 완료 알림](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L546-L566), [자동 동기화·초안 보존](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L389-L450)

저장 직후 최종 CSV readback은 결과 카탈로그 전체 갱신과 별개입니다. 저장 후 재조회는 컨트롤러가 종료되면 취소될 수 있습니다. 재조회 실패만으로 보정을 다시 적용하지 않습니다. [Apply/Undo/Redo의 commit·확인 경계](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1409-L1476)

기존 Controller의 현위치 측정 API는 전체 목록 갱신을 생략해도 `EnsureCurrentAsync`의 모델·회차·좌표 Setting·장치 모드·Offset Revision 검사는 남습니다. 실제 정지/도착 feedback과 Vision/결과 파일 저장도 필요하므로, 그 부분의 지연까지 표시 최적화로 없애지는 않습니다. 원시 측정 속도는 설비 환경에서 별도 계측해야 합니다. [현재 기준 검사·worker I/O](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L620-L650), [정지 feedback·현위치 측정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L898-L927)

기존 `RefreshScopeCases`는 FakeBackend로 load/read/refresh 발생 횟수를 확인하는 합성 테스트입니다. 본 장 갱신에서는 테스트 소스의 assertions를 읽었고 재실행하지 않았습니다. 실제 WPF/장비/큰 모델 응답시간 통과로 표현하지 않습니다. [갱신 범위 회귀의 실제 검사 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/RefreshScopeCases.cs#L15-L120)
