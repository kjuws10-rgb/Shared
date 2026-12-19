# 01. 프로그램은 어떻게 시작되고 누가 무엇을 소유하는가

## 문서 12.19.0 · Ver 12.18.0

장치가 등록되고 연결된 뒤에도 첫 유효 표본이 올 때까지는 레이저 상태가 확정되지 않습니다. [화면의 첫 표본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L55-L89)

[장치 송신과 실제 응답](12-18-devices.md) · [Monitor와 검사 화면 갱신](12-18-monitor.md)

## 이전 문서 12.18.0 · Ver 12.17.0

Root는 수동 모드·PM 잠금·현재 동작 상태를 검사할 함수를 Manual에 전달합니다. AUX 작업 중에는 AUTO 전환이나 공정 시작을 막습니다. 종료할 때는 Monitor의 갱신 요청도 끕니다. [조립](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L2818-L2822) · [전환 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L893-L906) · [종료](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L290-L303)

[수동 보조축 0 확인](12-17-aux-zero.md) · [MELSEC 현재값과 재조회](12-17-monitor.md)

## 이전 문서 12.17.0 · Ver 12.16.0

시작 창의 장치 진행률은 초기화 작업을 예약한 시점을 포함합니다. 주 화면의 Recipe·Shot 준비 완료와 각 장치의 실제 응답을 분리해서 확인합니다.

[시작과 파워 보정](12-16-runtime.md) · [가공과 Head 배정](12-16-process.md) · [Review와 저장](../review/12-16-review.md)

> 최신 원본 기준: **2026-12-19 · master Ver12.18.0 · `f5126ea4caf51660a4c20e40aceaacddb32e705d`**. 아래 수동 소스 추적과 자동 구문 설명을 구분합니다.

## 12.11.1 변경 이력 · 예외 관찰과 연결 검사

DispatcherUnhandledException은 ProgramOpen에 쓰지만 Handled=true를 더 이상 설정하지 않습니다. 기본 미처리 예외 경로로 앱이 종료될 수 있습니다. 로그가 작업 rollback·장비 정지·재시작 안전을 보장하지 않습니다. 이전 “로그 후 계속 실행/흡수” 설명은 현재에서 철회합니다. [Dispatcher 예외 관찰](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L170-L188)

Manager는 최신 Option 캐시를 읽는 delegate를 기존/신규 Automation1 comm에 주입합니다. 실제 Connect/Start 뒤 축 목록과 설정을 대조하므로 물리 무동작/Home/안전 정지를 새로 인증하는 기능은 아닙니다. 헤더는 개별 장치 페이지 대신 모듈 전체 상태와 TCP peer를 따로 집계합니다. [검증 delegate 주입](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L100-L106) [Connect/Start 뒤 검증](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L621-L656) [05장](05-device-interfaces-and-drivers.md)

---


## 12/08 도입 이력: 코드와 외부 운영 환경을 먼저 구분

당시 문서 버전은 **12.08.0**, 원본은 master **2026.12.7.0 / c8fadf0b**였습니다. 아래 외부 환경 계약은 12.11.1 원본에서도 유지됩니다. 현재 Git에는 Config와 Data의 추적 파일이 없습니다. 프로그램이 필수 설정 양식을 스스로 재생성하는 구조로 바뀐 것은 아닙니다. **새 checkout만 받아 실행하는 경우**와 **승인된 외부 Config/Data를 갖춘 환경에서 실행하는 경우**를 분리해야 합니다. 현재 변경 사항은 맨 위 12.11.1 절을 우선합니다.

```mermaid
flowchart TD
 A[앱 시작] --> B[A3_LD_ENV_ROOT 확인]
 B -->|설정됨| C[절대 환경루트 아래 Config]
 B -->|없음| D[상위 solution 또는 작업폴더 Config]
 C --> E[JHMI_SETTING 존재 선검사]
 D --> F[Setting 양식 실제 읽기]
 E --> F
 F -->|필수 파일 없음| G[로그와 오류창 후 Shutdown]
 F -->|정상| H[Manager와 RootView 조립]
 H --> I[장치 초기화는 별도 Task]
 H --> J[UI 표시와 백그라운드 감시]
```

