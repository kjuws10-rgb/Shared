# Drilling.UI/CApp.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 7bddab5e400732566cf292292e43bd33cd2317d9c744772e52d79b990e8b82a4 |
| 파일 분류 | code |
| 원본 크기/행 | 9,343 bytes / 254 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../diagrams/files/cc7cc73a19ba72076588.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CApp | ClassDeclaration | 9–254 | CApp: Application |
| MONITORINFO | StructDeclaration | 237–244 | MONITORINFO |
| RECT | StructDeclaration | 246–253 | RECT |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| MonitorDefaultToNearest | FieldDeclaration | L11–11 | uint Drilling.UI.CApp.MonitorDefaultToNearest |
| _monitorFitTimer | FieldDeclaration | L12–12 | DispatcherTimer Drilling.UI.CApp._monitorFitTimer |
| _focusTrackedWindows | FieldDeclaration | L13–13 | System.Collections.Generic.HashSet<Window> Drilling.UI.CApp._focusTrackedWindows |
| _lastActiveWindow | FieldDeclaration | L14–14 | Window? Drilling.UI.CApp._lastActiveWindow |
| _isFittingMainWindow | FieldDeclaration | L15–15 | bool Drilling.UI.CApp._isFittingMainWindow |
| _rootView | FieldDeclaration | L16–16 | Drilling.UI.CRootView? Drilling.UI.CApp._rootView |
| .ctor | ConstructorDeclaration | L17–23 | Drilling.UI.CApp.CApp() |
| OnStartup | MethodDeclaration | L25–50 | void Drilling.UI.CApp.OnStartup(StartupEventArgs) |
| OnExit | MethodDeclaration | L52–56 | void Drilling.UI.CApp.OnExit(ExitEventArgs) |
| RegisterPopupFocusRestore | MethodDeclaration | L58–63 | void Drilling.UI.CApp.RegisterPopupFocusRestore() |
| TrackWindowFocus | MethodDeclaration | L65–95 | void Drilling.UI.CApp.TrackWindowFocus(Window) |
| RememberActivation | LocalFunctionStatement | L72–77 | void RememberActivation(object?, System.EventArgs) |
| RestorePopupFocus | MethodDeclaration | L97–102 | void Drilling.UI.CApp.RestorePopupFocus(Window?, Window?) |
| GetPopupFocusTarget | MethodDeclaration | L104–113 | Window? Drilling.UI.CApp.GetPopupFocusTarget(Window, Window?, Window?) |
| CanReceivePopupFocus | MethodDeclaration | L115–122 | bool Drilling.UI.CApp.CanReceivePopupFocus(Window?) |
| RegisterExceptionHandlers | MethodDeclaration | L124–144 | void Drilling.UI.CApp.RegisterExceptionHandlers() |
| HandleUnhandledException | LocalFunctionStatement | L131–135 | void HandleUnhandledException(object, System.UnhandledExceptionEventArgs) |
| HandleUnobservedTaskException | LocalFunctionStatement | L138–141 | void HandleUnobservedTaskException(object?, System.Threading.Tasks.UnobservedTaskExceptionEventArgs) |
| ConfigureMainWindowBounds | MethodDeclaration | L146–165 | void Drilling.UI.CApp.ConfigureMainWindowBounds(Window) |
| ScheduleMainWindowFit | MethodDeclaration | L167–176 | void Drilling.UI.CApp.ScheduleMainWindowFit(Window) |
| FitMainWindowToCurrentMonitor | MethodDeclaration | L178–229 | void Drilling.UI.CApp.FitMainWindowToCurrentMonitor(Window) |
| MonitorFromWindow | MethodDeclaration | L231–232 | nint Drilling.UI.CApp.MonitorFromWindow(nint, uint) |
| GetMonitorInfo | MethodDeclaration | L233–234 | bool Drilling.UI.CApp.GetMonitorInfo(nint, ref Drilling.UI.CApp.MONITORINFO) |
| IsWindowEnabled | MethodDeclaration | L235–236 | bool Drilling.UI.CApp.IsWindowEnabled(nint) |
| cbSize | FieldDeclaration | L240–240 | int Drilling.UI.CApp.MONITORINFO.cbSize |
| rcMonitor | FieldDeclaration | L241–241 | Drilling.UI.CApp.RECT Drilling.UI.CApp.MONITORINFO.rcMonitor |
| rcWork | FieldDeclaration | L242–242 | Drilling.UI.CApp.RECT Drilling.UI.CApp.MONITORINFO.rcWork |
| dwFlags | FieldDeclaration | L243–243 | uint Drilling.UI.CApp.MONITORINFO.dwFlags |
| Left | FieldDeclaration | L249–249 | int Drilling.UI.CApp.RECT.Left |
| Top | FieldDeclaration | L250–250 | int Drilling.UI.CApp.RECT.Top |
| Right | FieldDeclaration | L251–251 | int Drilling.UI.CApp.RECT.Right |
| Bottom | FieldDeclaration | L252–252 | int Drilling.UI.CApp.RECT.Bottom |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `MonitorDefaultToNearest` · L11–11

