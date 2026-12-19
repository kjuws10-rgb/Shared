# Drilling.UI/CApp.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 66d102314e20f29d722b18eaf10096cd2f9168146dccf453976279ace44a269f |
| 파일 분류 | code |
| 원본 크기/행 | 12,232 bytes / 301 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../diagrams/files/cc7cc73a19ba72076588.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CApp | ClassDeclaration | 11–301 | CApp: Application |
| MONITORINFO | StructDeclaration | 284–291 | MONITORINFO |
| RECT | StructDeclaration | 293–300 | RECT |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| MonitorDefaultToNearest | FieldDeclaration | L13–13 | uint Drilling.UI.CApp.MonitorDefaultToNearest |
| _monitorFitTimer | FieldDeclaration | L14–14 | DispatcherTimer Drilling.UI.CApp._monitorFitTimer |
| _focusTrackedWindows | FieldDeclaration | L15–15 | System.Collections.Generic.HashSet<Window> Drilling.UI.CApp._focusTrackedWindows |
| _lastActiveWindow | FieldDeclaration | L16–16 | Window? Drilling.UI.CApp._lastActiveWindow |
| _isFittingMainWindow | FieldDeclaration | L17–17 | bool Drilling.UI.CApp._isFittingMainWindow |
| _rootView | FieldDeclaration | L18–18 | Drilling.UI.CRootView? Drilling.UI.CApp._rootView |
| _startup | FieldDeclaration | L19–19 | Drilling.UI.CStartupProgress? Drilling.UI.CApp._startup |
| .ctor | ConstructorDeclaration | L20–26 | Drilling.UI.CApp.CApp() |
| OnStartup | MethodDeclaration | L28–95 | void Drilling.UI.CApp.OnStartup(StartupEventArgs) |
| OnRendered | LocalFunctionStatement | L52–52 | void OnRendered(object?, System.EventArgs) |
| OnExit | MethodDeclaration | L97–102 | void Drilling.UI.CApp.OnExit(ExitEventArgs) |
| RegisterPopupFocusRestore | MethodDeclaration | L104–109 | void Drilling.UI.CApp.RegisterPopupFocusRestore() |
| TrackWindowFocus | MethodDeclaration | L111–141 | void Drilling.UI.CApp.TrackWindowFocus(Window) |
| RememberActivation | LocalFunctionStatement | L118–123 | void RememberActivation(object?, System.EventArgs) |
| RestorePopupFocus | MethodDeclaration | L143–148 | void Drilling.UI.CApp.RestorePopupFocus(Window?, Window?) |
| GetPopupFocusTarget | MethodDeclaration | L150–159 | Window? Drilling.UI.CApp.GetPopupFocusTarget(Window, Window?, Window?) |
| CanReceivePopupFocus | MethodDeclaration | L161–168 | bool Drilling.UI.CApp.CanReceivePopupFocus(Window?) |
| RegisterExceptionHandlers | MethodDeclaration | L170–189 | void Drilling.UI.CApp.RegisterExceptionHandlers() |
| HandleUnhandledException | LocalFunctionStatement | L176–180 | void HandleUnhandledException(object, System.UnhandledExceptionEventArgs) |
| HandleUnobservedTaskException | LocalFunctionStatement | L183–186 | void HandleUnobservedTaskException(object?, System.Threading.Tasks.UnobservedTaskExceptionEventArgs) |
| ConfigureMainWindowBounds | MethodDeclaration | L191–210 | void Drilling.UI.CApp.ConfigureMainWindowBounds(Window) |
| ScheduleMainWindowFit | MethodDeclaration | L212–221 | void Drilling.UI.CApp.ScheduleMainWindowFit(Window) |
| FitMainWindowToCurrentMonitor | MethodDeclaration | L223–274 | void Drilling.UI.CApp.FitMainWindowToCurrentMonitor(Window) |
| GetForegroundWindow | MethodDeclaration | L276–277 | nint Drilling.UI.CApp.GetForegroundWindow() |
| MonitorFromWindow | MethodDeclaration | L278–279 | nint Drilling.UI.CApp.MonitorFromWindow(nint, uint) |
| GetMonitorInfo | MethodDeclaration | L280–281 | bool Drilling.UI.CApp.GetMonitorInfo(nint, ref Drilling.UI.CApp.MONITORINFO) |
| IsWindowEnabled | MethodDeclaration | L282–283 | bool Drilling.UI.CApp.IsWindowEnabled(nint) |
| cbSize | FieldDeclaration | L287–287 | int Drilling.UI.CApp.MONITORINFO.cbSize |
| rcMonitor | FieldDeclaration | L288–288 | Drilling.UI.CApp.RECT Drilling.UI.CApp.MONITORINFO.rcMonitor |
| rcWork | FieldDeclaration | L289–289 | Drilling.UI.CApp.RECT Drilling.UI.CApp.MONITORINFO.rcWork |
| dwFlags | FieldDeclaration | L290–290 | uint Drilling.UI.CApp.MONITORINFO.dwFlags |
| Left | FieldDeclaration | L296–296 | int Drilling.UI.CApp.RECT.Left |
| Top | FieldDeclaration | L297–297 | int Drilling.UI.CApp.RECT.Top |
| Right | FieldDeclaration | L298–298 | int Drilling.UI.CApp.RECT.Right |
| Bottom | FieldDeclaration | L299–299 | int Drilling.UI.CApp.RECT.Bottom |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `MonitorDefaultToNearest` · L13–13