`A3_LD_ENV_ROOT`에는 Config 자체가 아닌 **Config의 부모 환경루트 절대경로**를 넣습니다. 설정했는데 상대경로이거나 그 아래 `Config/JHMI_SETTING.csv`가 없으면 즉시 예외입니다. 환경변수가 없으면 기존 solution 탐색→현재 작업폴더 fallback을 유지합니다. 파일 한 개의 존재 선검사는 다른 JHMI·Recipe·인터페이스·알람 정의까지 검증한 결과가 아닙니다. [루트 선택과 필수 Setting 존재 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L163-L195)

`CreateMainViewModel`은 Manager를 만들기 **전** Script 경로를 얻으려고 Option Setting을 읽습니다. `CSettingFile.Load`는 외부 양식의 헤더를 검사하며, 없는 파일은 `FileNotFoundException`입니다. 따라서 빈 checkout은 폴더 검사 화면까지 모두 진행한 뒤 조용히 기본값으로 운전하는 흐름이 아닙니다. OnStartup의 catch가 시작 실패 로그·메시지를 남기고 `Shutdown(-1)`을 호출합니다. 이는 소스로 확정한 분기이며 실제 WPF를 실행한 재현은 아닙니다. [조립 전 Setting 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L18-L43) · [Script 경로가 Setting에 의존](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L198-L212) · [필수 양식 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L145-L156) · [파일 없음과 빈 헤더 예외](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L280-L295) · [시작 실패 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L28-L94)

외부 환경이 준비되면 Manager 초기화는 기존처럼 `Task.Run`에서 진행되고 창 표시와 분리됩니다. 새 ALL CONNECT는 초기화 성공을 대신하지 않고 Setting에서 미연결 장치를 다시 연결하는 별도 작업입니다. 감시는 이제 Motor 전용 스냅샷과 Interface가 소유한 Laser/BET 스냅샷을 사용합니다. 같은 Laser/BET 값을 다시 일반 취득기로 감싸던 중복 계층이 없어졌습니다. [비동기 초기화와 감시 시작](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L44-L110) · [현재 감시 소유자](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L265-L308)

팝업을 닫으면 마지막 활성 창·Owner·MainWindow 중 보이고 활성화 가능한 대상을 찾아 Input 우선순위로 포커스를 돌립니다. 다른 활성 팝업을 우선하며 최소화·비활성 창은 제외합니다. 이는 창 포커스 보완이며 장비 동작 취소가 아닙니다. Dispatcher 미처리 예외는 로그에 쓰지만 현재 Handled=true를 설정하지 않습니다. **앱이 계속 반응한다는 사실은 실패한 명령의 복구·장비 정지·원자적 롤백을 보장하지 않습니다.** [포커스 복원과 전역 예외 정책](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L104-L188)

검증은 외부루트 미설정/상대경로/잘못된 루트/Setting만 있음/나머지 JHMI 누락/정상 배포를 나눠야 합니다. 환경루트별 쓰기 권한과 실제 선택된 Config·Log·Data 위치를 기록하고, 장치 연결은 별도 모의 장치로 확인합니다. 이번 문서 작업은 프로그램·장비를 실행하지 않았습니다.

## 2026-12-02 현재 추가 경로: 준비한 모델의 저장 보정부터 읽기

이번 버전은 Correction 아래 Manual Inspection을 별도 Controller/Backend/Workspace로 연결합니다. **프로그램 창이 보이는 시점, 가공 모델이 준비되는 시점, Manual 화면이 저장 보정을 읽는 시점**은 다릅니다. `InitializeProcessModel`은 먼저 `PrepareInitialProcess`를 기다린 다음 `EnsureLoaded`를 호출합니다. 설정의 임시 선택 Recipe로 먼저 읽지 않고 실제 준비된 모델의 마지막 Review Offset을 읽으려는 순서입니다. 이 동작은 측정하거나 새 보정을 적용하는 작업이 아닙니다. 저장값 읽기 실패는 상태 메시지에 남지만, 가공 준비 자체가 성공한 상태와 구분합니다. [현행 초기 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1680-L1717).

