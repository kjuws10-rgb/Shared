# tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | a9d6ca1c5b127093f0836a579edf26175f1c668163c5b64988a0c83d385c3418 |
| 파일 분류 | code |
| 원본 크기/행 | 4,855 bytes / 58 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/9748621c80d5e16c26cd.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–58 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunPerformanceCorrectnessChecks | MethodDeclaration | L8–57 | System.Threading.Tasks.Task Program.RunPerformanceCorrectnessChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunPerformanceCorrectnessChecks` · L8–57

[tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs:8–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs#L8-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunPerformanceCorrectnessChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs:103:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | Check | candidate | OverloadResolutionFailure |
| 12 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | c.RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1375 |
| 12 | True | candidate | OverloadResolutionFailure |
| 13 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 13 | stages.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 14 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | f.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 14 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 15 | True | candidate | OverloadResolutionFailure |
| 15 | stages.Contains | resolved | bool System.Collections.Generic.List<string>.Contains(string) |
| 15 | stages.Contains | resolved | bool System.Collections.Generic.List<string>.Contains(string) |
| 15 | stages.Contains | resolved | bool System.Collections.Generic.List<string>.Contains(string) |
| 16 | c.RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1375 |
| 16 | f.CancelObserved.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 16 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 16 | f.Release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 17 | True | candidate | OverloadResolutionFailure |
| 19 | Check | candidate | OverloadResolutionFailure |
| 21 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 21 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 22 | new List<IReadOnlyList<CManualInspectionUiPoint>> | resolved | System.Collections.Generic.List<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>.List() |
| 23 | progressOnlyLists.Add | resolved | void System.Collections.Generic.List<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>.Add(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 24 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 26 | progressOnlyLists.All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>.All<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Func<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, bool>) |
| 26 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 26 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 26 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 27 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 27 | progressOnlyLists.Count | resolved | int System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>.Count<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Func<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, bool>) |
| 27 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 27 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 27 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 28 | True | candidate | OverloadResolutionFailure |
| 28 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 30 | Check | candidate | OverloadResolutionFailure |
| 32 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 32 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 32 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 36 | typeof(CManualInspectionController).GetField("_lastCheckpoint",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 36 | typeof(CManualInspectionController).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 36 | DateTimeOffset.UtcNow.AddSeconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddSeconds(double) |
| 37 | File.Delete | unresolved | None |
| 37 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 41 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 42 | c.Snapshot.Points.Take(2).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 42 | c.Snapshot.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 44 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 44 | Directory.Delete | resolved | void System.IO.Directory.Delete(string) |
| 45 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 47 | Check | candidate | OverloadResolutionFailure |
| 49 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 49 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 50 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 50 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 51 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 51 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 52 | True | candidate | OverloadResolutionFailure |
| 52 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 52 | c.StopAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1391 |
| 52 | Task.Yield | resolved | System.Runtime.CompilerServices.YieldAwaitable System.Threading.Tasks.Task.Yield() |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 54 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 55 | c.Snapshot.Points.Take(2).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 55 | c.Snapshot.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | await | 비동기 완료를 기다립니다: await Check("performance_idle_stop_does_not_leave_stopping_stage_on_the_next_measurement",async()=> { var(f,c)=await Loaded();c.RequestStop();True(!c.IsBusy&&c.Snapshot.ProgressStage=="IDLE"); var stages=new List<string>();c.Chang |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("performance_idle_stop_does_not_leave_stopping_stage_on_the_next_measurement",async()=> { var(f,c)=await Loaded();c.RequestStop();True(!c.IsBusy&&c.Snapshot.ProgressStage=="IDLE"); var stages=new List<string>();c.C… |
| 12 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 12 | await | 비동기 완료를 기다립니다: await Loaded() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.RequestStop() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&c.Snapshot.ProgressStage=="IDLE") |
| 13 | assignment | 값을 대상에 대입합니다: f.Hold=true |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stages.Add(c.Snapshot.ProgressStage) |
| 13 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed+=(_,_)=>stages.Add(c.Snapshot.ProgressStage) |
| 13 | local-declaration | 지역 변수를 선언합니다: var stages=new List<string>(); |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: stages=new List<string>() |
| 14 | await | 비동기 완료를 기다립니다: await f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 14 | local-declaration | 지역 변수를 선언합니다: var measuring=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: measuring=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy&&stages.Contains("PREPARING")&&stages.Contains("MEASURING")&&!stages.Contains("STOPPING")) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stages.Contains("PREPARING") |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stages.Contains("MEASURING") |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stages.Contains("STOPPING") |
| 16 | await | 비동기 완료를 기다립니다: await f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 16 | await | 비동기 완료를 기다립니다: await measuring |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.RequestStop() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Release.TrySetResult() |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&c.Snapshot.ProgressStage=="IDLE"&&f.Saves==0) |
| 19 | await | 비동기 완료를 기다립니다: await Check("performance_measure_reuses_unchanged_point_records_without_implicit_offset_save",async()=> { var(f,c)=await Loaded();var before=c.Snapshot.Points.Single(p=>p.Key=="P2");var beforeRaw=c.Snapshot.Points.Single(p=>p.Key= |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("performance_measure_reuses_unchanged_point_records_without_implicit_offset_save",async()=> { var(f,c)=await Loaded();var before=c.Snapshot.Points.Single(p=>p.Key=="P2");var beforeRaw=c.Snapshot.Points.Single(p=>p.… |
| 21 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 21 | await | 비동기 완료를 기다립니다: await Loaded() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 21 | local-declaration | 지역 변수를 선언합니다: var before=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 21 | local-declaration | 지역 변수를 선언합니다: var beforeRaw=c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm; |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: before=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: beforeRaw=c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<IReadOnlyList<CManualInspectionUiPoint>>() |
| 22 | local-declaration | 지역 변수를 선언합니다: var progressOnlyLists=new List<IReadOnlyList<CManualInspectionUiPoint>>(); |
| 22 | local-declaration | 지역 변수를 선언합니다: var starting=c.Snapshot.Points; |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: progressOnlyLists=new List<IReadOnlyList<CManualInspectionUiPoint>>() |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: starting=c.Snapshot.Points |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: progressOnlyLists.Add(c.Snapshot.Points) |
| 23 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed+=(_,_)=>{if(c.Snapshot.IsBusy&&c.Snapshot.MeasurementSequence==0)progressOnlyLists.Add(c.Snapshot.Points);} |
| 23 | if | 조건에 따라 분기합니다: if (c.Snapshot.IsBusy&&c.Snapshot.MeasurementSequence==0) |
| 24 | assignment | 값을 대상에 대입합니다: f.NewX=7 |
| 24 | assignment | 값을 대상에 대입합니다: f.NewY=-2 |
| 24 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 25 | local-declaration | 지역 변수를 선언합니다: var point=c.Snapshot.Points.Single(p=>p.Key=="P1"); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: point=c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: progressOnlyLists.All(p=>ReferenceEquals(p,starting)) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(p,starting) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(before,c.Snapshot.Points.Single(p=>p.Key=="P2")) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 26 | if | 조건에 따라 분기합니다: if (!(progressOnlyLists.Count>0&&progressOnlyLists.All(p=>ReferenceEquals(p,starting))&&ReferenceEquals(before,c.Snapshot.Points.Single(p=>p.Key=="P2")))) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"point publication identity: progress={progressOnlyLists.Count}, initial-list-matches={progressOnlyLists.Count(p=>ReferenceEquals(p,starting))}, unchanged-P2-record={ReferenceEquals(before,… |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: progressOnlyLists.Count(p=>ReferenceEquals(p,starting)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(p,starting) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(before,c.Snapshot.Points.Single(p=>p.Key=="P2")) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 27 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"point publication identity: progress={progressOnlyLists.Count}, initial-list-matches={progressOnlyLists.Count(p=>ReferenceEquals(p,starting))}, unchanged-P2-record={ReferenceEquals(before,c.Sn |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(point.OriginalXUm==7&&point.OriginalYUm==-2&&point.WorkingXUm==7&&point.OriginalXUm!=beforeRaw&&point.BaseXUm==0&&f.Saves==0&&f.Executed.SequenceEqual(["P1"])&&!c.IsBusy) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 30 | await | 비동기 완료를 기다립니다: await Check("performance_due_flying_checkpoint_error_preserves_received_raw_and_stops_before_next_line",async()=> { var(f,c)=await Loaded();var checkpoint=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Sing |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("performance_due_flying_checkpoint_error_preserves_received_raw_and_stops_before_next_line",async()=> { var(f,c)=await Loaded();var checkpoint=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").… |
| 32 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 32 | await | 비동기 완료를 기다립니다: await Loaded() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 32 | local-declaration | 지역 변수를 선언합니다: var checkpoint=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(); |
| 32 | local-declaration | 지역 변수를 선언합니다: var changed=false; |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: checkpoint=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: changed=false |
| 33 | assignment | 값을 대상에 대입합니다: f.PointHook=key=> { if(changed)return;changed=true; typeof(CManualInspectionController).GetField("_lastCheckpoint",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue(c,DateTimeOffset.UtcNow.AddSeconds(-3)); File.Delete(checkp |
| 35 | assignment | 값을 대상에 대입합니다: changed=true |
| 35 | if | 조건에 따라 분기합니다: if (changed) |
| 35 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionController).GetField("_lastCheckpoint",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue(c,DateTimeOffset.UtcNow.AddSeconds(-3)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionController).GetField("_lastCheckpoint",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddSeconds(-3) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Delete(checkpoint) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(checkpoint) |
| 39 | try | 예외 처리 범위입니다: try |
| 41 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 41 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{MeasurementMode="FLYING"})) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{MeasurementMode="FLYING"})) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{MeasurementMode="FLYING"}) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1","P2"])&&c.Snapshot.Points.Take(2).All(p=>p.OriginalXUm==f.NewX)&&c.Snapshot.CompletedCount==2&&c.Snapshot.RemainingCount==1&&c.Snapshot.HasIncomplete&&!c.IsBusy&&f.Saves==0) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P2"]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(2).All(p=>p.OriginalXUm==f.NewX) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(2) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(checkpoint) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Delete(checkpoint) |
| 44 | finally | 종료 정리 구간입니다: finally |
| 44 | if | 조건에 따라 분기합니다: if (Directory.Exists(checkpoint)) |
| 45 | assignment | 값을 대상에 대입합니다: f.PointHook=null |
| 45 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1","P2","P3"])&&!c.Snapshot.HasIncomplete&&f.Saves==0) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P2","P3"]) |
| 47 | await | 비동기 완료를 기다립니다: await Check("performance_stop_waits_for_line_fence_cleanup_and_does_not_start_another_line",async()=> { var(f,c)=await Loaded();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously);var release=n |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("performance_stop_waits_for_line_fence_cleanup_and_does_not_start_another_line",async()=> { var(f,c)=await Loaded();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously);var relea… |
| 49 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 49 | await | 비동기 완료를 기다립니다: await Loaded() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 49 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 49 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 50 | assignment | 값을 대상에 대입합니다: f.AfterLineHook=async token=>{entered.TrySetResult();await release.Task;token.ThrowIfCancellationRequested();} |
| 50 | await | 비동기 완료를 기다립니다: await release.Task |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 51 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 51 | await | 비동기 완료를 기다립니다: await entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{MeasurementMode="FLYING"}) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 51 | local-declaration | 지역 변수를 선언합니다: var run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{MeasurementMode="FLYING"}); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{MeasurementMode="FLYING"}) |
| 52 | await | 비동기 완료를 기다립니다: await Task.Yield() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy&&f.Executed.SequenceEqual(["P1","P2"])) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P2"]) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.StopAsync() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Yield() |
| 52 | local-declaration | 지역 변수를 선언합니다: var stopping=c.StopAsync(); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: stopping=c.StopAsync() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!stopping.IsCompleted&&!run.IsCompleted&&c.IsBusy&&f.Executed.SequenceEqual(["P1","P2"])) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P2"]) |
| 54 | await | 비동기 완료를 기다립니다: await stopping |
| 54 | await | 비동기 완료를 기다립니다: await run |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&f.Executed.SequenceEqual(["P1","P2"])&&c.Snapshot.HasIncomplete&&c.Snapshot.RemainingCount==1&&c.Snapshot.Points.Take(2).All(p=>p.OriginalXUm==f.NewX)&&f.Saves==0) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P2"]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(2).All(p=>p.OriginalXUm==f.NewX) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunPerformanceCorrectnessChecks"]
 N0["L23 if"]
 M -->|포함| N0
 N1["L26 if"]
 M -->|포함| N1
 N2["L35 if"]
 M -->|포함| N2
 N3["L39 try"]
 M -->|포함| N3
 N4["L44 finally"]
 N3 -->|포함| N4
 N5["L44 if"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/PerformanceCorrectnessCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
