# tests/ManualInspection/PerformanceHarness/Program.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 8d0d11e755fb0cef43a5d832fa7ef1f156bb04942edaffd5f6931a6ca125b1bf |
| 파일 분류 | code |
| 원본 크기/행 | 12,522 bytes / 131 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/f8ba5321b1986dccb7f5.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 13–131 | Program |
| Sample | RecordDeclaration | 90–90 | Sample |
| Heartbeat | ClassDeclaration | 91–105 | Heartbeat:IDisposable |
| ImmediateBackend | ClassDeclaration | 106–130 | ImmediateBackend:IManualInspectionBackend |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Cases | FieldDeclaration | L15–15 | System.Collections.Generic.List<object> Program.Cases |
| JsonOptions | FieldDeclaration | L16–16 | System.Text.Json.JsonSerializerOptions Program.JsonOptions |
| ForceCheckpointDue | FieldDeclaration | L17–17 | bool Program.ForceCheckpointDue |
| Main | MethodDeclaration | L18–26 | int Program.Main(string[]) |
| Run | MethodDeclaration | L27–56 | System.Threading.Tasks.Task<int> Program.Run(string[]) |
| RunSize | MethodDeclaration | L57–78 | System.Threading.Tasks.Task Program.RunSize(int, int, bool) |
| Timed | MethodDeclaration | L79–88 | System.Threading.Tasks.Task<Program.Sample> Program.Timed(string, System.Func<System.Threading.Tasks.Task>) |
| Require | MethodDeclaration | L89–89 | void Program.Require(bool, string) |
| timer | FieldDeclaration | L93–93 | System.Threading.Timer? Program.Heartbeat.timer |
| pending | FieldDeclaration | L93–93 | int Program.Heartbeat.pending |
| stopped | FieldDeclaration | L93–93 | bool Program.Heartbeat.stopped |
| last | FieldDeclaration | L93–93 | long Program.Heartbeat.last |
| gap | FieldDeclaration | L93–93 | double Program.Heartbeat.gap |
| delay | FieldDeclaration | L93–93 | double Program.Heartbeat.delay |
| MaxGapMs | PropertyDeclaration | L94–94 | double Program.Heartbeat.MaxGapMs |
| MaxQueueDelayMs | PropertyDeclaration | L94–94 | double Program.Heartbeat.MaxQueueDelayMs |
| Pulses | PropertyDeclaration | L94–94 | int Program.Heartbeat.Pulses |
| get_Pulses | GetAccessorDeclaration | L94–94 | int Program.Heartbeat.Pulses.get |
| set_Pulses | SetAccessorDeclaration | L94–94 | void Program.Heartbeat.Pulses.set |
| Ms | MethodDeclaration | L95–95 | double Program.Heartbeat.Ms(long) |
| Start | MethodDeclaration | L96–96 | void Program.Heartbeat.Start() |
| Queue | MethodDeclaration | L97–102 | void Program.Heartbeat.Queue() |
| Finish | MethodDeclaration | L103–103 | void Program.Heartbeat.Finish() |
| Dispose | MethodDeclaration | L104–104 | void Program.Heartbeat.Dispose() |
| source | FieldDeclaration | L108–108 | Drilling.UI.Menu.Menus.CManualInspectionSource Program.ImmediateBackend.source |
| CurrentChecks | FieldDeclaration | L108–108 | int Program.ImmediateBackend.CurrentChecks |
| Measures | FieldDeclaration | L108–108 | int Program.ImmediateBackend.Measures |
| MotionCalls | FieldDeclaration | L108–108 | int Program.ImmediateBackend.MotionCalls |
| Saves | FieldDeclaration | L108–108 | int Program.ImmediateBackend.Saves |
| BeforeReturn | FieldDeclaration | L109–109 | System.Action? Program.ImmediateBackend.BeforeReturn |
| .ctor | ConstructorDeclaration | L110–116 | Program.ImmediateBackend.ImmediateBackend(int) |
| IsSimulation | PropertyDeclaration | L117–117 | bool Program.ImmediateBackend.IsSimulation |
| StateDirectory | PropertyDeclaration | L117–117 | string Program.ImmediateBackend.StateDirectory |
| get_StateDirectory | GetAccessorDeclaration | L117–117 | string Program.ImmediateBackend.StateDirectory.get |
| LoadAsync | MethodDeclaration | L118–118 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.ImmediateBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| EnsureCurrentAsync | MethodDeclaration | L119–119 | System.Threading.Tasks.Task Program.ImmediateBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| GuardOperation | MethodDeclaration | L120–120 | void Program.ImmediateBackend.GuardOperation() |
| ExecutePointAsync | MethodDeclaration | L121–126 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.ImmediateBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L127–127 | System.Threading.Tasks.Task Program.ImmediateBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| SaveAsync | MethodDeclaration | L128–128 | System.Threading.Tasks.Task<string> Program.ImmediateBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| Stop | MethodDeclaration | L129–129 | void Program.ImmediateBackend.Stop() |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `Cases` · L15–15

