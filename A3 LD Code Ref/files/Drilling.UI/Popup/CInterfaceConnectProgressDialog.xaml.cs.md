# Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | c162a9b2ac08309eda8ec1bf53330fdfd1eff8444e22f2f75d5870a0e2a3fd1e |
| 파일 분류 | code |
| 원본 크기/행 | 3,273 bytes / 83 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/0874e7adb0218a51eb1a.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CInterfaceConnectProgressDialog | ClassDeclaration | 7–83 | CInterfaceConnectProgressDialog: Window |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _connect | FieldDeclaration | L9–9 | System.Func<System.IProgress<Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS>, System.Threading.CancellationToken, System.Threading.Tasks.Task<Drilling.Common.Interface.ST_INTERFACE_CONNECT_RESULT>> Drilling.UI.Popup.CInterfaceConnectProgressDialog._connect |
| _stopAfterCurrent | FieldDeclaration | L10–10 | System.Threading.CancellationTokenSource Drilling.UI.Popup.CInterfaceConnectProgressDialog._stopAfterCurrent |
| _running | FieldDeclaration | L11–11 | bool Drilling.UI.Popup.CInterfaceConnectProgressDialog._running |
| .ctor | ConstructorDeclaration | L13–18 | Drilling.UI.Popup.CInterfaceConnectProgressDialog.CInterfaceConnectProgressDialog(System.Func<System.IProgress<Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS>, System.Threading.CancellationToken, System.Threading.Tasks.Task<Drilling.Common.Interface.ST_INTERFACE_CONNECT_RESULT>>) |
| Outcome | PropertyDeclaration | L20–20 | string Drilling.UI.Popup.CInterfaceConnectProgressDialog.Outcome |
| get_Outcome | GetAccessorDeclaration | L20–20 | string Drilling.UI.Popup.CInterfaceConnectProgressDialog.Outcome.get |
| set_Outcome | SetAccessorDeclaration | L20–20 | void Drilling.UI.Popup.CInterfaceConnectProgressDialog.Outcome.set |
| Connect | MethodDeclaration | L22–57 | void Drilling.UI.Popup.CInterfaceConnectProgressDialog.Connect(object?, System.EventArgs) |
| StopClicked | MethodDeclaration | L59–65 | void Drilling.UI.Popup.CInterfaceConnectProgressDialog.StopClicked(object, RoutedEventArgs) |
| UpdateProgress | MethodDeclaration | L67–76 | void Drilling.UI.Popup.CInterfaceConnectProgressDialog.UpdateProgress(Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS) |
| OnClosing | MethodDeclaration | L78–82 | void Drilling.UI.Popup.CInterfaceConnectProgressDialog.OnClosing(System.ComponentModel.CancelEventArgs) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_connect` · L9–9

[Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.IProgress<Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS>, System.Threading.CancellationToken, System.Threading.Tasks.Task<Drilling.Common.Interface.ST_INTERFACE_CONNECT_RESULT>> Drilling.UI.Popup.CInterfaceConnectProgressDialog._connect |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<System.IProgress<Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS>, System.Threading.CancellationToken, System.Threading.Tasks.Task<Drilling.Common.Interface.ST_INTERFACE_CONNECT_RESULT>> |
| 소속 타입 | source:Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stopAfterCurrent` · L10–10

[Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource Drilling.UI.Popup.CInterfaceConnectProgressDialog._stopAfterCurrent |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.CancellationTokenSource |
| 소속 타입 | source:Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | new | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: _stopAfterCurrent = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_running` · L11–11

[Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CInterfaceConnectProgressDialog._running |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: _running = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L13–18

[Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:13–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L13-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CInterfaceConnectProgressDialog.CInterfaceConnectProgressDialog(System.Func<System.IProgress<Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS>, System.Threading.CancellationToken, System.Threading.Tasks.Task<Drilling.Common.Interface.ST_INTERFACE_CONNECT_RESULT>>) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| connect | System.Func<System.IProgress<Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS>, System.Threading.CancellationToken, System.Threading.Tasks.Task<Drilling.Common.Interface.ST_INTERFACE_CONNECT_RESULT>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuSetting.cs:415–415](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuSetting.cs#L415-L415) | new CInterfaceConnectProgressDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | InitializeComponent | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 16 | assignment | 값을 대상에 대입합니다: _connect = connect |
| 17 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ContentRendered += Connect |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Outcome` · L20–20

[Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CInterfaceConnectProgressDialog.Outcome |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Outcome` · L20–20

[Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CInterfaceConnectProgressDialog.Outcome.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Outcome` · L20–20

[Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CInterfaceConnectProgressDialog.Outcome.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Connect` · L22–57

[Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:22–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L22-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CInterfaceConnectProgressDialog.Connect(object?, System.EventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| e | System.EventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 25 | new Progress<ST_INTERFACE_CONNECT_PROGRESS> | resolved | System.Progress<Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS>.Progress(System.Action<Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS>) |
| 28 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_INTERFACE_CONNECT_RESULT> System.Threading.Tasks.Task.Run<Drilling.Common.Interface.ST_INTERFACE_CONNECT_RESULT>(System.Func<System.Threading.Tasks.Task<Drilling.Common.Interface.ST_INTERFACE_CONNECT_RESULT>?>) |
| 28 | _connect | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_INTERFACE_CONNECT_RESULT> System.Func<System.IProgress<Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS>, System.Threading.CancellationToken, System.Threading.Tasks.Task<Drilling.Common.Interface.ST_INTERFACE_CONNECT_RESULT>>.Invoke(System.IProgress<Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS>, System.Threading.CancellationToken) |
| 29 | UpdateProgress | resolved | void Drilling.UI.Popup.CInterfaceConnectProgressDialog.UpdateProgress(Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS) · Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:67 |
| 29 | new | resolved | Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS.ST_INTERFACE_CONNECT_PROGRESS(int, int, string) · Drilling.Common/Interface/CInterfaceManager.cs:2960 |
| 37 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 52 | _stopAfterCurrent.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 55 | CloseButton.Focus | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ContentRendered -= Connect |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Progress<ST_INTERFACE_CONNECT_PROGRESS>(UpdateProgress) |
| 25 | local-declaration | 지역 변수를 선언합니다: var progress = new Progress<ST_INTERFACE_CONNECT_PROGRESS>(UpdateProgress); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: progress = new Progress<ST_INTERFACE_CONNECT_PROGRESS>(UpdateProgress) |
| 26 | try | 예외 처리 범위입니다: try |
| 28 | await | 비동기 완료를 기다립니다: await Task.Run(() => _connect(progress, _stopAfterCurrent.Token)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => _connect(progress, _stopAfterCurrent.Token)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _connect(progress, _stopAfterCurrent.Token) |
| 28 | local-declaration | 지역 변수를 선언합니다: var result = await Task.Run(() => _connect(progress, _stopAfterCurrent.Token)); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: result = await Task.Run(() => _connect(progress, _stopAfterCurrent.Token)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateProgress(new(result.Total, result.Completed, "")) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(result.Total, result.Completed, "") |
| 30 | assignment | 값을 대상에 대입합니다: Outcome = result.Total == 0 ? "연결할 미연결 장비가 없습니다." : (result.Completed < result.Total ? $"중지 · 미시도 {result.Total - result.Completed:N0} · " : "") + $"연결 성공 {result.Connected:N0} · 실패 {result.Failures.Count:N0}" + (result.Skipped >  |
| 30 | conditional-expression | 조건에 따라 결과식을 선택합니다: result.Total == 0 ? "연결할 미연결 장비가 없습니다." : (result.Completed < result.Total ? $"중지 · 미시도 {result.Total - result.Completed:N0} · " : "") + $"연결 성공 {result.Connected:N0} · 실패 {result.Failures.Count:N0}" + (result.Skipped > 0 ? $" · 건 |
| 31 | conditional-expression | 조건에 따라 결과식을 선택합니다: result.Completed < result.Total ? $"중지 · 미시도 {result.Total - result.Completed:N0} · " : "" |
| 33 | conditional-expression | 조건에 따라 결과식을 선택합니다: result.Skipped > 0 ? $" · 건너뜀 {result.Skipped:N0}" : "" |
| 34 | assignment | 값을 대상에 대입합니다: CurrentDeviceText.Text = Outcome |
| 35 | if | 조건에 따라 분기합니다: if (result.Failures.Count > 0) |
| 37 | assignment | 값을 대상에 대입합니다: FailureText.Text = string.Join(Environment.NewLine, result.Failures) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(Environment.NewLine, result.Failures) |
| 38 | assignment | 값을 대상에 대입합니다: FailurePanel.Visibility = Visibility.Visible |
| 41 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 43 | assignment | 값을 대상에 대입합니다: ConnectionProgress.IsIndeterminate = false |
| 44 | assignment | 값을 대상에 대입합니다: Outcome = "일괄 연결 중 오류가 발생했습니다." |
| 45 | assignment | 값을 대상에 대입합니다: CurrentDeviceText.Text = Outcome |
| 46 | assignment | 값을 대상에 대입합니다: FailureText.Text = error.Message |
| 47 | assignment | 값을 대상에 대입합니다: FailurePanel.Visibility = Visibility.Visible |
| 49 | finally | 종료 정리 구간입니다: finally |
| 51 | assignment | 값을 대상에 대입합니다: _running = false |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _stopAfterCurrent.Dispose() |
| 53 | assignment | 값을 대상에 대입합니다: StopButton.IsEnabled = false |
| 54 | assignment | 값을 대상에 대입합니다: CloseButton.IsEnabled = true |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseButton.Focus() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Connect"]
 N0["L26 try"]
 M -->|포함| N0
 N1["L35 if"]
 N0 -->|포함| N1
 N2["L41 catch"]
 N0 -->|포함| N2
 N3["L49 finally"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopClicked` · L59–65

[Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:59–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L59-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CInterfaceConnectProgressDialog.StopClicked(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 62 | _stopAfterCurrent.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 61 | if | 조건에 따라 분기합니다: if (!_running) |
| 61 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _stopAfterCurrent.Cancel() |
| 63 | assignment | 값을 대상에 대입합니다: StopButton.Content = "중지 대기 중" |
| 64 | assignment | 값을 대상에 대입합니다: StopButton.IsEnabled = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopClicked"]
 N0["L61 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateProgress` · L67–76

[Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:67–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L67-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CInterfaceConnectProgressDialog.UpdateProgress(Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Interface.ST_INTERFACE_CONNECT_PROGRESS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L29-L29) | UpdateProgress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 71 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 69 | if | 조건에 따라 분기합니다: if (!_running) |
| 69 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 70 | assignment | 값을 대상에 대입합니다: ConnectionProgress.IsIndeterminate = false |
| 71 | assignment | 값을 대상에 대입합니다: ConnectionProgress.Maximum = Math.Max(1, value.Total) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, value.Total) |
| 72 | assignment | 값을 대상에 대입합니다: ConnectionProgress.Value = value.Completed |
| 73 | assignment | 값을 대상에 대입합니다: ProgressText.Text = $"처리 {value.Completed:N0} / {value.Total:N0}" |
| 74 | if | 조건에 따라 분기합니다: if (value.CurrentDevice.Length > 0) |
| 75 | assignment | 값을 대상에 대입합니다: CurrentDeviceText.Text = $"연결 시도 중: {value.CurrentDevice}" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateProgress"]
 N0["L69 if"]
 M -->|포함| N0
 N1["L74 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnClosing` · L78–82

[Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:78–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs#L78-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CInterfaceConnectProgressDialog.OnClosing(System.ComponentModel.CancelEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | System.ComponentModel.CancelEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 80 | base.OnClosing | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnClosing(e) |
| 81 | assignment | 값을 대상에 대입합니다: e.Cancel = true |
| 81 | if | 조건에 따라 분기합니다: if (_running) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnClosing"]
 N0["L81 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