```mermaid
flowchart LR
 A[앱 구성·Manager 공유] --> B[초기 가공 모델 준비]
 B --> C[실제 선택 Recipe 확정]
 C --> D[Manual Inspection EnsureLoaded]
 D --> E[저장된 최종 Review F 읽기]
 E --> F[2D·우측 최종값 표시]
```

작업 허용 여부도 각 화면의 버튼만으로 정하지 않습니다. Root의 공통 전환 검사와 Manual/SAMPLE 전용 차단 사유가 MANUAL 모드, PM 잠금, 다른 작업의 Busy/정지 정리 상태 등을 함께 확인합니다. 이 UI 차단이 PLC/축 인터락을 대신하거나 실기계 안전을 인증하는 것은 아닙니다. [Stage 소유권의 전환 차단](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L881-L908), [메뉴 간 작업 차단 사유 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L2800-L2822).

관련 상세장은 [Manual Inspection UI와 최종값 공유](11-manual-inspection-ui-and-offset-flow.md)입니다. 아래의 기본 Manager 구성·파일 주입 설명은 그대로 적용하며, 이번 추가 경로와 함께 읽습니다.


> 기준: `A3Drilling/master` · `f5126ea4caf51660a4c20e40aceaacddb32e705d`. 본 장은 해당 Commit의 소스를 정적으로 읽어 설명합니다. 정식 설비 빌드·장비 연결·가공을 실행한 결과가 아닙니다.

처음 보는 개발자는 `CApp → CAppStartup → CManager → CRootView` 순서로 읽으면 됩니다. 화면과 파일 저장, 장비 통신을 한 클래스에서 모두 수행하는 구조가 아니라, 시작 지점에서 객체를 만들고 같은 Manager를 여러 메뉴에 전달합니다. 실제 객체 구성은 아래 근거로 확인할 수 있습니다.

![외부 운영 환경과 시작·연결의 분리](diagrams/01-startup.svg)

```mermaid
flowchart TD
 A[CApp.OnStartup] --> B[CAppStartup.CreateMainViewModel]
 B --> C[파일 어댑터와 CManager 생성]
 C --> D[설정·인터페이스·Product 구성 읽기]
 B --> E[Task.Run: manager.Initialize]
 B --> F[CRootView와 메뉴에 Manager 전달]
 F --> G[DataContext 연결·창 표시]
 B --> H[백그라운드 감시 시작]
 E --> I[Interface 연결 → Motion 초기화]
```

## 1. 시작 시점의 실제 호출 순서

| 단계 | 실제 진입점 | 입력·결과 | 확인할 문제 |
|---|---|---|---|
| 예외 처리 준비 | `CApp.OnStartup → RegisterExceptionHandlers` | Dispatcher/AppDomain/UnobservedTask 예외를 로그에 연결 | 로그 등록과 예외 복구는 다릅니다. 등록했다고 실행이 안전하게 계속된다는 뜻은 아닙니다. |
| 루트 창 읽기 | `LoadComponent(CRootView.xaml)` | WPF Window 인스턴스 | XAML 로드 실패와 ViewModel 생성 실패를 구분합니다. |
| 구성 객체 생성 | `CAppStartup.CreateMainViewModel` | 파일 어댑터, CManager, CRootView | 파일 경로·스키마 오류는 시작 실패 또는 시작 상태 메시지로 드러날 수 있습니다. |
| 화면 연결 | `window.DataContext = _rootView` | 화면이 RootView 속성·명령을 참조 | Manager를 UI에서 다시 만들면 캐시·상태 소유권이 갈라집니다. |
| 표시 | `window.Show()` | 화면 표시 | 표시 완료를 장비 연결 완료로 해석하면 안 됩니다. |

