# tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 08cffa6446a72f847b6d05b0011f1e50c5ca9987074c477186570ac948f328c8 |
| 파일 분류 | code |
| 원본 크기/행 | 7,525 bytes / 94 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/31315cc375d1050e19f1.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 7–94 | Program |
| SchedulingOffsets | ClassDeclaration | 75–93 | SchedulingOffsets:CReviewOffsetFileBase |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunNativeIoSchedulingChecks | MethodDeclaration | L11–74 | System.Threading.Tasks.Task Program.RunNativeIoSchedulingChecks() |
| Setup | LocalFunctionStatement | L13–17 | (Program.Fixture Fixture, Program.SchedulingOffsets Store, Drilling.UI.Menu.Menus.CManualInspectionBackend Backend) Setup() |
| Entered | PropertyDeclaration | L77–77 | System.Threading.Tasks.TaskCompletionSource Program.SchedulingOffsets.Entered |
| get_Entered | GetAccessorDeclaration | L77–77 | System.Threading.Tasks.TaskCompletionSource Program.SchedulingOffsets.Entered.get |
| set_Entered | SetAccessorDeclaration | L77–77 | void Program.SchedulingOffsets.Entered.set |
| Release | FieldDeclaration | L78–78 | System.Threading.ManualResetEventSlim Program.SchedulingOffsets.Release |
| ReadThreadId | FieldDeclaration | L78–78 | int Program.SchedulingOffsets.ReadThreadId |
| Writes | FieldDeclaration | L78–78 | int Program.SchedulingOffsets.Writes |
| SelectionOutsideOwner | FieldDeclaration | L78–78 | bool Program.SchedulingOffsets.SelectionOutsideOwner |
| Fault | FieldDeclaration | L78–78 | System.Exception? Program.SchedulingOffsets.Fault |
| armed | FieldDeclaration | L78–78 | bool Program.SchedulingOffsets.armed |
| Arm | MethodDeclaration | L79–79 | void Program.SchedulingOffsets.Arm() |
| Disarm | MethodDeclaration | L80–80 | void Program.SchedulingOffsets.Disarm() |
| RootPath | PropertyDeclaration | L81–81 | string Program.SchedulingOffsets.RootPath |
| LoadLatest | MethodDeclaration | L82–87 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.SchedulingOffsets.LoadLatest(string, System.Threading.CancellationToken) |
| SaveNew | MethodDeclaration | L88–88 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.SchedulingOffsets.SaveNew(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| FindSourceApplication | MethodDeclaration | L89–89 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Program.SchedulingOffsets.FindSourceApplication(string, string, System.Threading.CancellationToken) |
| FindCommittedSourceApplication | MethodDeclaration | L90–90 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Program.SchedulingOffsets.FindCommittedSourceApplication(string, string, System.Threading.CancellationToken) |
| SaveNewFromSource | MethodDeclaration | L91–91 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.SchedulingOffsets.SaveNewFromSource(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| RollbackLatest | MethodDeclaration | L92–92 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> Program.SchedulingOffsets.RollbackLatest(string, string, System.Threading.CancellationToken) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunNativeIoSchedulingChecks` · L11–74

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:11–74](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L11-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunNativeIoSchedulingChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:148:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | Check | candidate | OverloadResolutionFailure |
| 18 | MonitorSta | candidate | OverloadResolutionFailure |
| 20 | Setup | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | store.Arm | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | store.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 24 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 25 | Dispatcher.CurrentDispatcher.InvokeAsync | unresolved | None |
| 26 | True | candidate | OverloadResolutionFailure |
| 28 | store.Release.Set | resolved | void System.Threading.ManualResetEventSlim.Set() |
| 29 | True | candidate | OverloadResolutionFailure |
| 31 | Check | candidate | OverloadResolutionFailure |
| 31 | MonitorSta | candidate | OverloadResolutionFailure |
| 33 | Setup | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | store.Arm | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | store.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 37 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 38 | Dispatcher.CurrentDispatcher.InvokeAsync | unresolved | None |
| 39 | True | candidate | OverloadResolutionFailure |
| 41 | store.Release.Set | resolved | void System.Threading.ManualResetEventSlim.Set() |
| 42 | True | candidate | OverloadResolutionFailure |
| 44 | Check | candidate | OverloadResolutionFailure |
| 44 | MonitorSta | candidate | OverloadResolutionFailure |
| 46 | Setup | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | store.Arm | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 47 | backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | store.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 50 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 50 | cancel.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 51 | True | candidate | OverloadResolutionFailure |
| 53 | store.Release.Set | resolved | void System.Threading.ManualResetEventSlim.Set() |
| 54 | store.Disarm | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 56 | Check | candidate | OverloadResolutionFailure |
| 56 | MonitorSta | candidate | OverloadResolutionFailure |
| 58 | Setup | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | store.Arm | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | store.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 59 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 60 | store.Release.Set | resolved | void System.Threading.ManualResetEventSlim.Set() |
| 61 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | store.Disarm | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Setup | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 65 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 67 | backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | error.Message.Contains | resolved | bool string.Contains(string) |
| 67 | True | candidate | OverloadResolutionFailure |
| 68 | backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | System.IO.File.ReadAllBytesAsync | candidate | OverloadResolutionFailure |
| 69 | System.Text.Encoding.UTF8.GetString | candidate | OverloadResolutionFailure |
| 69 | original.Replace | resolved | string string.Replace(string, string?) |
| 69 | System.Text.Encoding.UTF8.GetBytes | resolved · 동적 구현 선택 가능 | byte[] System.Text.Encoding.GetBytes(string) |
| 70 | True | candidate | OverloadResolutionFailure |
| 71 | System.IO.File.GetLastWriteTimeUtc | candidate | OverloadResolutionFailure |
| 71 | System.IO.File.WriteAllBytesAsync | candidate | OverloadResolutionFailure |
| 71 | System.IO.File.SetLastWriteTimeUtc | candidate | OverloadResolutionFailure |
| 72 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | await | 비동기 완료를 기다립니다: await Check("native_load_synchronous_offset_store_entry_runs_off_dispatcher_and_keeps_input_alive",()=>MonitorSta(async()=> { var(f,store,backend)=Setup();store.Arm();var ui=Environment.CurrentManagedThreadId; Task<CManualInspecti |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_load_synchronous_offset_store_entry_runs_off_dispatcher_and_keeps_input_alive",()=>MonitorSta(async()=> { var(f,store,backend)=Setup();store.Arm();var ui=Environment.CurrentManagedThreadId; Task<CManualInsp… |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async()=> { var(f,store,backend)=Setup();store.Arm();var ui=Environment.CurrentManagedThreadId; Task<CManualInspectionSource>? pending=null; try { pending=backend.LoadAsync(null,default);await store.Entered.Ta… |
| 20 | assignment | 값을 대상에 대입합니다: var(f,store,backend)=Setup() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Setup() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Arm() |
| 20 | local-declaration | 지역 변수를 선언합니다: var ui=Environment.CurrentManagedThreadId; |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: ui=Environment.CurrentManagedThreadId |
| 21 | local-declaration | 지역 변수를 선언합니다: Task<CManualInspectionSource>? pending=null; |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: pending=null |
| 22 | try | 예외 처리 범위입니다: try |
| 24 | assignment | 값을 대상에 대입합니다: pending=backend.LoadAsync(null,default) |
| 24 | await | 비동기 완료를 기다립니다: await store.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.LoadAsync(null,default) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 25 | assignment | 값을 대상에 대입합니다: pulse=true |
| 25 | await | 비동기 완료를 기다립니다: await Dispatcher.CurrentDispatcher.InvokeAsync(()=>pulse=true,DispatcherPriority.Input) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.CurrentDispatcher.InvokeAsync(()=>pulse=true,DispatcherPriority.Input) |
| 25 | local-declaration | 지역 변수를 선언합니다: var pulse=false; |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: pulse=false |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(pulse&&!pending.IsCompleted&&store.ReadThreadId!=ui) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Release.Set() |
| 28 | finally | 종료 정리 구간입니다: finally |
| 29 | await | 비동기 완료를 기다립니다: await pending! |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(loaded.Context.RecipeId=="QA"&&loaded.Points.Count>0&&store.Writes==0&&!store.SelectionOutsideOwner) |
| 29 | local-declaration | 지역 변수를 선언합니다: var loaded=await pending!; |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: loaded=await pending! |
| 31 | await | 비동기 완료를 기다립니다: await Check("native_ensure_current_synchronous_offset_entry_does_not_block_dispatcher",()=>MonitorSta(async()=> { var(f,store,backend)=Setup();var source=await backend.LoadAsync(null,default);store.Arm();var ui=Environment.Current |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_ensure_current_synchronous_offset_entry_does_not_block_dispatcher",()=>MonitorSta(async()=> { var(f,store,backend)=Setup();var source=await backend.LoadAsync(null,default);store.Arm();var ui=Environment.Cur… |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async()=> { var(f,store,backend)=Setup();var source=await backend.LoadAsync(null,default);store.Arm();var ui=Environment.CurrentManagedThreadId; Task? pending=null; try { pending=backend.EnsureCurrentAsync(sou… |
| 33 | assignment | 값을 대상에 대입합니다: var(f,store,backend)=Setup() |
| 33 | await | 비동기 완료를 기다립니다: await backend.LoadAsync(null,default) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Setup() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.LoadAsync(null,default) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Arm() |
| 33 | local-declaration | 지역 변수를 선언합니다: var source=await backend.LoadAsync(null,default); |
| 33 | local-declaration | 지역 변수를 선언합니다: var ui=Environment.CurrentManagedThreadId; |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: source=await backend.LoadAsync(null,default) |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: ui=Environment.CurrentManagedThreadId |
| 34 | local-declaration | 지역 변수를 선언합니다: Task? pending=null; |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: pending=null |
| 35 | try | 예외 처리 범위입니다: try |
| 37 | assignment | 값을 대상에 대입합니다: pending=backend.EnsureCurrentAsync(source,default) |
| 37 | await | 비동기 완료를 기다립니다: await store.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.EnsureCurrentAsync(source,default) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 38 | assignment | 값을 대상에 대입합니다: pulse=true |
| 38 | await | 비동기 완료를 기다립니다: await Dispatcher.CurrentDispatcher.InvokeAsync(()=>pulse=true,DispatcherPriority.Input) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.CurrentDispatcher.InvokeAsync(()=>pulse=true,DispatcherPriority.Input) |
| 38 | local-declaration | 지역 변수를 선언합니다: var pulse=false; |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: pulse=false |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(pulse&&!pending.IsCompleted&&store.ReadThreadId!=ui) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Release.Set() |
| 41 | finally | 종료 정리 구간입니다: finally |
| 42 | await | 비동기 완료를 기다립니다: await pending! |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(store.Writes==0&&!store.SelectionOutsideOwner) |
| 44 | await | 비동기 완료를 기다립니다: await Check("native_ensure_current_cancelled_during_worker_io_propagates_without_write_or_cached_success",()=>MonitorSta(async()=> { var(f,store,backend)=Setup();var source=await backend.LoadAsync(null,default);store.Arm();using v |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_ensure_current_cancelled_during_worker_io_propagates_without_write_or_cached_success",()=>MonitorSta(async()=> { var(f,store,backend)=Setup();var source=await backend.LoadAsync(null,default);store.Arm();usi… |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async()=> { var(f,store,backend)=Setup();var source=await backend.LoadAsync(null,default);store.Arm();using var cancel=new CancellationTokenSource(); var pending=backend.EnsureCurrentAsync(source,cancel.Token)… |
| 46 | assignment | 값을 대상에 대입합니다: var(f,store,backend)=Setup() |
| 46 | await | 비동기 완료를 기다립니다: await backend.LoadAsync(null,default) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Setup() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.LoadAsync(null,default) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Arm() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 46 | local-declaration | 지역 변수를 선언합니다: var source=await backend.LoadAsync(null,default); |
| 46 | using-declaration | 정리할 자원을 선언합니다: using var cancel=new CancellationTokenSource(); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: source=await backend.LoadAsync(null,default) |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: cancel=new CancellationTokenSource() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.EnsureCurrentAsync(source,cancel.Token) |
| 47 | local-declaration | 지역 변수를 선언합니다: var pending=backend.EnsureCurrentAsync(source,cancel.Token); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: pending=backend.EnsureCurrentAsync(source,cancel.Token) |
| 48 | try | 예외 처리 범위입니다: try |
| 50 | await | 비동기 완료를 기다립니다: await store.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancel.Cancel() |
| 51 | assignment | 값을 대상에 대입합니다: cancelled=true |
| 51 | await | 비동기 완료를 기다립니다: await pending |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(cancelled&&store.Writes==0) |
| 51 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 51 | local-declaration | 지역 변수를 선언합니다: var cancelled=false; |
| 51 | try | 예외 처리 범위입니다: try |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: cancelled=false |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Release.Set() |
| 53 | finally | 종료 정리 구간입니다: finally |
| 54 | await | 비동기 완료를 기다립니다: await backend.EnsureCurrentAsync(source,default) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Disarm() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.EnsureCurrentAsync(source,default) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(store.Writes==0) |
| 56 | await | 비동기 완료를 기다립니다: await Check("native_ensure_current_rechecks_selected_recipe_after_off_thread_file_read",()=>MonitorSta(async()=> { var(f,store,backend)=Setup();var source=await backend.LoadAsync(null,default);store.Arm();var pending=backend.Ensur |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_ensure_current_rechecks_selected_recipe_after_off_thread_file_read",()=>MonitorSta(async()=> { var(f,store,backend)=Setup();var source=await backend.LoadAsync(null,default);store.Arm();var pending=backend.E… |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async()=> { var(f,store,backend)=Setup();var source=await backend.LoadAsync(null,default);store.Arm();var pending=backend.EnsureCurrentAsync(source,default); try {await store.Entered.Task.WaitAsync(TimeSpan.Fr… |
| 58 | assignment | 값을 대상에 대입합니다: var(f,store,backend)=Setup() |
| 58 | await | 비동기 완료를 기다립니다: await backend.LoadAsync(null,default) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Setup() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.LoadAsync(null,default) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Arm() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.EnsureCurrentAsync(source,default) |
| 58 | local-declaration | 지역 변수를 선언합니다: var source=await backend.LoadAsync(null,default); |
| 58 | local-declaration | 지역 변수를 선언합니다: var pending=backend.EnsureCurrentAsync(source,default); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: source=await backend.LoadAsync(null,default) |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: pending=backend.EnsureCurrentAsync(source,default) |
| 59 | assignment | 값을 대상에 대입합니다: f.Selected="OTHER" |
| 59 | await | 비동기 완료를 기다립니다: await store.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 59 | try | 예외 처리 범위입니다: try |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Release.Set() |
| 60 | finally | 종료 정리 구간입니다: finally |
| 61 | assignment | 값을 대상에 대입합니다: f.Selected="QA" |
| 61 | await | 비동기 완료를 기다립니다: await Reject(()=>pending) |
| 61 | await | 비동기 완료를 기다립니다: await backend.EnsureCurrentAsync(source,default) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>pending) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(store.Writes==0) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Disarm() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.EnsureCurrentAsync(source,default) |
| 63 | await | 비동기 완료를 기다립니다: await Check("native_worker_io_error_is_not_cached_and_same_path_same_stamp_changed_sha_stays_stale",async()=> { var(f,store,backend)=Setup();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]); |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_worker_io_error_is_not_cached_and_same_path_same_stamp_changed_sha_stays_stale",async()=> { var(f,store,backend)=Setup();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true… |
| 65 | assignment | 값을 대상에 대입합니다: var(f,store,backend)=Setup() |
| 65 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 65 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 65 | await | 비동기 완료를 기다립니다: await backend.LoadAsync(null,default) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Setup() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.002,.003){IsDesignCoordinate=true} |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.LoadAsync(null,default) |
| 65 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]); |
| 65 | local-declaration | 지역 변수를 선언합니다: var source=await backend.LoadAsync(null,default); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: source=await backend.LoadAsync(null,default) |
| 66 | assignment | 값을 대상에 대입합니다: store.Fault=new IOException("synthetic synchronous store read failure") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("synthetic synchronous store read failure") |
| 66 | local-declaration | 지역 변수를 선언합니다: var failed=false; |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: failed=false |
| 67 | assignment | 값을 대상에 대입합니다: failed=error.Message.Contains("synthetic synchronous") |
| 67 | await | 비동기 완료를 기다립니다: await backend.EnsureCurrentAsync(source,default) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.EnsureCurrentAsync(source,default) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.Message.Contains("synthetic synchronous") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(failed&&store.Writes==0) |
| 67 | catch | 지정 예외를 처리합니다: catch (IOException error) |
| 67 | try | 예외 처리 범위입니다: try |
| 68 | assignment | 값을 대상에 대입합니다: store.Fault=null |
| 68 | await | 비동기 완료를 기다립니다: await backend.EnsureCurrentAsync(source,default) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.EnsureCurrentAsync(source,default) |
| 69 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllBytesAsync(saved.FilePath) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytesAsync(saved.FilePath) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Encoding.UTF8.GetString(bytes) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: original.Replace("0.002000","0.004000") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Encoding.UTF8.GetBytes(changed) |
| 69 | local-declaration | 지역 변수를 선언합니다: var bytes=await System.IO.File.ReadAllBytesAsync(saved.FilePath); |
| 69 | local-declaration | 지역 변수를 선언합니다: var original=System.Text.Encoding.UTF8.GetString(bytes); |
| 69 | local-declaration | 지역 변수를 선언합니다: var changed=original.Replace("0.002000","0.004000"); |
| 69 | local-declaration | 지역 변수를 선언합니다: var replacement=System.Text.Encoding.UTF8.GetBytes(changed); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: bytes=await System.IO.File.ReadAllBytesAsync(saved.FilePath) |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: original=System.Text.Encoding.UTF8.GetString(bytes) |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: changed=original.Replace("0.002000","0.004000") |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: replacement=System.Text.Encoding.UTF8.GetBytes(changed) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(changed!=original&&replacement.Length==bytes.Length) |
| 71 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllBytesAsync(saved.FilePath,replacement) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.GetLastWriteTimeUtc(saved.FilePath) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllBytesAsync(saved.FilePath,replacement) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.SetLastWriteTimeUtc(saved.FilePath,stamp) |
| 71 | local-declaration | 지역 변수를 선언합니다: var stamp=System.IO.File.GetLastWriteTimeUtc(saved.FilePath); |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: stamp=System.IO.File.GetLastWriteTimeUtc(saved.FilePath) |
| 72 | await | 비동기 완료를 기다립니다: await Reject(()=>backend.EnsureCurrentAsync(source,default)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>backend.EnsureCurrentAsync(source,default)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.EnsureCurrentAsync(source,default) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(store.Writes==0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunNativeIoSchedulingChecks"]
 N0["L22 try"]
 M -->|포함| N0
 N1["L28 finally"]
 N0 -->|포함| N1
 N2["L35 try"]
 M -->|포함| N2
 N3["L41 finally"]
 N2 -->|포함| N3
 N4["L48 try"]
 M -->|포함| N4
 N5["L51 catch"]
 N4 -->|포함| N5
 N6["L51 try"]
 N4 -->|포함| N6
 N7["L53 finally"]
 N4 -->|포함| N7
 N8["L59 try"]
 M -->|포함| N8
 N9["L60 finally"]
 N8 -->|포함| N9
 N10["L67 catch"]
 M -->|포함| N10
 N11["L67 try"]
 M -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Setup` · L13–17

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:13–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L13-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Program.Fixture Fixture, Program.SchedulingOffsets Store, Drilling.UI.Menu.Menus.CManualInspectionBackend Backend) Setup() |
| 접근/수식자 | Private / static |
| 반환/값 타입 | (Program.Fixture Fixture, Program.SchedulingOffsets Store, Drilling.UI.Menu.Menus.CManualInspectionBackend Backend) |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:148:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | new SchedulingOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Dispatcher.FromThread | unresolved | None |
| 16 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | new CRecipeManager | resolved | Drilling.Common.Managers.CRecipeManager.CRecipeManager(Drilling.Common.Managers.CRecipeFileBase) · Drilling.Common/Managers/CRecipeManager.cs:11 |
| 16 | new RecipesFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | owner.CheckAccess | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SchedulingOffsets(f.Offsets) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.FromThread(Thread.CurrentThread) |
| 15 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 15 | local-declaration | 지역 변수를 선언합니다: var store=new SchedulingOffsets(f.Offsets); |
| 15 | local-declaration | 지역 변수를 선언합니다: var owner=Dispatcher.FromThread(Thread.CurrentThread); |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: store=new SchedulingOffsets(f.Offsets) |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: owner=Dispatcher.FromThread(Thread.CurrentThread) |
| 16 | assignment | 값을 대상에 대입합니다: store.SelectionOutsideOwner=true |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(f.Review,new CRecipeManager(new RecipesFile(f)),f.Settings,f.Results,store,()=>{if(owner is not null&&!owner.CheckAccess())store.SelectionOutsideOwner=true;return f.Selected;},null,()=>{}) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRecipeManager(new RecipesFile(f)) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipesFile(f) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.CheckAccess() |
| 16 | if | 조건에 따라 분기합니다: if (owner is not null&&!owner.CheckAccess()) |
| 16 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,store,new(f.Review,new CRecipeManager(new RecipesFile(f)),f.Settings,f.Results,store,()=>{if(owner is not null&&!owner.CheckAccess())store.SelectionOutsideOwner=true;return f.Selected;},null,()=>{})); |
| 16 | return | 호출자에게 값 또는 제어를 반환합니다: return f.Selected; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Setup"]
 N0["L16 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Entered` · L77–77

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Program.SchedulingOffsets.Entered |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 77 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Entered` · L77–77

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Program.SchedulingOffsets.Entered.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Entered` · L77–77

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.SchedulingOffsets.Entered.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Threading.Tasks.TaskCompletionSource | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Release` · L78–78

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.ManualResetEventSlim Program.SchedulingOffsets.Release |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Threading.ManualResetEventSlim |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 78 | new | resolved | System.Threading.ManualResetEventSlim.ManualResetEventSlim(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false) |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: Release=new(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ReadThreadId` · L78–78

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.SchedulingOffsets.ReadThreadId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Writes` · L78–78

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.SchedulingOffsets.Writes |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SelectionOutsideOwner` · L78–78

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.SchedulingOffsets.SelectionOutsideOwner |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Fault` · L78–78

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Exception? Program.SchedulingOffsets.Fault |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Exception? |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `armed` · L78–78

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.SchedulingOffsets.armed |
| 접근/수식자 | Private / private, volatile |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Arm` · L79–79

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.SchedulingOffsets.Arm() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 79 | Release.Reset | resolved | void System.Threading.ManualResetEventSlim.Reset() |
| 79 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 79 | assignment | 값을 대상에 대입합니다: Entered=new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 79 | assignment | 값을 대상에 대입합니다: armed=true |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Release.Reset() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Disarm` · L80–80

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.SchedulingOffsets.Disarm() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 80 | Release.Set | resolved | void System.Threading.ManualResetEventSlim.Set() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 80 | assignment | 값을 대상에 대입합니다: armed=false |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Release.Set() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RootPath` · L81–81

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.SchedulingOffsets.RootPath |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadLatest` · L82–87

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:82–87](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L82-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.SchedulingOffsets.LoadLatest(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 84 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 85 | Entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 85 | Release.Wait | resolved | bool System.Threading.ManualResetEventSlim.Wait(System.TimeSpan, System.Threading.CancellationToken) |
| 85 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 85 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |
| 86 | inner.LoadLatest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 84 | if | 조건에 따라 분기합니다: if (Fault is { } fault) |
| 84 | throw | 예외를 발생/전달합니다: throw fault; |
| 85 | assignment | 값을 대상에 대입합니다: ReadThreadId=Environment.CurrentManagedThreadId |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Entered.TrySetResult() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Release.Wait(TimeSpan.FromSeconds(5),token) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException("Synchronous read gate was not released; dispatcher remained blocked.") |
| 85 | if | 조건에 따라 분기합니다: if (armed) |
| 85 | if | 조건에 따라 분기합니다: if (!Release.Wait(TimeSpan.FromSeconds(5),token)) |
| 85 | throw | 예외를 발생/전달합니다: throw new TimeoutException("Synchronous read gate was not released; dispatcher remained blocked."); |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.LoadLatest(id,token) |
| 86 | return | 호출자에게 값 또는 제어를 반환합니다: return inner.LoadLatest(id,token); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadLatest"]
 N0["L84 if"]
 M -->|포함| N0
 N1["L85 if"]
 M -->|포함| N1
 N2["L85 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNew` · L88–88

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.SchedulingOffsets.SaveNew(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 88 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 88 | throw | 예외를 발생/전달합니다: throw new NotSupportedException(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindSourceApplication` · L89–89

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Program.SchedulingOffsets.FindSourceApplication(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | inner.FindSourceApplication | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.FindSourceApplication(id,path,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindCommittedSourceApplication` · L90–90

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Program.SchedulingOffsets.FindCommittedSourceApplication(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 90 | inner.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.FindCommittedSourceApplication(id,path,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewFromSource` · L91–91

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.SchedulingOffsets.SaveNewFromSource(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| path | string | None | False /  |
| duplicate | bool | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 91 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 91 | throw | 예외를 발생/전달합니다: throw new NotSupportedException(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RollbackLatest` · L92–92

[tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> Program.SchedulingOffsets.RollbackLatest(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs:5364:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 92 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 92 | throw | 예외를 발생/전달합니다: throw new NotSupportedException(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/NativeIoSchedulingCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
