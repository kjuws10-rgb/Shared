# tests/ManualInspection/ControllerHarness/Program.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 10ecde77554808c14561ea94c2980424e555e77aa990a163c89291e6ea45cd70 |
| 파일 분류 | code |
| 원본 크기/행 | 55,160 bytes / 455 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/a16a047b109c926b8c98.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 10–455 | Program |
| FakeBackend | ClassDeclaration | 357–454 | FakeBackend:IManualInspectionBackend |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Results | FieldDeclaration | L12–12 | System.Collections.Generic.List<object> Program.Results |
| Failed | FieldDeclaration | L13–13 | int Program.Failed |
| Root | FieldDeclaration | L14–14 | string Program.Root |
| Main | MethodDeclaration | L15–23 | int Program.Main(string[]) |
| RunAsync | MethodDeclaration | L24–108 | System.Threading.Tasks.Task<int> Program.RunAsync(string[]) |
| CopyApply | LocalFunctionStatement | L37–37 | System.Threading.Tasks.Task CopyApply() |
| VendorAssemblies | MethodDeclaration | L109–109 | string[] Program.VendorAssemblies() |
| RunSelectedCorrectionChecks | MethodDeclaration | L110–190 | System.Threading.Tasks.Task Program.RunSelectedCorrectionChecks() |
| RunAutomaticOffsetDraftRecoveryChecks | MethodDeclaration | L191–265 | System.Threading.Tasks.Task Program.RunAutomaticOffsetDraftRecoveryChecks() |
| RunBulkReentryChecks | MethodDeclaration | L266–301 | System.Threading.Tasks.Task Program.RunBulkReentryChecks() |
| RunEmptyOffsetMeasurementChecks | MethodDeclaration | L302–338 | System.Threading.Tasks.Task Program.RunEmptyOffsetMeasurementChecks() |
| Empty | LocalFunctionStatement | L304–309 | void Empty(Program.FakeBackend) |
| StageLegacyInitDraft | MethodDeclaration | L342–349 | System.Threading.Tasks.Task Program.StageLegacyInitDraft(Drilling.UI.Menu.Menus.CManualInspectionController, System.Collections.Generic.IReadOnlyList<string>?, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| Do | MethodDeclaration | L350–350 | System.Threading.Tasks.Task Program.Do(Drilling.UI.Menu.Menus.CManualInspectionController, Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>?, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| Prepared | MethodDeclaration | L351–351 | System.Threading.Tasks.Task Program.Prepared(Drilling.UI.Menu.Menus.CManualInspectionController) |
| Fixture | MethodDeclaration | L352–352 | (Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController) Program.Fixture(bool, bool) |
| Loaded | MethodDeclaration | L353–353 | System.Threading.Tasks.Task<(Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController)> Program.Loaded(bool) |
| True | MethodDeclaration | L354–354 | void Program.True(bool) |
| Near | MethodDeclaration | L354–354 | void Program.Near(double, double) |
| Throws | MethodDeclaration | L355–355 | System.Threading.Tasks.Task Program.Throws(System.Func<System.Threading.Tasks.Task>) |
| Check | MethodDeclaration | L356–356 | System.Threading.Tasks.Task Program.Check(string, System.Func<System.Threading.Tasks.Task>) |
| IsSimulation | PropertyDeclaration | L359–359 | bool Program.FakeBackend.IsSimulation |
| StateDirectory | PropertyDeclaration | L359–359 | string Program.FakeBackend.StateDirectory |
| get_StateDirectory | GetAccessorDeclaration | L359–359 | string Program.FakeBackend.StateDirectory.get |
| Source | FieldDeclaration | L359–359 | Drilling.UI.Menu.Menus.CManualInspectionSource Program.FakeBackend.Source |
| Loads | FieldDeclaration | L359–359 | int Program.FakeBackend.Loads |
| Saves | FieldDeclaration | L359–359 | int Program.FakeBackend.Saves |
| StopCalls | FieldDeclaration | L359–359 | int Program.FakeBackend.StopCalls |
| Ensures | FieldDeclaration | L359–359 | int Program.FakeBackend.Ensures |
| Guards | FieldDeclaration | L359–359 | int Program.FakeBackend.Guards |
| FailSave | FieldDeclaration | L359–359 | bool Program.FakeBackend.FailSave |
| Stale | FieldDeclaration | L359–359 | bool Program.FakeBackend.Stale |
| Hold | FieldDeclaration | L359–359 | bool Program.FakeBackend.Hold |
| Simulation | FieldDeclaration | L359–359 | bool Program.FakeBackend.Simulation |
| FailKey | FieldDeclaration | L359–359 | string? Program.FakeBackend.FailKey |
| NewX | FieldDeclaration | L359–359 | double Program.FakeBackend.NewX |
| NewY | FieldDeclaration | L359–359 | double Program.FakeBackend.NewY |
| NewJudge | FieldDeclaration | L359–359 | string Program.FakeBackend.NewJudge |
| Executed | FieldDeclaration | L359–359 | System.Collections.Generic.List<string> Program.FakeBackend.Executed |
| SourceIds | FieldDeclaration | L359–359 | System.Collections.Generic.List<string> Program.FakeBackend.SourceIds |
| FlyingKeys | FieldDeclaration | L359–359 | System.Collections.Generic.List<string> Program.FakeBackend.FlyingKeys |
| ReceiptSeeds | FieldDeclaration | L360–360 | System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>> Program.FakeBackend.ReceiptSeeds |
| SavedConsumption | FieldDeclaration | L360–360 | System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>> Program.FakeBackend.SavedConsumption |
| LoadHook | FieldDeclaration | L361–361 | System.Func<Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FakeBackend.LoadHook |
| FileSources | FieldDeclaration | L362–362 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionSource> Program.FakeBackend.FileSources |
| LoadedPaths | FieldDeclaration | L363–363 | System.Collections.Generic.List<string?> Program.FakeBackend.LoadedPaths |
| CumulativeInitializations | FieldDeclaration | L364–364 | System.Collections.Generic.List<bool> Program.FakeBackend.CumulativeInitializations |
| ExportedBundles | FieldDeclaration | L365–365 | System.Collections.Generic.List<(string Path, bool Draft, bool Initialize, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Values)> Program.FakeBackend.ExportedBundles |
| ImportedBundleValues | FieldDeclaration | L366–366 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? Program.FakeBackend.ImportedBundleValues |
| ImportedInitializedOffsetKeys | PropertyDeclaration | L367–367 | System.Collections.Generic.IReadOnlySet<string> Program.FakeBackend.ImportedInitializedOffsetKeys |
| get_ImportedInitializedOffsetKeys | GetAccessorDeclaration | L367–367 | System.Collections.Generic.IReadOnlySet<string> Program.FakeBackend.ImportedInitializedOffsetKeys.get |
| set_ImportedInitializedOffsetKeys | SetAccessorDeclaration | L367–367 | void Program.FakeBackend.ImportedInitializedOffsetKeys.set |
| SaveHook | FieldDeclaration | L368–368 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FakeBackend.SaveHook |
| StopHook | FieldDeclaration | L369–369 | System.Action? Program.FakeBackend.StopHook |
| PointHook | FieldDeclaration | L370–370 | System.Action<string>? Program.FakeBackend.PointHook |
| BeforePointResult | FieldDeclaration | L371–371 | System.Func<string, System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FakeBackend.BeforePointResult |
| EnsureHook | FieldDeclaration | L372–372 | System.Action? Program.FakeBackend.EnsureHook |
| Position | FieldDeclaration | L373–373 | Drilling.UI.Menu.Menus.CManualInspectionPosition? Program.FakeBackend.Position |
| PositionReads | FieldDeclaration | L374–374 | int Program.FakeBackend.PositionReads |
| PositionHook | FieldDeclaration | L375–375 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FakeBackend.PositionHook |
| FlyingActiveHook | FieldDeclaration | L376–376 | System.Action<System.Action<System.Collections.Generic.IReadOnlyList<string>>>? Program.FakeBackend.FlyingActiveHook |
| AfterLineHook | FieldDeclaration | L377–377 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FakeBackend.AfterLineHook |
| CancellationCallbackThrows | FieldDeclaration | L378–378 | bool Program.FakeBackend.CancellationCallbackThrows |
| RejectGuard | FieldDeclaration | L378–378 | bool Program.FakeBackend.RejectGuard |
| WatchRoots | PropertyDeclaration | L379–379 | System.Collections.Generic.IReadOnlyList<string> Program.FakeBackend.WatchRoots |
| get_WatchRoots | GetAccessorDeclaration | L379–379 | System.Collections.Generic.IReadOnlyList<string> Program.FakeBackend.WatchRoots.get |
| set_WatchRoots | SetAccessorDeclaration | L379–379 | void Program.FakeBackend.WatchRoots.set |
| ConsumedMeasurements | PropertyDeclaration | L380–380 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Program.FakeBackend.ConsumedMeasurements |
| Entered | FieldDeclaration | L381–381 | System.Threading.Tasks.TaskCompletionSource Program.FakeBackend.Entered |
| CancelObserved | FieldDeclaration | L381–381 | System.Threading.Tasks.TaskCompletionSource Program.FakeBackend.CancelObserved |
| Release | FieldDeclaration | L381–381 | System.Threading.Tasks.TaskCompletionSource Program.FakeBackend.Release |
| .ctor | ConstructorDeclaration | L382–387 | Program.FakeBackend.FakeBackend(string, bool, bool) |
| LoadAsync | MethodDeclaration | L388–388 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.FakeBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| GuardOperation | MethodDeclaration | L389–389 | void Program.FakeBackend.GuardOperation() |
| EnsureCurrentAsync | MethodDeclaration | L390–390 | System.Threading.Tasks.Task Program.FakeBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ReadCurrentPositionAsync | MethodDeclaration | L391–396 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> Program.FakeBackend.ReadCurrentPositionAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ExecutePointAsync | MethodDeclaration | L397–401 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.FakeBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L402–402 | System.Threading.Tasks.Task Program.FakeBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L403–409 | System.Threading.Tasks.Task Program.FakeBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L410–421 | System.Threading.Tasks.Task Program.FakeBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) |
| SaveAsync | MethodDeclaration | L422–439 | System.Threading.Tasks.Task<string> Program.FakeBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| SaveCumulativeAsync | MethodDeclaration | L440–450 | System.Threading.Tasks.Task<string> Program.FakeBackend.SaveCumulativeAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| ExportOffsetBundleAsync | MethodDeclaration | L451–451 | System.Threading.Tasks.Task Program.FakeBackend.ExportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, bool, System.Threading.CancellationToken) |
| ImportOffsetBundleAsync | MethodDeclaration | L452–452 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Program.FakeBackend.ImportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| Stop | MethodDeclaration | L453–453 | void Program.FakeBackend.Stop() |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `Results` · L12–12