근거: [OnStartup의 창 생성·표시·실패 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L28-L94), [전역 예외 로그 등록](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L170-L188), [CreateMainViewModel 전체 조립부](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L16-L110).

`CreateMainViewModel`은 `manager.Initialize()`를 `Task.Run`으로 시작하고 기다리지 않은 채 RootView를 반환합니다. 따라서 **구성 로드 → 창 표시 → 장비 초기화 완료**가 하나의 동기 함수처럼 끝나는 것으로 가정하면 안 됩니다. 이는 소스에서 확인되는 비동기 경계입니다. 실제 장비 준비 완료 판단은 연결 상태와 시작 단계 결과, 인터락을 따로 확인해야 합니다. [비동기 Initialize와 BackgroundMonitoring 시작](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L44-L110).

## 2. CManager 생성자가 만드는 소유 관계

| 객체 | 생성 목적 | 주로 소비하는 곳 | 바꾸면 함께 읽을 곳 |
|---|---|---|---|
| `CSettingManager` | Setting 파일을 읽고 메모리 캐시·검증을 제공 | 메뉴, 좌표 준비, 인터페이스·인터락 | `CSettingFile`, Setting UI, `BuildRuntimeParameters` |
| `CInterfaceManager` | 등록된 장치별 통신·상태·장치 명령의 공통 입구 | Automation, Review, Station, Monitor | `CComm`, 장치별 Comm, JHMI Interface 정의 |
| `CAutomationManager` | Automation1 명령·Script 경로·상태 취득을 묶음 | Station, Manual, Monitor | Automation1 Comm, Script 생성기 |
| `CMotionManager` | 축 정의와 컨트롤러를 연결하고 축 명령을 처리 | Station 및 수동 이동 UI | Motor 정의·컨트롤러별 구현 |
| `CProductManager` | 현재 Glass/Product의 상태·결과·스냅샷 관리 | Station, Review, Monitor | `CProductFile`의 compact 저장 형식 |
| `CReviewManager` | 리뷰 결과/측정 영역의 서비스 객체 | Review·Correction 및 Stage 연동 | 리뷰 전용 상세 장과 파일 레퍼런스 |
| `CRecipeManager` | 레시피 읽기·저장·이력·동시성 관리 | Recipe UI, Station, Review | `CJhmiRecipeFile`, JHMI_RCP 정의 |
| `CStationManager` | Process Station을 UI/상위 요청에 노출 | RootView, 수동/자동 기능 | `CStationProcess` 및 partial 파일 |

이 표는 실제 `CManager` 생성 순서를 요약한 것입니다. 모든 Manager가 임의로 직접 연결되는 것이 아니라 앞서 만들어진 객체가 뒤 객체의 생성자에 전달됩니다. `ProductManager`와 `RecipeManager`는 다른 책임을 갖고 같은 데이터를 저장하는 대체재가 아닙니다. [Manager 생성·주입과 실패 이벤트 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L91-L141).

## 3. 파일 객체를 인터페이스처럼 주입하는 이유