[tests/ManualInspection/PerformanceHarness/Program.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<object> Program.Cases |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.List<object> |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:446:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: Cases=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `JsonOptions` · L16–16

[tests/ManualInspection/PerformanceHarness/Program.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.Json.JsonSerializerOptions Program.JsonOptions |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Text.Json.JsonSerializerOptions |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:446:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | new | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){WriteIndented=true} |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: JsonOptions=new(){WriteIndented=true} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ForceCheckpointDue` · L17–17

[tests/ManualInspection/PerformanceHarness/Program.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.ForceCheckpointDue |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:446:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Main` · L18–26

[tests/ManualInspection/PerformanceHarness/Program.cs:18–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L18-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Main(string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:446:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| args | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | new Application | unresolved | None |
| 22 | SynchronizationContext.SetSynchronizationContext | candidate | OverloadResolutionFailure |
| 22 | new DispatcherSynchronizationContext | unresolved | None |
| 24 | app.Dispatcher.BeginInvoke | unresolved | None |
| 24 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | app.Shutdown | unresolved | None |
| 25 | app.Run | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | assignment | 값을 대상에 대입합니다: ShutdownMode=ShutdownMode.OnExplicitShutdown |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Application{ShutdownMode=ShutdownMode.OnExplicitShutdown} |
| 21 | local-declaration | 지역 변수를 선언합니다: var app=new Application{ShutdownMode=ShutdownMode.OnExplicitShutdown}; |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: app=new Application{ShutdownMode=ShutdownMode.OnExplicitShutdown} |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizationContext.SetSynchronizationContext(new DispatcherSynchronizationContext(app.Dispatcher)) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherSynchronizationContext(app.Dispatcher) |
| 23 | local-declaration | 지역 변수를 선언합니다: var exit=1; |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: exit=1 |
| 24 | assignment | 값을 대상에 대입합니다: exit=await Run(args) |
| 24 | await | 비동기 완료를 기다립니다: await Run(args) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: app.Dispatcher.BeginInvoke(async()=>{try{exit=await Run(args);}finally{app.Shutdown(exit);}}) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(args) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: app.Shutdown(exit) |
| 24 | finally | 종료 정리 구간입니다: finally |
| 24 | try | 예외 처리 범위입니다: try |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: app.Run() |
| 25 | return | 호출자에게 값 또는 제어를 반환합니다: return exit; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Main"]
 N0["L24 finally"]
 M -->|포함| N0
 N1["L24 try"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Run` · L27–56

[tests/ManualInspection/PerformanceHarness/Program.cs:27–56](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L27-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<int> Program.Run(string[]) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<int> |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:446:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| args | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 29 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 29 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 30 | args[1].Split(',').Select(int.Parse).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 30 | args[1].Split(',').Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<string>.Select<string, int>(System.Func<string, int>) |
| 30 | args[1].Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 31 | int.Parse | resolved | int int.Parse(string) |
| 32 | args.Contains | resolved | bool System.ReadOnlySpan<string>.Contains<string>(string, System.Collections.Generic.IEqualityComparer<string>?) |
| 37 | RunSize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | RunSize | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Cases.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 40 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 41 | Environment.GetEnvironmentVariable | resolved | string? System.Environment.GetEnvironmentVariable(string) |
| 42 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 43 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 44 | Convert.ToHexString(SHA256.HashData(await File.ReadAllBytesAsync(Path.Combine(sourceRoot,name)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 44 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 44 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 44 | File.ReadAllBytesAsync | unresolved | None |
| 44 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 45 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 45 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 46 | File.WriteAllTextAsync | unresolved | None |
| 46 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schema, bool passed, System.DateTimeOffset generatedAtUtc, int[] sizes, int iterations, bool checkpointDueDiagnostic, System.Collections.Generic.List<object> measurements, System.Collections.Generic.Dictionary<string, string> sourceFiles, string assemblySha256, string runtime, bool process64Bit, string scope, string[] cautions>>(<anonymous type: string schema, bool passed, System.DateTimeOffset generatedAtUtc, int[] sizes, int iterations, bool checkpointDueDiagnostic, System.Collections.Generic.List<object> measurements, System.Collections.Generic.Dictionary<string, string> sourceFiles, string assemblySha256, string runtime, bool process64Bit, string scope, string[] cautions>, System.Text.Json.JsonSerializerOptions?) |
| 50 | Convert.ToHexString(SHA256.HashData(await File.ReadAllBytesAsync(typeof(CManualInspectionController).Assembly.Location))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 50 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 50 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 50 | File.ReadAllBytesAsync | unresolved | None |
| 51 | Environment.Version.ToString | resolved · 동적 구현 선택 가능 | string System.Version.ToString() |
| 55 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(args[0]) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(AppContext.BaseDirectory,"performance.json") |
| 29 | conditional-expression | 조건에 따라 결과식을 선택합니다: args.Length>0?Path.GetFullPath(args[0]):Path.Combine(AppContext.BaseDirectory,"performance.json") |
| 29 | local-declaration | 지역 변수를 선언합니다: var path=args.Length>0?Path.GetFullPath(args[0]):Path.Combine(AppContext.BaseDirectory,"performance.json"); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: path=args.Length>0?Path.GetFullPath(args[0]):Path.Combine(AppContext.BaseDirectory,"performance.json") |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: args[1].Split(',').Select(int.Parse).ToArray() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: args[1].Split(',').Select(int.Parse) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: args[1].Split(',') |
| 30 | conditional-expression | 조건에 따라 결과식을 선택합니다: args.Length>1?args[1].Split(',').Select(int.Parse).ToArray():[1000,10000,20000,32000] |
| 30 | local-declaration | 지역 변수를 선언합니다: var sizes=args.Length>1?args[1].Split(',').Select(int.Parse).ToArray():[1000,10000,20000,32000]; |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: sizes=args.Length>1?args[1].Split(',').Select(int.Parse).ToArray():[1000,10000,20000,32000] |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(args[2]) |
| 31 | conditional-expression | 조건에 따라 결과식을 선택합니다: args.Length>2?int.Parse(args[2]):3 |
| 31 | local-declaration | 지역 변수를 선언합니다: var iterations=args.Length>2?int.Parse(args[2]):3; |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: iterations=args.Length>2?int.Parse(args[2]):3 |
| 32 | assignment | 값을 대상에 대입합니다: ForceCheckpointDue=args.Contains("--checkpoint-due",StringComparer.Ordinal) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: args.Contains("--checkpoint-due",StringComparer.Ordinal) |
| 33 | local-declaration | 지역 변수를 선언합니다: var failed=0; |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: failed=0 |
| 34 | try | 예외 처리 범위입니다: try |
| 37 | await | 비동기 완료를 기다립니다: await RunSize(64,1,warmup:true) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSize(64,1,warmup:true) |
| 38 | await | 비동기 완료를 기다립니다: await RunSize(count,iterations,warmup:false) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSize(count,iterations,warmup:false) |
| 38 | foreach | 컬렉션 요소를 순회합니다: foreach (var count in sizes) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Cases.Add(new{kind="fatal",passed=false,error=error.ToString()}) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 40 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Environment.GetEnvironmentVariable("A3_BENCH_SOURCE_ROOT") |
| 41 | local-declaration | 지역 변수를 선언합니다: var sourceRoot=Environment.GetEnvironmentVariable("A3_BENCH_SOURCE_ROOT"); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: sourceRoot=Environment.GetEnvironmentVariable("A3_BENCH_SOURCE_ROOT") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>(StringComparer.Ordinal) |
| 42 | local-declaration | 지역 변수를 선언합니다: var sourceFiles=new Dictionary<string,string>(StringComparer.Ordinal); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: sourceFiles=new Dictionary<string,string>(StringComparer.Ordinal) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(sourceRoot) |
| 43 | foreach | 컬렉션 요소를 순회합니다: foreach (var name in new[]{"Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs","Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs","Drilling.UI/Menu/Menus/CManualInspectionController.cs","Drill |
| 43 | if | 조건에 따라 분기합니다: if (!string.IsNullOrEmpty(sourceRoot)) |
| 44 | assignment | 값을 대상에 대입합니다: sourceFiles[name]=Convert.ToHexString(SHA256.HashData(await File.ReadAllBytesAsync(Path.Combine(sourceRoot,name)))).ToLowerInvariant() |
| 44 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(Path.Combine(sourceRoot,name)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(await File.ReadAllBytesAsync(Path.Combine(sourceRoot,name)))).ToLowerInvariant() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(await File.ReadAllBytesAsync(Path.Combine(sourceRoot,name)))) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(await File.ReadAllBytesAsync(Path.Combine(sourceRoot,name))) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(Path.Combine(sourceRoot,name)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(sourceRoot,name) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(path)!) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 46 | await | 비동기 완료를 기다립니다: await File.WriteAllTextAsync(path,JsonSerializer.Serialize(new { schema="a3-manual-inspection-controller-performance/1",passed=failed==0,generatedAtUtc=DateTimeOffset.UtcNow, sizes,iterations,checkpointDueDiagnostic=ForceCheckpoin |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllTextAsync(path,JsonSerializer.Serialize(new { schema="a3-manual-inspection-controller-performance/1",passed=failed==0,generatedAtUtc=DateTimeOffset.UtcNow, sizes,iterations,checkpointDueDiagnostic=ForceCheck… |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { schema="a3-manual-inspection-controller-performance/1",passed=failed==0,generatedAtUtc=DateTimeOffset.UtcNow, sizes,iterations,checkpointDueDiagnostic=ForceCheckpointDue,measurements=Cases,… |
| 50 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(typeof(CManualInspectionController).Assembly.Location) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(await File.ReadAllBytesAsync(typeof(CManualInspectionController).Assembly.Location))).ToLowerInvariant() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(await File.ReadAllBytesAsync(typeof(CManualInspectionController).Assembly.Location))) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(await File.ReadAllBytesAsync(typeof(CManualInspectionController).Assembly.Location)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(typeof(CManualInspectionController).Assembly.Location) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Environment.Version.ToString() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Performance report: {path}; passed={failed==0}") |
| 55 | conditional-expression | 조건에 따라 결과식을 선택합니다: failed==0?0:1 |
| 55 | return | 호출자에게 값 또는 제어를 반환합니다: return failed==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Run"]
 N0["L34 try"]
 M -->|포함| N0
 N1["L38 foreach"]
 N0 -->|포함| N1
 N2["L40 catch"]
 N0 -->|포함| N2
 N3["L43 foreach"]
 M -->|포함| N3
 N4["L43 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSize` · L57–78

[tests/ManualInspection/PerformanceHarness/Program.cs:57–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L57-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunSize(int, int, bool) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:446:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| count | int | None | False /  |
| iterations | int | None | False /  |
| warmup | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 59 | new ImmediateBackend | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 60 | typeof(CManualInspectionController).GetField("_lastCheckpoint",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 60 | typeof(CManualInspectionController).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 60 | DateTimeOffset.UtcNow.AddSeconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddSeconds(double) |
| 62 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 63 | Timed | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | controller.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 64 | Require | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Cases.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 69 | Timed | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | controller.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:466 |
| 69 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 70 | controller.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 71 | Require | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Require | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Require | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | controller.Snapshot.Points.Where(p=>p.Key!="P1").All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 73 | controller.Snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 74 | Cases.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 75 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 77 | Require | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string, System.IO.SearchOption) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ImmediateBackend(count) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(backend) |
| 59 | local-declaration | 지역 변수를 선언합니다: var backend=new ImmediateBackend(count); |
| 59 | local-declaration | 지역 변수를 선언합니다: var controller=new CManualInspectionController(backend); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: backend=new ImmediateBackend(count) |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: controller=new CManualInspectionController(backend) |
| 60 | assignment | 값을 대상에 대입합니다: backend.BeforeReturn=()=>typeof(CManualInspectionController).GetField("_lastCheckpoint",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance)!.SetValue(controller,DateTimeOffset.UtcNow.AddSeconds(-3)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionController).GetField("_lastCheckpoint",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance)!.SetValue(controller,DateTimeOffset.UtcNow.AddSeconds(-3)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionController).GetField("_lastCheckpoint",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddSeconds(-3) |
| 60 | if | 조건에 따라 분기합니다: if (ForceCheckpointDue) |
| 61 | local-declaration | 지역 변수를 선언합니다: var publications=0; |
| 61 | local-declaration | 지역 변수를 선언합니다: var pointsRebuilt=0; |
| 61 | local-declaration | 지역 변수를 선언합니다: object? oldPoints=null; |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: publications=0 |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: pointsRebuilt=0 |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: oldPoints=null |
| 62 | assignment | 값을 대상에 대입합니다: oldPoints=controller.Snapshot.Points |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(oldPoints,controller.Snapshot.Points) |
| 62 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: controller.Changed+=(_,_)=>{publications++;if(!ReferenceEquals(oldPoints,controller.Snapshot.Points)){pointsRebuilt++;oldPoints=controller.Snapshot.Points;}} |
| 62 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(oldPoints,controller.Snapshot.Points)) |
| 63 | await | 비동기 완료를 기다립니다: await Timed("load",()=>controller.EnsureLoaded()) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Timed("load",()=>controller.EnsureLoaded()) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.EnsureLoaded() |
| 63 | local-declaration | 지역 변수를 선언합니다: var loaded=await Timed("load",()=>controller.EnsureLoaded()); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: loaded=await Timed("load",()=>controller.EnsureLoaded()) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Require(controller.Snapshot.Points.Count==count&&!controller.Snapshot.IsBusy,"loaded point population") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Cases.Add(new{kind="load",count,timing=loaded,publications,pointsRebuilt}) |
| 65 | if | 조건에 따라 분기합니다: if (!warmup) |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: iteration=0 |
| 66 | for | 초기화·조건·증감이 있는 반복입니다: for (var iteration=0; iteration<iterations; iteration++) |
| 68 | local-declaration | 지역 변수를 선언합니다: var publicationsBefore=publications; |
| 68 | local-declaration | 지역 변수를 선언합니다: var pointsBefore=pointsRebuilt; |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: publicationsBefore=publications |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: pointsBefore=pointsRebuilt |
| 69 | assignment | 값을 대상에 대입합니다: ExpectedVersion=controller.Snapshot.Version |
| 69 | assignment | 값을 대상에 대입합니다: Keys=["P1"] |
| 69 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 69 | await | 비동기 완료를 기다립니다: await Timed("Measure",()=>controller.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Measure,new(){ExpectedVersion=controller.Snapshot.Version,Keys=["P1"],CurrentCellNo=1})) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Timed("Measure",()=>controller.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Measure,new(){ExpectedVersion=controller.Snapshot.Version,Keys=["P1"],CurrentCellNo=1})) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Measure,new(){ExpectedVersion=controller.Snapshot.Version,Keys=["P1"],CurrentCellNo=1}) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){ExpectedVersion=controller.Snapshot.Version,Keys=["P1"],CurrentCellNo=1} |
| 69 | local-declaration | 지역 변수를 선언합니다: var result=await Timed("Measure",()=>controller.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Measure,new(){ExpectedVersion=controller.Snapshot.Version,Keys=["P1"],CurrentCellNo=1})); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: result=await Timed("Measure",()=>controller.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Measure,new(){ExpectedVersion=controller.Snapshot.Version,Keys=["P1"],CurrentCellNo=1})) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Snapshot.Points.Single(p=>p.Key=="P1") |
| 70 | local-declaration | 지역 변수를 선언합니다: var point=controller.Snapshot.Points.Single(p=>p.Key=="P1"); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: point=controller.Snapshot.Points.Single(p=>p.Key=="P1") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Require(point.OriginalXUm==2.25&&point.OriginalYUm==-1.5&&point.WorkingJudge=="OK"&&!controller.IsBusy&&!controller.Snapshot.HasIncomplete,"measurement/raw/completion") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Require(backend.Saves==0&&backend.MotionCalls==0&&backend.Measures==iteration+1,"no implicit movement or offset save") |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Require(controller.Snapshot.Points.Where(p=>p.Key!="P1").All(p=>p.OriginalXUm is null&&p.BaseXUm==0),"unrelated points remain absent and baseline remains zero") |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Snapshot.Points.Where(p=>p.Key!="P1").All(p=>p.OriginalXUm is null&&p.BaseXUm==0) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Snapshot.Points.Where(p=>p.Key!="P1") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Cases.Add(new{kind=ForceCheckpointDue?"current_position_measure_checkpoint_due":"current_position_measure",count,iteration=iteration+1,timing=result,publications=publications-publicationsBefore,pointsRebuilt=pointsRebuil… |
| 74 | conditional-expression | 조건에 따라 결과식을 선택합니다: ForceCheckpointDue?"current_position_measure_checkpoint_due":"current_position_measure" |
| 74 | if | 조건에 따라 분기합니다: if (!warmup) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"{(warmup?"warmup":"sample")} n={count} i={iteration+1}: {result.WallMs:0.0} ms, UI dispatch gap {result.MaxDispatcherGapMs:0.0} ms, total alloc {result.TotalAllocatedBytes:N0}") |
| 75 | conditional-expression | 조건에 따라 결과식을 선택합니다: warmup?"warmup":"sample" |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Require(Directory.GetFiles(backend.StateDirectory,"*.json",SearchOption.AllDirectories).Length>0,"actual checkpoint JSON written") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(backend.StateDirectory,"*.json",SearchOption.AllDirectories) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSize"]
 N0["L60 if"]
 M -->|포함| N0
 N1["L62 if"]
 M -->|포함| N1
 N2["L65 if"]
 M -->|포함| N2
 N3["L66 for"]
 M -->|포함| N3
 N4["L74 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Timed` · L79–88

[tests/ManualInspection/PerformanceHarness/Program.cs:79–88](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L79-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Program.Sample> Program.Timed(string, System.Func<System.Threading.Tasks.Task>) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Program.Sample> |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:446:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| action | System.Func<System.Threading.Tasks.Task> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 82 | Application.Current.Dispatcher.InvokeAsync | unresolved | None |
| 83 | new Heartbeat | candidate | OverloadResolutionFailure |
| 84 | GC.CollectionCount | resolved | int System.GC.CollectionCount(int) |
| 84 | GC.CollectionCount | resolved | int System.GC.CollectionCount(int) |
| 84 | GC.CollectionCount | resolved | int System.GC.CollectionCount(int) |
| 85 | GC.GetTotalAllocatedBytes | resolved | long System.GC.GetTotalAllocatedBytes(bool) |
| 85 | GC.GetAllocatedBytesForCurrentThread | resolved | long System.GC.GetAllocatedBytesForCurrentThread() |
| 85 | Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |
| 86 | heartbeat.Start | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | action | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 86 | Application.Current.Dispatcher.InvokeAsync | unresolved | None |
| 86 | heartbeat.Finish | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | watch.Stop | resolved | void System.Diagnostics.Stopwatch.Stop() |
| 87 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | GC.GetTotalAllocatedBytes | resolved | long System.GC.GetTotalAllocatedBytes(bool) |
| 87 | GC.GetAllocatedBytesForCurrentThread | resolved | long System.GC.GetAllocatedBytesForCurrentThread() |
| 87 | GC.CollectionCount | resolved | int System.GC.CollectionCount(int) |
| 87 | GC.CollectionCount | resolved | int System.GC.CollectionCount(int) |
| 87 | GC.CollectionCount | resolved | int System.GC.CollectionCount(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 82 | await | 비동기 완료를 기다립니다: await Application.Current.Dispatcher.InvokeAsync(()=>{},DispatcherPriority.ContextIdle) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Application.Current.Dispatcher.InvokeAsync(()=>{},DispatcherPriority.ContextIdle) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Heartbeat(Application.Current.Dispatcher) |
| 83 | using-declaration | 정리할 자원을 선언합니다: using var heartbeat=new Heartbeat(Application.Current.Dispatcher); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: heartbeat=new Heartbeat(Application.Current.Dispatcher) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GC.CollectionCount(0) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GC.CollectionCount(1) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GC.CollectionCount(2) |
| 84 | local-declaration | 지역 변수를 선언합니다: var gc0=GC.CollectionCount(0); |
| 84 | local-declaration | 지역 변수를 선언합니다: var gc1=GC.CollectionCount(1); |
| 84 | local-declaration | 지역 변수를 선언합니다: var gc2=GC.CollectionCount(2); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: gc0=GC.CollectionCount(0) |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: gc1=GC.CollectionCount(1) |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: gc2=GC.CollectionCount(2) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GC.GetTotalAllocatedBytes(precise:true) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GC.GetAllocatedBytesForCurrentThread() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.StartNew() |
| 85 | local-declaration | 지역 변수를 선언합니다: var beforeAll=GC.GetTotalAllocatedBytes(precise:true); |
| 85 | local-declaration | 지역 변수를 선언합니다: var beforeUi=GC.GetAllocatedBytesForCurrentThread(); |
| 85 | local-declaration | 지역 변수를 선언합니다: var watch=Stopwatch.StartNew(); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: beforeAll=GC.GetTotalAllocatedBytes(precise:true) |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: beforeUi=GC.GetAllocatedBytesForCurrentThread() |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: watch=Stopwatch.StartNew() |
| 86 | await | 비동기 완료를 기다립니다: await action() |
| 86 | await | 비동기 완료를 기다립니다: await Application.Current.Dispatcher.InvokeAsync(()=>{},DispatcherPriority.Input) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heartbeat.Start() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Application.Current.Dispatcher.InvokeAsync(()=>{},DispatcherPriority.Input) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heartbeat.Finish() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: watch.Stop() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(name,watch.Elapsed.TotalMilliseconds,heartbeat.MaxGapMs,heartbeat.MaxQueueDelayMs,heartbeat.Pulses,GC.GetTotalAllocatedBytes(true)-beforeAll,GC.GetAllocatedBytesForCurrentThread()-beforeUi,GC.CollectionCount(0)-gc0,G… |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GC.GetTotalAllocatedBytes(true) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GC.GetAllocatedBytesForCurrentThread() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GC.CollectionCount(0) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GC.CollectionCount(1) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GC.CollectionCount(2) |
| 87 | return | 호출자에게 값 또는 제어를 반환합니다: return new(name,watch.Elapsed.TotalMilliseconds,heartbeat.MaxGapMs,heartbeat.MaxQueueDelayMs,heartbeat.Pulses,GC.GetTotalAllocatedBytes(true)-beforeAll,GC.GetAllocatedBytesForCurrentThread()-beforeUi,GC.CollectionCount(0)-gc0,GC.C |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Require` · L89–89

[tests/ManualInspection/PerformanceHarness/Program.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Require(bool, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:446:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |
| detail | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Benchmark state check failed: "+detail) |
| 89 | if | 조건에 따라 분기합니다: if (!value) |
| 89 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Benchmark state check failed: "+detail); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Require"]
 N0["L89 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `timer` · L93–93

[tests/ManualInspection/PerformanceHarness/Program.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Timer? Program.Heartbeat.timer |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Timer? |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `pending` · L93–93

[tests/ManualInspection/PerformanceHarness/Program.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Heartbeat.pending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `stopped` · L93–93

[tests/ManualInspection/PerformanceHarness/Program.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.Heartbeat.stopped |
| 접근/수식자 | Private / private, volatile |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `last` · L93–93

[tests/ManualInspection/PerformanceHarness/Program.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Program.Heartbeat.last |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `gap` · L93–93

[tests/ManualInspection/PerformanceHarness/Program.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Program.Heartbeat.gap |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `delay` · L93–93

[tests/ManualInspection/PerformanceHarness/Program.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Program.Heartbeat.delay |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaxGapMs` · L94–94

[tests/ManualInspection/PerformanceHarness/Program.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Program.Heartbeat.MaxGapMs |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaxQueueDelayMs` · L94–94

[tests/ManualInspection/PerformanceHarness/Program.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Program.Heartbeat.MaxQueueDelayMs |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Pulses` · L94–94

[tests/ManualInspection/PerformanceHarness/Program.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Heartbeat.Pulses |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Pulses` · L94–94

[tests/ManualInspection/PerformanceHarness/Program.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Heartbeat.Pulses.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Pulses` · L94–94

[tests/ManualInspection/PerformanceHarness/Program.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Heartbeat.Pulses.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Ms` · L95–95

[tests/ManualInspection/PerformanceHarness/Program.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Program.Heartbeat.Ms(long) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| ticks | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Start` · L96–96

[tests/ManualInspection/PerformanceHarness/Program.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Heartbeat.Start() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 96 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 96 | new | resolved | System.Threading.Timer.Timer(System.Threading.TimerCallback, object?, int, int) |
| 96 | Queue | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 96 | assignment | 값을 대상에 대입합니다: last=Stopwatch.GetTimestamp() |
| 96 | assignment | 값을 대상에 대입합니다: timer=new(_=>Queue(),null,10,10) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_=>Queue(),null,10,10) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Queue() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Queue` · L97–102

[tests/ManualInspection/PerformanceHarness/Program.cs:97–102](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L97-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Heartbeat.Queue() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 99 | Interlocked.CompareExchange | resolved | int System.Threading.Interlocked.CompareExchange(ref int, int, int) |
| 99 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 100 | dispatcher.BeginInvoke | unresolved | None |
| 100 | new Action | unresolved | None |
| 101 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 101 | Math.Max | resolved | double System.Math.Max(double, double) |
| 101 | Ms | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Math.Max | resolved | double System.Math.Max(double, double) |
| 101 | Ms | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.CompareExchange(ref pending,1,0) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 99 | if | 조건에 따라 분기합니다: if (stopped&#124;&#124;Interlocked.CompareExchange(ref pending,1,0)!=0) |
| 99 | local-declaration | 지역 변수를 선언합니다: var sent=Stopwatch.GetTimestamp(); |
| 99 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: sent=Stopwatch.GetTimestamp() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.BeginInvoke(DispatcherPriority.Input,new Action(()=> {if(!stopped){var now=Stopwatch.GetTimestamp();delay=Math.Max(delay,Ms(now-sent));gap=Math.Max(gap,Ms(now-last));last=now;Pulses++;}Interlocked.Exchange(ref… |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(()=> {if(!stopped){var now=Stopwatch.GetTimestamp();delay=Math.Max(delay,Ms(now-sent));gap=Math.Max(gap,Ms(now-last));last=now;Pulses++;}Interlocked.Exchange(ref pending,0);}) |
| 101 | assignment | 값을 대상에 대입합니다: delay=Math.Max(delay,Ms(now-sent)) |
| 101 | assignment | 값을 대상에 대입합니다: gap=Math.Max(gap,Ms(now-last)) |
| 101 | assignment | 값을 대상에 대입합니다: last=now |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(delay,Ms(now-sent)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ms(now-sent) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(gap,Ms(now-last)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ms(now-last) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref pending,0) |
| 101 | if | 조건에 따라 분기합니다: if (!stopped) |
| 101 | local-declaration | 지역 변수를 선언합니다: var now=Stopwatch.GetTimestamp(); |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: now=Stopwatch.GetTimestamp() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Queue"]
 N0["L99 if"]
 M -->|포함| N0
 N1["L101 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Finish` · L103–103

[tests/ManualInspection/PerformanceHarness/Program.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Heartbeat.Finish() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 103 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 103 | Math.Max | resolved | double System.Math.Max(double, double) |
| 103 | Ms | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | .Dispose | resolved | void System.Threading.Timer.Dispose() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 103 | assignment | 값을 대상에 대입합니다: gap=Math.Max(gap,Ms(now-last)) |
| 103 | assignment | 값을 대상에 대입합니다: stopped=true |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(gap,Ms(now-last)) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ms(now-last) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 103 | local-declaration | 지역 변수를 선언합니다: var now=Stopwatch.GetTimestamp(); |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: now=Stopwatch.GetTimestamp() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Dispose` · L104–104

[tests/ManualInspection/PerformanceHarness/Program.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Heartbeat.Dispose() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:8463:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 104 | .Dispose | resolved | void System.Threading.Timer.Dispose() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 104 | assignment | 값을 대상에 대입합니다: stopped=true |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `source` · L108–108

[tests/ManualInspection/PerformanceHarness/Program.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource Program.ImmediateBackend.source |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CurrentChecks` · L108–108

[tests/ManualInspection/PerformanceHarness/Program.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.ImmediateBackend.CurrentChecks |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Measures` · L108–108

[tests/ManualInspection/PerformanceHarness/Program.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.ImmediateBackend.Measures |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MotionCalls` · L108–108

[tests/ManualInspection/PerformanceHarness/Program.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.ImmediateBackend.MotionCalls |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Saves` · L108–108

[tests/ManualInspection/PerformanceHarness/Program.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.ImmediateBackend.Saves |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `BeforeReturn` · L109–109

[tests/ManualInspection/PerformanceHarness/Program.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action? Program.ImmediateBackend.BeforeReturn |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Action? |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L110–116

[tests/ManualInspection/PerformanceHarness/Program.cs:110–116](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L110-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Program.ImmediateBackend.ImmediateBackend(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| count | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 112 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 112 | Path.GetTempPath | resolved | string System.IO.Path.GetTempPath() |
| 112 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 112 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 113 | Enumerable.Range(0,count).Select(i=>new ST_MANUAL_POINT("P"+(i+1),i%45+1,1,i/45+1,11,(i/45%100)*.1,(i/4500)*.1){Row=i/4500,Column=i/45%100,Judge="UNMEASURED",Source="KEPT",IsMeasurementOffsetInitialized=true}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 113 | Enumerable.Range(0,count).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 113 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 113 | new ST_MANUAL_POINT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 114 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.ST_MANUAL_CONTEXT(string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13 |
| 114 | points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 114 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 114 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 115 | points.Select(p=>p.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 115 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 112 | assignment | 값을 대상에 대입합니다: StateDirectory=Path.Combine(Path.GetTempPath(),"A3Performance",Guid.NewGuid().ToString("N")) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetTempPath(),"A3Performance",Guid.NewGuid().ToString("N")) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetTempPath() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 113 | assignment | 값을 대상에 대입합니다: Row=i/4500 |
| 113 | assignment | 값을 대상에 대입합니다: Column=i/45%100 |
| 113 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 113 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 113 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0,count).Select(i=>new ST_MANUAL_POINT("P"+(i+1),i%45+1,1,i/45+1,11,(i/45%100)*.1,(i/4500)*.1){Row=i/4500,Column=i/45%100,Judge="UNMEASURED",Source="KEPT",IsMeasurementOffsetInitialized=true}).ToArray() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0,count).Select(i=>new ST_MANUAL_POINT("P"+(i+1),i%45+1,1,i/45+1,11,(i/45%100)*.1,(i/4500)*.1){Row=i/4500,Column=i/45%100,Judge="UNMEASURED",Source="KEPT",IsMeasurementOffsetInitialized=true}) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0,count) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_POINT("P"+(i+1),i%45+1,1,i/45+1,11,(i/45%100)*.1,(i/4500)*.1){Row=i/4500,Column=i/45%100,Judge="UNMEASURED",Source="KEPT",IsMeasurementOffsetInitialized=true} |
| 113 | local-declaration | 지역 변수를 선언합니다: var points=Enumerable.Range(0,count).Select(i=>new ST_MANUAL_POINT("P"+(i+1),i%45+1,1,i/45+1,11,(i/45%100)*.1,(i/4500)*.1){Row=i/4500,Column=i/45%100,Judge="UNMEASURED",Source="KEPT",IsMeasurementOffsetInitialized=true}).ToArray() |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: points=Enumerable.Range(0,count).Select(i=>new ST_MANUAL_POINT("P"+(i+1),i%45+1,1,i/45+1,11,(i/45%100)*.1,(i/4500)*.1){Row=i/4500,Column=i/45%100,Judge="UNMEASURED",Source="KEPT",IsMeasurementOffsetInitialized=true}).ToArray() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("PERF-SYNTHETIC","SYNTHETIC-RUN","INITIAL_ZERO","SYNTHETIC-COORD") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(30,200,5) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(true,"synthetic no-device field") |
| 114 | assignment | 값을 대상에 대입합니다: source=new(new("PERF-SYNTHETIC","SYNTHETIC-RUN","INITIAL_ZERO","SYNTHETIC-COORD"),points,points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero),new(30,200,5),(_,_,_)=>new(true,"synthetic no-device field"),5,5,"","Synthetic perform |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(new("PERF-SYNTHETIC","SYNTHETIC-RUN","INITIAL_ZERO","SYNTHETIC-COORD"),points,points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero),new(30,200,5),(_,_,_)=>new(true,"synthetic no-device field"),5,5,"","Synthetic perf… |
| 115 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p=>p.OffsetKey) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L117–117

[tests/ManualInspection/PerformanceHarness/Program.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.ImmediateBackend.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L117–117

[tests/ManualInspection/PerformanceHarness/Program.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.ImmediateBackend.StateDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StateDirectory` · L117–117

[tests/ManualInspection/PerformanceHarness/Program.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.ImmediateBackend.StateDirectory.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAsync` · L118–118

[tests/ManualInspection/PerformanceHarness/Program.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.ImmediateBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| displayKeys | System.Collections.Generic.IReadOnlyList<string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 118 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 118 | Task.FromResult | resolved | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> System.Threading.Tasks.Task.FromResult<Drilling.UI.Menu.Menus.CManualInspectionSource>(Drilling.UI.Menu.Menus.CManualInspectionSource) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(source) |
| 118 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.FromResult(source); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L119–119

[tests/ManualInspection/PerformanceHarness/Program.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.ImmediateBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 119 | Task.Yield | resolved | System.Runtime.CompilerServices.YieldAwaitable System.Threading.Tasks.Task.Yield() |
| 119 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 119 | Require | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 119 | await | 비동기 완료를 기다립니다: await Task.Yield() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Yield() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Require(s.Context==source.Context,"same synthetic native context") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardOperation` · L120–120

[tests/ManualInspection/PerformanceHarness/Program.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.ImmediateBackend.GuardOperation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L121–126

[tests/ManualInspection/PerformanceHarness/Program.cs:121–126](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L121-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.ImmediateBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| key | string | None | False /  |
| kind | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND | None | False /  |
| progress | System.Action<string> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 123 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 124 | progress | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 124 | Task.Yield | resolved | System.Runtime.CompilerServices.YieldAwaitable System.Threading.Tasks.Task.Yield() |
| 124 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 125 | s.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 125 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 125 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Benchmark forbids movement") |
| 123 | if | 조건에 따라 분기합니다: if (kind!=EN_MANUAL_OPERATION_KIND.Measure) |
| 123 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Benchmark forbids movement"); |
| 124 | await | 비동기 완료를 기다립니다: await Task.Yield() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: progress("Synthetic Vision response pending; no device") |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Yield() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 125 | assignment | 값을 대상에 대입합니다: RawData="Synthetic observation "+Measures |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.First(p=>p.Key==key) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(key,new("OK",2.25,-1.5,"PERF-RAW-"+Measures,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic observation "+Measures},p.XMm,p.YMm) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("OK",2.25,-1.5,"PERF-RAW-"+Measures,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic observation "+Measures} |
| 125 | local-declaration | 지역 변수를 선언합니다: var p=s.Points.First(p=>p.Key==key); |
| 125 | return | 호출자에게 값 또는 제어를 반환합니다: return new(key,new("OK",2.25,-1.5,"PERF-RAW-"+Measures,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic observation "+Measures},p.XMm,p.YMm); |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: p=s.Points.First(p=>p.Key==key) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecutePointAsync"]
 N0["L123 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L127–127

[tests/ManualInspection/PerformanceHarness/Program.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.ImmediateBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 127 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Benchmark forbids flying") |
| 127 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Benchmark forbids flying") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L128–128

[tests/ManualInspection/PerformanceHarness/Program.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L128-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Program.ImmediateBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| identity | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumed | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 128 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Benchmark forbids offset saving") |
| 128 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Benchmark forbids offset saving"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L129–129

[tests/ManualInspection/PerformanceHarness/Program.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/PerformanceHarness/Program.cs#L129-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.ImmediateBackend.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/PerformanceHarness/Program.cs:9592:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/PerformanceHarness/Program.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