[tests/ManualInspection/ControllerHarness/Program.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<object> Program.Results |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.List<object> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: Results=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Failed` · L13–13

[tests/ManualInspection/ControllerHarness/Program.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Failed |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Root` · L14–14

[tests/ManualInspection/ControllerHarness/Program.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.Root |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 14 | Path.GetTempPath | resolved | string System.IO.Path.GetTempPath() |
| 14 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 14 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetTempPath(),"A3ManualInspectionControllerTests",Guid.NewGuid().ToString("N")) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetTempPath() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: Root=Path.Combine(Path.GetTempPath(),"A3ManualInspectionControllerTests",Guid.NewGuid().ToString("N")) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Main` · L15–23

[tests/ManualInspection/ControllerHarness/Program.cs:15–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L15-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Main(string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| args | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | new Application | unresolved | None |
| 19 | SynchronizationContext.SetSynchronizationContext | candidate | OverloadResolutionFailure |
| 19 | new DispatcherSynchronizationContext | unresolved | None |
| 21 | app.Dispatcher.BeginInvoke | unresolved | None |
| 21 | RunAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | app.Shutdown | unresolved | None |
| 22 | app.Run | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | assignment | 값을 대상에 대입합니다: ShutdownMode=ShutdownMode.OnExplicitShutdown |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Application { ShutdownMode=ShutdownMode.OnExplicitShutdown } |
| 18 | local-declaration | 지역 변수를 선언합니다: var app=new Application { ShutdownMode=ShutdownMode.OnExplicitShutdown }; |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: app=new Application { ShutdownMode=ShutdownMode.OnExplicitShutdown } |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizationContext.SetSynchronizationContext(new DispatcherSynchronizationContext(app.Dispatcher)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherSynchronizationContext(app.Dispatcher) |
| 20 | local-declaration | 지역 변수를 선언합니다: var result=1; |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: result=1 |
| 21 | assignment | 값을 대상에 대입합니다: result=await RunAsync(args) |
| 21 | await | 비동기 완료를 기다립니다: await RunAsync(args) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: app.Dispatcher.BeginInvoke(async()=>{try{result=await RunAsync(args);}finally{app.Shutdown(result);}}) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunAsync(args) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: app.Shutdown(result) |
| 21 | finally | 종료 정리 구간입니다: finally |
| 21 | try | 예외 처리 범위입니다: try |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: app.Run() |
| 22 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Main"]
 N0["L21 finally"]
 M -->|포함| N0
 N1["L21 try"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunAsync` · L24–108

[tests/ManualInspection/ControllerHarness/Program.cs:24–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L24-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<int> Program.RunAsync(string[]) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<int> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| args | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | Check | candidate | OverloadResolutionFailure |
| 26 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | True | candidate | OverloadResolutionFailure |
| 27 | Check | candidate | OverloadResolutionFailure |
| 27 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | True | candidate | OverloadResolutionFailure |
| 28 | Check | candidate | OverloadResolutionFailure |
| 28 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | c.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:466 |
| 28 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 28 | True | candidate | OverloadResolutionFailure |
| 29 | Check | candidate | OverloadResolutionFailure |
| 29 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Check | candidate | OverloadResolutionFailure |
| 30 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | True | candidate | OverloadResolutionFailure |
| 30 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 31 | Check | candidate | OverloadResolutionFailure |
| 31 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | True | candidate | OverloadResolutionFailure |
| 31 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Check | candidate | OverloadResolutionFailure |
| 32 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | True | candidate | OverloadResolutionFailure |
| 32 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | True | candidate | OverloadResolutionFailure |
| 33 | Check | candidate | OverloadResolutionFailure |
| 33 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Check | candidate | OverloadResolutionFailure |
| 34 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | True | candidate | OverloadResolutionFailure |
| 35 | Check | candidate | OverloadResolutionFailure |
| 35 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | True | candidate | OverloadResolutionFailure |
| 36 | Check | candidate | OverloadResolutionFailure |
| 36 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Check | candidate | OverloadResolutionFailure |
| 37 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | CopyApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | CopyApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | True | candidate | OverloadResolutionFailure |
| 38 | Check | candidate | OverloadResolutionFailure |
| 38 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 39 | Check | candidate | OverloadResolutionFailure |
| 39 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | True | candidate | OverloadResolutionFailure |
| 40 | Check | candidate | OverloadResolutionFailure |
| 40 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | True | candidate | OverloadResolutionFailure |
| 41 | Check | candidate | OverloadResolutionFailure |
| 41 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | True | candidate | OverloadResolutionFailure |
| 42 | Check | candidate | OverloadResolutionFailure |
| 42 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Check | candidate | OverloadResolutionFailure |
| 43 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | f.Executed.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 43 | f.Executed.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 44 | Check | candidate | OverloadResolutionFailure |
| 44 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | f.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 44 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 44 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | c.RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1479 |
| 44 | f.CancelObserved.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 44 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | f.Release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 44 | True | candidate | OverloadResolutionFailure |
| 45 | Check | candidate | OverloadResolutionFailure |
| 45 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | f.Source.Values.ToDictionary | unresolved | None |
| 45 | f.Source.Points.Append(other).ToArray | unresolved | None |
| 45 | f.Source.Points.Append | unresolved | None |
| 45 | Do | candidate | OverloadResolutionFailure |
| 45 | Do | candidate | OverloadResolutionFailure |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | f.FlyingKeys.ToHashSet().SetEquals | unresolved | None |
| 45 | f.FlyingKeys.ToHashSet | unresolved | None |
| 46 | Check | candidate | OverloadResolutionFailure |
| 46 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | True | candidate | OverloadResolutionFailure |
| 47 | Check | candidate | OverloadResolutionFailure |
| 47 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | c.Snapshot.Points.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 47 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | True | candidate | OverloadResolutionFailure |
| 47 | c.Snapshot.Points.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 48 | Check | candidate | OverloadResolutionFailure |
| 48 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Check | candidate | OverloadResolutionFailure |
| 49 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Check | candidate | OverloadResolutionFailure |
| 50 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 50 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | File.ReadAllTextAsync | unresolved | None |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | text.Contains | unresolved | None |
| 50 | text.Contains | unresolved | None |
| 50 | text.Contains | unresolved | None |
| 50 | text.Contains | unresolved | None |
| 51 | Check | candidate | OverloadResolutionFailure |
| 51 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | True | candidate | OverloadResolutionFailure |
| 51 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Check | candidate | OverloadResolutionFailure |
| 52 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 52 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Do | candidate | OverloadResolutionFailure |
| 52 | True | candidate | OverloadResolutionFailure |
| 52 | Do | candidate | OverloadResolutionFailure |
| 52 | True | candidate | OverloadResolutionFailure |
| 52 | fresh.Executed.SequenceEqual | unresolved | None |
| 53 | Check | candidate | OverloadResolutionFailure |
| 53 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 53 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Do | candidate | OverloadResolutionFailure |
| 53 | Do | candidate | OverloadResolutionFailure |
| 53 | Do | candidate | OverloadResolutionFailure |
| 53 | True | candidate | OverloadResolutionFailure |
| 54 | Check | candidate | OverloadResolutionFailure |
| 54 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | c.Snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 55 | Check | candidate | OverloadResolutionFailure |
| 55 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | text.Contains | resolved | bool string.Contains(string) |
| 55 | text.Contains | resolved | bool string.Contains(string) |
| 55 | text.Contains | resolved | bool string.Contains(string) |
| 56 | Check | candidate | OverloadResolutionFailure |
| 56 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | new FakeBackend | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 56 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | True | candidate | OverloadResolutionFailure |
| 56 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 56 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 57 | Check | candidate | OverloadResolutionFailure |
| 57 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 57 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 57 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 57 | File.WriteAllTextAsync | unresolved | None |
| 57 | new FakeBackend | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 57 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | True | candidate | OverloadResolutionFailure |
| 58 | Check | candidate | OverloadResolutionFailure |
| 58 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | True | candidate | OverloadResolutionFailure |
| 58 | new FakeBackend | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 58 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | True | candidate | OverloadResolutionFailure |
| 58 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | True | candidate | OverloadResolutionFailure |
| 59 | Check | candidate | OverloadResolutionFailure |
| 59 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | fresh.ReceiptSeeds.AddRange | unresolved | None |
| 59 | Do | candidate | OverloadResolutionFailure |
| 59 | Do | candidate | OverloadResolutionFailure |
| 59 | Do | candidate | OverloadResolutionFailure |
| 59 | True | candidate | OverloadResolutionFailure |
| 60 | Check | candidate | OverloadResolutionFailure |
| 60 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 60 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 60 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 60 | File.Delete | unresolved | None |
| 60 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 60 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | Directory.Delete | resolved | void System.IO.Directory.Delete(string) |
| 60 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | True | candidate | OverloadResolutionFailure |
| 61 | Check | candidate | OverloadResolutionFailure |
| 61 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | c.StopAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1495 |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | True | candidate | OverloadResolutionFailure |
| 78 | RunSynchronizationChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | RunFinalOffsetSyncChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | RunCoverageChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | RunHardeningChecks | candidate | OverloadResolutionFailure |
| 82 | RunPresentationChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | RunCellOverviewChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | RunOffsetInitChecks | candidate | OverloadResolutionFailure |
| 85 | RunMeasurementWorkflowChecks | candidate | OverloadResolutionFailure |
| 86 | RunBulkHistoryChecks | candidate | OverloadResolutionFailure |
| 87 | RunEmptyOffsetMeasurementChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | RunBulkReentryChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | RunAutomaticOffsetDraftRecoveryChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | RunSelectedCorrectionChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | RunRepresentativeChecks | candidate | OverloadResolutionFailure |
| 92 | RunRetryVisibilityChecks | candidate | OverloadResolutionFailure |
| 93 | RunFirstLoadStateChecks | candidate | OverloadResolutionFailure |
| 94 | RunInitRecoveryChecks | candidate | OverloadResolutionFailure |
| 95 | RunStartupFinalOffsetsCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | RunRepresentativeApplyChecks | candidate | OverloadResolutionFailure |
| 97 | RunBulkFinalVerificationChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | RunCellCsvWorkflowChecks | candidate | OverloadResolutionFailure |
| 99 | RunReplacementWorkflowChecks | candidate | OverloadResolutionFailure |
| 100 | RunPerformanceCorrectnessChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | RunRefreshScopeChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | RunLocateAndMultiCellChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Check | candidate | OverloadResolutionFailure |
| 103 | True | candidate | OverloadResolutionFailure |
| 103 | Application.Current.GetType | unresolved | None |
| 103 | True | candidate | OverloadResolutionFailure |
| 103 | VendorAssemblies().Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 103 | VendorAssemblies | candidate | OverloadResolutionFailure |
| 104 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 104 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 104 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 104 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 106 | File.WriteAllTextAsync | unresolved | None |
| 106 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schemaVersion, bool passed,  count, Program.Failed failed, Program.Results tests, System.Collections.Generic.List<object> presentation, string? controllerAssembly, string controllerAssemblySha256, string[] loadedVendorAssemblies, string scope>>(<anonymous type: string schemaVersion, bool passed,  count, Program.Failed failed, Program.Results tests, System.Collections.Generic.List<object> presentation, string? controllerAssembly, string controllerAssemblySha256, string[] loadedVendorAssemblies, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 106 | assembly.GetName | resolved · 동적 구현 선택 가능 | System.Reflection.AssemblyName System.Reflection.Assembly.GetName() |
| 106 | Convert.ToHexString(SHA256.HashData(await File.ReadAllBytesAsync(assembly.Location))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 106 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 106 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 106 | File.ReadAllBytesAsync | unresolved | None |
| 106 | VendorAssemblies | candidate | OverloadResolutionFailure |
| 106 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 107 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 26 | await | 비동기 완료를 기다립니다: await Check("constructor_has_no_implicit_backend_operation",async()=>{var(f,c)=Fixture();True(f.Loads==0&&f.Saves==0&&f.Executed.Count==0);await Task.CompletedTask;}) |
| 26 | await | 비동기 완료를 기다립니다: await Task.CompletedTask |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("constructor_has_no_implicit_backend_operation",async()=>{var(f,c)=Fixture();True(f.Loads==0&&f.Saves==0&&f.Executed.Count==0);await Task.CompletedTask;}) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads==0&&f.Saves==0&&f.Executed.Count==0) |
| 27 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 27 | await | 비동기 완료를 기다립니다: await Check("load_projects_current_native_source",async()=>{var(f,c)=await Loaded();True(c.Snapshot.Points.Count==3&&!c.IsBusy&&!c.Snapshot.IsReadOnly&&f.Loads==1);}) |
| 27 | await | 비동기 완료를 기다립니다: await Loaded() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("load_projects_current_native_source",async()=>{var(f,c)=await Loaded();True(c.Snapshot.Points.Count==3&&!c.IsBusy&&!c.Snapshot.IsReadOnly&&f.Loads==1);}) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Count==3&&!c.IsBusy&&!c.Snapshot.IsReadOnly&&f.Loads==1) |
| 28 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 28 | assignment | 값을 대상에 대입합니다: ExpectedVersion=c.Snapshot.Version-1 |
| 28 | assignment | 값을 대상에 대입합니다: Keys=["P1"] |
| 28 | await | 비동기 완료를 기다립니다: await Check("stale_ui_version_rejects_before_side_effect",async()=>{var(f,c)=await Loaded();await Throws(()=>c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Move,new(){ExpectedVersion=c.Snapshot.Version-1,Keys=["P1"]}));True(f.Execu |
| 28 | await | 비동기 완료를 기다립니다: await Loaded() |
| 28 | await | 비동기 완료를 기다립니다: await Throws(()=>c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Move,new(){ExpectedVersion=c.Snapshot.Version-1,Keys=["P1"]})) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("stale_ui_version_rejects_before_side_effect",async()=>{var(f,c)=await Loaded();await Throws(()=>c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Move,new(){ExpectedVersion=c.Snapshot.Version-1,Keys=["P1"]}));True(f.E… |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Move,new(){ExpectedVersion=c.Snapshot.Version-1,Keys=["P1"]})) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.Move,new(){ExpectedVersion=c.Snapshot.Version-1,Keys=["P1"]}) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){ExpectedVersion=c.Snapshot.Version-1,Keys=["P1"]} |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==0) |
| 29 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 29 | await | 비동기 완료를 기다립니다: await Check("calculate_and_validate_do_not_save",async()=>{var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate);True(c.Snapshot.CanApply&&f.Saves== |
| 29 | await | 비동기 완료를 기다립니다: await Loaded() |
| 29 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 29 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("calculate_and_validate_do_not_save",async()=>{var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate);True(c.Snapshot.CanApply&&f.Sav… |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CanApply&&f.Saves==0) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.CandidateRows[0].FinalXUm,3) |
| 30 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 30 | await | 비동기 완료를 기다립니다: await Check("legacy_apply_forwards_to_current_cell_bulk_with_internal_validation",async()=>{var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);True( |
| 30 | await | 비동기 완료를 기다립니다: await Loaded() |
| 30 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 30 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("legacy_apply_forwards_to_current_cell_bulk_with_internal_validation",async()=>{var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);T… |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&!c.IsBusy&&c.Snapshot.Points.All(p=>p.BaseXUm!=0)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.BaseXUm!=0) |
| 31 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 31 | await | 비동기 완료를 기다립니다: await Check("save_success_updates_active_and_revision",async()=>{var(f,c)=await Loaded();await Prepared(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);True(f.Saves==1&&c.Snapshot.ActiveRevisionId=="REV-1"&&!c.IsBusy&&!c.Snaps |
| 31 | await | 비동기 완료를 기다립니다: await Loaded() |
| 31 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 31 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("save_success_updates_active_and_revision",async()=>{var(f,c)=await Loaded();await Prepared(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);True(f.Saves==1&&c.Snapshot.ActiveRevisionId=="REV-1"&&!c.IsBusy&&!c.S… |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.ActiveRevisionId=="REV-1"&&!c.IsBusy&&!c.Snapshot.CanApply) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,3) |
| 32 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 32 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 32 | assignment | 값을 대상에 대입합니다: f.FailSave=false |
| 32 | await | 비동기 완료를 기다립니다: await Check("failed_save_preserves_active_and_can_revalidate",async()=>{var(f,c)=await Loaded();await Prepared(c);f.FailSave=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply));Near(c.Snapshot.Points[0].BaseXUm,0);Tr |
| 32 | await | 비동기 완료를 기다립니다: await Loaded() |
| 32 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 32 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 32 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 32 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("failed_save_preserves_active_and_can_revalidate",async()=>{var(f,c)=await Loaded();await Prepared(c);f.FailSave=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply));Near(c.Snapshot.Points[0].BaseXUm,0… |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,0) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.ActiveRevisionId=="INITIAL"&&!c.IsBusy) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.ActiveRevisionId=="REV-1") |
| 33 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 33 | assignment | 값을 대상에 대입합니다: f.Stale=true |
| 33 | await | 비동기 완료를 기다립니다: await Check("changed_backend_context_prevents_save",async()=>{var(f,c)=await Loaded();await Prepared(c);f.Stale=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply));True(f.Saves==0);Near(c.Snapshot.Points[0].BaseXUm,0 |
| 33 | await | 비동기 완료를 기다립니다: await Loaded() |
| 33 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 33 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("changed_backend_context_prevents_save",async()=>{var(f,c)=await Loaded();await Prepared(c);f.Stale=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply));True(f.Saves==0);Near(c.Snapshot.Points[0].BaseX… |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,0) |
| 34 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture(readOnly:true) |
| 34 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Context=f.Source.Context with{LineageValid=false}} |
| 34 | assignment | 값을 대상에 대입합니다: Context=f.Source.Context with{LineageValid=false} |
| 34 | assignment | 값을 대상에 대입합니다: LineageValid=false |
| 34 | await | 비동기 완료를 기다립니다: await Check("legacy_readonly_source_reconnects_for_fresh_current_measurement_without_old_raw_promotion",async()=>{var(f,c)=Fixture(readOnly:true);f.Source=f.Source with{Context=f.Source.Context with{LineageValid=false}};await Do(c |
| 34 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 34 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 34 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"])) |
| 34 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 34 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("legacy_readonly_source_reconnects_for_fresh_current_measurement_without_old_raw_promotion",async()=>{var(f,c)=Fixture(readOnly:true);f.Source=f.Source with{Context=f.Source.Context with{LineageValid=false}};await … |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture(readOnly:true) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Count==3&&!c.Snapshot.IsReadOnly) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"])) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==2&&f.Saves==0&&c.Snapshot.CanApply) |
| 35 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded(ngReference:true) |
| 35 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 35 | assignment | 값을 대상에 대입합니다: Reason="NG inherited" |
| 35 | await | 비동기 완료를 기다립니다: await Check("ng_reference_stages_working_and_preserves_original_without_a_candidate",async()=>{var(f,c)=await Loaded(ngReference:true);var old=c.Snapshot.Points[1].OriginalXUm;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReferenc |
| 35 | await | 비동기 완료를 기다립니다: await Loaded(ngReference:true) |
| 35 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="NG inherited"}) |
| 35 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("ng_reference_stages_working_and_preserves_original_without_a_candidate",async()=>{var(f,c)=await Loaded(ngReference:true);var old=c.Snapshot.Points[1].OriginalXUm;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyRefe… |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded(ngReference:true) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="NG inherited"}) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[1].WorkingJudge=="NG"&&c.Snapshot.Points[1].OriginalXUm==old&&c.Snapshot.Points[1].BaseXUm==0&&!c.Snapshot.CanApply&&f.Saves==1) |
| 35 | local-declaration | 지역 변수를 선언합니다: var old=c.Snapshot.Points[1].OriginalXUm; |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: old=c.Snapshot.Points[1].OriginalXUm |
| 36 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 36 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 36 | assignment | 값을 대상에 대입합니다: Reason="Use native representative" |
| 36 | await | 비동기 완료를 기다립니다: await Check("confirmed_manual_copy_stages_then_explicit_correction_saves",async()=>{var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="Use native representati |
| 36 | await | 비동기 완료를 기다립니다: await Loaded() |
| 36 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="Use native representative"}) |
| 36 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 36 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("confirmed_manual_copy_stages_then_explicit_correction_saves",async()=>{var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="Use native represen… |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="Use native representative"}) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&!c.Snapshot.CanApply) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[1].BaseXUm,3) |
| 37 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 37 | assignment | 값을 대상에 대입합니다: f.NewX=1.5 |
| 37 | await | 비동기 완료를 기다립니다: await Check("new_reference_measurement_changes_durable_manual_source_identity",async()=>{var(f,c)=await Loaded();async Task CopyApply(){await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Rea |
| 37 | await | 비동기 완료를 기다립니다: await Loaded() |
| 37 | await | 비동기 완료를 기다립니다: await CopyApply() |
| 37 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 37 | await | 비동기 완료를 기다립니다: await CopyApply() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("new_reference_measurement_changes_durable_manual_source_identity",async()=>{var(f,c)=await Loaded();async Task CopyApply(){await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1"… |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CopyApply() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CopyApply() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.SourceIds.Count==2&&f.SourceIds[0]!=f.SourceIds[1]) |
| 38 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 38 | await | 비동기 완료를 기다립니다: await Check("move_only_changes_position_not_measurement",async()=>{var(f,c)=await Loaded();var old=c.Snapshot.Points[0].WorkingXUm;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]);True(f.Executed.SequenceEqual(["P1"])&&c.Sna |
| 38 | await | 비동기 완료를 기다립니다: await Loaded() |
| 38 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("move_only_changes_position_not_measurement",async()=>{var(f,c)=await Loaded();var old=c.Snapshot.Points[0].WorkingXUm;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]);True(f.Executed.SequenceEqual(["P1"])&&c… |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1"])&&c.Snapshot.Points[0].WorkingXUm==old&&f.Saves==0) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 38 | local-declaration | 지역 변수를 선언합니다: var old=c.Snapshot.Points[0].WorkingXUm; |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: old=c.Snapshot.Points[0].WorkingXUm |
| 39 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 39 | await | 비동기 완료를 기다립니다: await Check("current_position_measure_rejects_multiple_targets",async()=>{var(f,c)=await Loaded();await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1","P2"]));True(f.Executed.Count==0);}) |
| 39 | await | 비동기 완료를 기다립니다: await Loaded() |
| 39 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1","P2"])) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("current_position_measure_rejects_multiple_targets",async()=>{var(f,c)=await Loaded();await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1","P2"]));True(f.Executed.Count==0);}) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1","P2"])) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1","P2"]) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==0) |
| 40 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 40 | await | 비동기 완료를 기다립니다: await Check("removed_move_measure_correct_rejects_before_any_motion_or_save",async()=>{var(f,c)=await Loaded();await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,["P1","P2"]));True(f.Saves==0&&f.Executed.Count |
| 40 | await | 비동기 완료를 기다립니다: await Loaded() |
| 40 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,["P1","P2"])) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("removed_move_measure_correct_rejects_before_any_motion_or_save",async()=>{var(f,c)=await Loaded();await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,["P1","P2"]));True(f.Saves==0&&f.Executed.C… |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,["P1","P2"])) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,["P1","P2"]) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Executed.Count==0&&!c.Snapshot.HasIncomplete) |
| 41 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 41 | assignment | 값을 대상에 대입합니다: f.NewJudge="NG" |
| 41 | await | 비동기 완료를 기다립니다: await Check("fresh_ng_move_measure_never_saves",async()=>{var(f,c)=await Loaded();f.NewJudge="NG";await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]);True(f.Saves==0&&!c.Snapshot.HasIncomplete&&!c.Snapshot.CanApply&&c.Sn |
| 41 | await | 비동기 완료를 기다립니다: await Loaded() |
| 41 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("fresh_ng_move_measure_never_saves",async()=>{var(f,c)=await Loaded();f.NewJudge="NG";await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]);True(f.Saves==0&&!c.Snapshot.HasIncomplete&&!c.Snapshot.CanApply&&… |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&!c.Snapshot.HasIncomplete&&!c.Snapshot.CanApply&&c.Snapshot.Points[0].WorkingJudge=="NG") |
| 42 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 42 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 42 | await | 비동기 완료를 기다립니다: await Check("partial_error_preserves_remaining_and_blocks_old_candidate",async()=>{var(f,c)=await Loaded();await Prepared(c);f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));True(c.Snap |
| 42 | await | 비동기 완료를 기다립니다: await Loaded() |
| 42 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 42 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 42 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("partial_error_preserves_remaining_and_blocks_old_candidate",async()=>{var(f,c)=await Loaded();await Prepared(c);f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));True(c.… |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CompletedCount==1&&c.Snapshot.RemainingCount==1&&c.Snapshot.HasIncomplete&&!c.IsBusy&&f.Saves==0) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 43 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 43 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 43 | assignment | 값을 대상에 대입합니다: f.FailKey=null |
| 43 | await | 비동기 완료를 기다립니다: await Check("retry_remaining_recovers_without_implicit_auto_correction",async()=>{var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));f.FailKey=null;await Do(c,EN_M |
| 43 | await | 비동기 완료를 기다립니다: await Loaded() |
| 43 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 43 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_remaining_recovers_without_implicit_auto_correction",async()=>{var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));f.FailKey=null;await Do(c,… |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete&&f.Saves==0&&f.Executed.Count(x=>x=="P1")==1&&f.Executed.Count(x=>x=="P2")==2) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.Count(x=>x=="P1") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.Count(x=>x=="P2") |
| 44 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 44 | assignment | 값을 대상에 대입합니다: f.Hold=true |
| 44 | await | 비동기 완료를 기다립니다: await Check("concurrent_command_rejected_and_stop_waits_for_cleanup",async()=>{var(f,c)=await Loaded();f.Hold=true;var running=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]);await f.Entered.Task.WaitAsync(TimeSpan.Fr |
| 44 | await | 비동기 완료를 기다립니다: await Loaded() |
| 44 | await | 비동기 완료를 기다립니다: await f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 44 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"])) |
| 44 | await | 비동기 완료를 기다립니다: await f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 44 | await | 비동기 완료를 기다립니다: await running |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("concurrent_command_rejected_and_stop_waits_for_cleanup",async()=>{var(f,c)=await Loaded();f.Hold=true;var running=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]);await f.Entered.Task.WaitAsync(TimeSpa… |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"])) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.RequestStop() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy&&f.StopCalls==1) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Release.TrySetResult() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&c.Snapshot.HasIncomplete&&f.Saves==0) |
| 44 | local-declaration | 지역 변수를 선언합니다: var running=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: running=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 45 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 45 | assignment | 값을 대상에 대입합니다: Key="OTHER_BEAM" |
| 45 | assignment | 값을 대상에 대입합니다: BeamNo=1 |
| 45 | assignment | 값을 대상에 대입합니다: values[other.Key]=ST_MANUAL_OFFSET.Zero |
| 45 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Append(other).ToArray(),Values=values} |
| 45 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Append(other).ToArray() |
| 45 | assignment | 값을 대상에 대입합니다: Values=values |
| 45 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 45 | await | 비동기 완료를 기다립니다: await Check("flying_expands_only_same_cell_head_row_and_beam",async()=>{var(f,c)=Fixture();var other=f.Source.Points[0] with{Key="OTHER_BEAM",BeamNo=1};var values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Value);values[other.Key] |
| 45 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 45 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"],r=>r with{MeasurementMode="FLYING"}) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("flying_expands_only_same_cell_head_row_and_beam",async()=>{var(f,c)=Fixture();var other=f.Source.Points[0] with{Key="OTHER_BEAM",BeamNo=1};var values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Value);values[other.… |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.ToDictionary(p=>p.Key,p=>p.Value) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Append(other).ToArray() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Append(other) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"],r=>r with{MeasurementMode="FLYING"}) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.FlyingKeys.ToHashSet().SetEquals(["P1","P2"])&&f.Saves==0) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.FlyingKeys.ToHashSet().SetEquals(["P1","P2"]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.FlyingKeys.ToHashSet() |
| 45 | local-declaration | 지역 변수를 선언합니다: var other=f.Source.Points[0] with{Key="OTHER_BEAM",BeamNo=1}; |
| 45 | local-declaration | 지역 변수를 선언합니다: var values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Value); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: other=f.Source.Points[0] with{Key="OTHER_BEAM",BeamNo=1} |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Value) |
| 46 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 46 | assignment | 값을 대상에 대입합니다: Scenario="good" |
| 46 | await | 비동기 완료를 기다립니다: await Check("simulation_example_is_rejected_in_real_backend",async()=>{var(f,c)=await Loaded();await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"}));True(f.Executed.Count==0&&f.Saves= |
| 46 | await | 비동기 완료를 기다립니다: await Loaded() |
| 46 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"})) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("simulation_example_is_rejected_in_real_backend",async()=>{var(f,c)=await Loaded();await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"}));True(f.Executed.Count==0&&f.Sa… |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"})) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"}) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==0&&f.Saves==0&&c.Snapshot.RecipeId=="QA") |
| 47 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 47 | assignment | 값을 대상에 대입합니다: LevelMetric="RADIAL" |
| 47 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=[1,2,3] |
| 47 | assignment | 값을 대상에 대입합니다: LevelNames=["A","B","C","D"] |
| 47 | await | 비동기 완료를 기다립니다: await Check("level_display_change_preserves_judge_and_offsets",async()=>{var(f,c)=await Loaded();var before=c.Snapshot.Points.ToArray();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="RADIAL",Lev |
| 47 | await | 비동기 완료를 기다립니다: await Loaded() |
| 47 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="RADIAL",LevelBoundsUm=[1,2,3],LevelNames=["A","B","C","D"]}) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("level_display_change_preserves_judge_and_offsets",async()=>{var(f,c)=await Loaded();var before=c.Snapshot.Points.ToArray();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="RADIAL"… |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.ToArray() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="RADIAL",LevelBoundsUm=[1,2,3],LevelNames=["A","B","C","D"]}) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.LevelMetric=="RADIAL"&&c.Snapshot.Points.SequenceEqual(before)&&f.Saves==0) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.SequenceEqual(before) |
| 47 | local-declaration | 지역 변수를 선언합니다: var before=c.Snapshot.Points.ToArray(); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: before=c.Snapshot.Points.ToArray() |
| 48 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 48 | assignment | 값을 대상에 대입합니다: LevelMetric="MAX_AXIS" |
| 48 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=[1,2,3] |
| 48 | assignment | 값을 대상에 대입합니다: LevelNames=["A","A","C","D"] |
| 48 | await | 비동기 완료를 기다립니다: await Check("level_duplicate_names_are_rejected",async()=>{var(f,c)=await Loaded();await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=[1,2,3],LevelNames=["A","A"," |
| 48 | await | 비동기 완료를 기다립니다: await Loaded() |
| 48 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=[1,2,3],LevelNames=["A","A","C","D"]})) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("level_duplicate_names_are_rejected",async()=>{var(f,c)=await Loaded();await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=[1,2,3],LevelNames=["A","… |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=[1,2,3],LevelNames=["A","A","C","D"]})) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=[1,2,3],LevelNames=["A","A","C","D"]}) |
| 49 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 49 | assignment | 값을 대상에 대입합니다: LevelMetric="MAX_AXIS" |
| 49 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=b |
| 49 | assignment | 값을 대상에 대입합니다: LevelNames=["A","B","C","D"] |
| 49 | await | 비동기 완료를 기다립니다: await Check("level_zero_and_nonfinite_boundaries_are_rejected",async()=>{var(f,c)=await Loaded();foreach(var b in new[]{new[]{0d,2,3},new[]{double.NaN,2,3}})await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r= |
| 49 | await | 비동기 완료를 기다립니다: await Loaded() |
| 49 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=b,LevelNames=["A","B","C","D"]})) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("level_zero_and_nonfinite_boundaries_are_rejected",async()=>{var(f,c)=await Loaded();foreach(var b in new[]{new[]{0d,2,3},new[]{double.NaN,2,3}})await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,nul… |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=b,LevelNames=["A","B","C","D"]})) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,null,r=>r with{LevelMetric="MAX_AXIS",LevelBoundsUm=b,LevelNames=["A","B","C","D"]}) |
| 49 | foreach | 컬렉션 요소를 순회합니다: foreach (var b in new[]{new[]{0d,2,3},new[]{double.NaN,2,3}}) |
| 50 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 50 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,_)=>path |
| 50 | await | 비동기 완료를 기다립니다: await Check("csv_export_distinguishes_original_working_and_active",async()=>{var(f,c)=await Loaded();var path=Path.Combine(f.StateDirectory,"export.csv");c.ChooseFile=(_,_)=>path;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv |
| 50 | await | 비동기 완료를 기다립니다: await Loaded() |
| 50 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv) |
| 50 | await | 비동기 완료를 기다립니다: await File.ReadAllTextAsync(path) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("csv_export_distinguishes_original_working_and_active",async()=>{var(f,c)=await Loaded();var path=Path.Combine(f.StateDirectory,"export.csv");c.ChooseFile=(_,_)=>path;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Expor… |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"export.csv") |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllTextAsync(path) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(text.Contains("WORK_DX_DESIGN_UM")&&text.Contains("ORIGINAL_DX_DESIGN_UM")&&text.Contains("BASE_X_DESIGN_UM")&&text.Contains("ORIGINAL_RAW")&&f.Saves==0) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("WORK_DX_DESIGN_UM") |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("ORIGINAL_DX_DESIGN_UM") |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("BASE_X_DESIGN_UM") |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("ORIGINAL_RAW") |
| 50 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.StateDirectory,"export.csv"); |
| 50 | local-declaration | 지역 변수를 선언합니다: var text=await File.ReadAllTextAsync(path); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.StateDirectory,"export.csv") |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: text=await File.ReadAllTextAsync(path) |
| 51 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 51 | await | 비동기 완료를 기다립니다: await Check("rollback_creates_new_revision_and_restores_base",async()=>{var(f,c)=await Loaded();await Prepared(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Rollback);True(f.Saves==2 |
| 51 | await | 비동기 완료를 기다립니다: await Loaded() |
| 51 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 51 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 51 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Rollback) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("rollback_creates_new_revision_and_restores_base",async()=>{var(f,c)=await Loaded();await Prepared(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Rollback);True(f.Save… |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Rollback) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==2&&c.Snapshot.ActiveRevisionId=="REV-2"&&c.Snapshot.Revisions.Count==3) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,0) |
| 52 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 52 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 52 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,_)=>path |
| 52 | assignment | 값을 대상에 대입합니다: var(fresh,g)=Fixture() |
| 52 | assignment | 값을 대상에 대입합니다: g.ChooseFile=(_,_)=>path |
| 52 | await | 비동기 완료를 기다립니다: await Check("export_import_incomplete_session_keeps_remaining_without_motion",async()=>{var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var path=Path.Combine(f. |
| 52 | await | 비동기 완료를 기다립니다: await Loaded() |
| 52 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 52 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 52 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 52 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("export_import_incomplete_session_keeps_remaining_without_motion",async()=>{var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var path=Path.Combin… |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"paused.json") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(g.Snapshot.HasIncomplete&&g.Snapshot.CompletedCount==1&&g.Snapshot.RemainingCount==1&&fresh.Executed.Count==0&&fresh.Saves==0) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!g.Snapshot.HasIncomplete&&fresh.Executed.SequenceEqual(["P2"])&&fresh.Saves==0) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.Executed.SequenceEqual(["P2"]) |
| 52 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.StateDirectory,"paused.json"); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.StateDirectory,"paused.json") |
| 53 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 53 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,_)=>path |
| 53 | assignment | 값을 대상에 대입합니다: var(fresh,g)=Fixture() |
| 53 | assignment | 값을 대상에 대입합니다: fresh.Source=f.Source |
| 53 | assignment | 값을 대상에 대입합니다: g.ChooseFile=(_,_)=>path |
| 53 | await | 비동기 완료를 기다립니다: await Check("roundtrip_session_retains_duplicate_raw_guard",async()=>{var(f,c)=await Loaded();await Prepared(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);var path=Path.Combine(f.StateDirectory,"applied.json");c.ChooseFile=( |
| 53 | await | 비동기 완료를 기다립니다: await Loaded() |
| 53 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 53 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 53 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 53 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 53 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 53 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("roundtrip_session_retains_duplicate_raw_guard",async()=>{var(f,c)=await Loaded();await Prepared(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);var path=Path.Combine(f.StateDirectory,"applied.json");c.ChooseFi… |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"applied.json") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!g.Snapshot.CanApply&&fresh.Saves==0) |
| 53 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.StateDirectory,"applied.json"); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.StateDirectory,"applied.json") |
| 54 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 54 | assignment | 값을 대상에 대입합니다: f.Simulation=true |
| 54 | assignment | 값을 대상에 대입합니다: Scenario="good" |
| 54 | await | 비동기 완료를 기다립니다: await Check("replay_application_does_not_remake_holes_in_same_run",async()=>{var(f,c)=await Loaded();f.Simulation=true;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"});var point=c.Snapshot.P |
| 54 | await | 비동기 완료를 기다립니다: await Loaded() |
| 54 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"}) |
| 54 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,[point.Key]) |
| 54 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 54 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 54 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[point.Key]) |
| 54 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,[point.Key]) |
| 54 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("replay_application_does_not_remake_holes_in_same_run",async()=>{var(f,c)=await Loaded();f.Simulation=true;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"});var point=c.Snapsh… |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"}) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.First(p=>!p.IsMasked) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,[point.Key]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[point.Key]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key==point.Key) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(after.WorkingXUm==x&&after.WorkingYUm==y&&f.Executed.Count==0&&f.Saves==0) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,[point.Key]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanApply) |
| 54 | local-declaration | 지역 변수를 선언합니다: var point=c.Snapshot.Points.First(p=>!p.IsMasked); |
| 54 | local-declaration | 지역 변수를 선언합니다: var x=point.WorkingXUm; |
| 54 | local-declaration | 지역 변수를 선언합니다: var y=point.WorkingYUm; |
| 54 | local-declaration | 지역 변수를 선언합니다: var after=c.Snapshot.Points.Single(p=>p.Key==point.Key); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: point=c.Snapshot.Points.First(p=>!p.IsMasked) |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: x=point.WorkingXUm |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: y=point.WorkingYUm |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: after=c.Snapshot.Points.Single(p=>p.Key==point.Key) |
| 55 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 55 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 55 | assignment | 값을 대상에 대입합니다: Reason="History evidence" |
| 55 | assignment | 값을 대상에 대입합니다: c.ShowDetails=(_,value)=>text=value |
| 55 | assignment | 값을 대상에 대입합니다: text=value |
| 55 | await | 비동기 완료를 기다립니다: await Check("show_point_exposes_preserved_raw_and_full_history",async()=>{var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="History evidence"});string text=" |
| 55 | await | 비동기 완료를 기다립니다: await Loaded() |
| 55 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="History evidence"}) |
| 55 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint,["P2"]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("show_point_exposes_preserved_raw_and_full_history",async()=>{var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="History evidence"});string te… |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="History evidence"}) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint,["P2"]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(text.Contains("Synthetic raw 2")&&text.Contains("REFERENCE_COPY")&&text.Contains("History evidence")&&f.Saves==0) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("Synthetic raw 2") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("REFERENCE_COPY") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("History evidence") |
| 55 | local-declaration | 지역 변수를 선언합니다: string text=""; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: text="" |
| 56 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 56 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 56 | await | 비동기 완료를 기다립니다: await Check("native_load_defers_incomplete_disk_session_without_implicit_motion",async()=>{var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var fresh=new FakeBac |
| 56 | await | 비동기 완료를 기다립니다: await Loaded() |
| 56 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 56 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_load_defers_incomplete_disk_session_without_implicit_motion",async()=>{var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var fresh=new Fak… |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeBackend(f.StateDirectory,false,false) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(fresh) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!g.Snapshot.HasIncomplete&&g.Snapshot.RemainingCount==0&&fresh.Executed.Count==0&&!g.Snapshot.IsReadOnly&&Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"incomplete-operation-*.json").Length==1) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"incomplete-operation-*.json") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 56 | local-declaration | 지역 변수를 선언합니다: var fresh=new FakeBackend(f.StateDirectory,false,false); |
| 56 | local-declaration | 지역 변수를 선언합니다: var g=new CManualInspectionController(fresh); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new FakeBackend(f.StateDirectory,false,false) |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: g=new CManualInspectionController(fresh) |
| 57 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 57 | await | 비동기 완료를 기다립니다: await Check("corrupt_local_session_allows_reconnect_and_fresh_current_measurement",async()=>{var(f,c)=await Loaded();var path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single();await File.WriteAllTextA |
| 57 | await | 비동기 완료를 기다립니다: await Loaded() |
| 57 | await | 비동기 완료를 기다립니다: await File.WriteAllTextAsync(path,"{ invalid JSON") |
| 57 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 57 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("corrupt_local_session_allows_reconnect_and_fresh_current_measurement",async()=>{var(f,c)=await Loaded();var path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single();await File.WriteAllT… |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllTextAsync(path,"{ invalid JSON") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeBackend(f.StateDirectory,false,false) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(fresh) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!g.Snapshot.IsReadOnly&&g.Snapshot.Points.Count==3&&fresh.Executed.Count==0) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Executed.Count==1&&!g.Snapshot.IsReadOnly) |
| 57 | local-declaration | 지역 변수를 선언합니다: var path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(); |
| 57 | local-declaration | 지역 변수를 선언합니다: var fresh=new FakeBackend(f.StateDirectory,false,false); |
| 57 | local-declaration | 지역 변수를 선언합니다: var g=new CManualInspectionController(fresh); |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new FakeBackend(f.StateDirectory,false,false) |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: g=new CManualInspectionController(fresh) |
| 58 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 58 | await | 비동기 완료를 기다립니다: await Check("saved_candidate_session_drops_approval_but_current_cell_bulk_validates_fresh",async()=>{var(f,c)=await Loaded();await Prepared(c);True(c.Snapshot.CanApply);var fresh=new FakeBackend(f.StateDirectory,false,false);var g |
| 58 | await | 비동기 완료를 기다립니다: await Loaded() |
| 58 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 58 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 58 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("saved_candidate_session_drops_approval_but_current_cell_bulk_validates_fresh",async()=>{var(f,c)=await Loaded();await Prepared(c);True(c.Snapshot.CanApply);var fresh=new FakeBackend(f.StateDirectory,false,false);v… |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CanApply) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeBackend(f.StateDirectory,false,false) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(fresh) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!g.Snapshot.CanApply&&g.Snapshot.CandidateRows.Count==1) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Saves==1) |
| 58 | local-declaration | 지역 변수를 선언합니다: var fresh=new FakeBackend(f.StateDirectory,false,false); |
| 58 | local-declaration | 지역 변수를 선언합니다: var g=new CManualInspectionController(fresh); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new FakeBackend(f.StateDirectory,false,false) |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: g=new CManualInspectionController(fresh) |
| 59 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 59 | assignment | 값을 대상에 대입합니다: var(fresh,g)=Fixture() |
| 59 | assignment | 값을 대상에 대입합니다: fresh.Source=f.Source |
| 59 | await | 비동기 완료를 기다립니다: await Check("fresh_controller_seeds_committed_receipts_without_session_file",async()=>{var(f,c)=await Loaded();await Prepared(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);var(fresh,g)=Fixture();fresh.Source=f.Source;fresh.R |
| 59 | await | 비동기 완료를 기다립니다: await Loaded() |
| 59 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 59 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 59 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 59 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 59 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("fresh_controller_seeds_committed_receipts_without_session_file",async()=>{var(f,c)=await Loaded();await Prepared(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);var(fresh,g)=Fixture();fresh.Source=f.Source;fre… |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ReceiptSeeds.AddRange(f.SavedConsumption) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!g.Snapshot.CanApply&&fresh.Saves==0) |
| 60 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 60 | await | 비동기 완료를 기다립니다: await Check("initial_session_write_failure_releases_operation_and_keeps_retry",async()=>{var(f,c)=await Loaded();var path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single();File.Delete(path);Directory. |
| 60 | await | 비동기 완료를 기다립니다: await Loaded() |
| 60 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 60 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("initial_session_write_failure_releases_operation_and_keeps_retry",async()=>{var(f,c)=await Loaded();var path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single();File.Delete(path);Direct… |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Delete(path) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(path) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==0&&c.Snapshot.HasIncomplete&&!c.IsBusy) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Delete(path) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&!c.Snapshot.HasIncomplete&&f.Executed.Count==2&&f.Saves==0) |
| 60 | local-declaration | 지역 변수를 선언합니다: var path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 61 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 61 | assignment | 값을 대상에 대입합니다: c.ShowDetails=(_,_)=>{var stop=c.StopAsync();True(stop.IsCompletedSuccessfully&&c.IsBusy&&f.StopCalls==0);returned=true;} |
| 61 | assignment | 값을 대상에 대입합니다: returned=true |
| 61 | await | 비동기 완료를 기다립니다: await Check("alarm_stop_does_not_wait_for_information_dialog",async()=>{var(f,c)=await Loaded();var returned=false;c.ShowDetails=(_,_)=>{var stop=c.StopAsync();True(stop.IsCompletedSuccessfully&&c.IsBusy&&f.StopCalls==0);returned= |
| 61 | await | 비동기 완료를 기다립니다: await Loaded() |
| 61 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint,["P1"]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("alarm_stop_does_not_wait_for_information_dialog",async()=>{var(f,c)=await Loaded();var returned=false;c.ShowDetails=(_,_)=>{var stop=c.StopAsync();True(stop.IsCompletedSuccessfully&&c.IsBusy&&f.StopCalls==0);retur… |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.StopAsync() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(stop.IsCompletedSuccessfully&&c.IsBusy&&f.StopCalls==0) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint,["P1"]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(returned&&!c.IsBusy) |
| 61 | local-declaration | 지역 변수를 선언합니다: var returned=false; |
| 61 | local-declaration | 지역 변수를 선언합니다: var stop=c.StopAsync(); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: returned=false |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: stop=c.StopAsync() |
| 78 | await | 비동기 완료를 기다립니다: await RunSynchronizationChecks() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSynchronizationChecks() |
| 79 | await | 비동기 완료를 기다립니다: await RunFinalOffsetSyncChecks() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunFinalOffsetSyncChecks() |
| 80 | await | 비동기 완료를 기다립니다: await RunCoverageChecks() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunCoverageChecks() |
| 81 | await | 비동기 완료를 기다립니다: await RunHardeningChecks() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunHardeningChecks() |
| 82 | await | 비동기 완료를 기다립니다: await RunPresentationChecks() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunPresentationChecks() |
| 83 | await | 비동기 완료를 기다립니다: await RunCellOverviewChecks() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunCellOverviewChecks() |
| 84 | await | 비동기 완료를 기다립니다: await RunOffsetInitChecks() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunOffsetInitChecks() |
| 85 | await | 비동기 완료를 기다립니다: await RunMeasurementWorkflowChecks() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunMeasurementWorkflowChecks() |
| 86 | await | 비동기 완료를 기다립니다: await RunBulkHistoryChecks() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBulkHistoryChecks() |
| 87 | await | 비동기 완료를 기다립니다: await RunEmptyOffsetMeasurementChecks() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunEmptyOffsetMeasurementChecks() |
| 88 | await | 비동기 완료를 기다립니다: await RunBulkReentryChecks() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBulkReentryChecks() |
| 89 | await | 비동기 완료를 기다립니다: await RunAutomaticOffsetDraftRecoveryChecks() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunAutomaticOffsetDraftRecoveryChecks() |
| 90 | await | 비동기 완료를 기다립니다: await RunSelectedCorrectionChecks() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSelectedCorrectionChecks() |
| 91 | await | 비동기 완료를 기다립니다: await RunRepresentativeChecks() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRepresentativeChecks() |
| 92 | await | 비동기 완료를 기다립니다: await RunRetryVisibilityChecks() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRetryVisibilityChecks() |
| 93 | await | 비동기 완료를 기다립니다: await RunFirstLoadStateChecks() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunFirstLoadStateChecks() |
| 94 | await | 비동기 완료를 기다립니다: await RunInitRecoveryChecks() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunInitRecoveryChecks() |
| 95 | await | 비동기 완료를 기다립니다: await RunStartupFinalOffsetsCases() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunStartupFinalOffsetsCases() |
| 96 | await | 비동기 완료를 기다립니다: await RunRepresentativeApplyChecks() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRepresentativeApplyChecks() |
| 97 | await | 비동기 완료를 기다립니다: await RunBulkFinalVerificationChecks() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBulkFinalVerificationChecks() |
| 98 | await | 비동기 완료를 기다립니다: await RunCellCsvWorkflowChecks() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunCellCsvWorkflowChecks() |
| 99 | await | 비동기 완료를 기다립니다: await RunReplacementWorkflowChecks() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunReplacementWorkflowChecks() |
| 100 | await | 비동기 완료를 기다립니다: await RunPerformanceCorrectnessChecks() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunPerformanceCorrectnessChecks() |
| 101 | await | 비동기 완료를 기다립니다: await RunRefreshScopeChecks() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRefreshScopeChecks() |
| 102 | await | 비동기 완료를 기다립니다: await RunLocateAndMultiCellChecks() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunLocateAndMultiCellChecks() |
| 103 | await | 비동기 완료를 기다립니다: await Check("generic_sta_application_and_no_loaded_vendor_assemblies",async()=>{True(Application.Current.GetType()==typeof(Application));True(!VendorAssemblies().Any());await Task.CompletedTask;}) |
| 103 | await | 비동기 완료를 기다립니다: await Task.CompletedTask |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("generic_sta_application_and_no_loaded_vendor_assemblies",async()=>{True(Application.Current.GetType()==typeof(Application));True(!VendorAssemblies().Any());await Task.CompletedTask;}) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Application.Current.GetType()==typeof(Application)) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Application.Current.GetType() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!VendorAssemblies().Any()) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VendorAssemblies().Any() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VendorAssemblies() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(AppContext.BaseDirectory,"controller-results.json") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(Path.GetFullPath(path))!) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(Path.GetFullPath(path)) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 104 | conditional-expression | 조건에 따라 결과식을 선택합니다: args.Length==2&&args[0]=="--report"?args[1]:Path.Combine(AppContext.BaseDirectory,"controller-results.json") |
| 104 | local-declaration | 지역 변수를 선언합니다: var path=args.Length==2&&args[0]=="--report"?args[1]:Path.Combine(AppContext.BaseDirectory,"controller-results.json"); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: path=args.Length==2&&args[0]=="--report"?args[1]:Path.Combine(AppContext.BaseDirectory,"controller-results.json") |
| 105 | local-declaration | 지역 변수를 선언합니다: var assembly=typeof(CManualInspectionController).Assembly; |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: assembly=typeof(CManualInspectionController).Assembly |
| 106 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 106 | await | 비동기 완료를 기다립니다: await File.WriteAllTextAsync(path,JsonSerializer.Serialize(new{schemaVersion="a3-manual-inspection-controller-tests/1",passed=Failed==0,count=Results.Count,failed=Failed,tests=Results,presentation=PresentationObservations,controll |
| 106 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(assembly.Location) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllTextAsync(path,JsonSerializer.Serialize(new{schemaVersion="a3-manual-inspection-controller-tests/1",passed=Failed==0,count=Results.Count,failed=Failed,tests=Results,presentation=PresentationObservations,cont… |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new{schemaVersion="a3-manual-inspection-controller-tests/1",passed=Failed==0,count=Results.Count,failed=Failed,tests=Results,presentation=PresentationObservations,controllerAssembly=assembly.GetN… |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: assembly.GetName() |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(await File.ReadAllBytesAsync(assembly.Location))).ToLowerInvariant() |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(await File.ReadAllBytesAsync(assembly.Location))) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(await File.ReadAllBytesAsync(assembly.Location)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(assembly.Location) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VendorAssemblies() |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Controller tests: {Results.Count-Failed}/{Results.Count} passed. Report: {path}") |
| 107 | conditional-expression | 조건에 따라 결과식을 선택합니다: Failed==0?0:1 |
| 107 | return | 호출자에게 값 또는 제어를 반환합니다: return Failed==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunAsync"]
 N0["L49 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CopyApply` · L37–37

[tests/ManualInspection/ControllerHarness/Program.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task CopyApply() |
| 접근/수식자 | Private / async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 37 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 37 | assignment | 값을 대상에 대입합니다: Reason="Same reason" |
| 37 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="Same reason"}) |
| 37 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="Same reason"}) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `VendorAssemblies` · L109–109

[tests/ManualInspection/ControllerHarness/Program.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Program.VendorAssemblies() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string[] |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 109 | AppDomain.CurrentDomain.GetAssemblies().Select(a=>a.GetName().Name??"").Where(n=>new[]{"Aerotech","Automation1","ACS.SPii","Newport.XPS","CmdLib","DeviceIOLib","NpEthernet","NpSerial","UsbDllWrap"}.Any(s=>n.Contains(s,StringComparison.OrdinalIgnoreCase))).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 109 | AppDomain.CurrentDomain.GetAssemblies().Select(a=>a.GetName().Name??"").Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 109 | AppDomain.CurrentDomain.GetAssemblies().Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Reflection.Assembly>.Select<System.Reflection.Assembly, string>(System.Func<System.Reflection.Assembly, string>) |
| 109 | AppDomain.CurrentDomain.GetAssemblies | resolved | System.Reflection.Assembly[] System.AppDomain.GetAssemblies() |
| 109 | a.GetName | resolved · 동적 구현 선택 가능 | System.Reflection.AssemblyName System.Reflection.Assembly.GetName() |
| 109 | new[]{"Aerotech","Automation1","ACS.SPii","Newport.XPS","CmdLib","DeviceIOLib","NpEthernet","NpSerial","UsbDllWrap"}.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 109 | n.Contains | resolved | bool string.Contains(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppDomain.CurrentDomain.GetAssemblies().Select(a=>a.GetName().Name??"").Where(n=>new[]{"Aerotech","Automation1","ACS.SPii","Newport.XPS","CmdLib","DeviceIOLib","NpEthernet","NpSerial","UsbDllWrap"}.Any(s=>n.Contains(s,St… |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppDomain.CurrentDomain.GetAssemblies().Select(a=>a.GetName().Name??"").Where(n=>new[]{"Aerotech","Automation1","ACS.SPii","Newport.XPS","CmdLib","DeviceIOLib","NpEthernet","NpSerial","UsbDllWrap"}.Any(s=>n.Contains(s,St… |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppDomain.CurrentDomain.GetAssemblies().Select(a=>a.GetName().Name??"") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppDomain.CurrentDomain.GetAssemblies() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.GetName() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"Aerotech","Automation1","ACS.SPii","Newport.XPS","CmdLib","DeviceIOLib","NpEthernet","NpSerial","UsbDllWrap"}.Any(s=>n.Contains(s,StringComparison.OrdinalIgnoreCase)) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: n.Contains(s,StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSelectedCorrectionChecks` · L110–190

[tests/ManualInspection/ControllerHarness/Program.cs:110–190](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L110-L190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunSelectedCorrectionChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 112 | Check | candidate | OverloadResolutionFailure |
| 114 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | True | candidate | OverloadResolutionFailure |
| 117 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 117 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 117 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 119 | Check | candidate | OverloadResolutionFailure |
| 123 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | f.Source.Points.Select(p=>p.Key!="P2"?p:kind switch { "NG"=>p with { Judge="NG" },"MASKED"=>p with { Masked=true },"MISSING"=>p with { Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null },_=>p }).ToArray | unresolved | None |
| 123 | f.Source.Points.Select | unresolved | None |
| 125 | Do | candidate | OverloadResolutionFailure |
| 126 | Do | candidate | OverloadResolutionFailure |
| 127 | True | candidate | OverloadResolutionFailure |
| 127 | c.Snapshot.Points.Single | unresolved | None |
| 127 | c.Snapshot.Points.Single | unresolved | None |
| 128 | True | candidate | OverloadResolutionFailure |
| 131 | Check | candidate | OverloadResolutionFailure |
| 133 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | f.Source.Points.Select(p=>p.Key=="P2"?p with { ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with { ErrorXUm=999 } }:p).ToArray | unresolved | None |
| 133 | f.Source.Points.Select | unresolved | None |
| 135 | Do | candidate | OverloadResolutionFailure |
| 136 | Do | candidate | OverloadResolutionFailure |
| 137 | True | candidate | OverloadResolutionFailure |
| 137 | c.Snapshot.Points.Single | unresolved | None |
| 137 | c.Snapshot.Points.Single | unresolved | None |
| 139 | Check | candidate | OverloadResolutionFailure |
| 141 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | f.Source.Points.Select(p=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true }).ToArray | unresolved | None |
| 141 | f.Source.Points.Select | unresolved | None |
| 142 | f.Source.Points.Select(p=>p.OffsetKey).ToHashSet | unresolved | None |
| 142 | f.Source.Points.Select | unresolved | None |
| 143 | Do | candidate | OverloadResolutionFailure |
| 144 | Do | candidate | OverloadResolutionFailure |
| 144 | Do | candidate | OverloadResolutionFailure |
| 145 | True | candidate | OverloadResolutionFailure |
| 146 | Throws | candidate | OverloadResolutionFailure |
| 146 | Do | candidate | OverloadResolutionFailure |
| 146 | True | candidate | OverloadResolutionFailure |
| 147 | Do | candidate | OverloadResolutionFailure |
| 147 | True | candidate | OverloadResolutionFailure |
| 148 | Do | candidate | OverloadResolutionFailure |
| 148 | True | candidate | OverloadResolutionFailure |
| 150 | Check | candidate | OverloadResolutionFailure |
| 152 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 152 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | True | candidate | OverloadResolutionFailure |
| 153 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 155 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | True | candidate | OverloadResolutionFailure |
| 157 | Check | candidate | OverloadResolutionFailure |
| 159 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | True | candidate | OverloadResolutionFailure |
| 160 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 161 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | True | candidate | OverloadResolutionFailure |
| 163 | Check | candidate | OverloadResolutionFailure |
| 165 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 166 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 167 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 167 | release.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 168 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 168 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 169 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 169 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 169 | True | candidate | OverloadResolutionFailure |
| 170 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 171 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | True | candidate | OverloadResolutionFailure |
| 173 | Check | candidate | OverloadResolutionFailure |
| 175 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 175 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 176 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | True | candidate | OverloadResolutionFailure |
| 178 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | True | candidate | OverloadResolutionFailure |
| 179 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 181 | Check | candidate | OverloadResolutionFailure |
| 183 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | f.Source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 183 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 184 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 186 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 186 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 187 | True | candidate | OverloadResolutionFailure |
| 187 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 188 | True | candidate | OverloadResolutionFailure |
| 188 | f.Source.Values.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 112 | await | 비동기 완료를 기다립니다: await Check("legacy_selected_action_forwards_to_current_cell_with_one_context_check",async()=> { var(f,c)=await Loaded();var checks=f.Ensures;var guards=f.Guards; await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1 |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("legacy_selected_action_forwards_to_current_cell_with_one_context_check",async()=> { var(f,c)=await Loaded();var checks=f.Ensures;var guards=f.Guards; await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,… |
| 114 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 114 | await | 비동기 완료를 기다립니다: await Loaded() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 114 | local-declaration | 지역 변수를 선언합니다: var checks=f.Ensures; |
| 114 | local-declaration | 지역 변수를 선언합니다: var guards=f.Guards; |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: checks=f.Ensures |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: guards=f.Guards |
| 115 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1","P3"]) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1","P3"]) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Executed.Count==0&&f.Ensures==checks+1&&f.Guards==guards+1&&c.Snapshot.UndoOffsetCount==1) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm,3) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm,1) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P3").BaseXUm,1) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 119 | await | 비동기 완료를 기다립니다: await Check("selected_correction_excludes_ng_missing_but_masked_or_empty_selection_still_rejects",async()=> { foreach(var kind in new[]{"NG","MASKED","MISSING","EMPTY"}) { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Sourc |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("selected_correction_excludes_ng_missing_but_masked_or_empty_selection_still_rejects",async()=> { foreach(var kind in new[]{"NG","MASKED","MISSING","EMPTY"}) { var(f,c)=Fixture();f.Source=f.Source with { Points=f.S… |
| 121 | foreach | 컬렉션 요소를 순회합니다: foreach (var kind in new[]{"NG","MASKED","MISSING","EMPTY"}) |
| 123 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 123 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key!="P2"?p:kind switch { "NG"=>p with { Judge="NG" },"MASKED"=>p with { Masked=true },"MISSING"=>p with { Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,OriginalMeasurem |
| 123 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key!="P2"?p:kind switch { "NG"=>p with { Judge="NG" },"MASKED"=>p with { Masked=true },"MISSING"=>p with { Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null },_=>p }).ToArra |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key!="P2"?p:kind switch { "NG"=>p with { Judge="NG" },"MASKED"=>p with { Masked=true },"MISSING"=>p with { Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null },_=>p }).ToA… |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key!="P2"?p:kind switch { "NG"=>p with { Judge="NG" },"MASKED"=>p with { Masked=true },"MISSING"=>p with { Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null },_=>p }) |
| 123 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key!="P2"?p:kind switch { "NG"=>p with { Judge="NG" },"MASKED"=>p with { Masked=true },"MISSING"=>p with { Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null },_=>p } |
| 123 | switch-expression | 값별 결과식을 선택합니다: kind switch { "NG"=>p with { Judge="NG" },"MASKED"=>p with { Masked=true },"MISSING"=>p with { Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null },_=>p } |
| 124 | assignment | 값을 대상에 대입합니다: Judge="NG" |
| 124 | assignment | 값을 대상에 대입합니다: Masked=true |
| 124 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 124 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 124 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 124 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 125 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 126 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,kind=="EMPTY"?[]:["P1","P2"]) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,kind=="EMPTY"?[]:["P1","P2"]) |
| 126 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind=="EMPTY"?[]:["P1","P2"] |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==3&&c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm==(kind=="EMPTY"?1:0)) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 127 | conditional-expression | 조건에 따라 결과식을 선택합니다: kind=="EMPTY"?1:0 |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==0) |
| 131 | await | 비동기 완료를 기다립니다: await Check("selected_correction_numeric_exclusion_saves_only_valid_companion_points",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P2"?p with { ErrorXUm=999,OriginalMeasurement=p |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("selected_correction_numeric_exclusion_saves_only_valid_companion_points",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P2"?p with { ErrorXUm=999,OriginalMeasureme… |
| 133 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 133 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P2"?p with { ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with { ErrorXUm=999 } }:p).ToArray() } |
| 133 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P2"?p with { ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with { ErrorXUm=999 } }:p).ToArray() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with { ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with { ErrorXUm=999 } }:p).ToArray() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with { ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with { ErrorXUm=999 } }:p) |
| 133 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P2"?p with { ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with { ErrorXUm=999 } }:p |
| 134 | assignment | 값을 대상에 대입합니다: ErrorXUm=999 |
| 134 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=p.OriginalMeasurement! with { ErrorXUm=999 } |
| 134 | assignment | 값을 대상에 대입합니다: ErrorXUm=999 |
| 135 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 136 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1","P2"]) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1","P2"]) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==3&&c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm==0&&!c.IsBusy) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 139 | await | 비동기 완료를 기다립니다: await Check("selected_real_zero_first_apply_then_repeat_is_one_save_and_undo_redo_preserve_empty_semantics",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p with { Judge="UNMEASURED",Sourc |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("selected_real_zero_first_apply_then_repeat_is_one_save_and_undo_redo_preserve_empty_semantics",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p with { Judge="UNMEASURED",S… |
| 141 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 141 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true }).ToArray() |
| 141 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 141 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 141 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 141 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 141 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 141 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true }).ToArray() |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true }) |
| 141 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Points=f.Source.Points.Select(p=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true }).ToArray(), StoredInitializedOffsetKeys |
| 142 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=f.Source.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.OffsetKey) |
| 143 | assignment | 값을 대상에 대입합니다: f.NewX=0 |
| 143 | assignment | 값을 대상에 대입합니다: f.NewY=0 |
| 143 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 144 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 144 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&!c.Snapshot.Points[0].IsMeasurementOffsetInitialized&&c.Snapshot.Points[0].HasMeasurementHistory) |
| 146 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 147 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[0].IsMeasurementOffsetInitialized&&!c.Snapshot.Points[0].HasMeasurementHistory) |
| 148 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.Points[0].IsMeasurementOffsetInitialized&&!c.Snapshot.Points[0].HasMeasurementHistory&&f.Saves==3) |
| 150 | await | 비동기 완료를 기다립니다: await Check("selected_representative_copy_applies_captured_final_once_without_extra_manual_checkbox",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1", |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("selected_representative_copy_applies_captured_final_once_without_extra_manual_checkbox",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="… |
| 152 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 152 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 152 | assignment | 값을 대상에 대입합니다: Reason="Synthetic verified copy" |
| 152 | await | 비동기 완료를 기다립니다: await Loaded() |
| 152 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="Synthetic verified copy" }) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="Synthetic verified copy" }) |
| 153 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm,3) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 155 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"])) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"])) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Executed.Count==0) |
| 157 | await | 비동기 완료를 기다립니다: await Check("selected_correction_failed_writer_can_retry_without_consumption_or_partial_save",async()=> { var(f,c)=await Loaded();f.FailSave=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]));  |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("selected_correction_failed_writer_can_retry_without_consumption_or_partial_save",async()=> { var(f,c)=await Loaded();f.FailSave=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]… |
| 159 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 159 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 159 | await | 비동기 완료를 기다립니다: await Loaded() |
| 159 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.SavedConsumption.Count==0&&c.Snapshot.Points.All(p=>p.BaseXUm==0)&&!c.IsBusy) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.BaseXUm==0) |
| 161 | assignment | 값을 대상에 대입합니다: f.FailSave=false |
| 161 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.UndoOffsetCount==1) |
| 163 | await | 비동기 완료를 기다립니다: await Check("selected_correction_rapid_repeat_during_write_never_creates_second_save",async()=> { var(f,c)=await Loaded();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); var release=new Ta |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("selected_correction_rapid_repeat_during_write_never_creates_second_save",async()=> { var(f,c)=await Loaded();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); var release=ne… |
| 165 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 165 | await | 비동기 완료를 기다립니다: await Loaded() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 165 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 166 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 167 | assignment | 값을 대상에 대입합니다: f.SaveHook=async token=>{entered.TrySetResult();await release.Task.WaitAsync(token);} |
| 167 | await | 비동기 완료를 기다립니다: await release.Task.WaitAsync(token) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Task.WaitAsync(token) |
| 168 | await | 비동기 완료를 기다립니다: await entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 168 | local-declaration | 지역 변수를 선언합니다: var first=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]); |
| 168 | variable-initializer | 변수의 초기값을 지정합니다: first=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 169 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 169 | try | 예외 처리 범위입니다: try |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 170 | finally | 종료 정리 구간입니다: finally |
| 171 | await | 비동기 완료를 기다립니다: await first |
| 171 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&!c.IsBusy) |
| 173 | await | 비동기 완료를 기다립니다: await Check("pending_init_save_revalidates_after_limits_change_without_separate_validate_action",async()=> { var(f,c)=await Loaded();await StageLegacyInitDraft(c); await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=>r w |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("pending_init_save_revalidates_after_limits_change_without_separate_validate_action",async()=> { var(f,c)=await Loaded();await StageLegacyInitDraft(c); await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=… |
| 175 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 175 | await | 비동기 완료를 기다립니다: await Loaded() |
| 175 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 176 | assignment | 값을 대상에 대입합니다: DeltaLimitUm=30 |
| 176 | assignment | 값을 대상에 대입합니다: TotalLimitUm=200 |
| 176 | assignment | 값을 대상에 대입합니다: ScannerFieldMm=5 |
| 176 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=>r with { DeltaLimitUm=30,TotalLimitUm=200,ScannerFieldMm=5 }) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=>r with { DeltaLimitUm=30,TotalLimitUm=200,ScannerFieldMm=5 }) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsOffsetEditPending&&!c.Snapshot.ValidationPassed) |
| 177 | local-declaration | 지역 변수를 선언합니다: var checks=f.Ensures; |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: checks=f.Ensures |
| 178 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Ensures==checks+1&&!c.Snapshot.IsOffsetEditPending&&c.Snapshot.Points.All(p=>p.IsMeasurementOffsetInitialized)) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.IsMeasurementOffsetInitialized) |
| 181 | await | 비동기 완료를 기다립니다: await Check("pending_import_save_runs_validation_and_rejects_unsafe_values_without_write",async()=> { var(f,c)=await Loaded();f.ImportedBundleValues=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(42,-9)); await Do(c |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("pending_import_save_runs_validation_and_rejects_unsafe_values_without_write",async()=> { var(f,c)=await Loaded();f.ImportedBundleValues=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(42,-9)); await … |
| 183 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 183 | assignment | 값을 대상에 대입합니다: f.ImportedBundleValues=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(42,-9)) |
| 183 | await | 비동기 완료를 기다립니다: await Loaded() |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(42,-9)) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(42,-9) |
| 184 | assignment | 값을 대상에 대입합니다: ResultPath="synthetic-offsets.json" |
| 184 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,null,r=>r with { ResultPath="synthetic-offsets.json" }) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,null,r=>r with { ResultPath="synthetic-offsets.json" }) |
| 185 | assignment | 값을 대상에 대입합니다: DeltaLimitUm=5 |
| 185 | assignment | 값을 대상에 대입합니다: TotalLimitUm=10 |
| 185 | assignment | 값을 대상에 대입합니다: ScannerFieldMm=5 |
| 185 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=>r with { DeltaLimitUm=5,TotalLimitUm=10,ScannerFieldMm=5 }) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=>r with { DeltaLimitUm=5,TotalLimitUm=10,ScannerFieldMm=5 }) |
| 186 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.IsOffsetEditPending&&!c.Snapshot.ValidationPassed&&c.Snapshot.Points.All(p=>p.BaseXUm==42)) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.BaseXUm==42) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Source.Values.Values.All(value=>value==ST_MANUAL_OFFSET.Zero)) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Values.All(value=>value==ST_MANUAL_OFFSET.Zero) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSelectedCorrectionChecks"]
 N0["L121 foreach"]
 M -->|포함| N0
 N1["L123 switch-expression"]
 N0 -->|포함| N1
 N2["L169 try"]
 M -->|포함| N2
 N3["L170 finally"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunAutomaticOffsetDraftRecoveryChecks` · L191–265

[tests/ManualInspection/ControllerHarness/Program.cs:191–265](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L191-L265)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunAutomaticOffsetDraftRecoveryChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 193 | Check | candidate | OverloadResolutionFailure |
| 195 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 196 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 196 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 196 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 196 | File.ReadAllBytesAsync | unresolved | None |
| 197 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 197 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"offset-draft-*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 198 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 198 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 199 | True | candidate | OverloadResolutionFailure |
| 199 | File.ReadAllBytes(backup).SequenceEqual | unresolved | None |
| 199 | File.ReadAllBytes | unresolved | None |
| 199 | File.ReadAllBytes(sessionPath).SequenceEqual | unresolved | None |
| 199 | File.ReadAllBytes | unresolved | None |
| 201 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 202 | True | candidate | OverloadResolutionFailure |
| 202 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 202 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 204 | Check | candidate | OverloadResolutionFailure |
| 206 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 207 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 207 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 208 | f.Source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 208 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 209 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 210 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 210 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | True | candidate | OverloadResolutionFailure |
| 212 | reopened.Snapshot.Points.Select(p=>p.BaseXUm).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<double>.SequenceEqual<double>(System.Collections.Generic.IEnumerable<double>) |
| 212 | reopened.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double>) |
| 212 | before.Points.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double>) |
| 213 | reopened.Snapshot.Points.Select(p=>p.OriginalXUm).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<double?>.SequenceEqual<double?>(System.Collections.Generic.IEnumerable<double?>) |
| 213 | reopened.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<double?> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double?>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double?>) |
| 213 | before.Points.Select | resolved | System.Collections.Generic.IEnumerable<double?> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double?>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double?>) |
| 215 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | True | candidate | OverloadResolutionFailure |
| 216 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 216 | True | candidate | OverloadResolutionFailure |
| 218 | Check | candidate | OverloadResolutionFailure |
| 220 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 221 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 221 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 221 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 221 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 222 | File.WriteAllBytesAsync | unresolved | None |
| 222 | File.ReadAllBytesAsync | unresolved | None |
| 223 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | True | candidate | OverloadResolutionFailure |
| 224 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 224 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 225 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 226 | True | candidate | OverloadResolutionFailure |
| 227 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 227 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 228 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 228 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 229 | True | candidate | OverloadResolutionFailure |
| 229 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 231 | Check | candidate | OverloadResolutionFailure |
| 233 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 233 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 234 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 234 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 234 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 234 | File.ReadAllBytesAsync | unresolved | None |
| 235 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 235 | File.WriteAllTextAsync | unresolved | None |
| 236 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 236 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 236 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 237 | True | candidate | OverloadResolutionFailure |
| 237 | File.ReadAllBytes(sessionPath).SequenceEqual | unresolved | None |
| 237 | File.ReadAllBytes | unresolved | None |
| 238 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 238 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 238 | True | candidate | OverloadResolutionFailure |
| 238 | File.ReadAllBytes(sessionPath).SequenceEqual | unresolved | None |
| 238 | File.ReadAllBytes | unresolved | None |
| 239 | File.Delete | unresolved | None |
| 239 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 240 | True | candidate | OverloadResolutionFailure |
| 240 | Directory.GetFiles(recovery,"offset-draft-*.json").Any | candidate | OverloadResolutionFailure |
| 240 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 240 | File.ReadAllBytes(path).SequenceEqual | unresolved | None |
| 240 | File.ReadAllBytes | unresolved | None |
| 242 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 242 | True | candidate | OverloadResolutionFailure |
| 242 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 244 | Check | candidate | OverloadResolutionFailure |
| 246 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 246 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 247 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 247 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 247 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 247 | File.ReadAllBytesAsync | unresolved | None |
| 248 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 248 | File.WriteAllTextAsync | unresolved | None |
| 249 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 249 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 249 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 251 | f.Source.Points.Select(p=>p with { OriginalMeasurement=p.OriginalMeasurement! with { RecipeId=context.RecipeId,RunId=context.RunId,CoordinateSignature=context.CoordinateSignature } }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 251 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 253 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 254 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 255 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>(System.Func<string, bool>) |
| 255 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 255 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 256 | File.ReadAllBytesAsync | unresolved | None |
| 257 | True | candidate | OverloadResolutionFailure |
| 257 | System.Text.Encoding.UTF8.GetString(bytesB).Contains | resolved | bool string.Contains(string) |
| 257 | System.Text.Encoding.UTF8.GetString | candidate | OverloadResolutionFailure |
| 258 | File.ReadAllBytes(pathA).SequenceEqual | unresolved | None |
| 258 | File.ReadAllBytes | unresolved | None |
| 259 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 259 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 260 | True | candidate | OverloadResolutionFailure |
| 260 | File.ReadAllBytes(pathA).SequenceEqual | unresolved | None |
| 260 | File.ReadAllBytes | unresolved | None |
| 260 | File.ReadAllBytes(pathB).SequenceEqual | unresolved | None |
| 260 | File.ReadAllBytes | unresolved | None |
| 261 | File.Delete | unresolved | None |
| 261 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 262 | True | candidate | OverloadResolutionFailure |
| 263 | Directory.GetFiles(recovery,"offset-draft-*.json").Any | candidate | OverloadResolutionFailure |
| 263 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 263 | File.ReadAllBytes(path).SequenceEqual | unresolved | None |
| 263 | File.ReadAllBytes | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 193 | await | 비동기 완료를 기다립니다: await Check("first_model_load_archives_unsaved_offset_init_exact_bytes_without_relocking_measurement",async()=> { var(f,previous)=await Loaded();await StageLegacyInitDraft(previous); var sessionPath=Directory.GetFiles(Path.Combine |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_model_load_archives_unsaved_offset_init_exact_bytes_without_relocking_measurement",async()=> { var(f,previous)=await Loaded();await StageLegacyInitDraft(previous); var sessionPath=Directory.GetFiles(Path.Com… |
| 195 | assignment | 값을 대상에 대입합니다: var(f,previous)=await Loaded() |
| 195 | await | 비동기 완료를 기다립니다: await Loaded() |
| 195 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(previous) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(previous) |
| 196 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(sessionPath) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(sessionPath) |
| 196 | local-declaration | 지역 변수를 선언합니다: var sessionPath=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(); |
| 196 | local-declaration | 지역 변수를 선언합니다: var bytes=await File.ReadAllBytesAsync(sessionPath); |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: sessionPath=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: bytes=await File.ReadAllBytesAsync(sessionPath) |
| 197 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 197 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"offset-draft-*.json").Single() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"offset-draft-*.json") |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 198 | local-declaration | 지역 변수를 선언합니다: var backup=Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"offset-draft-*.json").Single(); |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: backup=Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"offset-draft-*.json").Single() |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(backup).SequenceEqual(bytes) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(backup) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(sessionPath).SequenceEqual(bytes) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(sessionPath) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(File.ReadAllBytes(backup).SequenceEqual(bytes)&&!File.ReadAllBytes(sessionPath).SequenceEqual(bytes) &&!reopened.Snapshot.IsOffsetEditPending&&!reopened.IsBusy&&f.Saves==0&&f.Executed.Count==0) |
| 201 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1"])&&f.Saves==0&&reopened.Snapshot.Points.Single(p=>p.Key=="P1").HasWorkingMeasurement) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P1") |
| 204 | await | 비동기 완료를 기다립니다: await Check("automatic_import_draft_recovery_keeps_saved_base_raw_ledger_and_undo_redo_history",async()=> { var(f,previous)=await Loaded(); for(var n=1;n<=2;n++){f.NewX=n;await Do(previous,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasur |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("automatic_import_draft_recovery_keeps_saved_base_raw_ledger_and_undo_redo_history",async()=> { var(f,previous)=await Loaded(); for(var n=1;n<=2;n++){f.NewX=n;await Do(previous,EN_MANUAL_INSPECTION_UI_ACTION.MoveMe… |
| 206 | assignment | 값을 대상에 대입합니다: var(f,previous)=await Loaded() |
| 206 | await | 비동기 완료를 기다립니다: await Loaded() |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 207 | assignment | 값을 대상에 대입합니다: f.NewX=n |
| 207 | await | 비동기 완료를 기다립니다: await Do(previous,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 207 | await | 비동기 완료를 기다립니다: await Do(previous,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(previous,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(previous,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 207 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=1; n<=2; n++) |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: n=1 |
| 208 | assignment | 값을 대상에 대입합니다: f.ImportedBundleValues=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(42,-9)) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(42,-9)) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(42,-9) |
| 208 | local-declaration | 지역 변수를 선언합니다: var before=previous.Snapshot; |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: before=previous.Snapshot |
| 209 | assignment | 값을 대상에 대입합니다: ResultPath="synthetic-portable.json" |
| 209 | await | 비동기 완료를 기다립니다: await Do(previous,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,null,r=>r with { ResultPath="synthetic-portable.json" }) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(previous,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,null,r=>r with { ResultPath="synthetic-portable.json" }) |
| 210 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 210 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!reopened.Snapshot.IsOffsetEditPending&&reopened.Snapshot.ActiveRevisionId==before.ActiveRevisionId &&reopened.Snapshot.Points.Select(p=>p.BaseXUm).SequenceEqual(before.Points.Select(p=>p.BaseXUm)) &&reopened.Snapsh… |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Select(p=>p.BaseXUm).SequenceEqual(before.Points.Select(p=>p.BaseXUm)) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Select(p=>p.BaseXUm) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Points.Select(p=>p.BaseXUm) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Select(p=>p.OriginalXUm).SequenceEqual(before.Points.Select(p=>p.OriginalXUm)) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Select(p=>p.OriginalXUm) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Points.Select(p=>p.OriginalXUm) |
| 215 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==2) |
| 216 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==3&&reopened.Snapshot.RedoOffsetCount==1) |
| 218 | await | 비동기 완료를 기다립니다: await Check("explicit_session_import_keeps_archived_unsaved_offset_draft_and_live_workspace_edit_stays_pending",async()=> { var(f,previous)=await Loaded();await StageLegacyInitDraft(previous); var sourcePath=Directory.GetFiles(Pat |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("explicit_session_import_keeps_archived_unsaved_offset_draft_and_live_workspace_edit_stays_pending",async()=> { var(f,previous)=await Loaded();await StageLegacyInitDraft(previous); var sourcePath=Directory.GetFiles… |
| 220 | assignment | 값을 대상에 대입합니다: var(f,previous)=await Loaded() |
| 220 | await | 비동기 완료를 기다립니다: await Loaded() |
| 220 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(previous) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(previous) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"explicit-draft.json") |
| 221 | local-declaration | 지역 변수를 선언합니다: var sourcePath=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(); |
| 221 | local-declaration | 지역 변수를 선언합니다: var explicitPath=Path.Combine(f.StateDirectory,"explicit-draft.json"); |
| 221 | variable-initializer | 변수의 초기값을 지정합니다: sourcePath=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 221 | variable-initializer | 변수의 초기값을 지정합니다: explicitPath=Path.Combine(f.StateDirectory,"explicit-draft.json") |
| 222 | await | 비동기 완료를 기다립니다: await File.WriteAllBytesAsync(explicitPath,await File.ReadAllBytesAsync(sourcePath)) |
| 222 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(sourcePath) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllBytesAsync(explicitPath,await File.ReadAllBytesAsync(sourcePath)) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(sourcePath) |
| 223 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(previous,EN_MANUAL_INSPECTION_UI_ACTION.Refresh)) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(previous,EN_MANUAL_INSPECTION_UI_ACTION.Refresh)) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(previous,EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(previous.Snapshot.IsOffsetEditPending&&f.Saves==0) |
| 224 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 224 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 224 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 225 | assignment | 값을 대상에 대입합니다: reopened.ChooseFile=(_,_)=>explicitPath |
| 225 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(reopened.Snapshot.IsOffsetEditPending&&reopened.Snapshot.OffsetInitPending&&f.Saves==0&&f.Executed.Count==0) |
| 227 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"])) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"])) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 228 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 228 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1"])&&f.Saves==0) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 231 | await | 비동기 완료를 기다립니다: await Check("draft_recovery_backup_failure_never_overwrites_original_checkpoint_and_retry_is_safe",async()=> { var(f,previous)=await Loaded();await StageLegacyInitDraft(previous); var sessionPath=Directory.GetFiles(Path.Combine(f. |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("draft_recovery_backup_failure_never_overwrites_original_checkpoint_and_retry_is_safe",async()=> { var(f,previous)=await Loaded();await StageLegacyInitDraft(previous); var sessionPath=Directory.GetFiles(Path.Combin… |
| 233 | assignment | 값을 대상에 대입합니다: var(f,previous)=await Loaded() |
| 233 | await | 비동기 완료를 기다립니다: await Loaded() |
| 233 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(previous) |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(previous) |
| 234 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(sessionPath) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(sessionPath) |
| 234 | local-declaration | 지역 변수를 선언합니다: var sessionPath=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(); |
| 234 | local-declaration | 지역 변수를 선언합니다: var bytes=await File.ReadAllBytesAsync(sessionPath); |
| 234 | variable-initializer | 변수의 초기값을 지정합니다: sessionPath=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 234 | variable-initializer | 변수의 초기값을 지정합니다: bytes=await File.ReadAllBytesAsync(sessionPath) |
| 235 | await | 비동기 완료를 기다립니다: await File.WriteAllTextAsync(recovery,"synthetic file blocks Recovery directory") |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllTextAsync(recovery,"synthetic file blocks Recovery directory") |
| 235 | local-declaration | 지역 변수를 선언합니다: var recovery=Path.Combine(f.StateDirectory,"Recovery"); |
| 235 | variable-initializer | 변수의 초기값을 지정합니다: recovery=Path.Combine(f.StateDirectory,"Recovery") |
| 236 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 236 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(File.ReadAllBytes(sessionPath).SequenceEqual(bytes)&&f.Saves==0&&f.Executed.Count==0&&!reopened.IsBusy) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(sessionPath).SequenceEqual(bytes) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(sessionPath) |
| 238 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(File.ReadAllBytes(sessionPath).SequenceEqual(bytes)) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(sessionPath).SequenceEqual(bytes) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(sessionPath) |
| 239 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Delete(recovery) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(recovery,"offset-draft-*.json").Any(path=>File.ReadAllBytes(path).SequenceEqual(bytes)) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(recovery,"offset-draft-*.json") |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(path).SequenceEqual(bytes) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(path) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Directory.GetFiles(recovery,"offset-draft-*.json").Any(path=>File.ReadAllBytes(path).SequenceEqual(bytes)) &&!reopened.Snapshot.IsOffsetEditPending&&f.Saves==0&&f.Executed.Count==0) |
| 242 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1"])) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 244 | await | 비동기 완료를 기다립니다: await Check("failed_draft_backup_only_blocks_its_checkpoint_and_other_recipe_still_saves_measurements",async()=> { var(f,previous)=await Loaded();await StageLegacyInitDraft(previous);var sourceA=f.Source; var pathA=Directory.GetFi |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("failed_draft_backup_only_blocks_its_checkpoint_and_other_recipe_still_saves_measurements",async()=> { var(f,previous)=await Loaded();await StageLegacyInitDraft(previous);var sourceA=f.Source; var pathA=Directory.G… |
| 246 | assignment | 값을 대상에 대입합니다: var(f,previous)=await Loaded() |
| 246 | await | 비동기 완료를 기다립니다: await Loaded() |
| 246 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(previous) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(previous) |
| 246 | local-declaration | 지역 변수를 선언합니다: var sourceA=f.Source; |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: sourceA=f.Source |
| 247 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(pathA) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(pathA) |
| 247 | local-declaration | 지역 변수를 선언합니다: var pathA=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(); |
| 247 | local-declaration | 지역 변수를 선언합니다: var bytesA=await File.ReadAllBytesAsync(pathA); |
| 247 | variable-initializer | 변수의 초기값을 지정합니다: pathA=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 247 | variable-initializer | 변수의 초기값을 지정합니다: bytesA=await File.ReadAllBytesAsync(pathA) |
| 248 | await | 비동기 완료를 기다립니다: await File.WriteAllTextAsync(recovery,"synthetic Recovery directory blocker") |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllTextAsync(recovery,"synthetic Recovery directory blocker") |
| 248 | local-declaration | 지역 변수를 선언합니다: var recovery=Path.Combine(f.StateDirectory,"Recovery"); |
| 248 | variable-initializer | 변수의 초기값을 지정합니다: recovery=Path.Combine(f.StateDirectory,"Recovery") |
| 249 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 249 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 250 | assignment | 값을 대상에 대입합니다: RecipeId="QB" |
| 250 | assignment | 값을 대상에 대입합니다: RunId="RUN-QB" |
| 250 | assignment | 값을 대상에 대입합니다: CoordinateSignature="COORD-QB" |
| 250 | local-declaration | 지역 변수를 선언합니다: var context=f.Source.Context with { RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB" }; |
| 250 | variable-initializer | 변수의 초기값을 지정합니다: context=f.Source.Context with { RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB" } |
| 251 | assignment | 값을 대상에 대입합니다: Context=context |
| 251 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Context=context,Points=f.Source.Points.Select(p=>p with { OriginalMeasurement=p.OriginalMeasurement! with { RecipeId=context.RecipeId,RunId=context.RunId,CoordinateSignature=context.CoordinateSignature } } |
| 251 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p with { OriginalMeasurement=p.OriginalMeasurement! with { RecipeId=context.RecipeId,RunId=context.RunId,CoordinateSignature=context.CoordinateSignature } }).ToArray() |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with { OriginalMeasurement=p.OriginalMeasurement! with { RecipeId=context.RecipeId,RunId=context.RunId,CoordinateSignature=context.CoordinateSignature } }).ToArray() |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with { OriginalMeasurement=p.OriginalMeasurement! with { RecipeId=context.RecipeId,RunId=context.RunId,CoordinateSignature=context.CoordinateSignature } }) |
| 252 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=p.OriginalMeasurement! with { RecipeId=context.RecipeId,RunId=context.RunId,CoordinateSignature=context.CoordinateSignature } |
| 252 | assignment | 값을 대상에 대입합니다: RecipeId=context.RecipeId |
| 252 | assignment | 값을 대상에 대입합니다: RunId=context.RunId |
| 252 | assignment | 값을 대상에 대입합니다: CoordinateSignature=context.CoordinateSignature |
| 253 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 254 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(path=>path!=pathA) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 255 | local-declaration | 지역 변수를 선언합니다: var pathB=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(path=>path!=pathA); |
| 255 | variable-initializer | 변수의 초기값을 지정합니다: pathB=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(path=>path!=pathA) |
| 256 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(pathB) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(pathB) |
| 256 | local-declaration | 지역 변수를 선언합니다: var bytesB=await File.ReadAllBytesAsync(pathB); |
| 256 | variable-initializer | 변수의 초기값을 지정합니다: bytesB=await File.ReadAllBytesAsync(pathB) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Encoding.UTF8.GetString(bytesB).Contains("NEW-RAW-") |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Encoding.UTF8.GetString(bytesB) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(reopened.Snapshot.RecipeId=="QB"&&System.Text.Encoding.UTF8.GetString(bytesB).Contains("NEW-RAW-") &&File.ReadAllBytes(pathA).SequenceEqual(bytesA)&&f.Saves==0) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(pathA).SequenceEqual(bytesA) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(pathA) |
| 259 | assignment | 값을 대상에 대입합니다: f.Source=sourceA |
| 259 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(File.ReadAllBytes(pathA).SequenceEqual(bytesA)&&File.ReadAllBytes(pathB).SequenceEqual(bytesB)) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(pathA).SequenceEqual(bytesA) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(pathA) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(pathB).SequenceEqual(bytesB) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(pathB) |
| 261 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Delete(recovery) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!reopened.Snapshot.IsOffsetEditPending&&reopened.Snapshot.RecipeId=="QA" &&Directory.GetFiles(recovery,"offset-draft-*.json").Any(path=>File.ReadAllBytes(path).SequenceEqual(bytesA))) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(recovery,"offset-draft-*.json").Any(path=>File.ReadAllBytes(path).SequenceEqual(bytesA)) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(recovery,"offset-draft-*.json") |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(path).SequenceEqual(bytesA) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(path) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunAutomaticOffsetDraftRecoveryChecks"]
 N0["L207 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBulkReentryChecks` · L266–301

[tests/ManualInspection/ControllerHarness/Program.cs:266–301](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L266-L301)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunBulkReentryChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 268 | Check | candidate | OverloadResolutionFailure |
| 270 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 270 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 271 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 272 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 272 | release.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 273 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 273 | entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 273 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 276 | True | candidate | OverloadResolutionFailure |
| 277 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 277 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 277 | True | candidate | OverloadResolutionFailure |
| 279 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 281 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 281 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 282 | True | candidate | OverloadResolutionFailure |
| 284 | Check | candidate | OverloadResolutionFailure |
| 286 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 286 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 287 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 287 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 288 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 289 | c.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:466 |
| 289 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 290 | entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 290 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 290 | cancellation.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 291 | True | candidate | OverloadResolutionFailure |
| 291 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 292 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 293 | True | candidate | OverloadResolutionFailure |
| 295 | Check | candidate | OverloadResolutionFailure |
| 297 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 297 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 297 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 298 | True | candidate | OverloadResolutionFailure |
| 299 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 299 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 268 | await | 비동기 완료를 기다립니다: await Check("bulk_apply_pending_writer_rejects_rapid_repeat_and_same_raw_after_success",async()=> { var(f,c)=await Loaded();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); var release=new  |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_apply_pending_writer_rejects_rapid_repeat_and_same_raw_after_success",async()=> { var(f,c)=await Loaded();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); var release=… |
| 270 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 270 | await | 비동기 완료를 기다립니다: await Loaded() |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 270 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 270 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 271 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 272 | assignment | 값을 대상에 대입합니다: f.SaveHook=async token=>{entered.TrySetResult();await release.Task.WaitAsync(token);} |
| 272 | await | 비동기 완료를 기다립니다: await release.Task.WaitAsync(token) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Task.WaitAsync(token) |
| 273 | await | 비동기 완료를 기다립니다: await entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 273 | local-declaration | 지역 변수를 선언합니다: var first=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply); |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: first=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 274 | try | 예외 처리 범위입니다: try |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy&&!c.Snapshot.CanBulkApply&&f.Saves==0) |
| 277 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Executed.Count==0) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 279 | finally | 종료 정리 구간입니다: finally |
| 280 | await | 비동기 완료를 기다립니다: await first |
| 280 | local-declaration | 지역 변수를 선언합니다: var revision=c.Snapshot.ActiveRevisionId; |
| 280 | variable-initializer | 변수의 초기값을 지정합니다: revision=c.Snapshot.ActiveRevisionId |
| 281 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Executed.Count==0&&c.Snapshot.ActiveRevisionId==revision&&c.Snapshot.UndoOffsetCount==1&&!c.IsBusy) |
| 284 | await | 비동기 완료를 기다립니다: await Check("bulk_apply_cancelled_writer_does_not_consume_measurement_or_leave_command_locked",async()=> { var(f,c)=await Loaded();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); f.SaveHoo |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_apply_cancelled_writer_does_not_consume_measurement_or_leave_command_locked",async()=> { var(f,c)=await Loaded();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); f.Sav… |
| 286 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 286 | await | 비동기 완료를 기다립니다: await Loaded() |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 286 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 286 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 287 | assignment | 값을 대상에 대입합니다: f.SaveHook=async token=>{entered.TrySetResult();await Task.Delay(Timeout.Infinite,token);} |
| 287 | await | 비동기 완료를 기다립니다: await Task.Delay(Timeout.Infinite,token) |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(Timeout.Infinite,token) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 288 | using-declaration | 정리할 자원을 선언합니다: using var cancellation=new CancellationTokenSource(); |
| 288 | variable-initializer | 변수의 초기값을 지정합니다: cancellation=new CancellationTokenSource() |
| 289 | assignment | 값을 대상에 대입합니다: ExpectedVersion=c.Snapshot.Version |
| 289 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,new(){ExpectedVersion=c.Snapshot.Version,CurrentCellNo=1},cancellation.Token) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){ExpectedVersion=c.Snapshot.Version,CurrentCellNo=1} |
| 289 | local-declaration | 지역 변수를 선언합니다: var first=c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,new(){ExpectedVersion=c.Snapshot.Version,CurrentCellNo=1},cancellation.Token); |
| 289 | variable-initializer | 변수의 초기값을 지정합니다: first=c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,new(){ExpectedVersion=c.Snapshot.Version,CurrentCellNo=1},cancellation.Token) |
| 290 | await | 비동기 완료를 기다립니다: await entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 290 | await | 비동기 완료를 기다립니다: await first |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Cancel() |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.SavedConsumption.Count==0&&f.Executed.Count==0&&!c.IsBusy&&c.Snapshot.Points.All(p=>p.BaseXUm==0)&&c.Snapshot.UndoOffsetCount==0) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.BaseXUm==0) |
| 292 | assignment | 값을 대상에 대입합니다: f.SaveHook=null |
| 292 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.UndoOffsetCount==1&&!c.IsBusy) |
| 295 | await | 비동기 완료를 기다립니다: await Check("bulk_apply_rechecks_equipment_guard_before_any_write",async()=> { var(f,c)=await Loaded();f.RejectGuard=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)); True(f.Saves==0&&f.SavedConsumption.Count= |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_apply_rechecks_equipment_guard_before_any_write",async()=> { var(f,c)=await Loaded();f.RejectGuard=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)); True(f.Saves==0&&f.SavedConsumption.Co… |
| 297 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 297 | assignment | 값을 대상에 대입합니다: f.RejectGuard=true |
| 297 | await | 비동기 완료를 기다립니다: await Loaded() |
| 297 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.SavedConsumption.Count==0&&f.Executed.Count==0&&!c.IsBusy) |
| 299 | assignment | 값을 대상에 대입합니다: f.RejectGuard=false |
| 299 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Executed.Count==0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBulkReentryChecks"]
 N0["L274 try"]
 M -->|포함| N0
 N1["L279 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunEmptyOffsetMeasurementChecks` · L302–338

[tests/ManualInspection/ControllerHarness/Program.cs:302–338](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L302-L338)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunEmptyOffsetMeasurementChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 310 | Check | candidate | OverloadResolutionFailure |
| 312 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 312 | Empty | candidate | OverloadResolutionFailure |
| 312 | Do | candidate | OverloadResolutionFailure |
| 313 | True | candidate | OverloadResolutionFailure |
| 313 | c.Snapshot.Points.All | unresolved | None |
| 314 | Do | candidate | OverloadResolutionFailure |
| 315 | c.Snapshot.Points.Single | unresolved | None |
| 316 | True | candidate | OverloadResolutionFailure |
| 316 | f.Executed.SequenceEqual | unresolved | None |
| 317 | True | candidate | OverloadResolutionFailure |
| 317 | c.Snapshot.Points.Where(p=>p.Key!="P1").All | unresolved | None |
| 317 | c.Snapshot.Points.Where | unresolved | None |
| 319 | Check | candidate | OverloadResolutionFailure |
| 321 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 321 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 322 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 323 | True | candidate | OverloadResolutionFailure |
| 323 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 324 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 325 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 326 | True | candidate | OverloadResolutionFailure |
| 326 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 328 | f.Source.StoredInitializedOffsetKeys!.Contains | unresolved | None |
| 330 | Check | candidate | OverloadResolutionFailure |
| 332 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 332 | Empty | candidate | OverloadResolutionFailure |
| 332 | f.Source.Points.Select(p=>p.Key=="P2"?p with { Masked=true }:p).ToArray | unresolved | None |
| 332 | f.Source.Points.Select | unresolved | None |
| 333 | Do | candidate | OverloadResolutionFailure |
| 334 | Throws | candidate | OverloadResolutionFailure |
| 334 | Do | candidate | OverloadResolutionFailure |
| 334 | True | candidate | OverloadResolutionFailure |
| 335 | Throws | candidate | OverloadResolutionFailure |
| 335 | Do | candidate | OverloadResolutionFailure |
| 336 | True | candidate | OverloadResolutionFailure |
| 336 | c.Snapshot.Points.All | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 310 | await | 비동기 완료를 기다립니다: await Check("fresh_model_without_measured_offset_accepts_move_then_measure_without_implicit_save",async()=> { var(f,c)=Fixture();Empty(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); True(!c.Snapshot.IsOffsetEditP |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("fresh_model_without_measured_offset_accepts_move_then_measure_without_implicit_save",async()=> { var(f,c)=Fixture();Empty(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); True(!c.Snapshot.IsOffsetE… |
| 312 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 312 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Empty(f) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&c.Snapshot.Points.All(p=>p.IsMeasurementOffsetInitialized&&!p.HasMeasurementHistory&&p.WorkingXUm is null)) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.IsMeasurementOffsetInitialized&&!p.HasMeasurementHistory&&p.WorkingXUm is null) |
| 314 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 315 | local-declaration | 지역 변수를 선언합니다: var measured=c.Snapshot.Points.Single(p=>p.Key=="P1"); |
| 315 | variable-initializer | 변수의 초기값을 지정합니다: measured=c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1"])&&f.Saves==0&&measured.WorkingJudge=="OK"&&!measured.IsMeasurementOffsetInitialized&&measured.HasWorkingMeasurement&&c.Snapshot.CanBulkApply) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Where(p=>p.Key!="P1").All(p=>p.IsMeasurementOffsetInitialized&&!p.HasMeasurementHistory)) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.Key!="P1").All(p=>p.IsMeasurementOffsetInitialized&&!p.HasMeasurementHistory) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.Key!="P1") |
| 319 | await | 비동기 완료를 기다립니다: await Check("saved_offset_init_accepts_new_real_zero_measurement_and_retains_unsaved_model_empty_state",async()=> { var(f,c)=await Loaded();await StageLegacyInitDraft(c); await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);var revisi |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("saved_offset_init_accepts_new_real_zero_measurement_and_retains_unsaved_model_empty_state",async()=> { var(f,c)=await Loaded();await StageLegacyInitDraft(c); await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply);var re… |
| 321 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 321 | await | 비동기 완료를 기다립니다: await Loaded() |
| 321 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 322 | assignment | 값을 대상에 대입합니다: f.NewX=0 |
| 322 | assignment | 값을 대상에 대입합니다: f.NewY=0 |
| 322 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 322 | local-declaration | 지역 변수를 선언합니다: var revision=c.Snapshot.ActiveRevisionId; |
| 322 | variable-initializer | 변수의 초기값을 지정합니다: revision=c.Snapshot.ActiveRevisionId |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&c.Snapshot.Points.All(p=>p.IsMeasurementOffsetInitialized)) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.IsMeasurementOffsetInitialized) |
| 324 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 325 | local-declaration | 지역 변수를 선언합니다: var measured=c.Snapshot.Points.Single(p=>p.Key=="P1"); |
| 325 | variable-initializer | 변수의 초기값을 지정합니다: measured=c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1"])&&f.Saves==1&&c.Snapshot.ActiveRevisionId==revision &&measured.WorkingXUm==0&&measured.WorkingJudge=="OK"&&!measured.IsMeasurementOffsetInitialized &&measured.HasMeasurementHistory&&f… |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.StoredInitializedOffsetKeys!.Contains(f.Source.Points[0].OffsetKey) |
| 330 | await | 비동기 완료를 기다립니다: await Check("saved_offset_init_keeps_masked_point_and_equipment_guard_restrictions",async()=> { var(f,c)=Fixture();Empty(f);f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P2"?p with { Masked=true }:p).ToArray()  |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("saved_offset_init_keeps_masked_point_and_equipment_guard_restrictions",async()=> { var(f,c)=Fixture();Empty(f);f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P2"?p with { Masked=true }:p).ToArra… |
| 332 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 332 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P2"?p with { Masked=true }:p).ToArray() } |
| 332 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P2"?p with { Masked=true }:p).ToArray() |
| 332 | assignment | 값을 대상에 대입합니다: Masked=true |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Empty(f) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with { Masked=true }:p).ToArray() |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with { Masked=true }:p) |
| 332 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P2"?p with { Masked=true }:p |
| 333 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 334 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"])) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"])) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"]) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==0&&f.Saves==0) |
| 335 | assignment | 값을 대상에 대입합니다: f.RejectGuard=true |
| 335 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"])) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"])) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==0&&f.Saves==0&&!c.IsBusy&&!c.Snapshot.HasIncomplete&&c.Snapshot.Points.All(p=>p.IsMeasurementOffsetInitialized)) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.IsMeasurementOffsetInitialized) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Empty` · L304–309

[tests/ManualInspection/ControllerHarness/Program.cs:304–309](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L304-L309)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Empty(Program.FakeBackend) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| backend | Program.FakeBackend | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 306 | backend.Source.Points.Select(p=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null, OriginalMeasurement=null,MeasurementVersion=0,IsMeasurementOffsetInitialized=true }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 306 | backend.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 308 | backend.Source.Points.Select(p=>p.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 308 | backend.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 304 | assignment | 값을 대상에 대입합니다: backend.Source=backend.Source with { Points=backend.Source.Points.Select(p=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null, OriginalMeasurement=null,MeasurementVersion=0,IsMeasurementOffsetInitialized=true } |
| 306 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 306 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 306 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 306 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 306 | assignment | 값을 대상에 대입합니다: Points=backend.Source.Points.Select(p=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null, OriginalMeasurement=null,MeasurementVersion=0,IsMeasurementOffsetInitialized=true }).ToArray() |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.Source.Points.Select(p=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null, OriginalMeasurement=null,MeasurementVersion=0,IsMeasurementOffsetInitialized=true }).ToArray() |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.Source.Points.Select(p=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null, OriginalMeasurement=null,MeasurementVersion=0,IsMeasurementOffsetInitialized=true }) |
| 307 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 307 | assignment | 값을 대상에 대입합니다: MeasurementVersion=0 |
| 307 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 308 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=backend.Source.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.Source.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.Source.Points.Select(p=>p.OffsetKey) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StageLegacyInitDraft` · L342–349

[tests/ManualInspection/ControllerHarness/Program.cs:342–349](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L342-L349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.StageLegacyInitDraft(Drilling.UI.Menu.Menus.CManualInspectionController, System.Collections.Generic.IReadOnlyList<string>?, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string>? | None | True / null |
| edit | System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 344 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 345 | typeof(CManualInspectionController).GetMethod("InitializeOffsets",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 345 | typeof(CManualInspectionController).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 345 | .Invoke | resolved · 동적 구현 선택 가능 | Drilling.UI.Views.CManualInspectionUiRequest System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>.Invoke(Drilling.UI.Views.CManualInspectionUiRequest) |
| 347 | System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture(error.InnerException).Throw | resolved | void System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() |
| 347 | System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture | resolved | System.Runtime.ExceptionServices.ExceptionDispatchInfo System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture(System.Exception) |
| 348 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 344 | assignment | 값을 대상에 대입합니다: ExpectedVersion=c.Snapshot.Version |
| 344 | assignment | 값을 대상에 대입합니다: Keys=keys??[] |
| 344 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys??[],CurrentCellNo=1} |
| 344 | local-declaration | 지역 변수를 선언합니다: var request=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys??[],CurrentCellNo=1}; |
| 344 | variable-initializer | 변수의 초기값을 지정합니다: request=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys??[],CurrentCellNo=1} |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionController).GetMethod("InitializeOffsets",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance)!.Invoke(c,[edit?.Invoke(request)??request]) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionController).GetMethod("InitializeOffsets",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(request) |
| 345 | try | 예외 처리 범위입니다: try |
| 346 | catch | 지정 예외를 처리합니다: catch (System.Reflection.TargetInvocationException error) when(error.InnerException is not null) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture(error.InnerException).Throw() |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture(error.InnerException) |
| 347 | throw | 예외를 발생/전달합니다: throw; |
| 348 | assignment | 값을 대상에 대입합니다: AllowManual=false |
| 348 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.SetAllowManual,[],r=>r with{AllowManual=false}) |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.SetAllowManual,[],r=>r with{AllowManual=false}) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StageLegacyInitDraft"]
 N0["L345 try"]
 M -->|포함| N0
 N1["L346 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Do` · L350–350

[tests/ManualInspection/ControllerHarness/Program.cs:350–350](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L350-L350)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.Do(Drilling.UI.Menu.Menus.CManualInspectionController, Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>?, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string>? | None | True / null |
| edit | System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 350 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 350 | c.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:466 |
| 350 | .Invoke | resolved · 동적 구현 선택 가능 | Drilling.UI.Views.CManualInspectionUiRequest System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>.Invoke(Drilling.UI.Views.CManualInspectionUiRequest) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 350 | assignment | 값을 대상에 대입합니다: ExpectedVersion=c.Snapshot.Version |
| 350 | assignment | 값을 대상에 대입합니다: Keys=keys??[] |
| 350 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys??[],CurrentCellNo=1} |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.ExecuteAsync(action,edit?.Invoke(r)??r) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(r) |
| 350 | local-declaration | 지역 변수를 선언합니다: var r=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys??[],CurrentCellNo=1}; |
| 350 | return | 호출자에게 값 또는 제어를 반환합니다: return c.ExecuteAsync(action,edit?.Invoke(r)??r); |
| 350 | variable-initializer | 변수의 초기값을 지정합니다: r=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys??[],CurrentCellNo=1} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Prepared` · L351–351

[tests/ManualInspection/ControllerHarness/Program.cs:351–351](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L351-L351)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.Prepared(Drilling.UI.Menu.Menus.CManualInspectionController) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 351 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 351 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 351 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 351 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Fixture` · L352–352

[tests/ManualInspection/ControllerHarness/Program.cs:352–352](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L352-L352)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController) Program.Fixture(bool, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController) |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| readOnly | bool | None | True / false |
| ngReference | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 352 | new FakeBackend | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 352 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 352 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 352 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 352 | new | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeBackend(Path.Combine(Root,Guid.NewGuid().ToString("N")),readOnly,ngReference) |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Root,Guid.NewGuid().ToString("N")) |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(f) |
| 352 | local-declaration | 지역 변수를 선언합니다: var f=new FakeBackend(Path.Combine(Root,Guid.NewGuid().ToString("N")),readOnly,ngReference); |
| 352 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,new(f)); |
| 352 | variable-initializer | 변수의 초기값을 지정합니다: f=new FakeBackend(Path.Combine(Root,Guid.NewGuid().ToString("N")),readOnly,ngReference) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Loaded` · L353–353

[tests/ManualInspection/ControllerHarness/Program.cs:353–353](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L353-L353)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<(Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController)> Program.Loaded(bool) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<(Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController)> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| ngReference | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 353 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 353 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 353 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture(ngReference:ngReference) |
| 353 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture(ngReference:ngReference) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 353 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,c); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `True` · L354–354

[tests/ManualInspection/ControllerHarness/Program.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L354-L354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.True(bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 354 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Assertion failed") |
| 354 | if | 조건에 따라 분기합니다: if (!x) |
| 354 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Assertion failed"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["True"]
 N0["L354 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Near` · L354–354

[tests/ManualInspection/ControllerHarness/Program.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L354-L354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Near(double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| a | double | None | False /  |
| b | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 354 | Math.Abs | resolved | double System.Math.Abs(double) |
| 354 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(a-b) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Expected {b}, actual {a}") |
| 354 | if | 조건에 따라 분기합니다: if (Math.Abs(a-b)>1e-8) |
| 354 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Expected {b}, actual {a}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Near"]
 N0["L354 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Throws` · L355–355

[tests/ManualInspection/ControllerHarness/Program.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L355-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.Throws(System.Func<System.Threading.Tasks.Task>) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| a | System.Func<System.Threading.Tasks.Task> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 355 | a | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 355 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 355 | assignment | 값을 대상에 대입합니다: thrown=true |
| 355 | await | 비동기 완료를 기다립니다: await a() |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a() |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(thrown) |
| 355 | catch | 지정 예외를 처리합니다: catch  |
| 355 | local-declaration | 지역 변수를 선언합니다: var thrown=false; |
| 355 | try | 예외 처리 범위입니다: try |
| 355 | variable-initializer | 변수의 초기값을 지정합니다: thrown=false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Throws"]
 N0["L355 catch"]
 M -->|포함| N0
 N1["L355 try"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Check` · L356–356

[tests/ManualInspection/ControllerHarness/Program.cs:356–356](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L356-L356)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.Check(string, System.Func<System.Threading.Tasks.Task>) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| a | System.Func<System.Threading.Tasks.Task> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 356 | a | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 356 | Results.Add | unresolved | None |
| 356 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 356 | Results.Add | unresolved | None |
| 356 | e.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 356 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 356 | await | 비동기 완료를 기다립니다: await a() |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a() |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Results.Add(new{name,passed=true}) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine("PASS "+name) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Results.Add(new{name,passed=false,error=e.ToString()}) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.ToString() |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine("FAIL "+name+": "+e.Message) |
| 356 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 356 | try | 예외 처리 범위입니다: try |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Check"]
 N0["L356 catch"]
 M -->|포함| N0
 N1["L356 try"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.FakeBackend.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.FakeBackend.StateDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StateDirectory` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.FakeBackend.StateDirectory.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Source` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource Program.FakeBackend.Source |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Loads` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.FakeBackend.Loads |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Saves` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.FakeBackend.Saves |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `StopCalls` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.FakeBackend.StopCalls |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Ensures` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.FakeBackend.Ensures |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Guards` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.FakeBackend.Guards |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FailSave` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.FakeBackend.FailSave |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Stale` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.FakeBackend.Stale |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Hold` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.FakeBackend.Hold |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Simulation` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.FakeBackend.Simulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FailKey` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Program.FakeBackend.FailKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `NewX` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Program.FakeBackend.NewX |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: NewX=.5 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `NewY` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Program.FakeBackend.NewY |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: NewY=-.25 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `NewJudge` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.FakeBackend.NewJudge |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: NewJudge="OK" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Executed` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<string> Program.FakeBackend.Executed |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.List<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: Executed=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SourceIds` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<string> Program.FakeBackend.SourceIds |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.List<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: SourceIds=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FlyingKeys` · L359–359

[tests/ManualInspection/ControllerHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<string> Program.FakeBackend.FlyingKeys |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.List<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: FlyingKeys=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ReceiptSeeds` · L360–360

[tests/ManualInspection/ControllerHarness/Program.cs:360–360](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L360-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>> Program.FakeBackend.ReceiptSeeds |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 360 | variable-initializer | 변수의 초기값을 지정합니다: ReceiptSeeds=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SavedConsumption` · L360–360

[tests/ManualInspection/ControllerHarness/Program.cs:360–360](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L360-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>> Program.FakeBackend.SavedConsumption |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 360 | variable-initializer | 변수의 초기값을 지정합니다: SavedConsumption=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `LoadHook` · L361–361

[tests/ManualInspection/ControllerHarness/Program.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L361-L361)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FakeBackend.LoadHook |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken, System.Threading.Tasks.Task>? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FileSources` · L362–362

[tests/ManualInspection/ControllerHarness/Program.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L362-L362)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionSource> Program.FakeBackend.FileSources |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 362 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionSource>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 362 | variable-initializer | 변수의 초기값을 지정합니다: FileSources=new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `LoadedPaths` · L363–363

[tests/ManualInspection/ControllerHarness/Program.cs:363–363](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L363-L363)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<string?> Program.FakeBackend.LoadedPaths |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.List<string?> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 363 | variable-initializer | 변수의 초기값을 지정합니다: LoadedPaths=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CumulativeInitializations` · L364–364

[tests/ManualInspection/ControllerHarness/Program.cs:364–364](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L364-L364)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<bool> Program.FakeBackend.CumulativeInitializations |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.List<bool> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 364 | variable-initializer | 변수의 초기값을 지정합니다: CumulativeInitializations=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ExportedBundles` · L365–365

[tests/ManualInspection/ControllerHarness/Program.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L365-L365)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<(string Path, bool Draft, bool Initialize, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Values)> Program.FakeBackend.ExportedBundles |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.List<(string Path, bool Draft, bool Initialize, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Values)> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 365 | variable-initializer | 변수의 초기값을 지정합니다: ExportedBundles=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ImportedBundleValues` · L366–366

[tests/ManualInspection/ControllerHarness/Program.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L366-L366)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? Program.FakeBackend.ImportedBundleValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ImportedInitializedOffsetKeys` · L367–367

[tests/ManualInspection/ControllerHarness/Program.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L367-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Program.FakeBackend.ImportedInitializedOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 367 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ImportedInitializedOffsetKeys` · L367–367

[tests/ManualInspection/ControllerHarness/Program.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L367-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Program.FakeBackend.ImportedInitializedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ImportedInitializedOffsetKeys` · L367–367

[tests/ManualInspection/ControllerHarness/Program.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L367-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.FakeBackend.ImportedInitializedOffsetKeys.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlySet<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SaveHook` · L368–368

[tests/ManualInspection/ControllerHarness/Program.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L368-L368)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FakeBackend.SaveHook |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `StopHook` · L369–369

[tests/ManualInspection/ControllerHarness/Program.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L369-L369)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action? Program.FakeBackend.StopHook |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Action? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `PointHook` · L370–370

[tests/ManualInspection/ControllerHarness/Program.cs:370–370](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L370-L370)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string>? Program.FakeBackend.PointHook |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Action<string>? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `BeforePointResult` · L371–371

[tests/ManualInspection/ControllerHarness/Program.cs:371–371](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L371-L371)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FakeBackend.BeforePointResult |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<string, System.Threading.CancellationToken, System.Threading.Tasks.Task>? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `EnsureHook` · L372–372

[tests/ManualInspection/ControllerHarness/Program.cs:372–372](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L372-L372)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action? Program.FakeBackend.EnsureHook |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Action? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Position` · L373–373

[tests/ManualInspection/ControllerHarness/Program.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L373-L373)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionPosition? Program.FakeBackend.Position |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionPosition? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `PositionReads` · L374–374

[tests/ManualInspection/ControllerHarness/Program.cs:374–374](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L374-L374)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.FakeBackend.PositionReads |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `PositionHook` · L375–375

[tests/ManualInspection/ControllerHarness/Program.cs:375–375](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L375-L375)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FakeBackend.PositionHook |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FlyingActiveHook` · L376–376

[tests/ManualInspection/ControllerHarness/Program.cs:376–376](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L376-L376)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<System.Action<System.Collections.Generic.IReadOnlyList<string>>>? Program.FakeBackend.FlyingActiveHook |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Action<System.Action<System.Collections.Generic.IReadOnlyList<string>>>? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `AfterLineHook` · L377–377

[tests/ManualInspection/ControllerHarness/Program.cs:377–377](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L377-L377)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.FakeBackend.AfterLineHook |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CancellationCallbackThrows` · L378–378

[tests/ManualInspection/ControllerHarness/Program.cs:378–378](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L378-L378)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.FakeBackend.CancellationCallbackThrows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `RejectGuard` · L378–378

[tests/ManualInspection/ControllerHarness/Program.cs:378–378](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L378-L378)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.FakeBackend.RejectGuard |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WatchRoots` · L379–379

[tests/ManualInspection/ControllerHarness/Program.cs:379–379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L379-L379)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Program.FakeBackend.WatchRoots |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_WatchRoots` · L379–379

[tests/ManualInspection/ControllerHarness/Program.cs:379–379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L379-L379)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Program.FakeBackend.WatchRoots.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_WatchRoots` · L379–379

[tests/ManualInspection/ControllerHarness/Program.cs:379–379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L379-L379)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.FakeBackend.WatchRoots.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ConsumedMeasurements` · L380–380

[tests/ManualInspection/ControllerHarness/Program.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L380-L380)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Program.FakeBackend.ConsumedMeasurements |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 380 | ReceiptSeeds.Concat(SavedConsumption).Distinct().ToArray | resolved | System.Collections.Generic.KeyValuePair<string, string>[] System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.ToArray<System.Collections.Generic.KeyValuePair<string, string>>() |
| 380 | ReceiptSeeds.Concat(SavedConsumption).Distinct | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Distinct<System.Collections.Generic.KeyValuePair<string, string>>() |
| 380 | ReceiptSeeds.Concat | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Concat<System.Collections.Generic.KeyValuePair<string, string>>(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReceiptSeeds.Concat(SavedConsumption).Distinct().ToArray() |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReceiptSeeds.Concat(SavedConsumption).Distinct() |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReceiptSeeds.Concat(SavedConsumption) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Entered` · L381–381

[tests/ManualInspection/ControllerHarness/Program.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L381-L381)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Program.FakeBackend.Entered |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 381 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: Entered=new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CancelObserved` · L381–381

[tests/ManualInspection/ControllerHarness/Program.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L381-L381)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Program.FakeBackend.CancelObserved |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 381 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: CancelObserved=new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Release` · L381–381

[tests/ManualInspection/ControllerHarness/Program.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L381-L381)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Program.FakeBackend.Release |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 381 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: Release=new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L382–387

[tests/ManualInspection/ControllerHarness/Program.cs:382–387](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L382-L387)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Program.FakeBackend.FakeBackend(string, bool, bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| readOnly | bool | None | False /  |
| ng | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 384 | new ST_MANUAL_CONTEXT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.ST_MANUAL_CONTEXT(string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13 |
| 385 | Enumerable.Range(1,3).Select(i=>{var judge=i==1&&ng?"NG":"OK";var m=new ST_MANUAL_MEASUREMENT(judge,i==1?3:1,-1,"RAW-"+i,context.RecipeId,context.RunId,context.CoordinateSignature){RawData="Synthetic raw "+i};return new ST_MANUAL_POINT("P"+i,1,1,i,11,.1*i,.2*i){Row=i==3?1:0,Column=i-1,Judge=judge,Source="MEASURED",ErrorXUm=m.ErrorXUm,ErrorYUm=m.Err… | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 385 | Enumerable.Range(1,3).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 385 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 385 | new ST_MANUAL_MEASUREMENT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 385 | new ST_MANUAL_POINT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 386 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 386 | points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 386 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 386 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 384 | assignment | 값을 대상에 대입합니다: StateDirectory=path |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_CONTEXT("QA","RUN-1","INITIAL","COORD-1") |
| 384 | local-declaration | 지역 변수를 선언합니다: var context=new ST_MANUAL_CONTEXT("QA","RUN-1","INITIAL","COORD-1"); |
| 384 | variable-initializer | 변수의 초기값을 지정합니다: context=new ST_MANUAL_CONTEXT("QA","RUN-1","INITIAL","COORD-1") |
| 385 | assignment | 값을 대상에 대입합니다: RawData="Synthetic raw "+i |
| 385 | assignment | 값을 대상에 대입합니다: Row=i==3?1:0 |
| 385 | assignment | 값을 대상에 대입합니다: Column=i-1 |
| 385 | assignment | 값을 대상에 대입합니다: Judge=judge |
| 385 | assignment | 값을 대상에 대입합니다: Source="MEASURED" |
| 385 | assignment | 값을 대상에 대입합니다: ErrorXUm=m.ErrorXUm |
| 385 | assignment | 값을 대상에 대입합니다: ErrorYUm=m.ErrorYUm |
| 385 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=m |
| 385 | assignment | 값을 대상에 대입합니다: MeasurementVersion=1 |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,3).Select(i=>{var judge=i==1&&ng?"NG":"OK";var m=new ST_MANUAL_MEASUREMENT(judge,i==1?3:1,-1,"RAW-"+i,context.RecipeId,context.RunId,context.CoordinateSignature){RawData="Synthetic raw "+i};return new … |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,3).Select(i=>{var judge=i==1&&ng?"NG":"OK";var m=new ST_MANUAL_MEASUREMENT(judge,i==1?3:1,-1,"RAW-"+i,context.RecipeId,context.RunId,context.CoordinateSignature){RawData="Synthetic raw "+i};return new … |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,3) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_MEASUREMENT(judge,i==1?3:1,-1,"RAW-"+i,context.RecipeId,context.RunId,context.CoordinateSignature){RawData="Synthetic raw "+i} |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_POINT("P"+i,1,1,i,11,.1*i,.2*i){Row=i==3?1:0,Column=i-1,Judge=judge,Source="MEASURED",ErrorXUm=m.ErrorXUm,ErrorYUm=m.ErrorYUm,OriginalMeasurement=m,MeasurementVersion=1} |
| 385 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==1&&ng?"NG":"OK" |
| 385 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==1?3:1 |
| 385 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==3?1:0 |
| 385 | local-declaration | 지역 변수를 선언합니다: var points=Enumerable.Range(1,3).Select(i=>{var judge=i==1&&ng?"NG":"OK";var m=new ST_MANUAL_MEASUREMENT(judge,i==1?3:1,-1,"RAW-"+i,context.RecipeId,context.RunId,context.CoordinateSignature){RawData="Synthetic raw "+i};return new |
| 385 | local-declaration | 지역 변수를 선언합니다: var judge=i==1&&ng?"NG":"OK"; |
| 385 | local-declaration | 지역 변수를 선언합니다: var m=new ST_MANUAL_MEASUREMENT(judge,i==1?3:1,-1,"RAW-"+i,context.RecipeId,context.RunId,context.CoordinateSignature){RawData="Synthetic raw "+i}; |
| 385 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MANUAL_POINT("P"+i,1,1,i,11,.1*i,.2*i){Row=i==3?1:0,Column=i-1,Judge=judge,Source="MEASURED",ErrorXUm=m.ErrorXUm,ErrorYUm=m.ErrorYUm,OriginalMeasurement=m,MeasurementVersion=1}; |
| 385 | variable-initializer | 변수의 초기값을 지정합니다: points=Enumerable.Range(1,3).Select(i=>{var judge=i==1&&ng?"NG":"OK";var m=new ST_MANUAL_MEASUREMENT(judge,i==1?3:1,-1,"RAW-"+i,context.RecipeId,context.RunId,context.CoordinateSignature){RawData="Synthetic raw "+i};return new ST_ |
| 385 | variable-initializer | 변수의 초기값을 지정합니다: judge=i==1&&ng?"NG":"OK" |
| 385 | variable-initializer | 변수의 초기값을 지정합니다: m=new ST_MANUAL_MEASUREMENT(judge,i==1?3:1,-1,"RAW-"+i,context.RecipeId,context.RunId,context.CoordinateSignature){RawData="Synthetic raw "+i} |
| 386 | assignment | 값을 대상에 대입합니다: Source=new(context,points,points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero),new(30,200,5),(_,_,_)=>new(true,"synthetic field"),5,5,"","Synthetic current source"){ReadOnly=readOnly} |
| 386 | assignment | 값을 대상에 대입합니다: ReadOnly=readOnly |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(context,points,points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero),new(30,200,5),(_,_,_)=>new(true,"synthetic field"),5,5,"","Synthetic current source"){ReadOnly=readOnly} |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero) |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(30,200,5) |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(true,"synthetic field") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAsync` · L388–388

[tests/ManualInspection/ControllerHarness/Program.cs:388–388](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L388-L388)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.FakeBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| p | string? | None | False /  |
| t | System.Threading.CancellationToken | None | False /  |
| displayKeys | System.Collections.Generic.IReadOnlyList<string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 388 | LoadedPaths.Add | resolved | void System.Collections.Generic.List<string?>.Add(string?) |
| 388 | FileSources.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.CManualInspectionSource>.TryGetValue(string, out Drilling.UI.Menu.Menus.CManualInspectionSource) |
| 388 | LoadHook | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 388 | t.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 388 | captured.Points.Select(point=>point with { HasAppliedOffsetEvidence=captured.AppliedOffsetKeys.Contains(point.Key)&&captured.StoredInitializedOffsetKeys?.Contains(point.OffsetKey)!=true&&!point.IsMeasurementOffsetInitialized }).ToArray | unresolved | None |
| 388 | captured.Points.Select | candidate | OverloadResolutionFailure |
| 388 | captured.AppliedOffsetKeys.Contains | unresolved | None |
| 388 | .Contains | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 388 | assignment | 값을 대상에 대입합니다: Points=captured.Points.Select(point=>point with { HasAppliedOffsetEvidence=captured.AppliedOffsetKeys.Contains(point.Key)&&captured.StoredInitializedOffsetKeys?.Contains(point.OffsetKey)!=true&&!point.IsMeasurementOffsetInitialize |
| 388 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=captured.AppliedOffsetKeys.Contains(point.Key)&&captured.StoredInitializedOffsetKeys?.Contains(point.OffsetKey)!=true&&!point.IsMeasurementOffsetInitialized |
| 388 | await | 비동기 완료를 기다립니다: await LoadHook(captured,t) |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadedPaths.Add(p) |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileSources.TryGetValue(p,out var file) |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadHook(captured,t) |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: t.ThrowIfCancellationRequested() |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: captured.Points.Select(point=>point with { HasAppliedOffsetEvidence=captured.AppliedOffsetKeys.Contains(point.Key)&&captured.StoredInitializedOffsetKeys?.Contains(point.OffsetKey)!=true&&!point.IsMeasurementOffsetInitial… |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: captured.Points.Select(point=>point with { HasAppliedOffsetEvidence=captured.AppliedOffsetKeys.Contains(point.Key)&&captured.StoredInitializedOffsetKeys?.Contains(point.OffsetKey)!=true&&!point.IsMeasurementOffsetInitial… |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: captured.AppliedOffsetKeys.Contains(point.Key) |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Contains(point.OffsetKey) |
| 388 | conditional-expression | 조건에 따라 결과식을 선택합니다: p is not null&&FileSources.TryGetValue(p,out var file)?file:Source |
| 388 | if | 조건에 따라 분기합니다: if (LoadHook is not null) |
| 388 | local-declaration | 지역 변수를 선언합니다: var captured=p is not null&&FileSources.TryGetValue(p,out var file)?file:Source; |
| 388 | return | 호출자에게 값 또는 제어를 반환합니다: return captured with { Points=captured.Points.Select(point=>point with { HasAppliedOffsetEvidence=captured.AppliedOffsetKeys.Contains(point.Key)&&captured.StoredInitializedOffsetKeys?.Contains(point.OffsetKey)!=true&&!point.IsMeas |
| 388 | variable-initializer | 변수의 초기값을 지정합니다: captured=p is not null&&FileSources.TryGetValue(p,out var file)?file:Source |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadAsync"]
 N0["L388 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardOperation` · L389–389

[tests/ManualInspection/ControllerHarness/Program.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L389-L389)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.FakeBackend.GuardOperation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 389 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Synthetic equipment safety interlock") |
| 389 | if | 조건에 따라 분기합니다: if (RejectGuard) |
| 389 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Synthetic equipment safety interlock"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GuardOperation"]
 N0["L389 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L390–390

[tests/ManualInspection/ControllerHarness/Program.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L390-L390)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.FakeBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| t | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 390 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 390 | t.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 390 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: t.ThrowIfCancellationRequested() |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Changed native context") |
| 390 | if | 조건에 따라 분기합니다: if (Stale) |
| 390 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 390 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Changed native context"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureCurrentAsync"]
 N0["L390 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCurrentPositionAsync` · L391–396

[tests/ManualInspection/ControllerHarness/Program.cs:391–396](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L391-L396)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> Program.FakeBackend.ReadCurrentPositionAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 393 | PositionHook | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(System.Threading.CancellationToken) |
| 393 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 394 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 395 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 393 | await | 비동기 완료를 기다립니다: await PositionHook(token) |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionHook(token) |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 393 | if | 조건에 따라 분기합니다: if (PositionHook is not null) |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Synthetic current position authority changed") |
| 394 | if | 조건에 따라 분기합니다: if (Stale&#124;&#124;source.Context!=Source.Context) |
| 394 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Synthetic current position authority changed"); |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException("Synthetic stationary position is unavailable; no recent-result fallback.") |
| 395 | return | 호출자에게 값 또는 제어를 반환합니다: return Position??throw new NotSupportedException("Synthetic stationary position is unavailable; no recent-result fallback."); |
| 395 | throw | 예외를 발생/전달합니다: throw new NotSupportedException("Synthetic stationary position is unavailable; no recent-result fallback.") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadCurrentPositionAsync"]
 N0["L393 if"]
 M -->|포함| N0
 N1["L394 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L397–401

[tests/ManualInspection/ControllerHarness/Program.cs:397–401](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L397-L401)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.FakeBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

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
| 399 | Executed.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 399 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 399 | Entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 399 | BeforePointResult | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<string, System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(string, System.Threading.CancellationToken) |
| 399 | token.Register | resolved | System.Threading.CancellationTokenRegistration System.Threading.CancellationToken.Register(System.Action) |
| 399 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 399 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 399 | CancelObserved.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 400 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 400 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |
| 400 | s.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 400 | new ST_MANUAL_MEASUREMENT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 400 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 399 | await | 비동기 완료를 기다립니다: await BeforePointResult(key,token) |
| 399 | await | 비동기 완료를 기다립니다: await Task.Delay(Timeout.Infinite,token) |
| 399 | await | 비동기 완료를 기다립니다: await Release.Task |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Executed.Add(key) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(key) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Entered.TrySetResult() |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeforePointResult(key,token) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.Register(()=>throw new IOException("Synthetic cancellation callback failure")) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Synthetic cancellation callback failure") |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(Timeout.Infinite,token) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelObserved.TrySetResult() |
| 399 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 399 | conditional-expression | 조건에 따라 결과식을 선택합니다: CancellationCallbackThrows?token.Register(()=>throw new IOException("Synthetic cancellation callback failure")):default |
| 399 | if | 조건에 따라 분기합니다: if (BeforePointResult is not null) |
| 399 | if | 조건에 따라 분기합니다: if (Hold) |
| 399 | throw | 예외를 발생/전달합니다: throw new IOException("Synthetic cancellation callback failure") |
| 399 | throw | 예외를 발생/전달합니다: throw; |
| 399 | try | 예외 처리 범위입니다: try |
| 399 | using-declaration | 정리할 자원을 선언합니다: using var registration=CancellationCallbackThrows?token.Register(()=>throw new IOException("Synthetic cancellation callback failure")):default; |
| 399 | variable-initializer | 변수의 초기값을 지정합니다: registration=CancellationCallbackThrows?token.Register(()=>throw new IOException("Synthetic cancellation callback failure")):default |
| 400 | assignment | 값을 대상에 대입합니다: RawData="Synthetic new raw" |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException("Synthetic missing response") |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.First(p=>p.Key==key) |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_MEASUREMENT(NewJudge,NewX,NewY,"NEW-RAW-"+NewX,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic new raw"} |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(key,m,p.XMm,p.YMm) |
| 400 | if | 조건에 따라 분기합니다: if (key==FailKey) |
| 400 | local-declaration | 지역 변수를 선언합니다: var p=s.Points.First(p=>p.Key==key); |
| 400 | local-declaration | 지역 변수를 선언합니다: var m=new ST_MANUAL_MEASUREMENT(NewJudge,NewX,NewY,"NEW-RAW-"+NewX,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic new raw"}; |
| 400 | return | 호출자에게 값 또는 제어를 반환합니다: return new(key,m,p.XMm,p.YMm); |
| 400 | throw | 예외를 발생/전달합니다: throw new TimeoutException("Synthetic missing response"); |
| 400 | variable-initializer | 변수의 초기값을 지정합니다: p=s.Points.First(p=>p.Key==key) |
| 400 | variable-initializer | 변수의 초기값을 지정합니다: m=new ST_MANUAL_MEASUREMENT(NewJudge,NewX,NewY,"NEW-RAW-"+NewX,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic new raw"} |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecutePointAsync"]
 N0["L399 catch"]
 M -->|포함| N0
 N1["L399 if"]
 M -->|포함| N1
 N2["L399 if"]
 M -->|포함| N2
 N3["L399 try"]
 M -->|포함| N3
 N4["L400 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L402–402

[tests/ManualInspection/ControllerHarness/Program.cs:402–402](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L402-L402)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.FakeBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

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
| 402 | FlyingKeys.AddRange | resolved | void System.Collections.Generic.List<string>.AddRange(System.Collections.Generic.IEnumerable<string>) |
| 402 | measured | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>.Invoke(Drilling.UI.Menu.Menus.CManualInspectionMeasurement) |
| 402 | ExecutePointAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 402 | await | 비동기 완료를 기다립니다: await ExecutePointAsync(s,k,EN_MANUAL_OPERATION_KIND.Flying,progress,token) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlyingKeys.AddRange(keys) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured(await ExecutePointAsync(s,k,EN_MANUAL_OPERATION_KIND.Flying,progress,token)) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecutePointAsync(s,k,EN_MANUAL_OPERATION_KIND.Flying,progress,token) |
| 402 | foreach | 컬렉션 요소를 순회합니다: foreach (var k in keys) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteFlyingAsync"]
 N0["L402 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L403–409

[tests/ManualInspection/ControllerHarness/Program.cs:403–409](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L403-L409)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.FakeBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| activeTargets | System.Action<System.Collections.Generic.IReadOnlyList<string>> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 405 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<System.Action<System.Collections.Generic.IReadOnlyList<string>>>.Invoke(System.Action<System.Collections.Generic.IReadOnlyList<string>>) |
| 405 | s.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 406 | keys.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row, int BeamNo), string>> System.Collections.Generic.IEnumerable<string>.GroupBy<string, (int CellNo, int HeadNo, int Row, int BeamNo)>(System.Func<string, (int CellNo, int HeadNo, int Row, int BeamNo)>) |
| 407 | line.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 407 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 407 | ExecuteFlyingAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 408 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(activeTargets) |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 405 | local-declaration | 지역 변수를 선언합니다: var points=s.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal); |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: points=s.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.GroupBy(key=>(points[key].CellNo,points[key].HeadNo,points[key].Row,points[key].BeamNo)) |
| 406 | foreach | 컬렉션 요소를 순회합니다: foreach (var line in keys.GroupBy(key=>(points[key].CellNo,points[key].HeadNo,points[key].Row,points[key].BeamNo))) |
| 407 | await | 비동기 완료를 기다립니다: await ExecuteFlyingAsync(s,current,measured,progress,token) |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.ToArray() |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets(current) |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFlyingAsync(s,current,measured,progress,token) |
| 407 | local-declaration | 지역 변수를 선언합니다: var current=line.ToArray(); |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: current=line.ToArray() |
| 407 | try | 예외 처리 범위입니다: try |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets([]) |
| 408 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteFlyingAsync"]
 N0["L406 foreach"]
 M -->|포함| N0
 N1["L407 try"]
 N0 -->|포함| N1
 N2["L408 finally"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L410–421

[tests/ManualInspection/ControllerHarness/Program.cs:410–421](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L410-L421)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.FakeBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| activeTargets | System.Action<System.Collections.Generic.IReadOnlyList<string>> | None | False /  |
| afterLine | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 412 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<System.Action<System.Collections.Generic.IReadOnlyList<string>>>.Invoke(System.Action<System.Collections.Generic.IReadOnlyList<string>>) |
| 412 | s.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 413 | keys.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo, int Row, int BeamNo), string>> System.Collections.Generic.IEnumerable<string>.GroupBy<string, (int CellNo, int HeadNo, int Row, int BeamNo)>(System.Func<string, (int CellNo, int HeadNo, int Row, int BeamNo)>) |
| 416 | line.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 416 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 416 | ExecuteFlyingAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 417 | AfterLineHook | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(System.Threading.CancellationToken) |
| 418 | afterLine | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(System.Threading.CancellationToken) |
| 420 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(activeTargets) |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 412 | local-declaration | 지역 변수를 선언합니다: var points=s.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal); |
| 412 | variable-initializer | 변수의 초기값을 지정합니다: points=s.Points.ToDictionary(p=>p.Key,StringComparer.Ordinal) |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.GroupBy(key=>(points[key].CellNo,points[key].HeadNo,points[key].Row,points[key].BeamNo)) |
| 413 | foreach | 컬렉션 요소를 순회합니다: foreach (var line in keys.GroupBy(key=>(points[key].CellNo,points[key].HeadNo,points[key].Row,points[key].BeamNo))) |
| 414 | try | 예외 처리 범위입니다: try |
| 416 | await | 비동기 완료를 기다립니다: await ExecuteFlyingAsync(s,current,measured,progress,token) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.ToArray() |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets(current) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFlyingAsync(s,current,measured,progress,token) |
| 416 | local-declaration | 지역 변수를 선언합니다: var current=line.ToArray(); |
| 416 | variable-initializer | 변수의 초기값을 지정합니다: current=line.ToArray() |
| 417 | await | 비동기 완료를 기다립니다: await AfterLineHook(token) |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AfterLineHook(token) |
| 417 | if | 조건에 따라 분기합니다: if (AfterLineHook is not null) |
| 418 | await | 비동기 완료를 기다립니다: await afterLine(token) |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: afterLine(token) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets([]) |
| 420 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteFlyingAsync"]
 N0["L413 foreach"]
 M -->|포함| N0
 N1["L414 try"]
 N0 -->|포함| N1
 N2["L417 if"]
 N1 -->|포함| N2
 N3["L420 finally"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L422–439

[tests/ManualInspection/ControllerHarness/Program.cs:422–439](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L422-L439)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Program.FakeBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| identity | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumedMeasurements | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 424 | SaveHook | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(System.Threading.CancellationToken) |
| 424 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 424 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 425 | SourceIds.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 425 | SavedConsumption.AddRange | resolved | void System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>>.AddRange(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) |
| 426 | Source.Context.RevisionId.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 426 | int.TryParse | resolved | bool int.TryParse(System.ReadOnlySpan<char>, out int) |
| 426 | Source.Context.RevisionId.AsSpan | resolved | System.ReadOnlySpan<char> string?.AsSpan(int) |
| 427 | Math.Max | resolved | int System.Math.Max(int, int) |
| 428 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>) |
| 429 | JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 430 | json.RootElement.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 432 | state.EnumerateArray().Select(x=>x.GetString()!).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 432 | state.EnumerateArray().Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Select<System.Text.Json.JsonElement, string>(System.Func<System.Text.Json.JsonElement, string>) |
| 432 | state.EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 432 | x.GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 433 | Source.AppliedOffsetKeys.Concat(Source.Points.Where(p=>!initialized.Contains(p.OffsetKey)).Select(p=>p.Key)).ToHashSet | unresolved | None |
| 433 | Source.AppliedOffsetKeys.Concat | unresolved | None |
| 433 | Source.Points.Where(p=>!initialized.Contains(p.OffsetKey)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 433 | Source.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 433 | initialized.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 434 | Source.Points.Select(p=>initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,HasAppliedOffsetEvidence=false,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,ProxySource=null,AdoptedFileMeasurement=null} :p with{IsMeasurementOffsetInitialized=false,HasAppliedOffsetEvidence=applied.Contains(p.Key)}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 434 | Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 434 | initialized.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 436 | applied.Contains | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 424 | await | 비동기 완료를 기다립니다: await SaveHook(token) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveHook(token) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Synthetic writer error") |
| 424 | if | 조건에 따라 분기합니다: if (SaveHook is not null) |
| 424 | if | 조건에 따라 분기합니다: if (FailSave) |
| 424 | throw | 예외를 발생/전달합니다: throw new IOException("Synthetic writer error"); |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SourceIds.Add(identity) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedConsumption.AddRange(consumedMeasurements) |
| 425 | if | 조건에 따라 분기합니다: if (consumedMeasurements is not null) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source.Context.RevisionId.StartsWith("REV-",StringComparison.Ordinal) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(Source.Context.RevisionId.AsSpan(4),out var parsed) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source.Context.RevisionId.AsSpan(4) |
| 426 | conditional-expression | 조건에 따라 결과식을 선택합니다: Source.Context.RevisionId.StartsWith("REV-",StringComparison.Ordinal)&&int.TryParse(Source.Context.RevisionId.AsSpan(4),out var parsed)?parsed:0 |
| 426 | local-declaration | 지역 변수를 선언합니다: var previousNumber=Source.Context.RevisionId.StartsWith("REV-",StringComparison.Ordinal)&&int.TryParse(Source.Context.RevisionId.AsSpan(4),out var parsed)?parsed:0; |
| 426 | variable-initializer | 변수의 초기값을 지정합니다: previousNumber=Source.Context.RevisionId.StartsWith("REV-",StringComparison.Ordinal)&&int.TryParse(Source.Context.RevisionId.AsSpan(4),out var parsed)?parsed:0 |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(Saves,previousNumber+1) |
| 427 | local-declaration | 지역 변수를 선언합니다: var id="REV-"+Math.Max(Saves,previousNumber+1); |
| 427 | variable-initializer | 변수의 초기값을 지정합니다: id="REV-"+Math.Max(Saves,previousNumber+1) |
| 428 | assignment | 값을 대상에 대입합니다: Source=Source with{Context=Source.Context with{RevisionId=id},Values=new Dictionary<string,ST_MANUAL_OFFSET>(values)} |
| 428 | assignment | 값을 대상에 대입합니다: Context=Source.Context with{RevisionId=id} |
| 428 | assignment | 값을 대상에 대입합니다: RevisionId=id |
| 428 | assignment | 값을 대상에 대입합니다: Values=new Dictionary<string,ST_MANUAL_OFFSET>(values) |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>(values) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonDocument.Parse(identity) |
| 429 | using-declaration | 정리할 자원을 선언합니다: using var json=JsonDocument.Parse(identity); |
| 429 | variable-initializer | 변수의 초기값을 지정합니다: json=JsonDocument.Parse(identity) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.RootElement.TryGetProperty("InitializedOffsetKeys",out var state) |
| 430 | if | 조건에 따라 분기합니다: if (json.RootElement.TryGetProperty("InitializedOffsetKeys",out var state)) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.EnumerateArray().Select(x=>x.GetString()!).ToHashSet(StringComparer.Ordinal) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.EnumerateArray().Select(x=>x.GetString()!) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.EnumerateArray() |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.GetString() |
| 432 | local-declaration | 지역 변수를 선언합니다: var initialized=state.EnumerateArray().Select(x=>x.GetString()!).ToHashSet(StringComparer.Ordinal); |
| 432 | variable-initializer | 변수의 초기값을 지정합니다: initialized=state.EnumerateArray().Select(x=>x.GetString()!).ToHashSet(StringComparer.Ordinal) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source.AppliedOffsetKeys.Concat(Source.Points.Where(p=>!initialized.Contains(p.OffsetKey)).Select(p=>p.Key)).ToHashSet(StringComparer.Ordinal) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source.AppliedOffsetKeys.Concat(Source.Points.Where(p=>!initialized.Contains(p.OffsetKey)).Select(p=>p.Key)) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source.Points.Where(p=>!initialized.Contains(p.OffsetKey)).Select(p=>p.Key) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source.Points.Where(p=>!initialized.Contains(p.OffsetKey)) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Contains(p.OffsetKey) |
| 433 | local-declaration | 지역 변수를 선언합니다: var applied=Source.AppliedOffsetKeys.Concat(Source.Points.Where(p=>!initialized.Contains(p.OffsetKey)).Select(p=>p.Key)).ToHashSet(StringComparer.Ordinal); |
| 433 | variable-initializer | 변수의 초기값을 지정합니다: applied=Source.AppliedOffsetKeys.Concat(Source.Points.Where(p=>!initialized.Contains(p.OffsetKey)).Select(p=>p.Key)).ToHashSet(StringComparer.Ordinal) |
| 434 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=initialized |
| 434 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys=applied |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Contains(p.OffsetKey) |
| 434 | assignment | 값을 대상에 대입합니다: Source=Source with{StoredInitializedOffsetKeys=initialized,AppliedOffsetKeys=applied,Points=Source.Points.Select(p=>initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,HasAppliedOffsetEvidence=false,Judge |
| 434 | assignment | 값을 대상에 대입합니다: Points=Source.Points.Select(p=>initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,HasAppliedOffsetEvidence=false,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,ProxySource=null,AdoptedFileM |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source.Points.Select(p=>initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,HasAppliedOffsetEvidence=false,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,ProxySource=null,AdoptedFi… |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source.Points.Select(p=>initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,HasAppliedOffsetEvidence=false,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,ProxySource=null,AdoptedFi… |
| 434 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,HasAppliedOffsetEvidence=false,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,ProxySource=null,AdoptedFileMeasurement=null} :p with{IsMeas |
| 435 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 435 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=false |
| 435 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 435 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 435 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 435 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 435 | assignment | 값을 대상에 대입합니다: ProxySource=null |
| 435 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 436 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 436 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=applied.Contains(p.Key) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: applied.Contains(p.Key) |
| 438 | return | 호출자에게 값 또는 제어를 반환합니다: return id; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveAsync"]
 N0["L424 if"]
 M -->|포함| N0
 N1["L424 if"]
 M -->|포함| N1
 N2["L425 if"]
 M -->|포함| N2
 N3["L430 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveCumulativeAsync` · L440–450

[tests/ManualInspection/ControllerHarness/Program.cs:440–450](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L440-L450)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Program.FakeBackend.SaveCumulativeAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, bool, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| identity | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| initializeAllReviewRows | bool | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumedMeasurements | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 442 | CumulativeInitializations.Add | resolved | void System.Collections.Generic.List<bool>.Add(bool) |
| 442 | SaveAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 444 | JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 444 | json.RootElement.TryGetProperty | resolved | bool System.Text.Json.JsonElement.TryGetProperty(string, out System.Text.Json.JsonElement) |
| 445 | state.EnumerateArray().Select(x=>x.GetString()!).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 445 | state.EnumerateArray().Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Select<System.Text.Json.JsonElement, string>(System.Func<System.Text.Json.JsonElement, string>) |
| 445 | state.EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 445 | x.GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 446 | s.Points.Select(p=>p.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 446 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 446 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 447 | s.Points.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 447 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 447 | Source.Points.Select(p=>initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,ProxySource=null,AdoptedFileMeasurement=null} :p with{IsMeasurementOffsetInitialized=false}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 447 | Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 447 | initialized.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 442 | await | 비동기 완료를 기다립니다: await SaveAsync(s,values,identity,rows,token,consumedMeasurements) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CumulativeInitializations.Add(initializeAllReviewRows) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveAsync(s,values,identity,rows,token,consumedMeasurements) |
| 442 | local-declaration | 지역 변수를 선언합니다: var revision=await SaveAsync(s,values,identity,rows,token,consumedMeasurements); |
| 442 | variable-initializer | 변수의 초기값을 지정합니다: revision=await SaveAsync(s,values,identity,rows,token,consumedMeasurements) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonDocument.Parse(identity) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.RootElement.TryGetProperty("InitializedOffsetKeys",out var state) |
| 444 | using-declaration | 정리할 자원을 선언합니다: using var json=JsonDocument.Parse(identity); |
| 444 | variable-initializer | 변수의 초기값을 지정합니다: json=JsonDocument.Parse(identity) |
| 444 | conditional-expression | 조건에 따라 결과식을 선택합니다: json.RootElement.TryGetProperty("InitializedOffsetKeys",out var state) ?state.EnumerateArray().Select(x=>x.GetString()!).ToHashSet(StringComparer.Ordinal) :initializeAllReviewRows?s.Points.Select(p=>p.OffsetKey).ToHashSet(StringCo |
| 444 | local-declaration | 지역 변수를 선언합니다: var initialized=json.RootElement.TryGetProperty("InitializedOffsetKeys",out var state) ?state.EnumerateArray().Select(x=>x.GetString()!).ToHashSet(StringComparer.Ordinal) :initializeAllReviewRows?s.Points.Select(p=>p.OffsetKey).To |
| 444 | variable-initializer | 변수의 초기값을 지정합니다: initialized=json.RootElement.TryGetProperty("InitializedOffsetKeys",out var state) ?state.EnumerateArray().Select(x=>x.GetString()!).ToHashSet(StringComparer.Ordinal) :initializeAllReviewRows?s.Points.Select(p=>p.OffsetKey).ToHash |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.EnumerateArray().Select(x=>x.GetString()!).ToHashSet(StringComparer.Ordinal) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.EnumerateArray().Select(x=>x.GetString()!) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.EnumerateArray() |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.GetString() |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 446 | conditional-expression | 조건에 따라 결과식을 선택합니다: initializeAllReviewRows?s.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal):new HashSet<string>(StringComparer.Ordinal) |
| 447 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys=s.Points.Select(p=>p.Key).ToHashSet() |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.Key).ToHashSet() |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.Key) |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Contains(p.OffsetKey) |
| 447 | assignment | 값을 대상에 대입합니다: Source=Source with{AppliedOffsetKeys=s.Points.Select(p=>p.Key).ToHashSet(),Points=Source.Points.Select(p=>initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null |
| 447 | assignment | 값을 대상에 대입합니다: Points=Source.Points.Select(p=>initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,ProxySource=null,AdoptedFileMeasurement=null} :p with{IsMeas |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source.Points.Select(p=>initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,ProxySource=null,AdoptedFileMeasurement=null} :p with{IsM… |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source.Points.Select(p=>initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,ProxySource=null,AdoptedFileMeasurement=null} :p with{IsM… |
| 447 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialized.Contains(p.OffsetKey) ?p with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,ProxySource=null,AdoptedFileMeasurement=null} :p with{IsMeasurementOffsetInitialized=false} |
| 448 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 448 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 448 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 448 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 448 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 448 | assignment | 값을 대상에 대입합니다: ProxySource=null |
| 448 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 449 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 449 | return | 호출자에게 값 또는 제어를 반환합니다: return revision; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportOffsetBundleAsync` · L451–451

[tests/ManualInspection/ControllerHarness/Program.cs:451–451](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L451-L451)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.FakeBackend.ExportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| path | string | None | False /  |
| isDraft | bool | None | False /  |
| initializeAllReviewRows | bool | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 451 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 451 | ExportedBundles.Add | resolved | void System.Collections.Generic.List<(string Path, bool Draft, bool Initialize, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Values)>.Add((string Path, bool Draft, bool Initialize, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Values)) |
| 451 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportedBundles.Add((path,isDraft,initializeAllReviewRows,new Dictionary<string,ST_MANUAL_OFFSET>(values))) |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>(values) |
| 451 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ImportOffsetBundleAsync` · L452–452

[tests/ManualInspection/ControllerHarness/Program.cs:452–452](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L452-L452)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Program.FakeBackend.ImportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 452 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 452 | Task.FromResult | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> System.Threading.Tasks.Task.FromResult<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(ImportedBundleValues??s.Values) |
| 452 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.FromResult(ImportedBundleValues??s.Values); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L453–453

[tests/ManualInspection/ControllerHarness/Program.cs:453–453](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/Program.cs#L453-L453)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.FakeBackend.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/Program.cs:43543:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 453 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 비활성 전처리 범위

현재 분석 조건에서 비활성인 영역입니다. 원문 주석본에는 해당 텍스트도 보존했습니다.

| 시작 | 끝 | 구분 |
| --- | --- | --- |
| 63 | 77 | disabled |

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/Program.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