[Drilling.UI/CApp.xaml.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | uint Drilling.UI.CApp.MonitorDefaultToNearest |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | uint |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: MonitorDefaultToNearest = 0x00000002 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_monitorFitTimer` · L12–12

[Drilling.UI/CApp.xaml.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.CApp._monitorFitTimer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_focusTrackedWindows` · L13–13

[Drilling.UI/CApp.xaml.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<Window> Drilling.UI.CApp._focusTrackedWindows |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.HashSet<Window> |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: _focusTrackedWindows = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastActiveWindow` · L14–14

[Drilling.UI/CApp.xaml.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Window? Drilling.UI.CApp._lastActiveWindow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Window? |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_isFittingMainWindow` · L15–15

[Drilling.UI/CApp.xaml.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.CApp._isFittingMainWindow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_rootView` · L16–16

[Drilling.UI/CApp.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CRootView? Drilling.UI.CApp._rootView |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.CRootView? |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L17–23

[Drilling.UI/CApp.xaml.cs:17–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L17-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CApp.CApp() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | new DispatcherTimer | unresolved | None |
| 21 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | assignment | 값을 대상에 대입합니다: _monitorFitTimer = new DispatcherTimer { Interval = TimeSpan.FromMilliseconds(450) } |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer { Interval = TimeSpan.FromMilliseconds(450) } |
| 21 | assignment | 값을 대상에 대입합니다: Interval = TimeSpan.FromMilliseconds(450) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(450) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnStartup` · L25–50

[Drilling.UI/CApp.xaml.cs:25–50](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L25-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.OnStartup(StartupEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | StartupEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 27 | RegisterExceptionHandlers | resolved | void Drilling.UI.CApp.RegisterExceptionHandlers() · Drilling.UI/CApp.xaml.cs:124 |
| 28 | RegisterPopupFocusRestore | resolved | void Drilling.UI.CApp.RegisterPopupFocusRestore() · Drilling.UI/CApp.xaml.cs:58 |
| 31 | CAppStartup.GetConfigRoot | resolved | string Drilling.UI.CAppStartup.GetConfigRoot() · Drilling.UI/CAppStartup.cs:122 |
| 32 | CProgramOpenLog.UseConfigRoot | resolved | void Drilling.Common.Log.CProgramOpenLog.UseConfigRoot(string) · Drilling.Common/Log/CLogManager.cs:1516 |
| 33 | base.OnStartup | unresolved | None |
| 34 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1535 |
| 35 | LoadComponent | unresolved | None |
| 35 | new Uri | resolved | System.Uri.Uri(string, System.UriKind) |
| 36 | CAppStartup.CreateMainViewModel | resolved | Drilling.UI.CRootView Drilling.UI.CAppStartup.CreateMainViewModel(string) · Drilling.UI/CAppStartup.cs:16 |
| 38 | ConfigureMainWindowBounds | resolved | void Drilling.UI.CApp.ConfigureMainWindowBounds(Window) · Drilling.UI/CApp.xaml.cs:146 |
| 40 | window.Show | unresolved | None |
| 41 | _rootView.StartProtectWindowRequestNotice | resolved | void Drilling.UI.CRootView.StartProtectWindowRequestNotice(Window) · Drilling.UI/CRootView.cs:3211 |
| 42 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1535 |
| 46 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, System.Exception) · Drilling.Common/Log/CLogManager.cs:1530 |
| 47 | MessageBox.Show | unresolved | None |
| 48 | Shutdown | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RegisterExceptionHandlers() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RegisterPopupFocusRestore() |
| 29 | try | 예외 처리 범위입니다: try |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAppStartup.GetConfigRoot() |
| 31 | local-declaration | 지역 변수를 선언합니다: var configRoot = CAppStartup.GetConfigRoot(); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: configRoot = CAppStartup.GetConfigRoot() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.UseConfigRoot(configRoot) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnStartup(e) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("PROGRAM_OPEN", "Application startup started.") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadComponent(new Uri("CRootView.xaml", UriKind.Relative)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Uri("CRootView.xaml", UriKind.Relative) |
| 35 | local-declaration | 지역 변수를 선언합니다: var window = (Window)LoadComponent(new Uri("CRootView.xaml", UriKind.Relative)); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: window = (Window)LoadComponent(new Uri("CRootView.xaml", UriKind.Relative)) |
| 36 | assignment | 값을 대상에 대입합니다: _rootView = CAppStartup.CreateMainViewModel(configRoot) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAppStartup.CreateMainViewModel(configRoot) |
| 37 | assignment | 값을 대상에 대입합니다: window.DataContext = _rootView |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfigureMainWindowBounds(window) |
| 39 | assignment | 값을 대상에 대입합니다: MainWindow = window |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _rootView.StartProtectWindowRequestNotice(window) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("PROGRAM_OPEN", "Main window opened.") |
| 44 | catch | 지정 예외를 처리합니다: catch (Exception exception) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("PROGRAM_OPEN_FAILED", exception) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show($"프로그램을 시작하지 못했습니다.{Environment.NewLine}{exception.Message}{Environment.NewLine}{Environment.NewLine}로그: {CProgramOpenLog.LogPath}", "Laser Drilling", MessageBoxButton.OK, MessageBoxImage.Error) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Shutdown(-1) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnStartup"]
 N0["L29 try"]
 M -->|포함| N0
 N1["L44 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnExit` · L52–56

[Drilling.UI/CApp.xaml.cs:52–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L52-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.OnExit(ExitEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | ExitEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 54 | .StopAutomationStatusAcquisition | resolved | void Drilling.UI.CRootView.StopAutomationStatusAcquisition() · Drilling.UI/CRootView.cs:275 |
| 55 | base.OnExit | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .StopAutomationStatusAcquisition() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnExit(e) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RegisterPopupFocusRestore` · L58–63

[Drilling.UI/CApp.xaml.cs:58–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L58-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.RegisterPopupFocusRestore() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L28-L28) | RegisterPopupFocusRestore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 58 | EventManager.RegisterClassHandler | unresolved | None |
| 59 | new RoutedEventHandler | unresolved | None |
| 61 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 62 | TrackWindowFocus | resolved | void Drilling.UI.CApp.TrackWindowFocus(Window) · Drilling.UI/CApp.xaml.cs:65 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EventManager.RegisterClassHandler(typeof(Window), FrameworkElement.LoadedEvent, new RoutedEventHandler((sender, args) => { if (sender is Window window && ReferenceEquals(window, args.OriginalSource)) TrackWindowFocus(win… |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventHandler((sender, args) => { if (sender is Window window && ReferenceEquals(window, args.OriginalSource)) TrackWindowFocus(window); }) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(window, args.OriginalSource) |
| 61 | if | 조건에 따라 분기합니다: if (sender is Window window && ReferenceEquals(window, args.OriginalSource)) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TrackWindowFocus(window) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RegisterPopupFocusRestore"]
 N0["L61 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TrackWindowFocus` · L65–95

[Drilling.UI/CApp.xaml.cs:65–95](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L65-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.TrackWindowFocus(Window) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| window | Window | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L62-L62) | TrackWindowFocus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 67 | _focusTrackedWindows.Add | resolved | bool System.Collections.Generic.HashSet<Window>.Add(Window) |
| 80 | RememberActivation | candidate | OverloadResolutionFailure |
| 83 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 88 | _focusTrackedWindows.Remove | resolved | bool System.Collections.Generic.HashSet<Window>.Remove(Window) |
| 89 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 93 | Dispatcher.BeginInvoke | unresolved | None |
| 93 | RestorePopupFocus | resolved | void Drilling.UI.CApp.RestorePopupFocus(Window?, Window?) · Drilling.UI/CApp.xaml.cs:97 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _focusTrackedWindows.Add(window) |
| 67 | if | 조건에 따라 분기합니다: if (!_focusTrackedWindows.Add(window)) |
| 67 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 69 | local-declaration | 지역 변수를 선언합니다: Window? previous = null; |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: previous = null |
| 70 | local-declaration | 지역 변수를 선언합니다: Window? owner = null; |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: owner = null |
| 71 | local-declaration | 지역 변수를 선언합니다: var restore = false; |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: restore = false |
| 79 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.Activated += RememberActivation |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RememberActivation(window, EventArgs.Empty) |
| 80 | if | 조건에 따라 분기합니다: if (window.IsActive) |
| 81 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.Closing += (_, _) => { restore = !ReferenceEquals(window, MainWindow) && window.IsActive; owner = window.Owner; } |
| 83 | assignment | 값을 대상에 대입합니다: restore = !ReferenceEquals(window, MainWindow) && window.IsActive |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(window, MainWindow) |
| 84 | assignment | 값을 대상에 대입합니다: owner = window.Owner |
| 86 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.Closed += (_, _) => { _focusTrackedWindows.Remove(window); if (ReferenceEquals(_lastActiveWindow, window)) _lastActiveWindow = null; if (!restore &#124;&#124; Dispatcher.HasShutdownStarted) return; // ShowDialog releases the native o |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _focusTrackedWindows.Remove(window) |
| 89 | assignment | 값을 대상에 대입합니다: _lastActiveWindow = null |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_lastActiveWindow, window) |
| 89 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_lastActiveWindow, window)) |
| 90 | if | 조건에 따라 분기합니다: if (!restore &#124;&#124; Dispatcher.HasShutdownStarted) |
| 90 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Input, () => RestorePopupFocus(previous, owner)) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestorePopupFocus(previous, owner) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TrackWindowFocus"]
 N0["L67 if"]
 M -->|포함| N0
 N1["L80 if"]
 M -->|포함| N1
 N2["L89 if"]
 M -->|포함| N2
 N3["L90 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `RememberActivation` · L72–77

[Drilling.UI/CApp.xaml.cs:72–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L72-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void RememberActivation(object?, System.EventArgs) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| args | System.EventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 74 | ReferenceEquals | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_lastActiveWindow, window) |
| 74 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_lastActiveWindow, window)) |
| 74 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 75 | assignment | 값을 대상에 대입합니다: previous = _lastActiveWindow |
| 76 | assignment | 값을 대상에 대입합니다: _lastActiveWindow = window |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RememberActivation"]
 N0["L74 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestorePopupFocus` · L97–102

[Drilling.UI/CApp.xaml.cs:97–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L97-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.RestorePopupFocus(Window?, Window?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| previous | Window? | None | False /  |
| owner | Window? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L93-L93) | RestorePopupFocus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 101 | GetPopupFocusTarget | candidate | OverloadResolutionFailure |
| 101 | .Activate | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 99 | if | 조건에 따라 분기합니다: if (MainWindow is not { IsVisible: true } main &#124;&#124; Dispatcher.HasShutdownStarted) |
| 99 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPopupFocusTarget(main, previous, owner) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Activate() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestorePopupFocus"]
 N0["L99 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPopupFocusTarget` · L104–113

[Drilling.UI/CApp.xaml.cs:104–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L104-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Window? Drilling.UI.CApp.GetPopupFocusTarget(Window, Window?, Window?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Window? |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| main | Window | None | False /  |
| previous | Window? | None | False /  |
| owner | Window? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 107 | Windows.OfType<Window>() .FirstOrDefault | unresolved | None |
| 107 | Windows.OfType<Window> | unresolved | None |
| 108 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 108 | CanReceivePopupFocus | candidate | OverloadResolutionFailure |
| 110 | CanReceivePopupFocus | resolved | bool Drilling.UI.CApp.CanReceivePopupFocus(Window?) · Drilling.UI/CApp.xaml.cs:115 |
| 111 | CanReceivePopupFocus | resolved | bool Drilling.UI.CApp.CanReceivePopupFocus(Window?) · Drilling.UI/CApp.xaml.cs:115 |
| 112 | CanReceivePopupFocus | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Windows.OfType<Window>() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Windows.OfType<Window>() .FirstOrDefault(window => !ReferenceEquals(window, main) && window.IsActive && CanReceivePopupFocus(window)) |
| 107 | local-declaration | 지역 변수를 선언합니다: var activePopup = Windows.OfType<Window>() .FirstOrDefault(window => !ReferenceEquals(window, main) && window.IsActive && CanReceivePopupFocus(window)); |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: activePopup = Windows.OfType<Window>() .FirstOrDefault(window => !ReferenceEquals(window, main) && window.IsActive && CanReceivePopupFocus(window)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(window, main) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanReceivePopupFocus(window) |
| 109 | if | 조건에 따라 분기합니다: if (activePopup is not null) |
| 109 | return | 호출자에게 값 또는 제어를 반환합니다: return activePopup; |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanReceivePopupFocus(previous) |
| 110 | if | 조건에 따라 분기합니다: if (CanReceivePopupFocus(previous)) |
| 110 | return | 호출자에게 값 또는 제어를 반환합니다: return previous; |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanReceivePopupFocus(owner) |
| 111 | if | 조건에 따라 분기합니다: if (CanReceivePopupFocus(owner)) |
| 111 | return | 호출자에게 값 또는 제어를 반환합니다: return owner; |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanReceivePopupFocus(main) |
| 112 | conditional-expression | 조건에 따라 결과식을 선택합니다: CanReceivePopupFocus(main) ? main : null |
| 112 | return | 호출자에게 값 또는 제어를 반환합니다: return CanReceivePopupFocus(main) ? main : null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetPopupFocusTarget"]
 N0["L109 if"]
 M -->|포함| N0
 N1["L110 if"]
 M -->|포함| N1
 N2["L111 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CanReceivePopupFocus` · L115–122

[Drilling.UI/CApp.xaml.cs:115–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L115-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.CApp.CanReceivePopupFocus(Window?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| window | Window? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L110-L110) | CanReceivePopupFocus | False |
| [Drilling.UI/CApp.xaml.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L111-L111) | CanReceivePopupFocus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 120 | new WindowInteropHelper | unresolved | None |
| 121 | IsWindowEnabled | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 117 | if | 조건에 따라 분기합니다: if (window is not { IsVisible: true, IsEnabled: true } &#124;&#124; window.WindowState == WindowState.Minimized) |
| 118 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new WindowInteropHelper(window) |
| 120 | local-declaration | 지역 변수를 선언합니다: var handle = new WindowInteropHelper(window).Handle; |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: handle = new WindowInteropHelper(window).Handle |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsWindowEnabled(handle) |
| 121 | return | 호출자에게 값 또는 제어를 반환합니다: return handle != IntPtr.Zero && IsWindowEnabled(handle); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CanReceivePopupFocus"]
 N0["L117 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RegisterExceptionHandlers` · L124–144

[Drilling.UI/CApp.xaml.cs:124–144](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L124-L144)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.RegisterExceptionHandlers() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L27-L27) | RegisterExceptionHandlers | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 128 | CProgramOpenLog.Write | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 126 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: DispatcherUnhandledException += (_, args) => { CProgramOpenLog.Write("DISPATCHER_UNHANDLED", args.Exception); args.Handled = true; } |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("DISPATCHER_UNHANDLED", args.Exception) |
| 129 | assignment | 값을 대상에 대입합니다: args.Handled = true |
| 137 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: AppDomain.CurrentDomain.UnhandledException += HandleUnhandledException |
| 143 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: TaskScheduler.UnobservedTaskException += HandleUnobservedTaskException |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `HandleUnhandledException` · L131–135

[Drilling.UI/CApp.xaml.cs:131–135](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L131-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void HandleUnhandledException(object, System.UnhandledExceptionEventArgs) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| arg0 | object | None | False /  |
| args | System.UnhandledExceptionEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 134 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1535 |
| 134 | .ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 134 | .ToString | resolved · 동적 구현 선택 가능 | string? object.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 133 | local-declaration | 지역 변수를 선언합니다: var exception = args.ExceptionObject as Exception; |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: exception = args.ExceptionObject as Exception |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("APPDOMAIN_UNHANDLED", exception?.ToString() ?? args.ExceptionObject?.ToString() ?? "Unknown unhandled exception.") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `HandleUnobservedTaskException` · L138–141

[Drilling.UI/CApp.xaml.cs:138–141](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L138-L141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void HandleUnobservedTaskException(object?, System.Threading.Tasks.UnobservedTaskExceptionEventArgs) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| arg0 | object? | None | False /  |
| args | System.Threading.Tasks.UnobservedTaskExceptionEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 140 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, System.Exception) · Drilling.Common/Log/CLogManager.cs:1530 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("TASK_UNOBSERVED", args.Exception) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConfigureMainWindowBounds` · L146–165

[Drilling.UI/CApp.xaml.cs:146–165](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L146-L165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.ConfigureMainWindowBounds(Window) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| window | Window | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L38-L38) | ConfigureMainWindowBounds | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 153 | _monitorFitTimer.Stop | unresolved | None |
| 156 | ScheduleMainWindowFit | resolved | void Drilling.UI.CApp.ScheduleMainWindowFit(Window) · Drilling.UI/CApp.xaml.cs:167 |
| 160 | FitMainWindowToCurrentMonitor | resolved | void Drilling.UI.CApp.FitMainWindowToCurrentMonitor(Window) · Drilling.UI/CApp.xaml.cs:178 |
| 162 | FitMainWindowToCurrentMonitor | resolved | void Drilling.UI.CApp.FitMainWindowToCurrentMonitor(Window) · Drilling.UI/CApp.xaml.cs:178 |
| 163 | ScheduleMainWindowFit | resolved | void Drilling.UI.CApp.ScheduleMainWindowFit(Window) · Drilling.UI/CApp.xaml.cs:167 |
| 164 | ScheduleMainWindowFit | resolved | void Drilling.UI.CApp.ScheduleMainWindowFit(Window) · Drilling.UI/CApp.xaml.cs:167 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 148 | assignment | 값을 대상에 대입합니다: window.ResizeMode = ResizeMode.CanMinimize |
| 149 | assignment | 값을 대상에 대입합니다: window.WindowStartupLocation = WindowStartupLocation.CenterScreen |
| 150 | assignment | 값을 대상에 대입합니다: window.WindowState = WindowState.Maximized |
| 151 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _monitorFitTimer.Tick += (_, _) => { _monitorFitTimer.Stop(); if (Mouse.LeftButton == MouseButtonState.Pressed) { ScheduleMainWindowFit(window); return; } FitMainWindowToCurrentMonitor(window); } |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _monitorFitTimer.Stop() |
| 154 | if | 조건에 따라 분기합니다: if (Mouse.LeftButton == MouseButtonState.Pressed) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleMainWindowFit(window) |
| 157 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FitMainWindowToCurrentMonitor(window) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FitMainWindowToCurrentMonitor(window) |
| 162 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.SourceInitialized += (_, _) => FitMainWindowToCurrentMonitor(window) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleMainWindowFit(window) |
| 163 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.LocationChanged += (_, _) => ScheduleMainWindowFit(window) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScheduleMainWindowFit(window) |
| 164 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.StateChanged += (_, _) => ScheduleMainWindowFit(window) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ConfigureMainWindowBounds"]
 N0["L154 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScheduleMainWindowFit` · L167–176

[Drilling.UI/CApp.xaml.cs:167–176](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L167-L176)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.ScheduleMainWindowFit(Window) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| window | Window | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L156-L156) | ScheduleMainWindowFit | False |
| [Drilling.UI/CApp.xaml.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L163-L163) | ScheduleMainWindowFit | False |
| [Drilling.UI/CApp.xaml.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L164-L164) | ScheduleMainWindowFit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 174 | _monitorFitTimer.Stop | unresolved | None |
| 175 | _monitorFitTimer.Start | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 169 | if | 조건에 따라 분기합니다: if (_isFittingMainWindow &#124;&#124; window.WindowState == WindowState.Minimized) |
| 171 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _monitorFitTimer.Stop() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _monitorFitTimer.Start() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScheduleMainWindowFit"]
 N0["L169 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FitMainWindowToCurrentMonitor` · L178–229

[Drilling.UI/CApp.xaml.cs:178–229](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L178-L229)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CApp.FitMainWindowToCurrentMonitor(Window) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| window | Window | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L160-L160) | FitMainWindowToCurrentMonitor | False |
| [Drilling.UI/CApp.xaml.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L162-L162) | FitMainWindowToCurrentMonitor | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 185 | new WindowInteropHelper | unresolved | None |
| 191 | MonitorFromWindow | candidate | OverloadResolutionFailure |
| 197 | new MONITORINFO | resolved | Drilling.UI.CApp.MONITORINFO.MONITORINFO() · Drilling.UI/CApp.xaml.cs:238 |
| 199 | Marshal.SizeOf<MONITORINFO> | resolved | int System.Runtime.InteropServices.Marshal.SizeOf<Drilling.UI.CApp.MONITORINFO>() |
| 201 | GetMonitorInfo | resolved | bool Drilling.UI.CApp.GetMonitorInfo(nint, ref Drilling.UI.CApp.MONITORINFO) · Drilling.UI/CApp.xaml.cs:233 |
| 206 | PresentationSource.FromVisual | unresolved | None |
| 213 | transform.Value.Transform | unresolved | None |
| 213 | new Point | unresolved | None |
| 214 | transform.Value.Transform | unresolved | None |
| 214 | new Point | unresolved | None |
| 221 | Math.Max | candidate | OverloadResolutionFailure |
| 222 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 180 | if | 조건에 따라 분기합니다: if (_isFittingMainWindow &#124;&#124; window.WindowState == WindowState.Minimized) |
| 182 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new WindowInteropHelper(window) |
| 185 | local-declaration | 지역 변수를 선언합니다: var handle = new WindowInteropHelper(window).Handle; |
| 185 | variable-initializer | 변수의 초기값을 지정합니다: handle = new WindowInteropHelper(window).Handle |
| 186 | if | 조건에 따라 분기합니다: if (handle == IntPtr.Zero) |
| 188 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorFromWindow(handle, MonitorDefaultToNearest) |
| 191 | local-declaration | 지역 변수를 선언합니다: var monitor = MonitorFromWindow(handle, MonitorDefaultToNearest); |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: monitor = MonitorFromWindow(handle, MonitorDefaultToNearest) |
| 192 | if | 조건에 따라 분기합니다: if (monitor == IntPtr.Zero) |
| 194 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MONITORINFO { cbSize = Marshal.SizeOf<MONITORINFO>() } |
| 197 | local-declaration | 지역 변수를 선언합니다: var monitorInfo = new MONITORINFO { cbSize = Marshal.SizeOf<MONITORINFO>() }; |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: monitorInfo = new MONITORINFO { cbSize = Marshal.SizeOf<MONITORINFO>() } |
| 199 | assignment | 값을 대상에 대입합니다: cbSize = Marshal.SizeOf<MONITORINFO>() |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Marshal.SizeOf<MONITORINFO>() |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetMonitorInfo(monitor, ref monitorInfo) |
| 201 | if | 조건에 따라 분기합니다: if (!GetMonitorInfo(monitor, ref monitorInfo)) |
| 203 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PresentationSource.FromVisual(window) |
| 206 | local-declaration | 지역 변수를 선언합니다: var source = PresentationSource.FromVisual(window); |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: source = PresentationSource.FromVisual(window) |
| 207 | local-declaration | 지역 변수를 선언합니다: var transform = source?.CompositionTarget?.TransformFromDevice; |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: transform = source?.CompositionTarget?.TransformFromDevice |
| 208 | if | 조건에 따라 분기합니다: if (transform is null) |
| 210 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: transform.Value.Transform(new Point(monitorInfo.rcWork.Left, monitorInfo.rcWork.Top)) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(monitorInfo.rcWork.Left, monitorInfo.rcWork.Top) |
| 213 | local-declaration | 지역 변수를 선언합니다: var topLeft = transform.Value.Transform(new Point(monitorInfo.rcWork.Left, monitorInfo.rcWork.Top)); |
| 213 | variable-initializer | 변수의 초기값을 지정합니다: topLeft = transform.Value.Transform(new Point(monitorInfo.rcWork.Left, monitorInfo.rcWork.Top)) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: transform.Value.Transform(new Point(monitorInfo.rcWork.Right, monitorInfo.rcWork.Bottom)) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(monitorInfo.rcWork.Right, monitorInfo.rcWork.Bottom) |
| 214 | local-declaration | 지역 변수를 선언합니다: var bottomRight = transform.Value.Transform(new Point(monitorInfo.rcWork.Right, monitorInfo.rcWork.Bottom)); |
| 214 | variable-initializer | 변수의 초기값을 지정합니다: bottomRight = transform.Value.Transform(new Point(monitorInfo.rcWork.Right, monitorInfo.rcWork.Bottom)) |
| 215 | try | 예외 처리 범위입니다: try |
| 217 | assignment | 값을 대상에 대입합니다: _isFittingMainWindow = true |
| 218 | assignment | 값을 대상에 대입합니다: window.WindowState = WindowState.Normal |
| 219 | assignment | 값을 대상에 대입합니다: window.Left = topLeft.X |
| 220 | assignment | 값을 대상에 대입합니다: window.Top = topLeft.Y |
| 221 | assignment | 값을 대상에 대입합니다: window.Width = Math.Max(1, bottomRight.X - topLeft.X) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, bottomRight.X - topLeft.X) |
| 222 | assignment | 값을 대상에 대입합니다: window.Height = Math.Max(1, bottomRight.Y - topLeft.Y) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, bottomRight.Y - topLeft.Y) |
| 223 | assignment | 값을 대상에 대입합니다: window.WindowState = WindowState.Maximized |
| 225 | finally | 종료 정리 구간입니다: finally |
| 227 | assignment | 값을 대상에 대입합니다: _isFittingMainWindow = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FitMainWindowToCurrentMonitor"]
 N0["L180 if"]
 M -->|포함| N0
 N1["L186 if"]
 M -->|포함| N1
 N2["L192 if"]
 M -->|포함| N2
 N3["L201 if"]
 M -->|포함| N3
 N4["L208 if"]
 M -->|포함| N4
 N5["L215 try"]
 M -->|포함| N5
 N6["L225 finally"]
 N5 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MonitorFromWindow` · L231–232

[Drilling.UI/CApp.xaml.cs:231–232](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L231-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | nint Drilling.UI.CApp.MonitorFromWindow(nint, uint) |
| 접근/수식자 | Private / private, static, extern |
| 반환/값 타입 | nint |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| hwnd | nint | None | False /  |
| dwFlags | uint | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetMonitorInfo` · L233–234

[Drilling.UI/CApp.xaml.cs:233–234](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L233-L234)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.CApp.GetMonitorInfo(nint, ref Drilling.UI.CApp.MONITORINFO) |
| 접근/수식자 | Private / private, static, extern |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| hMonitor | nint | None | False /  |
| lpmi | Drilling.UI.CApp.MONITORINFO | Ref | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L201-L201) | GetMonitorInfo | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsWindowEnabled` · L235–236

[Drilling.UI/CApp.xaml.cs:235–236](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L235-L236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.CApp.IsWindowEnabled(nint) |
| 접근/수식자 | Private / private, static, extern |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| hwnd | nint | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `cbSize` · L240–240

[Drilling.UI/CApp.xaml.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L240-L240)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CApp.MONITORINFO.cbSize |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:8911:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `rcMonitor` · L241–241

[Drilling.UI/CApp.xaml.cs:241–241](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L241-L241)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CApp.RECT Drilling.UI.CApp.MONITORINFO.rcMonitor |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.CApp.RECT |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:8911:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `rcWork` · L242–242

[Drilling.UI/CApp.xaml.cs:242–242](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L242-L242)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CApp.RECT Drilling.UI.CApp.MONITORINFO.rcWork |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.CApp.RECT |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:8911:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `dwFlags` · L243–243

[Drilling.UI/CApp.xaml.cs:243–243](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L243-L243)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | uint Drilling.UI.CApp.MONITORINFO.dwFlags |
| 접근/수식자 | Public / public |
| 반환/값 타입 | uint |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:8911:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Left` · L249–249

[Drilling.UI/CApp.xaml.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L249-L249)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CApp.RECT.Left |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:9121:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Top` · L250–250

[Drilling.UI/CApp.xaml.cs:250–250](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L250-L250)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CApp.RECT.Top |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:9121:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Right` · L251–251

[Drilling.UI/CApp.xaml.cs:251–251](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L251-L251)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CApp.RECT.Right |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:9121:StructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Bottom` · L252–252

[Drilling.UI/CApp.xaml.cs:252–252](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L252-L252)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CApp.RECT.Bottom |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CApp.xaml.cs:9121:StructDeclaration |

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