[Drilling.UI/CApp.xaml.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | uint Drilling.UI.CApp.MonitorDefaultToNearest |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | uint |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: MonitorDefaultToNearest = 0x00000002 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_monitorFitTimer` · L14–14

[Drilling.UI/CApp.xaml.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.CApp._monitorFitTimer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_focusTrackedWindows` · L15–15

[Drilling.UI/CApp.xaml.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<Window> Drilling.UI.CApp._focusTrackedWindows |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.HashSet<Window> |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: _focusTrackedWindows = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastActiveWindow` · L16–16

[Drilling.UI/CApp.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Window? Drilling.UI.CApp._lastActiveWindow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Window? |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_isFittingMainWindow` · L17–17

[Drilling.UI/CApp.xaml.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.CApp._isFittingMainWindow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_rootView` · L18–18

[Drilling.UI/CApp.xaml.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CRootView? Drilling.UI.CApp._rootView |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.CRootView? |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_startup` · L19–19

[Drilling.UI/CApp.xaml.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CStartupProgress? Drilling.UI.CApp._startup |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.CStartupProgress? |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L20–26

[Drilling.UI/CApp.xaml.cs:20–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L20-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CApp.CApp() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | new DispatcherTimer | unresolved | None |
| 24 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | assignment | 값을 대상에 대입합니다: _monitorFitTimer = new DispatcherTimer { Interval = TimeSpan.FromMilliseconds(450) } |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer { Interval = TimeSpan.FromMilliseconds(450) } |
| 24 | assignment | 값을 대상에 대입합니다: Interval = TimeSpan.FromMilliseconds(450) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(450) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnStartup` · L28–95

[Drilling.UI/CApp.xaml.cs:28–95](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L28-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.OnStartup(StartupEventArgs) |
| 접근/수식자 | Protected / protected, override, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | StartupEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 30 | RegisterExceptionHandlers | resolved | void Drilling.UI.CApp.RegisterExceptionHandlers() · Drilling.UI/CApp.xaml.cs:170 |
| 31 | RegisterPopupFocusRestore | resolved | void Drilling.UI.CApp.RegisterPopupFocusRestore() · Drilling.UI/CApp.xaml.cs:104 |
| 32 | new CStartupProgress | resolved | Drilling.UI.CStartupProgress.CStartupProgress() · Drilling.UI/CStartupProgress.cs:10 |
| 35 | base.OnStartup | unresolved | None |
| 36 | startup.ShowAsync | resolved | System.Threading.Tasks.Task Drilling.UI.CStartupProgress.ShowAsync() · Drilling.UI/CStartupProgress.cs:30 |
| 37 | startup.Begin | resolved | void Drilling.UI.CStartupProgress.Begin(Drilling.UI.EN_STARTUP_STAGE, string) · Drilling.UI/CStartupProgress.cs:60 |
| 38 | CAppStartup.GetConfigRoot | resolved | string Drilling.UI.CAppStartup.GetConfigRoot() · Drilling.UI/CAppStartup.cs:163 |
| 39 | CProgramOpenLog.UseConfigRoot | resolved | void Drilling.Common.Log.CProgramOpenLog.UseConfigRoot(string) · Drilling.Common/Log/CLogManager.cs:1517 |
| 40 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1536 |
| 41 | LoadComponent | unresolved | None |
| 41 | new Uri | resolved | System.Uri.Uri(string, System.UriKind) |
| 42 | ConfigureMainWindowBounds | resolved | void Drilling.UI.CApp.ConfigureMainWindowBounds(Window) · Drilling.UI/CApp.xaml.cs:191 |
| 44 | startup.Complete | resolved | void Drilling.UI.CStartupProgress.Complete(Drilling.UI.EN_STARTUP_STAGE, string, bool) · Drilling.UI/CStartupProgress.cs:67 |
| 45 | CAppStartup.CreateRoot | resolved | Drilling.UI.CRootView Drilling.UI.CAppStartup.CreateRoot(string, Drilling.UI.CStartupProgress?) · Drilling.UI/CAppStartup.cs:21 |
| 51 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 55 | window.Show | unresolved | None |
| 59 | startup.Complete | resolved | void Drilling.UI.CStartupProgress.Complete(Drilling.UI.EN_STARTUP_STAGE, string, bool) · Drilling.UI/CStartupProgress.cs:67 |
| 62 | GetPopupFocusTarget | resolved | Window? Drilling.UI.CApp.GetPopupFocusTarget(Window, Window?, Window?) · Drilling.UI/CApp.xaml.cs:150 |
| 62 | .Activate | unresolved | None |
| 63 | startup.FinishAsync | resolved | System.Threading.Tasks.Task Drilling.UI.CStartupProgress.FinishAsync() · Drilling.UI/CStartupProgress.cs:82 |
| 67 | GetPopupFocusTarget | resolved | Window? Drilling.UI.CApp.GetPopupFocusTarget(Window, Window?, Window?) · Drilling.UI/CApp.xaml.cs:150 |
| 68 | GetForegroundWindow | resolved | nint Drilling.UI.CApp.GetForegroundWindow() · Drilling.UI/CApp.xaml.cs:276 |
| 68 | new WindowInteropHelper | unresolved | None |
| 69 | target.Activate | unresolved | None |
| 70 | _rootView.AttachStartupAlarm | resolved | void Drilling.UI.CRootView.AttachStartupAlarm(Window) · Drilling.UI/CRootView.cs:3092 |
| 71 | _rootView.StartProtectWindowRequestNotice | resolved | void Drilling.UI.CRootView.StartProtectWindowRequestNotice(Window) · Drilling.UI/CRootView.cs:3280 |
| 72 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1536 |
| 74 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 78 | .RecordResult | resolved | void Drilling.UI.CStartupProgress.RecordResult(System.Exception?) · Drilling.UI/CStartupProgress.cs:89 |
| 79 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, System.Exception) · Drilling.Common/Log/CLogManager.cs:1531 |
| 85 | CRecipeConfirmDialog.ShowStartupFailure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | startup.Close | resolved | void Drilling.UI.CStartupProgress.Close() · Drilling.UI/CStartupProgress.cs:100 |
| 90 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, System.Exception) · Drilling.Common/Log/CLogManager.cs:1531 |
| 91 | MessageBox.Show | unresolved | None |
| 93 | Shutdown | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RegisterExceptionHandlers() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RegisterPopupFocusRestore() |
| 32 | assignment | 값을 대상에 대입합니다: _startup = new CStartupProgress() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CStartupProgress() |
| 32 | local-declaration | 지역 변수를 선언합니다: var startup = _startup = new CStartupProgress(); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: startup = _startup = new CStartupProgress() |
| 33 | try | 예외 처리 범위입니다: try |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnStartup(e) |
| 36 | await | 비동기 완료를 기다립니다: await startup.ShowAsync() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: startup.ShowAsync() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: startup.Begin(EN_STARTUP_STAGE.Resources, "실행 경로와 화면 리소스를 확인하고 있습니다.") |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAppStartup.GetConfigRoot() |
| 38 | local-declaration | 지역 변수를 선언합니다: var configRoot = CAppStartup.GetConfigRoot(); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: configRoot = CAppStartup.GetConfigRoot() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.UseConfigRoot(configRoot) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("PROGRAM_OPEN", "Application startup started.") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadComponent(new Uri("CRootView.xaml", UriKind.Relative)) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Uri("CRootView.xaml", UriKind.Relative) |
| 41 | local-declaration | 지역 변수를 선언합니다: var window = (Window)LoadComponent(new Uri("CRootView.xaml", UriKind.Relative)); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: window = (Window)LoadComponent(new Uri("CRootView.xaml", UriKind.Relative)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfigureMainWindowBounds(window) |
| 43 | assignment | 값을 대상에 대입합니다: MainWindow = window |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: startup.Complete(EN_STARTUP_STAGE.Resources) |
| 45 | assignment | 값을 대상에 대입합니다: _rootView = CAppStartup.CreateRoot(configRoot, startup) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAppStartup.CreateRoot(configRoot, startup) |
| 46 | assignment | 값을 대상에 대입합니다: window.DataContext = _rootView |
| 47 | await | 비동기 완료를 기다립니다: await startup.MainPrepared.Task |
| 48 | if | 조건에 따라 분기합니다: if (Dispatcher.HasShutdownStarted) |
| 48 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 51 | local-declaration | 지역 변수를 선언합니다: var rendered = new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: rendered = new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 53 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.ContentRendered += OnRendered |
| 54 | assignment | 값을 대상에 대입합니다: window.IsHitTestVisible = false |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 56 | await | 비동기 완료를 기다립니다: await rendered.Task |
| 57 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.ContentRendered -= OnRendered |
| 58 | if | 조건에 따라 분기합니다: if (Dispatcher.HasShutdownStarted) |
| 58 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: startup.Complete(EN_STARTUP_STAGE.Main, "Main 화면 준비가 완료되었습니다.") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPopupFocusTarget(window, null, null) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Activate() |
| 63 | await | 비동기 완료를 기다립니다: await startup.FinishAsync() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: startup.FinishAsync() |
| 64 | if | 조건에 따라 분기합니다: if (Dispatcher.HasShutdownStarted &#124;&#124; !window.IsVisible) |
| 64 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 65 | assignment | 값을 대상에 대입합니다: _startup = null |
| 66 | assignment | 값을 대상에 대입합니다: window.IsHitTestVisible = true |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPopupFocusTarget(window, null, null) |
| 67 | local-declaration | 지역 변수를 선언합니다: var target = GetPopupFocusTarget(window, null, null); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: target = GetPopupFocusTarget(window, null, null) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetForegroundWindow() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new WindowInteropHelper(target) |
| 68 | if | 조건에 따라 분기합니다: if (target is not null && GetForegroundWindow() != new WindowInteropHelper(target).Handle) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.Activate() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _rootView.AttachStartupAlarm(window) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _rootView.StartProtectWindowRequestNotice(window) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("PROGRAM_OPEN", "Main window opened.") |
| 73 | if | 조건에 따라 분기합니다: if (startup.Warnings.Length > 0) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("프로그램 초기화 확인", $"운전 전 다음 항목을 확인해 주세요.\n\n{startup.Warnings}\n\n로그: {CProgramOpenLog.LogPath}", window) |
| 76 | catch | 지정 예외를 처리합니다: catch (Exception exception) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .RecordResult(exception) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("PROGRAM_OPEN_FAILED", exception) |
| 80 | conditional-expression | 조건에 따라 결과식을 선택합니다: exception is IOException && (exception.HResult & 0xFFFF) is 32 or 33 ? $"다른 프로그램이 사용 중인 파일을 닫아 주세요.\n{exception.Message}" : exception.Message |
| 80 | local-declaration | 지역 변수를 선언합니다: var reason = exception is IOException && (exception.HResult & 0xFFFF) is 32 or 33 ? $"다른 프로그램이 사용 중인 파일을 닫아 주세요.\n{exception.Message}" : exception.Message; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: reason = exception is IOException && (exception.HResult & 0xFFFF) is 32 or 33 ? $"다른 프로그램이 사용 중인 파일을 닫아 주세요.\n{exception.Message}" : exception.Message |
| 82 | local-declaration | 지역 변수를 선언합니다: var message = $"{startup.CurrentName} 단계에서 문제가 발생했습니다.\n\n{reason}\n\n문제를 해결한 후 프로그램을 다시 실행해 주세요.\n로그: {CProgramOpenLog.LogPath}"; |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: message = $"{startup.CurrentName} 단계에서 문제가 발생했습니다.\n\n{reason}\n\n문제를 해결한 후 프로그램을 다시 실행해 주세요.\n로그: {CProgramOpenLog.LogPath}" |
| 83 | try | 예외 처리 범위입니다: try |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowStartupFailure(message, startup.Close) |
| 87 | catch | 지정 예외를 처리합니다: catch (Exception dialogError) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: startup.Close() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("STARTUP_DIALOG_FAILED", dialogError) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(message, "프로그램 초기화 실패", MessageBoxButton.OK, MessageBoxImage.Error) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Shutdown(-1) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnStartup"]
 N0["L33 try"]
 M -->|포함| N0
 N1["L48 if"]
 N0 -->|포함| N1
 N2["L58 if"]
 N0 -->|포함| N2
 N3["L64 if"]
 N0 -->|포함| N3
 N4["L68 if"]
 N0 -->|포함| N4
 N5["L73 if"]
 N0 -->|포함| N5
 N6["L76 catch"]
 N0 -->|포함| N6
 N7["L83 try"]
 N6 -->|포함| N7
 N8["L87 catch"]
 N7 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `OnRendered` · L52–52

[Drilling.UI/CApp.xaml.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void OnRendered(object?, System.EventArgs) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| args | System.EventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 52 | rendered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rendered.TrySetResult() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnExit` · L97–102

[Drilling.UI/CApp.xaml.cs:97–102](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L97-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.OnExit(ExitEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | ExitEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 99 | .Close | resolved | void Drilling.UI.CStartupProgress.Close() · Drilling.UI/CStartupProgress.cs:100 |
| 100 | .StopAutomationStatusAcquisition | resolved | void Drilling.UI.CRootView.StopAutomationStatusAcquisition() · Drilling.UI/CRootView.cs:290 |
| 101 | base.OnExit | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Close() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .StopAutomationStatusAcquisition() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnExit(e) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RegisterPopupFocusRestore` · L104–109

[Drilling.UI/CApp.xaml.cs:104–109](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L104-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.RegisterPopupFocusRestore() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L31-L31) | RegisterPopupFocusRestore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 104 | EventManager.RegisterClassHandler | unresolved | None |
| 105 | new RoutedEventHandler | unresolved | None |
| 107 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 108 | TrackWindowFocus | resolved | void Drilling.UI.CApp.TrackWindowFocus(Window) · Drilling.UI/CApp.xaml.cs:111 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EventManager.RegisterClassHandler(typeof(Window), FrameworkElement.LoadedEvent, new RoutedEventHandler((sender, args) => { if (sender is Window window && window.Dispatcher == Dispatcher && ReferenceEquals(window, args.Or… |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventHandler((sender, args) => { if (sender is Window window && window.Dispatcher == Dispatcher && ReferenceEquals(window, args.OriginalSource)) TrackWindowFocus(window); }) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(window, args.OriginalSource) |
| 107 | if | 조건에 따라 분기합니다: if (sender is Window window && window.Dispatcher == Dispatcher && ReferenceEquals(window, args.OriginalSource)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TrackWindowFocus(window) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RegisterPopupFocusRestore"]
 N0["L107 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TrackWindowFocus` · L111–141

[Drilling.UI/CApp.xaml.cs:111–141](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L111-L141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.TrackWindowFocus(Window) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| window | Window | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L108-L108) | TrackWindowFocus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 113 | _focusTrackedWindows.Add | resolved | bool System.Collections.Generic.HashSet<Window>.Add(Window) |
| 126 | RememberActivation | candidate | OverloadResolutionFailure |
| 129 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 134 | _focusTrackedWindows.Remove | resolved | bool System.Collections.Generic.HashSet<Window>.Remove(Window) |
| 135 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 139 | Dispatcher.BeginInvoke | unresolved | None |
| 139 | RestorePopupFocus | resolved | void Drilling.UI.CApp.RestorePopupFocus(Window?, Window?) · Drilling.UI/CApp.xaml.cs:143 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _focusTrackedWindows.Add(window) |
| 113 | if | 조건에 따라 분기합니다: if (!_focusTrackedWindows.Add(window)) |
| 113 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 115 | local-declaration | 지역 변수를 선언합니다: Window? previous = null; |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: previous = null |
| 116 | local-declaration | 지역 변수를 선언합니다: Window? owner = null; |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: owner = null |
| 117 | local-declaration | 지역 변수를 선언합니다: var restore = false; |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: restore = false |
| 125 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.Activated += RememberActivation |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RememberActivation(window, EventArgs.Empty) |
| 126 | if | 조건에 따라 분기합니다: if (window.IsActive) |
| 127 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.Closing += (_, _) => { restore = !ReferenceEquals(window, MainWindow) && window.IsActive; owner = window.Owner; } |
| 129 | assignment | 값을 대상에 대입합니다: restore = !ReferenceEquals(window, MainWindow) && window.IsActive |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(window, MainWindow) |
| 130 | assignment | 값을 대상에 대입합니다: owner = window.Owner |
| 132 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.Closed += (_, _) => { _focusTrackedWindows.Remove(window); if (ReferenceEquals(_lastActiveWindow, window)) _lastActiveWindow = null; if (!restore &#124;&#124; Dispatcher.HasShutdownStarted) return; // ShowDialog releases the native o |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _focusTrackedWindows.Remove(window) |
| 135 | assignment | 값을 대상에 대입합니다: _lastActiveWindow = null |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_lastActiveWindow, window) |
| 135 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_lastActiveWindow, window)) |
| 136 | if | 조건에 따라 분기합니다: if (!restore &#124;&#124; Dispatcher.HasShutdownStarted) |
| 136 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Input, () => RestorePopupFocus(previous, owner)) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestorePopupFocus(previous, owner) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TrackWindowFocus"]
 N0["L113 if"]
 M -->|포함| N0
 N1["L126 if"]
 M -->|포함| N1
 N2["L135 if"]
 M -->|포함| N2
 N3["L136 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `RememberActivation` · L118–123

[Drilling.UI/CApp.xaml.cs:118–123](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L118-L123)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void RememberActivation(object?, System.EventArgs) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| args | System.EventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 120 | ReferenceEquals | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_lastActiveWindow, window) |
| 120 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_lastActiveWindow, window)) |
| 120 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 121 | assignment | 값을 대상에 대입합니다: previous = _lastActiveWindow |
| 122 | assignment | 값을 대상에 대입합니다: _lastActiveWindow = window |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RememberActivation"]
 N0["L120 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestorePopupFocus` · L143–148

[Drilling.UI/CApp.xaml.cs:143–148](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L143-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.RestorePopupFocus(Window?, Window?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| previous | Window? | None | False /  |
| owner | Window? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L139-L139) | RestorePopupFocus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 147 | GetPopupFocusTarget | candidate | OverloadResolutionFailure |
| 147 | .Activate | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 145 | if | 조건에 따라 분기합니다: if (MainWindow is not { IsVisible: true } main &#124;&#124; Dispatcher.HasShutdownStarted) |
| 145 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPopupFocusTarget(main, previous, owner) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Activate() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestorePopupFocus"]
 N0["L145 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPopupFocusTarget` · L150–159

[Drilling.UI/CApp.xaml.cs:150–159](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L150-L159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Window? Drilling.UI.CApp.GetPopupFocusTarget(Window, Window?, Window?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Window? |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| main | Window | None | False /  |
| previous | Window? | None | False /  |
| owner | Window? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L62-L62) | GetPopupFocusTarget | False |
| [Drilling.UI/CApp.xaml.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L67-L67) | GetPopupFocusTarget | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 153 | Windows.OfType<Window>() .FirstOrDefault | unresolved | None |
| 153 | Windows.OfType<Window> | unresolved | None |
| 154 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 154 | CanReceivePopupFocus | candidate | OverloadResolutionFailure |
| 156 | CanReceivePopupFocus | resolved | bool Drilling.UI.CApp.CanReceivePopupFocus(Window?) · Drilling.UI/CApp.xaml.cs:161 |
| 157 | CanReceivePopupFocus | resolved | bool Drilling.UI.CApp.CanReceivePopupFocus(Window?) · Drilling.UI/CApp.xaml.cs:161 |
| 158 | CanReceivePopupFocus | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Windows.OfType<Window>() |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Windows.OfType<Window>() .FirstOrDefault(window => !ReferenceEquals(window, main) && window.IsActive && CanReceivePopupFocus(window)) |
| 153 | local-declaration | 지역 변수를 선언합니다: var activePopup = Windows.OfType<Window>() .FirstOrDefault(window => !ReferenceEquals(window, main) && window.IsActive && CanReceivePopupFocus(window)); |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: activePopup = Windows.OfType<Window>() .FirstOrDefault(window => !ReferenceEquals(window, main) && window.IsActive && CanReceivePopupFocus(window)) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(window, main) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanReceivePopupFocus(window) |
| 155 | if | 조건에 따라 분기합니다: if (activePopup is not null) |
| 155 | return | 호출자에게 값 또는 제어를 반환합니다: return activePopup; |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanReceivePopupFocus(previous) |
| 156 | if | 조건에 따라 분기합니다: if (CanReceivePopupFocus(previous)) |
| 156 | return | 호출자에게 값 또는 제어를 반환합니다: return previous; |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanReceivePopupFocus(owner) |
| 157 | if | 조건에 따라 분기합니다: if (CanReceivePopupFocus(owner)) |
| 157 | return | 호출자에게 값 또는 제어를 반환합니다: return owner; |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanReceivePopupFocus(main) |
| 158 | conditional-expression | 조건에 따라 결과식을 선택합니다: CanReceivePopupFocus(main) ? main : null |
| 158 | return | 호출자에게 값 또는 제어를 반환합니다: return CanReceivePopupFocus(main) ? main : null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetPopupFocusTarget"]
 N0["L155 if"]
 M -->|포함| N0
 N1["L156 if"]
 M -->|포함| N1
 N2["L157 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CanReceivePopupFocus` · L161–168

[Drilling.UI/CApp.xaml.cs:161–168](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L161-L168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.CApp.CanReceivePopupFocus(Window?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| window | Window? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L156-L156) | CanReceivePopupFocus | False |
| [Drilling.UI/CApp.xaml.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L157-L157) | CanReceivePopupFocus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 166 | new WindowInteropHelper | unresolved | None |
| 167 | IsWindowEnabled | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 163 | if | 조건에 따라 분기합니다: if (window is not { IsVisible: true, IsEnabled: true } &#124;&#124; window.WindowState == WindowState.Minimized) |
| 164 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new WindowInteropHelper(window) |
| 166 | local-declaration | 지역 변수를 선언합니다: var handle = new WindowInteropHelper(window).Handle; |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: handle = new WindowInteropHelper(window).Handle |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsWindowEnabled(handle) |
| 167 | return | 호출자에게 값 또는 제어를 반환합니다: return handle != IntPtr.Zero && IsWindowEnabled(handle); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CanReceivePopupFocus"]
 N0["L163 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RegisterExceptionHandlers` · L170–189

[Drilling.UI/CApp.xaml.cs:170–189](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L170-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.RegisterExceptionHandlers() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L30-L30) | RegisterExceptionHandlers | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 174 | CProgramOpenLog.Write | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: DispatcherUnhandledException += (_, args) => { CProgramOpenLog.Write("DISPATCHER_UNHANDLED", args.Exception); } |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("DISPATCHER_UNHANDLED", args.Exception) |
| 182 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: AppDomain.CurrentDomain.UnhandledException += HandleUnhandledException |
| 188 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: TaskScheduler.UnobservedTaskException += HandleUnobservedTaskException |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `HandleUnhandledException` · L176–180

[Drilling.UI/CApp.xaml.cs:176–180](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L176-L180)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void HandleUnhandledException(object, System.UnhandledExceptionEventArgs) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| arg0 | object | None | False /  |
| args | System.UnhandledExceptionEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 179 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1536 |
| 179 | .ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 179 | .ToString | resolved · 동적 구현 선택 가능 | string? object.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 178 | local-declaration | 지역 변수를 선언합니다: var exception = args.ExceptionObject as Exception; |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: exception = args.ExceptionObject as Exception |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("APPDOMAIN_UNHANDLED", exception?.ToString() ?? args.ExceptionObject?.ToString() ?? "Unknown unhandled exception.") |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `HandleUnobservedTaskException` · L183–186

[Drilling.UI/CApp.xaml.cs:183–186](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L183-L186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void HandleUnobservedTaskException(object?, System.Threading.Tasks.UnobservedTaskExceptionEventArgs) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| arg0 | object? | None | False /  |
| args | System.Threading.Tasks.UnobservedTaskExceptionEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 185 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, System.Exception) · Drilling.Common/Log/CLogManager.cs:1531 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("TASK_UNOBSERVED", args.Exception) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConfigureMainWindowBounds` · L191–210

[Drilling.UI/CApp.xaml.cs:191–210](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L191-L210)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.ConfigureMainWindowBounds(Window) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| window | Window | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L42-L42) | ConfigureMainWindowBounds | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 198 | _monitorFitTimer.Stop | unresolved | None |
| 201 | ScheduleMainWindowFit | resolved | void Drilling.UI.CApp.ScheduleMainWindowFit(Window) · Drilling.UI/CApp.xaml.cs:212 |
| 205 | FitMainWindowToCurrentMonitor | resolved | void Drilling.UI.CApp.FitMainWindowToCurrentMonitor(Window) · Drilling.UI/CApp.xaml.cs:223 |
| 207 | FitMainWindowToCurrentMonitor | resolved | void Drilling.UI.CApp.FitMainWindowToCurrentMonitor(Window) · Drilling.UI/CApp.xaml.cs:223 |
| 208 | ScheduleMainWindowFit | resolved | void Drilling.UI.CApp.ScheduleMainWindowFit(Window) · Drilling.UI/CApp.xaml.cs:212 |
| 209 | ScheduleMainWindowFit | resolved | void Drilling.UI.CApp.ScheduleMainWindowFit(Window) · Drilling.UI/CApp.xaml.cs:212 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 193 | assignment | 값을 대상에 대입합니다: window.ResizeMode = ResizeMode.CanMinimize |
| 194 | assignment | 값을 대상에 대입합니다: window.WindowStartupLocation = WindowStartupLocation.CenterScreen |
| 195 | assignment | 값을 대상에 대입합니다: window.WindowState = WindowState.Maximized |
| 196 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _monitorFitTimer.Tick += (_, _) => { _monitorFitTimer.Stop(); if (Mouse.LeftButton == MouseButtonState.Pressed) { ScheduleMainWindowFit(window); return; } FitMainWindowToCurrentMonitor(window); } |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _monitorFitTimer.Stop() |
| 199 | if | 조건에 따라 분기합니다: if (Mouse.LeftButton == MouseButtonState.Pressed) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleMainWindowFit(window) |
| 202 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FitMainWindowToCurrentMonitor(window) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FitMainWindowToCurrentMonitor(window) |
| 207 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.SourceInitialized += (_, _) => FitMainWindowToCurrentMonitor(window) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleMainWindowFit(window) |
| 208 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.LocationChanged += (_, _) => ScheduleMainWindowFit(window) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleMainWindowFit(window) |
| 209 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.StateChanged += (_, _) => ScheduleMainWindowFit(window) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ConfigureMainWindowBounds"]
 N0["L199 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScheduleMainWindowFit` · L212–221

[Drilling.UI/CApp.xaml.cs:212–221](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L212-L221)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.ScheduleMainWindowFit(Window) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| window | Window | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L201-L201) | ScheduleMainWindowFit | False |
| [Drilling.UI/CApp.xaml.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L208-L208) | ScheduleMainWindowFit | False |
| [Drilling.UI/CApp.xaml.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L209-L209) | ScheduleMainWindowFit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 219 | _monitorFitTimer.Stop | unresolved | None |
| 220 | _monitorFitTimer.Start | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 214 | if | 조건에 따라 분기합니다: if (_isFittingMainWindow &#124;&#124; window.WindowState == WindowState.Minimized) |
| 216 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _monitorFitTimer.Stop() |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _monitorFitTimer.Start() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScheduleMainWindowFit"]
 N0["L214 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FitMainWindowToCurrentMonitor` · L223–274

[Drilling.UI/CApp.xaml.cs:223–274](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L223-L274)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.FitMainWindowToCurrentMonitor(Window) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| window | Window | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L205-L205) | FitMainWindowToCurrentMonitor | False |
| [Drilling.UI/CApp.xaml.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L207-L207) | FitMainWindowToCurrentMonitor | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 230 | new WindowInteropHelper | unresolved | None |
| 236 | MonitorFromWindow | candidate | OverloadResolutionFailure |
| 242 | new MONITORINFO | resolved | Drilling.UI.CApp.MONITORINFO.MONITORINFO() · Drilling.UI/CApp.xaml.cs:285 |
| 244 | Marshal.SizeOf<MONITORINFO> | resolved | int System.Runtime.InteropServices.Marshal.SizeOf<Drilling.UI.CApp.MONITORINFO>() |
| 246 | GetMonitorInfo | resolved | bool Drilling.UI.CApp.GetMonitorInfo(nint, ref Drilling.UI.CApp.MONITORINFO) · Drilling.UI/CApp.xaml.cs:280 |
| 251 | PresentationSource.FromVisual | unresolved | None |
| 258 | transform.Value.Transform | unresolved | None |
| 258 | new Point | unresolved | None |
| 259 | transform.Value.Transform | unresolved | None |
| 259 | new Point | unresolved | None |
| 266 | Math.Max | candidate | OverloadResolutionFailure |
| 267 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 225 | if | 조건에 따라 분기합니다: if (_isFittingMainWindow &#124;&#124; window.WindowState == WindowState.Minimized) |
| 227 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new WindowInteropHelper(window) |
| 230 | local-declaration | 지역 변수를 선언합니다: var handle = new WindowInteropHelper(window).Handle; |
| 230 | variable-initializer | 변수의 초기값을 지정합니다: handle = new WindowInteropHelper(window).Handle |
| 231 | if | 조건에 따라 분기합니다: if (handle == IntPtr.Zero) |
| 233 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorFromWindow(handle, MonitorDefaultToNearest) |
| 236 | local-declaration | 지역 변수를 선언합니다: var monitor = MonitorFromWindow(handle, MonitorDefaultToNearest); |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: monitor = MonitorFromWindow(handle, MonitorDefaultToNearest) |
| 237 | if | 조건에 따라 분기합니다: if (monitor == IntPtr.Zero) |
| 239 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MONITORINFO { cbSize = Marshal.SizeOf<MONITORINFO>() } |
| 242 | local-declaration | 지역 변수를 선언합니다: var monitorInfo = new MONITORINFO { cbSize = Marshal.SizeOf<MONITORINFO>() }; |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: monitorInfo = new MONITORINFO { cbSize = Marshal.SizeOf<MONITORINFO>() } |
| 244 | assignment | 값을 대상에 대입합니다: cbSize = Marshal.SizeOf<MONITORINFO>() |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Marshal.SizeOf<MONITORINFO>() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetMonitorInfo(monitor, ref monitorInfo) |
| 246 | if | 조건에 따라 분기합니다: if (!GetMonitorInfo(monitor, ref monitorInfo)) |
| 248 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PresentationSource.FromVisual(window) |
| 251 | local-declaration | 지역 변수를 선언합니다: var source = PresentationSource.FromVisual(window); |
| 251 | variable-initializer | 변수의 초기값을 지정합니다: source = PresentationSource.FromVisual(window) |
| 252 | local-declaration | 지역 변수를 선언합니다: var transform = source?.CompositionTarget?.TransformFromDevice; |
| 252 | variable-initializer | 변수의 초기값을 지정합니다: transform = source?.CompositionTarget?.TransformFromDevice |
| 253 | if | 조건에 따라 분기합니다: if (transform is null) |
| 255 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: transform.Value.Transform(new Point(monitorInfo.rcWork.Left, monitorInfo.rcWork.Top)) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(monitorInfo.rcWork.Left, monitorInfo.rcWork.Top) |
| 258 | local-declaration | 지역 변수를 선언합니다: var topLeft = transform.Value.Transform(new Point(monitorInfo.rcWork.Left, monitorInfo.rcWork.Top)); |
| 258 | variable-initializer | 변수의 초기값을 지정합니다: topLeft = transform.Value.Transform(new Point(monitorInfo.rcWork.Left, monitorInfo.rcWork.Top)) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: transform.Value.Transform(new Point(monitorInfo.rcWork.Right, monitorInfo.rcWork.Bottom)) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(monitorInfo.rcWork.Right, monitorInfo.rcWork.Bottom) |
| 259 | local-declaration | 지역 변수를 선언합니다: var bottomRight = transform.Value.Transform(new Point(monitorInfo.rcWork.Right, monitorInfo.rcWork.Bottom)); |
| 259 | variable-initializer | 변수의 초기값을 지정합니다: bottomRight = transform.Value.Transform(new Point(monitorInfo.rcWork.Right, monitorInfo.rcWork.Bottom)) |
| 260 | try | 예외 처리 범위입니다: try |
| 262 | assignment | 값을 대상에 대입합니다: _isFittingMainWindow = true |
| 263 | assignment | 값을 대상에 대입합니다: window.WindowState = WindowState.Normal |
| 264 | assignment | 값을 대상에 대입합니다: window.Left = topLeft.X |
| 265 | assignment | 값을 대상에 대입합니다: window.Top = topLeft.Y |
| 266 | assignment | 값을 대상에 대입합니다: window.Width = Math.Max(1, bottomRight.X - topLeft.X) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, bottomRight.X - topLeft.X) |
| 267 | assignment | 값을 대상에 대입합니다: window.Height = Math.Max(1, bottomRight.Y - topLeft.Y) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, bottomRight.Y - topLeft.Y) |
| 268 | assignment | 값을 대상에 대입합니다: window.WindowState = WindowState.Maximized |
| 270 | finally | 종료 정리 구간입니다: finally |
| 272 | assignment | 값을 대상에 대입합니다: _isFittingMainWindow = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FitMainWindowToCurrentMonitor"]
 N0["L225 if"]
 M -->|포함| N0
 N1["L231 if"]
 M -->|포함| N1
 N2["L237 if"]
 M -->|포함| N2
 N3["L246 if"]
 M -->|포함| N3
 N4["L253 if"]
 M -->|포함| N4
 N5["L260 try"]
 M -->|포함| N5
 N6["L270 finally"]
 N5 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetForegroundWindow` · L276–277

[Drilling.UI/CApp.xaml.cs:276–277](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L276-L277)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | nint Drilling.UI.CApp.GetForegroundWindow() |
| 접근/수식자 | Private / private, static, extern |
| 반환/값 타입 | nint |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L68-L68) | GetForegroundWindow | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MonitorFromWindow` · L278–279

[Drilling.UI/CApp.xaml.cs:278–279](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L278-L279)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | nint Drilling.UI.CApp.MonitorFromWindow(nint, uint) |
| 접근/수식자 | Private / private, static, extern |
| 반환/값 타입 | nint |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| hwnd | nint | None | False /  |
| dwFlags | uint | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetMonitorInfo` · L280–281

[Drilling.UI/CApp.xaml.cs:280–281](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L280-L281)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.CApp.GetMonitorInfo(nint, ref Drilling.UI.CApp.MONITORINFO) |
| 접근/수식자 | Private / private, static, extern |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| hMonitor | nint | None | False /  |
| lpmi | Drilling.UI.CApp.MONITORINFO | Ref | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L246-L246) | GetMonitorInfo | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsWindowEnabled` · L282–283

[Drilling.UI/CApp.xaml.cs:282–283](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L282-L283)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.CApp.IsWindowEnabled(nint) |
| 접근/수식자 | Private / private, static, extern |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:253:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| hwnd | nint | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `cbSize` · L287–287

[Drilling.UI/CApp.xaml.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L287-L287)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CApp.MONITORINFO.cbSize |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:11442:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `rcMonitor` · L288–288

[Drilling.UI/CApp.xaml.cs:288–288](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L288-L288)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CApp.RECT Drilling.UI.CApp.MONITORINFO.rcMonitor |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.CApp.RECT |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:11442:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `rcWork` · L289–289

[Drilling.UI/CApp.xaml.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L289-L289)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CApp.RECT Drilling.UI.CApp.MONITORINFO.rcWork |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.CApp.RECT |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:11442:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `dwFlags` · L290–290

[Drilling.UI/CApp.xaml.cs:290–290](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L290-L290)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | uint Drilling.UI.CApp.MONITORINFO.dwFlags |
| 접근/수식자 | Public / public |
| 반환/값 타입 | uint |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:11442:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Left` · L296–296

[Drilling.UI/CApp.xaml.cs:296–296](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L296-L296)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CApp.RECT.Left |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:11652:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Top` · L297–297

[Drilling.UI/CApp.xaml.cs:297–297](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L297-L297)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CApp.RECT.Top |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:11652:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Right` · L298–298

[Drilling.UI/CApp.xaml.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L298-L298)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CApp.RECT.Right |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:11652:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Bottom` · L299–299

[Drilling.UI/CApp.xaml.cs:299–299](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L299-L299)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CApp.RECT.Bottom |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:11652:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../annotated/Drilling.UI/CApp.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