`CAppStartup`은 `CJhmiRecipeFile`, `CSettingFile`, `CProductFile`, `CReviewResultFile`, `CReviewOffsetFile`, `CAutomation1ScriptFile` 등 구체 파일 객체를 만듭니다. Common 영역의 Manager가 파일 저장 방식을 직접 결정하기보다 주입받은 파일 객체에 작업을 요청하도록 구성되어 있습니다. 예를 들어 레시피 저장 흐름을 이해하려면 **UI의 Save 버튼 → CRecipeManager → CJhmiRecipeFile → CCsvParser**를 따라야 합니다. UI 파일만 읽고 실제 저장 형식을 확정하면 안 됩니다. [파일 어댑터 생성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L18-L42), [Recipe 파일 추상 계약](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CRecipeManager.cs#L408-L420).

이 분리는 수정 범위 판단에도 유용합니다. 화면 이름만 바꾸는 변경은 UI에 머물 수 있지만, 새 Parameter를 실제 저장하고 Script까지 사용하려면 정의 CSV와 File·Manager·계산기·UI의 연결을 함께 검토해야 합니다. 이 문장은 구조에서 도출한 변경 검토 방법이며, 자동으로 모든 의존성을 찾아주는 기능이 구현되어 있다는 뜻은 아닙니다.

## 4. ConfigRoot와 Script 경로가 정해지는 방식

`GetConfigRoot`는 먼저 A3_LD_ENV_ROOT의 절대 환경루트/필수 Setting 존재를 확인합니다. 환경변수가 없으면 실행 파일 위치에서 상위 폴더를 거슬러 `Drilling.sln`을 찾으면 그 폴더의 `Config`를 선택합니다. 찾지 못하면 현재 작업 디렉터리의 `Config`를 사용합니다. 실행 EXE 위치와 작업 디렉터리가 다르면 예상과 다른 Config를 읽을 수 있으므로, 경로 문제는 실제 선택된 `ConfigRoot`부터 확인해야 합니다. [ConfigRoot 탐색](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L163-L195).

`GetScriptDirectory`는 Option Setting의 `LocalScriptPath`를 Key 또는 Name으로 찾습니다. 값이 없으면 논리 경로 `Data/Script`를 사용하며, 상대 경로는 Config의 부모 프로젝트 경로를 기준으로 해석합니다. **로컬 Script 폴더와 Controller에 업로드되는 파일명은 별개**입니다. [Script 폴더 결정](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L198-L212), [로컬 경로와 Controller 파일명 전달](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Automation/CAutomationManager.cs#L315-L334).

## 5. 초기화·상태 취득·종료를 구분하기

| 동작 | 의미 | 소스 근거 |
|---|---|---|
| 생성자 | 객체·정의·캐시·Product를 준비 | `CManager` 생성부 |
| `Initialize` | Interface 연결 후 Motion Controller 초기화 | [Initialize 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L210-L224) |
| `StartBackgroundMonitoring` | 0선 대기·보호윈도우·스냅샷·알람 감시를 시작 | [백그라운드 감시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L265-L272) |
| `StopBackgroundMonitoring` | Stage 요청·감시·스냅샷 취득을 멈춤 | [감시 중지](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L274-L282) |
| `Destroy` | 감시 중지 외에 이력 flush·PowerMeasure dispose·Motion/Interface 종료·로그 정리를 수행 | [전체 종료 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L226-L263) |

앱 종료 시 보이는 경로는 `CApp.OnExit → CRootView.StopAutomationStatusAcquisition → CManager.StopBackgroundMonitoring`입니다. `Destroy`라는 별도 메서드가 존재한다는 이유만으로 이 경로가 `Destroy` 전체를 호출한다고 설명하면 틀립니다. 종료 시 장치 연결 해제까지 원하는 경우 호출 지점을 별도로 추적해야 합니다. [OnExit](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L97-L102), [RootView 종료 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L290-L303).

## 6. UI 개발 시 주의할 실제 형태

`CRootView`는 Menu 목록을 만들고 선택한 메뉴를 활성화하며 알람 이벤트를 구독하고 초기 ProcessModel 준비 Task를 시작합니다. Menu 클래스는 같은 Manager 인스턴스를 주입받습니다. [RootView 생성자 입력과 선택 Recipe](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L144-L192), [메뉴·이벤트·초기 모델 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L271-L277).

`CBindingBase`는 속성별 `...Changed` 이벤트와 `OnPropertyChanged`의 switch를 사용하는 구조입니다. 통상적인 MVVM 프레임워크의 `INotifyPropertyChanged` 구현이라고 단정해 새 Property만 추가하면 화면이 자동 갱신된다고 가정하면 안 됩니다. `SetProperty`와 `SetSequenceProperty`가 어떤 이벤트를 발생시키는지도 함께 맞춰야 합니다. [Property 변경 알림 구조](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/CBindingBase.cs#L795-L832).

## 7. 권장 검증 시나리오

아래는 실행 완료 결과가 아니라 앞으로 수행할 검증 절차입니다.

1. **경로 탐색**: 솔루션 폴더 안/밖에서 실행한 경우 선택된 ConfigRoot와 Script 경로가 설계한 위치인지 시작 로그로 확인합니다.
2. **초기화 지연**: 가짜 Interface 초기화가 지연되도록 한 격리 테스트에서 창이 먼저 열리는지, 준비 전 명령이 UI/인터락에서 차단되는지 확인합니다.
3. **잘못된 정의 파일**: 별도 복사본에서 필수 헤더를 제거하고 실패 단계와 사용자 메시지가 어느 위치에서 생성되는지 확인합니다.
4. **종료 중 지연 통신**: polling과 로그 flush가 진행 중일 때 종료하여 반환 시간·스레드 생존·연결 해제 여부를 기록합니다. 소스상 Stop 경로와 Destroy 경로를 각각 구분합니다.
5. **중복 객체 방지**: 새 메뉴를 추가할 때 기존 CManager를 받아 사용하고 별도 Manager를 몰래 생성하지 않는지 확인합니다.

## 8. Ver11.13.0에서 바뀐 조립과 화면 소유권

11.13.0의 변경은 메뉴 배치와 진단 입력까지 영향을 줍니다. `CMenuReview`를 만드는 곳은 계속 RootView이지만, 완성한 객체를 `Manual.ConfigureReview` 대신 **`Correction.ConfigureReview`에 연결**합니다. 메뉴 진입 시 Review 초기화와 실행 중 화면 이동 차단도 Correction 쪽을 봅니다. `CScreenViewModel.Review`의 `manual?.Review` fallback은 없어졌으므로, 예전 Manual 화면의 DataContext를 그대로 재사용하면 Review가 비어 보일 수 있습니다. [RootView의 메뉴 초기화·이동 차단](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L709-L722), [Correction에 Review 주입과 Monitor·Alarm 생성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L2729-L2822), [ScreenViewModel의 명시적 Review 입력](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuBase.cs#L427-L439).

```mermaid
flowchart TD
 R[RootView가 공유 Manager와 메뉴 생성] --> C[Correction에 CMenuReview 주입]
 R --> M[Monitor에 ReviewOffsetFile 주입]
 R --> A[Alarm 메뉴에 LogDirectory 주입]
 G[CManager] --> S[StationManager → StationProcess]
 S --> P[보호윈도우 재시도 소진 callback]
 P --> G
 G --> L[Station 경고 로그와 LIGHT 알람]
```

Monitor는 이제 최신 Review Offset 파일을 읽어 좌표 미리보기에 합치며, Alarm 메뉴는 LogDirectory를 받아 이력 한 건의 전후 로그를 분석합니다. 이것은 기존 파일·로그 서비스를 공유하는 연결입니다. 별도 Controller나 통신 드라이버를 만드는 변경으로 해석하지 않습니다. 또한 StationManager 생성자 끝에 재시도 소진 callback이 추가되어 `CManager → CStationManager → CStationProcess → CProtectWindowUsageRequest`로 전달됩니다. callback은 상태를 전달받아 로그와 알람을 요청합니다. [콜백 주입과 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Managers/CManager.cs#L122-L149), [StationManager 전달](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationManager.cs#L32-L67).

**변경 후 확인할 항목**: Correction을 처음 열 때 Review 상태가 초기화되는지, Review 작업 중 메뉴 이동 차단이 취소·정리 경계와 맞는지, Monitor가 같은 Recipe의 Offset 파일을 읽는지, Alarm 이력이 정확한 `OccurredAt`을 넘기는지 확인합니다. 모두 정적 분석에서 정한 후속 검증이며 이번 문서 작성 중 앱을 실행하지 않았습니다.

## 9. 2026-12-02 현행 Review 탭과 공유 객체의 역할

현재 XAML의 탭은 **SIMPLE=0, BEAM INSPECTION=1, INSPECTION=2**입니다. 11.19의 두 탭(SIMPLE0/INSPECTION1)은 이전 구조입니다. 현재는 2번 INSPECTION에 `CManualInspectionSampleView`가 배치되며, `ManualInspectionController`의 Snapshot을 DataContext로 받고 `CMenuReview`를 별도 `InspectionPreviewProvider`로 받습니다. 같은 화면에서 두 객체를 함께 쓰므로 이름만 보고 실제 측정·저장의 소유자를 정하면 안 됩니다. [현행 세 탭](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CCorrectionView.xaml#L268-L278), [현재 인덱스·전환 차단](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L274-L300).

| 현재 구성 | 실제 역할 | 동작 경계 |
|---|---|---|
| SIMPLE0 | 기존 Simple 입력·보정 패널 | 해당 탭에서만 Simple 갱신 |
| BEAM INSPECTION1 | 기존 `CReviewView` | `EnsureBeamInspectionMode` 뒤 Review.Build |
| INSPECTION2 | 새 `CManualInspectionSampleView` | Controller 저장값·기하 사본 준비 + provider Sample 미리보기·측정·결과편집·Offset 적용 |
| `CManualInspectionController` | Recipe/Run·실제 점·최종 CSV·변경 알림 Snapshot | 기존 Bulk/Init/Undo API도 남지만 이것을 현행 화면의 모든 버튼 경로로 단정하지 않음 |
| `CMenuReview` provider | Sample 검사·결과 revision·보정 계산/갱신/누적 | 공통 Correction writer로 최종 CSV 저장 |

[선택 탭별 실제 Build](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L616-L656), [새 UI의 Controller 구독](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L222-L267), [provider 검사 시작](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1090-L1116), [provider Offset 저장](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L92).

Correction은 기존 `ReviewData`, `InspectionReviewData`도 계속 조립합니다. 같은 파일 어댑터·Manager를 쓰는 별도 상태 객체입니다. 기존 `OpenSavedReviewResult` helper는 여전히 index1과 기존 RESULT 작업공간을 설정합니다. 반면 현행 INSPECTION2의 파일 열기·결과 편집은 SampleView/provider 경로입니다. 옛 helper가 남아 있다는 이유로 현재 탭 이름을 INSPECTION1로 부르지 않습니다. [기존 결과 패널 조립](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L144-L171), [콜백 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L428-L444), [기존 결과 열기 helper](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L569-L578), [공유 실행 차단](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L1814-L1836).

```mermaid
flowchart TD
 R[Correction과 공유 Review] --> T[SIMPLE0 / BEAM INSPECTION1 / INSPECTION2]
 T --> S[기존 Simple]
 T --> B[기존 CReviewView · Beam 모드]
 T --> I[CManualInspectionSampleView]
 C[ManualInspectionController Snapshot] --> I
 P[CMenuReview provider] --> I
 I --> X[Sample 검사·결과 편집·Offset 미리보기]
 X --> W[공통 Correction writer·최종 CSV]
```

`CManualInspectionView`는 별도 원본 XAML/코드가 남아 있으나 현행 `CCorrectionView`에는 배치되지 않습니다. REVIEW VIEWER 팝업도 별도 `CManualInspectionReviewViewerWindow`가 provider를 받아 그리는 화면입니다. 직접 참조를 조사한 구성상의 구분이며 모든 reflection/외부 동적 생성 가능성을 부정하는 실행 판정은 아닙니다. [현재 팝업 생성](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1205-L1247), [Viewer provider·200ms 카메라 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L12-L51).

현재 주 UI의 보정은 사용자가 **갱신(Δ로 대체) / 누적(B+Δ)** 미리보기를 고른 뒤 적용하며, 결과 X/Y 복사와 판정 변경도 따로 동작합니다. 기존 Controller Bulk의 항상 B+Δ·Cell Init·10단계 Undo를 현재 SAMPLE 버튼에 그대로 대입하면 안 됩니다. [현행과 기존 API의 상세 구분](11-manual-inspection-ui-and-offset-flow.md)을 우선합니다.

## 10. 화면 캐시와 PM 진입은 RootView가 조정합니다

메뉴 선택 시 이전 Build CTS를 취소하고, 해당 메뉴의 캐시 화면 또는 Loading 화면을 먼저 보여 준 뒤 Render 우선순위에 양보하고 새 Build를 수행합니다. Build 전후의 취소와 현재 선택 메뉴를 확인한 후 최신 화면을 게시합니다. 캐시 화면은 최신 파일을 다시 읽기 전의 표시일 수 있고 메뉴 객체의 참조를 포함하므로, 독립적인 불변 실행 스냅샷이라고 부르지 않습니다. 종료 처리도 Build를 취소합니다. [종료 취소](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L290-L303), [메뉴 전환](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L358-L400), [Build·게시·CTS 교체](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L602-L707)

PM 진입은 Manual 모드와 진행 동작 없음 확인→사유 입력→상태 재확인→StartPmSession 성공→메모리 잠금 순서입니다. PM 이력 호출 실패가 있으면 진입을 취소합니다. 잠금 중 다른 메뉴 선택은 비밀번호 해제 절차를 거치며 완료 이력 저장이 성공한 후 잠금을 풉니다. 상세 정지/잠금 경계는 [04장](04-product-and-station-lifecycle.md)에 있습니다. [PM 진입·실패](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1343-L1401), [PM 해제·실패](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1513-L1570)

다음 읽기: [02. Recipe·Setting·저장 형식](02-recipe-settings-and-csv.md), [06. 스레드·상태 취득·로그](06-threading-snapshots-and-logs.md), [08. 알람 원인 분석](08-alarm-cause-analysis.md).

## 11. 2026-12-04: 화면 재표시와 상태 문구의 변경 범위

당시 UI 프로젝트 Version은 **2026.12.3.0**입니다. 문서 작성일·문서 버전과 프로그램 Version을 구별합니다. CMenuMain의 FINE Monitor 기본 안내가 ‘AUTO 미연결’에서 ‘Manual/AUTO FINE 진행 상태 표시’와 ‘Stage Review START 대기 · 보정 미저장’으로 바뀌었습니다. 이 두 문자열 변경만으로 새 가공 시퀀스·AUTO 보정 저장 기능이 추가됐다고 결론내리지 않습니다. 실제 시작·측정·저장 호출은 기존 경로를 따릅니다. [프로젝트 버전](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Drilling.UI.csproj#L17-L22), [FINE Monitor 기본 안내](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMain.cs#L2491-L2506).

현재 SampleView는 보이지 않는 동안 Controller Changed와 Sample 결과 알림으로 지도를 다시 그리지 않고, Loaded·Visible 상태로 다시 들어오면 Refresh합니다. 데이터 수집·저장 자체를 중단하는 조건이 아니라 **표시 작업을 미루는 조건**입니다. Controller Changed가 UI 스레드 밖에서 오면 Background Dispatcher 한 번으로 모으고, 예약 실행 시에도 IsVisible을 다시 확인합니다. 숨겼다가 돌아온 화면이 그 시점 Snapshot/provider 상태로 갱신되는지 확인해야 합니다. [재표시·provider 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L125-L187), [Changed 병합과 Refresh](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L254-L294), [결과-only 알림](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L596-L599).

기존 초기 가공 모델 준비→Manual 저장 보정 로드, 공유 Manager, Sample provider 연결은 그대로입니다. 이번 diff는 보이는 화면의 갱신 범위를 줄이는 변경이며 저장된 보정값·원측정·Product를 대신하는 새 상태 저장소가 아닙니다.
