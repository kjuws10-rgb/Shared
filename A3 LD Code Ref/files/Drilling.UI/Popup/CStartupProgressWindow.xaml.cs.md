# Drilling.UI/Popup/CStartupProgressWindow.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | bfc3b705b01d47f2521c5c108aaa80b4f05e89e22f75c34ea3b2a508f8c10e67 |
| 파일 분류 | code |
| 원본 크기/행 | 2,987 bytes / 74 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/d12d9820e5e5e553cffa.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CStartupProgressWindow | ClassDeclaration | 9–74 | CStartupProgressWindow: Window |
| Stage | RecordDeclaration | 11–16 | Stage |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Running | PropertyDeclaration | L13–13 | bool Drilling.UI.Popup.CStartupProgressWindow.Stage.Running |
| Status | PropertyDeclaration | L14–15 | string Drilling.UI.Popup.CStartupProgressWindow.Stage.Status |
| _stages | FieldDeclaration | L18–18 | System.Collections.ObjectModel.ObservableCollection<Drilling.UI.Popup.CStartupProgressWindow.Stage> Drilling.UI.Popup.CStartupProgressWindow._stages |
| _elapsed | FieldDeclaration | L19–19 | System.Diagnostics.Stopwatch Drilling.UI.Popup.CStartupProgressWindow._elapsed |
| _timer | FieldDeclaration | L20–20 | DispatcherTimer Drilling.UI.Popup.CStartupProgressWindow._timer |
| _finished | FieldDeclaration | L21–21 | bool Drilling.UI.Popup.CStartupProgressWindow._finished |
| .ctor | ConstructorDeclaration | L23–33 | Drilling.UI.Popup.CStartupProgressWindow.CStartupProgressWindow(string[]) |
| UpdateStage | MethodDeclaration | L35–54 | void Drilling.UI.Popup.CStartupProgressWindow.UpdateStage(int, string, bool, bool) |
| Finish | MethodDeclaration | L56–67 | void Drilling.UI.Popup.CStartupProgressWindow.Finish() |
| OnClosing | MethodDeclaration | L69–73 | void Drilling.UI.Popup.CStartupProgressWindow.OnClosing(System.ComponentModel.CancelEventArgs) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Running` · L13–13

[Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CStartupProgressWindow.Stage.Running |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:247:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Status` · L14–15

[Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:14–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L14-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CStartupProgressWindow.Stage.Status |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:247:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | conditional-expression | 조건에 따라 결과식을 선택합니다: Completed ? "확인 필요" : "오류" |
| 14 | conditional-expression | 조건에 따라 결과식을 선택합니다: Warning ? (Completed ? "확인 필요" : "오류") : Completed ? "완료" : Running ? "진행 중" : "대기" |
| 15 | conditional-expression | 조건에 따라 결과식을 선택합니다: Completed ? "완료" : Running ? "진행 중" : "대기" |
| 15 | conditional-expression | 조건에 따라 결과식을 선택합니다: Running ? "진행 중" : "대기" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stages` · L18–18

[Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.ObjectModel.ObservableCollection<Drilling.UI.Popup.CStartupProgressWindow.Stage> Drilling.UI.Popup.CStartupProgressWindow._stages |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.ObjectModel.ObservableCollection<Drilling.UI.Popup.CStartupProgressWindow.Stage> |
| 소속 타입 | source:Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:186:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_elapsed` · L19–19

[Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Diagnostics.Stopwatch Drilling.UI.Popup.CStartupProgressWindow._elapsed |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Diagnostics.Stopwatch |
| 소속 타입 | source:Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:186:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.StartNew() |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: _elapsed = Stopwatch.StartNew() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_timer` · L20–20

[Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.Popup.CStartupProgressWindow._timer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:186:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | new | unresolved | None |
| 20 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | assignment | 값을 대상에 대입합니다: Interval = TimeSpan.FromSeconds(1) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { Interval = TimeSpan.FromSeconds(1) } |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(1) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: _timer = new() { Interval = TimeSpan.FromSeconds(1) } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_finished` · L21–21

[Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CStartupProgressWindow._finished |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:186:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L23–33

[Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:23–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L23-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CStartupProgressWindow.CStartupProgressWindow(string[]) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:186:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| stageNames | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CStartupProgress.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CStartupProgress.cs#L37-L37) | new CStartupProgressWindow | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 25 | InitializeComponent | unresolved | None |
| 26 | typeof(CStartupProgressWindow).Assembly.GetName | resolved · 동적 구현 선택 가능 | System.Reflection.AssemblyName System.Reflection.Assembly.GetName() |
| 27 | new ObservableCollection<Stage> | resolved | System.Collections.ObjectModel.ObservableCollection<Drilling.UI.Popup.CStartupProgressWindow.Stage>.ObservableCollection(System.Collections.Generic.IEnumerable<Drilling.UI.Popup.CStartupProgressWindow.Stage>) |
| 27 | stageNames.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Popup.CStartupProgressWindow.Stage> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.UI.Popup.CStartupProgressWindow.Stage>(System.Func<string, Drilling.UI.Popup.CStartupProgressWindow.Stage>) |
| 27 | new Stage | resolved | Drilling.UI.Popup.CStartupProgressWindow.Stage.Stage(string, string, bool, bool, bool) · Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:11 |
| 31 | _elapsed.Elapsed.ToString | resolved | string System.TimeSpan.ToString(string?) |
| 32 | _timer.Start | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 26 | assignment | 값을 대상에 대입합니다: VersionText.Text = $"SW v{typeof(CStartupProgressWindow).Assembly.GetName().Version}" |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CStartupProgressWindow).Assembly.GetName() |
| 27 | assignment | 값을 대상에 대입합니다: _stages = new ObservableCollection<Stage>(stageNames.Select(name => new Stage(name))) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ObservableCollection<Stage>(stageNames.Select(name => new Stage(name))) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stageNames.Select(name => new Stage(name)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Stage(name) |
| 28 | assignment | 값을 대상에 대입합니다: StageList.ItemsSource = _stages |
| 29 | assignment | 값을 대상에 대입합니다: StageProgress.Maximum = _stages.Count |
| 30 | assignment | 값을 대상에 대입합니다: CountText.Text = $"완료 0 / {_stages.Count}단계" |
| 31 | assignment | 값을 대상에 대입합니다: ElapsedText.Text = "경과 시간 " + _elapsed.Elapsed.ToString(@"hh\:mm\:ss") |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _elapsed.Elapsed.ToString(@"hh\:mm\:ss") |
| 31 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _timer.Tick += (_, _) => ElapsedText.Text = "경과 시간 " + _elapsed.Elapsed.ToString(@"hh\:mm\:ss") |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _timer.Start() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateStage` · L35–54

[Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:35–54](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L35-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CStartupProgressWindow.UpdateStage(int, string, bool, bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:186:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| index | int | None | False /  |
| detail | string | None | False /  |
| completed | bool | None | False /  |
| warning | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CStartupProgress.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CStartupProgress.cs#L64-L64) | .UpdateStage | False |
| [Drilling.UI/CStartupProgress.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CStartupProgress.cs#L71-L71) | .UpdateStage | False |
| [Drilling.UI/CStartupProgress.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CStartupProgress.cs#L94-L94) | .UpdateStage | False |
| [Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L39-L39) | UpdateStage | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 37 | Dispatcher.CheckAccess | unresolved | None |
| 39 | Dispatcher.InvokeAsync | unresolved | None |
| 39 | UpdateStage | resolved | void Drilling.UI.Popup.CStartupProgressWindow.UpdateStage(int, string, bool, bool) · Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:35 |
| 47 | _stages.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Popup.CStartupProgressWindow.Stage>.Count<Drilling.UI.Popup.CStartupProgressWindow.Stage>(System.Func<Drilling.UI.Popup.CStartupProgressWindow.Stage, bool>) |
| 52 | _stages.LastOrDefault | resolved | Drilling.UI.Popup.CStartupProgressWindow.Stage? System.Collections.Generic.IEnumerable<Drilling.UI.Popup.CStartupProgressWindow.Stage>.LastOrDefault<Drilling.UI.Popup.CStartupProgressWindow.Stage>(System.Func<Drilling.UI.Popup.CStartupProgressWindow.Stage, bool>) |
| 53 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.CheckAccess() |
| 37 | if | 조건에 따라 분기합니다: if (!Dispatcher.CheckAccess()) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.InvokeAsync(() => UpdateStage(index, detail, completed, warning)) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateStage(index, detail, completed, warning) |
| 40 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 42 | if | 조건에 따라 분기합니다: if (_finished &#124;&#124; (uint)index >= (uint)_stages.Count) |
| 42 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 45 | assignment | 값을 대상에 대입합니다: Started = true |
| 45 | assignment | 값을 대상에 대입합니다: Detail = detail |
| 45 | assignment | 값을 대상에 대입합니다: Completed = completed |
| 45 | assignment | 값을 대상에 대입합니다: Warning = warning |
| 45 | local-declaration | 지역 변수를 선언합니다: var current = _stages[index] with { Started = true, Detail = detail, Completed = completed, Warning = warning }; |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: current = _stages[index] with { Started = true, Detail = detail, Completed = completed, Warning = warning } |
| 46 | assignment | 값을 대상에 대입합니다: _stages[index] = current |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _stages.Count(stage => stage.Completed) |
| 47 | local-declaration | 지역 변수를 선언합니다: int count = _stages.Count(stage => stage.Completed); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: count = _stages.Count(stage => stage.Completed) |
| 48 | assignment | 값을 대상에 대입합니다: StageProgress.Value = count |
| 49 | assignment | 값을 대상에 대입합니다: PercentText.Text = $"{100.0 * count / _stages.Count:0}%" |
| 50 | assignment | 값을 대상에 대입합니다: CountText.Text = $"완료 {count} / {_stages.Count}단계" |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _stages.LastOrDefault(stage => stage.Running) |
| 52 | conditional-expression | 조건에 따라 결과식을 선택합니다: completed && !warning ? _stages.LastOrDefault(stage => stage.Running) ?? current : current |
| 52 | local-declaration | 지역 변수를 선언합니다: var active = completed && !warning ? _stages.LastOrDefault(stage => stage.Running) ?? current : current; |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: active = completed && !warning ? _stages.LastOrDefault(stage => stage.Running) ?? current : current |
| 53 | assignment | 값을 대상에 대입합니다: DetailText.Text = string.IsNullOrWhiteSpace(active.Detail) ? $"{active.Name} {active.Status}" : active.Detail |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(active.Detail) |
| 53 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(active.Detail) ? $"{active.Name} {active.Status}" : active.Detail |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateStage"]
 N0["L37 if"]
 M -->|포함| N0
 N1["L42 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Finish` · L56–67

[Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:56–67](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L56-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CStartupProgressWindow.Finish() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:186:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CStartupProgress.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CStartupProgress.cs#L100-L100) | .Finish | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 58 | Dispatcher.CheckAccess | unresolved | None |
| 60 | Dispatcher.InvokeAsync | unresolved | None |
| 65 | _timer.Stop | unresolved | None |
| 66 | Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.CheckAccess() |
| 58 | if | 조건에 따라 분기합니다: if (!Dispatcher.CheckAccess()) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.InvokeAsync(Finish) |
| 61 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 63 | if | 조건에 따라 분기합니다: if (_finished) |
| 63 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 64 | assignment | 값을 대상에 대입합니다: _finished = true |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _timer.Stop() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Finish"]
 N0["L58 if"]
 M -->|포함| N0
 N1["L63 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnClosing` · L69–73

[Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:69–73](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L69-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CStartupProgressWindow.OnClosing(System.ComponentModel.CancelEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:186:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | System.ComponentModel.CancelEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 71 | base.OnClosing | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnClosing(e) |
| 72 | assignment | 값을 대상에 대입합니다: e.Cancel = true |
| 72 | if | 조건에 따라 분기합니다: if (!_finished) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnClosing"]
 N0["L72 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
