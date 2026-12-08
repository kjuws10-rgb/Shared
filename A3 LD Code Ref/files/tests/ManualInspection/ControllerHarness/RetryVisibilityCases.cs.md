# tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | a678cc982ec7cdee0dace4e5f19db00584b0f6a83f6eae72107307a793ff259c |
| 파일 분류 | code |
| 원본 크기/행 | 12,804 bytes / 130 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/c8e661f1adc259ef6b6e.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 7–130 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunRetryVisibilityChecks | MethodDeclaration | L9–129 | System.Threading.Tasks.Task Program.RunRetryVisibilityChecks() |
| FailSecond | LocalFunctionStatement | L11–12 | System.Threading.Tasks.Task FailSecond(Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunRetryVisibilityChecks` · L9–129

[tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:9–129](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L9-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunRetryVisibilityChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:150:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | Check | candidate | OverloadResolutionFailure |
| 15 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | FailSecond | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | True | candidate | OverloadResolutionFailure |
| 17 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 18 | True | candidate | OverloadResolutionFailure |
| 19 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 19 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 19 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 19 | JsonSerializer.Deserialize<CManualInspectionController.SessionBundle> | candidate | OverloadResolutionFailure |
| 19 | File.ReadAllTextAsync | unresolved | None |
| 20 | JsonSerializer.Deserialize<ST_MANUAL_OPERATION> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION? System.Text.Json.JsonSerializer.Deserialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION>(string, System.Text.Json.JsonSerializerOptions?) |
| 20 | saved.Session.Audit.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT, bool>) |
| 21 | True | candidate | OverloadResolutionFailure |
| 21 | old.RemainingKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 21 | old.CompletedKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 22 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | True | candidate | OverloadResolutionFailure |
| 22 | f.SavedConsumption.All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.All<System.Collections.Generic.KeyValuePair<string, string>>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, bool>) |
| 24 | Check | candidate | OverloadResolutionFailure |
| 26 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | FailSecond | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | request.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 28 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | True | candidate | OverloadResolutionFailure |
| 28 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 30 | Check | candidate | OverloadResolutionFailure |
| 32 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | f.Source.Points.Select(p=>p.Key=="P3"?p with{Masked=true}:p).ToArray | unresolved | None |
| 32 | f.Source.Points.Select | unresolved | None |
| 33 | Do | candidate | OverloadResolutionFailure |
| 33 | FailSecond | candidate | OverloadResolutionFailure |
| 34 | Throws | candidate | OverloadResolutionFailure |
| 34 | c.ExecuteAsync | unresolved | None |
| 34 | new | unresolved | None |
| 35 | Throws | candidate | OverloadResolutionFailure |
| 35 | Do | candidate | OverloadResolutionFailure |
| 35 | True | candidate | OverloadResolutionFailure |
| 36 | Do | candidate | OverloadResolutionFailure |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | f.Executed.Last | unresolved | None |
| 38 | Check | candidate | OverloadResolutionFailure |
| 41 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | FailSecond | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | True | candidate | OverloadResolutionFailure |
| 41 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 43 | Check | candidate | OverloadResolutionFailure |
| 45 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | FailSecond | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | True | candidate | OverloadResolutionFailure |
| 47 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | True | candidate | OverloadResolutionFailure |
| 49 | Check | candidate | OverloadResolutionFailure |
| 51 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | new List<(string Key,string? Active,string? Last,string[] Batch,bool Measuring)> | resolved | System.Collections.Generic.List<(string Key, string? Active, string? Last, string[] Batch, bool Measuring)>.List() |
| 52 | observed.Add | resolved | void System.Collections.Generic.List<(string Key, string? Active, string? Last, string[] Batch, bool Measuring)>.Add((string Key, string? Active, string? Last, string[] Batch, bool Measuring)) |
| 52 | c.Snapshot.ActiveMeasurementPointKeys.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 53 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | observed.All | resolved | bool System.Collections.Generic.IEnumerable<(string Key, string? Active, string? Last, string[] Batch, bool Measuring)>.All<(string Key, string? Active, string? Last, string[] Batch, bool Measuring)>(System.Func<(string Key, string? Active, string? Last, string[] Batch, bool Measuring), bool>) |
| 54 | o.Batch.SequenceEqual | resolved | bool System.ReadOnlySpan<string>.SequenceEqual<string>(System.ReadOnlySpan<string>) |
| 55 | True | candidate | OverloadResolutionFailure |
| 57 | Check | candidate | OverloadResolutionFailure |
| 59 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | f.Entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 59 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | c.RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1375 |
| 61 | f.CancelObserved.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 61 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 61 | True | candidate | OverloadResolutionFailure |
| 62 | f.Release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 62 | True | candidate | OverloadResolutionFailure |
| 63 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | True | candidate | OverloadResolutionFailure |
| 65 | Check | candidate | OverloadResolutionFailure |
| 67 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 70 | Check | candidate | OverloadResolutionFailure |
| 72 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 72 | c.Snapshot.ActiveMeasurementPointKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 73 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 73 | batches.LastOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.LastOrDefault<string>() |
| 73 | batches.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 74 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | True | candidate | OverloadResolutionFailure |
| 75 | batches.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 77 | Check | candidate | OverloadResolutionFailure |
| 79 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | True | candidate | OverloadResolutionFailure |
| 81 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | True | candidate | OverloadResolutionFailure |
| 81 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 83 | Check | candidate | OverloadResolutionFailure |
| 85 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | old! | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 87 | True | candidate | OverloadResolutionFailure |
| 88 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 89 | active.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 90 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | active.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 90 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 91 | True | candidate | OverloadResolutionFailure |
| 91 | old | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 91 | True | candidate | OverloadResolutionFailure |
| 92 | c.RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1375 |
| 92 | f.CancelObserved.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 92 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 92 | f.Release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 92 | True | candidate | OverloadResolutionFailure |
| 94 | Check | candidate | OverloadResolutionFailure |
| 96 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | callback | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 96 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | True | candidate | OverloadResolutionFailure |
| 99 | Check | candidate | OverloadResolutionFailure |
| 101 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | c.Snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 103 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | True | candidate | OverloadResolutionFailure |
| 105 | Check | candidate | OverloadResolutionFailure |
| 107 | new CManualInspectionReplayBackend | resolved | Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.CManualInspectionReplayBackend(string, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION?) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:25 |
| 107 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 107 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 107 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 108 | replay.LoadAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:37 |
| 108 | source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(2).Select(g=>g.First().Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 108 | source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(2).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>.Select<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, string>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, string>) |
| 108 | source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>.Take<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>(int) |
| 108 | source.Points.Where(p=>!p.Masked).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 108 | source.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 108 | g.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 109 | True | candidate | OverloadResolutionFailure |
| 109 | replay.Configure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Configure(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:30 |
| 109 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 110 | new List<string[]> | resolved | System.Collections.Generic.List<string[]>.List() |
| 110 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 111 | replay.ExecuteFlyingAsync | candidate | OverloadResolutionFailure |
| 112 | True | candidate | OverloadResolutionFailure |
| 112 | active.Last().SequenceEqual | resolved | bool System.ReadOnlySpan<string>.SequenceEqual<string>(System.ReadOnlySpan<string>) |
| 112 | active.Last | resolved | string[] System.Collections.Generic.IEnumerable<string[]>.Last<string[]>() |
| 112 | measured.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 112 | active.Add | resolved | void System.Collections.Generic.List<string[]>.Add(string[]) |
| 112 | current.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 113 | True | candidate | OverloadResolutionFailure |
| 113 | measured.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 113 | active[0].SequenceEqual | resolved | bool System.ReadOnlySpan<string>.SequenceEqual<string>(System.ReadOnlySpan<string>) |
| 113 | active[1].SequenceEqual | resolved | bool System.ReadOnlySpan<string>.SequenceEqual<string>(System.ReadOnlySpan<string>) |
| 115 | Check | candidate | OverloadResolutionFailure |
| 119 | new CManualInspectionReplayBackend | resolved | Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.CManualInspectionReplayBackend(string, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION?) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:25 |
| 119 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 119 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 119 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 120 | replay.LoadAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:37 |
| 120 | source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(3).Select(g=>g.First().Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 120 | source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(3).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>.Select<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, string>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, string>) |
| 120 | source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>.Take<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>(int) |
| 120 | source.Points.Where(p=>!p.Masked).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 120 | source.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 120 | g.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 121 | True | candidate | OverloadResolutionFailure |
| 121 | replay.Configure | resolved | void Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Configure(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:30 |
| 121 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 122 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 122 | new List<string[]> | resolved | System.Collections.Generic.List<string[]>.List() |
| 122 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 123 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | replay.ExecuteFlyingAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:111 |
| 123 | measured.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 124 | active.Add | resolved | void System.Collections.Generic.List<string[]>.Add(string[]) |
| 124 | current.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 124 | cancellation.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 125 | True | candidate | OverloadResolutionFailure |
| 125 | active.All | resolved | bool System.Collections.Generic.IEnumerable<string[]>.All<string[]>(System.Func<string[], bool>) |
| 126 | True | candidate | OverloadResolutionFailure |
| 126 | active.Where(batch=>batch.Length>0).SelectMany(batch=>batch).All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 126 | active.Where(batch=>batch.Length>0).SelectMany | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string[]>.SelectMany<string[], string>(System.Func<string[], System.Collections.Generic.IEnumerable<string>>) |
| 126 | active.Where | resolved | System.Collections.Generic.IEnumerable<string[]> System.Collections.Generic.IEnumerable<string[]>.Where<string[]>(System.Func<string[], bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | await | 비동기 완료를 기다립니다: await Check("retry_failed_queue_does_not_force_old_remaining_when_new_point_is_explicitly_measured",async()=> { var(f,c)=await Loaded();await FailSecond(f,c);var original=c.Snapshot.Points[1].OriginalXUm;var completed=c.Snapshot.P |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_failed_queue_does_not_force_old_remaining_when_new_point_is_explicitly_measured",async()=> { var(f,c)=await Loaded();await FailSecond(f,c);var original=c.Snapshot.Points[1].OriginalXUm;var completed=c.Snapsh… |
| 15 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 15 | await | 비동기 완료를 기다립니다: await Loaded() |
| 15 | await | 비동기 완료를 기다립니다: await FailSecond(f,c) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailSecond(f,c) |
| 15 | local-declaration | 지역 변수를 선언합니다: var original=c.Snapshot.Points[1].OriginalXUm; |
| 15 | local-declaration | 지역 변수를 선언합니다: var completed=c.Snapshot.Points[0].WorkingXUm; |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: original=c.Snapshot.Points[1].OriginalXUm |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: completed=c.Snapshot.Points[0].WorkingXUm |
| 16 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1","P2","P3"])&&!c.Snapshot.HasIncomplete&&f.Saves==0&&c.Snapshot.Points[0].WorkingXUm==completed) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P2","P3"]) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[1].WorkingJudge=="UNMEASURED"&&c.Snapshot.Points[1].WorkingXUm is null&&c.Snapshot.Points[1].OriginalXUm==original) |
| 19 | await | 비동기 완료를 기다립니다: await File.ReadAllTextAsync(path) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<CManualInspectionController.SessionBundle>(await File.ReadAllTextAsync(path)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllTextAsync(path) |
| 19 | local-declaration | 지역 변수를 선언합니다: var path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(); |
| 19 | local-declaration | 지역 변수를 선언합니다: var saved=JsonSerializer.Deserialize<CManualInspectionController.SessionBundle>(await File.ReadAllTextAsync(path))!; |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: saved=JsonSerializer.Deserialize<CManualInspectionController.SessionBundle>(await File.ReadAllTextAsync(path))! |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<ST_MANUAL_OPERATION>(saved.Session.Audit.Single(a=>a.Kind=="OP_SUPERSEDED").Message) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Session.Audit.Single(a=>a.Kind=="OP_SUPERSEDED") |
| 20 | local-declaration | 지역 변수를 선언합니다: var old=JsonSerializer.Deserialize<ST_MANUAL_OPERATION>(saved.Session.Audit.Single(a=>a.Kind=="OP_SUPERSEDED").Message)!; |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: old=JsonSerializer.Deserialize<ST_MANUAL_OPERATION>(saved.Session.Audit.Single(a=>a.Kind=="OP_SUPERSEDED").Message)! |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(old.RemainingKeys.SequenceEqual(["P2"])&&old.CompletedKeys.SequenceEqual(["P1"])) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.RemainingKeys.SequenceEqual(["P2"]) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.CompletedKeys.SequenceEqual(["P1"]) |
| 22 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.SavedConsumption.All(pair=>pair.Key!="P2")) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SavedConsumption.All(pair=>pair.Key!="P2") |
| 24 | await | 비동기 완료를 기다립니다: await Check("retry_remaining_is_still_optional_and_unchanged_until_new_operation_begins",async()=> { var(f,c)=await Loaded();await FailSecond(f,c);var request=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys= |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_remaining_is_still_optional_and_unchanged_until_new_operation_begins",async()=> { var(f,c)=await Loaded();await FailSecond(f,c);var request=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,K… |
| 26 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 26 | assignment | 값을 대상에 대입합니다: ExpectedVersion=c.Snapshot.Version |
| 26 | assignment | 값을 대상에 대입합니다: Keys=["P3"] |
| 26 | await | 비동기 완료를 기다립니다: await Loaded() |
| 26 | await | 비동기 완료를 기다립니다: await FailSecond(f,c) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailSecond(f,c) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=["P3"]} |
| 26 | local-declaration | 지역 변수를 선언합니다: var request=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=["P3"]}; |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: request=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=["P3"]} |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete&&c.Snapshot.RemainingCount==1&&f.Executed.Count==2&&request.Keys.SequenceEqual(["P3"])) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.SequenceEqual(["P3"]) |
| 28 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1","P2","P2"])&&!c.Snapshot.HasIncomplete&&f.Saves==0) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P2","P2"]) |
| 30 | await | 비동기 완료를 기다립니다: await Check("retry_stale_or_all_masked_new_request_does_not_erase_existing_queue",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P3"?p with{Masked=true}:p).ToArray()}; await Do(c,EN_ |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_stale_or_all_masked_new_request_does_not_erase_existing_queue",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P3"?p with{Masked=true}:p).ToArray()}; await Do(c… |
| 32 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 32 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P3"?p with{Masked=true}:p).ToArray()} |
| 32 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P3"?p with{Masked=true}:p).ToArray() |
| 32 | assignment | 값을 대상에 대입합니다: Masked=true |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P3"?p with{Masked=true}:p).ToArray() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P3"?p with{Masked=true}:p) |
| 32 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P3"?p with{Masked=true}:p |
| 33 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 33 | await | 비동기 완료를 기다립니다: await FailSecond(f,c) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailSecond(f,c) |
| 34 | assignment | 값을 대상에 대입합니다: ExpectedVersion=c.Snapshot.Version-1 |
| 34 | assignment | 값을 대상에 대입합니다: Keys=["P1"] |
| 34 | await | 비동기 완료를 기다립니다: await Throws(()=>c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,new(){ExpectedVersion=c.Snapshot.Version-1,Keys=["P1"]})) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,new(){ExpectedVersion=c.Snapshot.Version-1,Keys=["P1"]})) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.ExecuteAsync(EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,new(){ExpectedVersion=c.Snapshot.Version-1,Keys=["P1"]}) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){ExpectedVersion=c.Snapshot.Version-1,Keys=["P1"]} |
| 35 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"])) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"])) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete&&c.Snapshot.RemainingCount==1&&f.Executed.Count==2&&f.Saves==0) |
| 36 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Last()=="P2"&&!c.Snapshot.HasIncomplete) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.Last() |
| 38 | await | 비동기 완료를 기다립니다: await Check("retry_new_current_measure_or_move_can_leave_stopped_queue_without_applying_old_residual",async()=> { foreach(var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.Measure,EN_MANUAL_INSPECTION_UI_ACTION.Move}) {var(f,c)=a |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_new_current_measure_or_move_can_leave_stopped_queue_without_applying_old_residual",async()=> { foreach(var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.Measure,EN_MANUAL_INSPECTION_UI_ACTION.Move}) {var(f,… |
| 40 | foreach | 컬렉션 요소를 순회합니다: foreach (var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.Measure,EN_MANUAL_INSPECTION_UI_ACTION.Move}) |
| 41 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 41 | await | 비동기 완료를 기다립니다: await Loaded() |
| 41 | await | 비동기 완료를 기다립니다: await FailSecond(f,c) |
| 41 | await | 비동기 완료를 기다립니다: await Do(c,action,["P3"]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailSecond(f,c) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,action,["P3"]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1","P2","P3"])&&!c.Snapshot.HasIncomplete&&c.Snapshot.Points[1].WorkingJudge=="UNMEASURED"&&f.Saves==0) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P2","P3"]) |
| 43 | await | 비동기 완료를 기다립니다: await Check("retry_new_ng_response_stays_ng_and_selected_correction_is_rejected",async()=> { var(f,c)=await Loaded();await FailSecond(f,c);f.NewJudge="NG";await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]); True(c.Snaps |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_new_ng_response_stays_ng_and_selected_correction_is_rejected",async()=> { var(f,c)=await Loaded();await FailSecond(f,c);f.NewJudge="NG";await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]); True(c.S… |
| 45 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 45 | assignment | 값을 대상에 대입합니다: f.NewJudge="NG" |
| 45 | await | 비동기 완료를 기다립니다: await Loaded() |
| 45 | await | 비동기 완료를 기다립니다: await FailSecond(f,c) |
| 45 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailSecond(f,c) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[2].WorkingJudge=="NG"&&!c.Snapshot.HasIncomplete) |
| 47 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P3"]) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P3"]) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points[2].WorkingJudge=="NG"&&c.Snapshot.Points[2].BaseXUm==0) |
| 49 | await | 비동기 완료를 기다립니다: await Check("active_p2p_target_is_published_before_response_and_is_separate_from_last_measured",async()=> { var(f,c)=await Loaded();var observed=new List<(string Key,string? Active,string? Last,string[] Batch,bool Measuring)>(); f |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("active_p2p_target_is_published_before_response_and_is_separate_from_last_measured",async()=> { var(f,c)=await Loaded();var observed=new List<(string Key,string? Active,string? Last,string[] Batch,bool Measuring)>(… |
| 51 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 51 | await | 비동기 완료를 기다립니다: await Loaded() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<(string Key,string? Active,string? Last,string[] Batch,bool Measuring)>() |
| 51 | local-declaration | 지역 변수를 선언합니다: var observed=new List<(string Key,string? Active,string? Last,string[] Batch,bool Measuring)>(); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: observed=new List<(string Key,string? Active,string? Last,string[] Batch,bool Measuring)>() |
| 52 | assignment | 값을 대상에 대입합니다: f.PointHook=key=>observed.Add((key,c.Snapshot.ActiveMeasurementPointKey,c.Snapshot.LastMeasuredPointKey,c.Snapshot.ActiveMeasurementPointKeys.ToArray(),c.Snapshot.IsMeasurementInProgress)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observed.Add((key,c.Snapshot.ActiveMeasurementPointKey,c.Snapshot.LastMeasuredPointKey,c.Snapshot.ActiveMeasurementPointKeys.ToArray(),c.Snapshot.IsMeasurementInProgress)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.ActiveMeasurementPointKeys.ToArray() |
| 53 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(observed.Count==2&&observed.All(o=>o.Measuring&&o.Active==o.Key&&o.Batch.SequenceEqual([o.Key]))&&observed[0].Last is null&&observed[1].Last=="P1") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observed.All(o=>o.Measuring&&o.Active==o.Key&&o.Batch.SequenceEqual([o.Key])) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: o.Batch.SequenceEqual([o.Key]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKey is null&&c.Snapshot.ActiveMeasurementPointKeys.Count==0) |
| 57 | await | 비동기 완료를 기다립니다: await Check("active_target_stays_inflight_until_stop_cleanup_and_clears_after_stop_or_error",async()=> { var(f,c)=await Loaded();f.Hold=true;var run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]);await f.Entered.Task.Wait |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("active_target_stays_inflight_until_stop_cleanup_and_clears_after_stop_or_error",async()=> { var(f,c)=await Loaded();f.Hold=true;var run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]);await f.Entered.Task.… |
| 59 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 59 | assignment | 값을 대상에 대입합니다: f.Hold=true |
| 59 | await | 비동기 완료를 기다립니다: await Loaded() |
| 59 | await | 비동기 완료를 기다립니다: await f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Entered.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 59 | local-declaration | 지역 변수를 선언합니다: var run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 60 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"])) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKey=="P1") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"])) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 61 | await | 비동기 완료를 기다립니다: await f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.RequestStop() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy&&c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKey=="P1") |
| 62 | await | 비동기 완료를 기다립니다: await run |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Release.TrySetResult() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&!c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKey is null&&c.Snapshot.ActiveMeasurementPointKeys.Count==0) |
| 63 | assignment | 값을 대상에 대입합니다: f.Hold=false |
| 63 | assignment | 값을 대상에 대입합니다: f.FailKey="P3" |
| 63 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"])) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"])) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKeys.Count==0&&f.Saves==0) |
| 65 | await | 비동기 완료를 기다립니다: await Check("active_target_is_never_reported_for_move_only_or_offset_file_write",async()=> { var(f,c)=await Loaded();var bad=false;c.Changed+=(_,_)=>bad&#124;=c.Snapshot.IsMeasurementInProgress&#124;&#124;c.Snapshot.ActiveMeasurementPointKey is  |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("active_target_is_never_reported_for_move_only_or_offset_file_write",async()=> { var(f,c)=await Loaded();var bad=false;c.Changed+=(_,_)=>bad&#124;=c.Snapshot.IsMeasurementInProgress&#124;&#124;c.Snapshot.ActiveMeasurementPointKey… |
| 67 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 67 | assignment | 값을 대상에 대입합니다: bad&#124;=c.Snapshot.IsMeasurementInProgress&#124;&#124;c.Snapshot.ActiveMeasurementPointKey is not null&#124;&#124;c.Snapshot.ActiveMeasurementPointKeys.Count>0 |
| 67 | await | 비동기 완료를 기다립니다: await Loaded() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 67 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed+=(_,_)=>bad&#124;=c.Snapshot.IsMeasurementInProgress&#124;&#124;c.Snapshot.ActiveMeasurementPointKey is not null&#124;&#124;c.Snapshot.ActiveMeasurementPointKeys.Count>0 |
| 67 | local-declaration | 지역 변수를 선언합니다: var bad=false; |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: bad=false |
| 68 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 68 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!bad&&f.Saves==1&&f.Executed.SequenceEqual(["P1"])) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 70 | await | 비동기 완료를 기다립니다: await Check("active_flying_batch_contains_only_current_typed_line_and_never_guesses_a_single_point",async()=> { var(f,c)=await Loaded();var batches=new List<string>();var bad=false;f.PointHook=key=>bad&#124;=!c.Snapshot.IsMeasurementIn |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("active_flying_batch_contains_only_current_typed_line_and_never_guesses_a_single_point",async()=> { var(f,c)=await Loaded();var batches=new List<string>();var bad=false;f.PointHook=key=>bad&#124;=!c.Snapshot.IsMeasureme… |
| 72 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 72 | assignment | 값을 대상에 대입합니다: f.PointHook=key=>bad&#124;=!c.Snapshot.IsMeasurementInProgress&#124;&#124;c.Snapshot.ActiveMeasurementPointKey is not null&#124;&#124;!c.Snapshot.ActiveMeasurementPointKeys.Contains(key) |
| 72 | assignment | 값을 대상에 대입합니다: bad&#124;=!c.Snapshot.IsMeasurementInProgress&#124;&#124;c.Snapshot.ActiveMeasurementPointKey is not null&#124;&#124;!c.Snapshot.ActiveMeasurementPointKeys.Contains(key) |
| 72 | await | 비동기 완료를 기다립니다: await Loaded() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.ActiveMeasurementPointKeys.Contains(key) |
| 72 | local-declaration | 지역 변수를 선언합니다: var batches=new List<string>(); |
| 72 | local-declaration | 지역 변수를 선언합니다: var bad=false; |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: batches=new List<string>() |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: bad=false |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",",c.Snapshot.ActiveMeasurementPointKeys) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batches.LastOrDefault() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batches.Add(current) |
| 73 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed+=(_,_)=>{if(c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKeys.Count>0){var current=string.Join(",",c.Snapshot.ActiveMeasurementPointKeys);if(batches.LastOrDefault()!=current)batches.Add(current);} |
| 73 | if | 조건에 따라 분기합니다: if (c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKeys.Count>0) |
| 73 | if | 조건에 따라 분기합니다: if (batches.LastOrDefault()!=current) |
| 73 | local-declaration | 지역 변수를 선언합니다: var current=string.Join(",",c.Snapshot.ActiveMeasurementPointKeys); |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: current=string.Join(",",c.Snapshot.ActiveMeasurementPointKeys) |
| 74 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 74 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{MeasurementMode="FLYING"}) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{MeasurementMode="FLYING"}) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!bad&&batches.SequenceEqual(["P1,P2","P3"])&&!c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKeys.Count==0&&f.Saves==0) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batches.SequenceEqual(["P1,P2","P3"]) |
| 77 | await | 비동기 완료를 기다립니다: await Check("active_flying_failure_clears_line_then_new_p2p_selection_is_not_blocked",async()=> { var(f,c)=await Loaded();f.FailKey="P3";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{Measur |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("active_flying_failure_clears_line_then_new_p2p_selection_is_not_blocked",async()=> { var(f,c)=await Loaded();f.FailKey="P3";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{Me… |
| 79 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 79 | assignment | 값을 대상에 대입합니다: f.FailKey="P3" |
| 79 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 79 | await | 비동기 완료를 기다립니다: await Loaded() |
| 79 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{MeasurementMode="FLYING"})) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{MeasurementMode="FLYING"})) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P3"],r=>r with{MeasurementMode="FLYING"}) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete&&!c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKeys.Count==0&&c.Snapshot.RemainingCount==1) |
| 81 | assignment | 값을 대상에 대입합니다: f.FailKey=null |
| 81 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete&&f.Executed.SequenceEqual(["P1","P2","P3","P1"])&&c.Snapshot.Points[2].WorkingJudge=="UNMEASURED") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P2","P3","P1"]) |
| 83 | await | 비동기 완료를 기다립니다: await Check("active_late_flying_callback_cannot_restart_or_clear_another_operations_marker",async()=> { var(f,c)=await Loaded();Action<IReadOnlyList<string>>? old=null;f.FlyingActiveHook=callback=>old=callback; await Do(c,EN_MANUA |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("active_late_flying_callback_cannot_restart_or_clear_another_operations_marker",async()=> { var(f,c)=await Loaded();Action<IReadOnlyList<string>>? old=null;f.FlyingActiveHook=callback=>old=callback; await Do(c,EN_M… |
| 85 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 85 | assignment | 값을 대상에 대입합니다: f.FlyingActiveHook=callback=>old=callback |
| 85 | assignment | 값을 대상에 대입합니다: old=callback |
| 85 | await | 비동기 완료를 기다립니다: await Loaded() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 85 | local-declaration | 지역 변수를 선언합니다: Action<IReadOnlyList<string>>? old=null; |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: old=null |
| 86 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 86 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"],r=>r with{MeasurementMode="FLYING"}) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"],r=>r with{MeasurementMode="FLYING"}) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old!(["P1"]) |
| 87 | assignment | 값을 대상에 대입합니다: f.Hold=true |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKeys.Count==0) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 88 | local-declaration | 지역 변수를 선언합니다: var active=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: active=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.TrySetResult() |
| 89 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed+=(_,_)=>{if(c.Snapshot.ActiveMeasurementPointKey=="P3")active.TrySetResult();} |
| 89 | if | 조건에 따라 분기합니다: if (c.Snapshot.ActiveMeasurementPointKey=="P3") |
| 90 | await | 비동기 완료를 기다립니다: await active.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 90 | local-declaration | 지역 변수를 선언합니다: var run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: run=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.ActiveMeasurementPointKey=="P3") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old([]) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.ActiveMeasurementPointKey=="P3"&&c.Snapshot.IsMeasurementInProgress) |
| 92 | await | 비동기 완료를 기다립니다: await f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 92 | await | 비동기 완료를 기다립니다: await run |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.RequestStop() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Release.TrySetResult() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKeys.Count==0) |
| 94 | await | 비동기 완료를 기다립니다: await Check("active_invalid_flying_target_is_rejected_before_backend_measurement",async()=> { var(f,c)=await Loaded();f.FlyingActiveHook=callback=>callback(["OUTSIDE-OPERATION"]);await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTIO |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("active_invalid_flying_target_is_rejected_before_backend_measurement",async()=> { var(f,c)=await Loaded();f.FlyingActiveHook=callback=>callback(["OUTSIDE-OPERATION"]);await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_A… |
| 96 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 96 | assignment | 값을 대상에 대입합니다: f.FlyingActiveHook=callback=>callback(["OUTSIDE-OPERATION"]) |
| 96 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 96 | await | 비동기 완료를 기다립니다: await Loaded() |
| 96 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"],r=>r with{MeasurementMode="FLYING"})) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: callback(["OUTSIDE-OPERATION"]) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"],r=>r with{MeasurementMode="FLYING"})) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"],r=>r with{MeasurementMode="FLYING"}) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==0&&f.Saves==0&&!c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKeys.Count==0) |
| 99 | await | 비동기 완료를 기다립니다: await Check("active_replay_backend_flying_remains_compatible_without_device_calls",async()=> { var(f,c)=await Loaded();f.Simulation=true;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"}); var |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("active_replay_backend_flying_remains_compatible_without_device_calls",async()=> { var(f,c)=await Loaded();f.Simulation=true;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"});… |
| 101 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 101 | assignment | 값을 대상에 대입합니다: f.Simulation=true |
| 101 | assignment | 값을 대상에 대입합니다: Scenario="good" |
| 101 | await | 비동기 완료를 기다립니다: await Loaded() |
| 101 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"}) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.NewSimulation,null,r=>r with{Scenario="good"}) |
| 102 | assignment | 값을 대상에 대입합니다: seen&#124;=c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKey is null&&c.Snapshot.ActiveMeasurementPointKeys.Count>0 |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.First(p=>!p.IsMasked) |
| 102 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed+=(_,_)=>seen&#124;=c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKey is null&&c.Snapshot.ActiveMeasurementPointKeys.Count>0 |
| 102 | local-declaration | 지역 변수를 선언합니다: var key=c.Snapshot.Points.First(p=>!p.IsMasked).Key; |
| 102 | local-declaration | 지역 변수를 선언합니다: var seen=false; |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: key=c.Snapshot.Points.First(p=>!p.IsMasked).Key |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: seen=false |
| 103 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 103 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[key],r=>r with{MeasurementMode="FLYING"}) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[key],r=>r with{MeasurementMode="FLYING"}) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(seen&&!c.Snapshot.IsMeasurementInProgress&&c.Snapshot.ActiveMeasurementPointKeys.Count==0&&f.Executed.Count==0&&f.Saves==0) |
| 105 | await | 비동기 완료를 기다립니다: await Check("actual_replay_flying_across_rows_publishes_only_the_current_synthetic_point",async()=> { var replay=new CManualInspectionReplayBackend("good",Path.Combine(Root,Guid.NewGuid().ToString("N"))); var source=await replay.L |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("actual_replay_flying_across_rows_publishes_only_the_current_synthetic_point",async()=> { var replay=new CManualInspectionReplayBackend("good",Path.Combine(Root,Guid.NewGuid().ToString("N"))); var source=await repl… |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReplayBackend("good",Path.Combine(Root,Guid.NewGuid().ToString("N"))) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Root,Guid.NewGuid().ToString("N")) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 107 | local-declaration | 지역 변수를 선언합니다: var replay=new CManualInspectionReplayBackend("good",Path.Combine(Root,Guid.NewGuid().ToString("N"))); |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: replay=new CManualInspectionReplayBackend("good",Path.Combine(Root,Guid.NewGuid().ToString("N"))) |
| 108 | await | 비동기 완료를 기다립니다: await replay.LoadAsync(null,default) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replay.LoadAsync(null,default) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(2).Select(g=>g.First().Key).ToArray() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(2).Select(g=>g.First().Key) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(2) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.First() |
| 108 | local-declaration | 지역 변수를 선언합니다: var source=await replay.LoadAsync(null,default); |
| 108 | local-declaration | 지역 변수를 선언합니다: var keys=source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(2).Select(g=>g.First().Key).ToArray(); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: source=await replay.LoadAsync(null,default) |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: keys=source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(2).Select(g=>g.First().Key).ToArray() |
| 109 | assignment | 값을 대상에 대입합니다: Keys=keys |
| 109 | assignment | 값을 대상에 대입합니다: Speed=16 |
| 109 | assignment | 값을 대상에 대입합니다: Fault="NONE" |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(keys.Length==2) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replay.Configure(new(){Keys=keys,Speed=16,Fault="NONE"}) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){Keys=keys,Speed=16,Fault="NONE"} |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string[]>() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 110 | local-declaration | 지역 변수를 선언합니다: var active=new List<string[]>(); |
| 110 | local-declaration | 지역 변수를 선언합니다: var measured=new List<string>(); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: active=new List<string[]>() |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: measured=new List<string>() |
| 111 | await | 비동기 완료를 기다립니다: await replay.ExecuteFlyingAsync(source,keys,value=> {True(active.Last().SequenceEqual([value.Key]));measured.Add(value.Key);},_=>{},current=>active.Add(current.ToArray()),default) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replay.ExecuteFlyingAsync(source,keys,value=> {True(active.Last().SequenceEqual([value.Key]));measured.Add(value.Key);},_=>{},current=>active.Add(current.ToArray()),default) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(active.Last().SequenceEqual([value.Key])) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Last().SequenceEqual([value.Key]) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Last() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.Add(value.Key) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Add(current.ToArray()) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.ToArray() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(measured.SequenceEqual(keys)&&active.Count==3&&active[0].SequenceEqual([keys[0]])&&active[1].SequenceEqual([keys[1]])&&active[2].Length==0) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.SequenceEqual(keys) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active[0].SequenceEqual([keys[0]]) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active[1].SequenceEqual([keys[1]]) |
| 115 | await | 비동기 완료를 기다립니다: await Check("actual_replay_flying_failure_and_cancellation_always_clear_the_current_target",async()=> { foreach(var cancel in new[]{false,true}) { var replay=new CManualInspectionReplayBackend("good",Path.Combine(Root,Guid.NewGuid |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("actual_replay_flying_failure_and_cancellation_always_clear_the_current_target",async()=> { foreach(var cancel in new[]{false,true}) { var replay=new CManualInspectionReplayBackend("good",Path.Combine(Root,Guid.New… |
| 117 | foreach | 컬렉션 요소를 순회합니다: foreach (var cancel in new[]{false,true}) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReplayBackend("good",Path.Combine(Root,Guid.NewGuid().ToString("N"))) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Root,Guid.NewGuid().ToString("N")) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 119 | local-declaration | 지역 변수를 선언합니다: var replay=new CManualInspectionReplayBackend("good",Path.Combine(Root,Guid.NewGuid().ToString("N"))); |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: replay=new CManualInspectionReplayBackend("good",Path.Combine(Root,Guid.NewGuid().ToString("N"))) |
| 120 | await | 비동기 완료를 기다립니다: await replay.LoadAsync(null,default) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replay.LoadAsync(null,default) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(3).Select(g=>g.First().Key).ToArray() |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(3).Select(g=>g.First().Key) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(3) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.First() |
| 120 | local-declaration | 지역 변수를 선언합니다: var source=await replay.LoadAsync(null,default); |
| 120 | local-declaration | 지역 변수를 선언합니다: var keys=source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(3).Select(g=>g.First().Key).ToArray(); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: source=await replay.LoadAsync(null,default) |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: keys=source.Points.Where(p=>!p.Masked).GroupBy(p=>p.Row).Take(3).Select(g=>g.First().Key).ToArray() |
| 121 | assignment | 값을 대상에 대입합니다: Keys=keys |
| 121 | assignment | 값을 대상에 대입합니다: Speed=16 |
| 121 | assignment | 값을 대상에 대입합니다: Fault=cancel?"NONE":"VISION_TIMEOUT" |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(keys.Length==3) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replay.Configure(new(){Keys=keys,Speed=16,Fault=cancel?"NONE":"VISION_TIMEOUT"}) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){Keys=keys,Speed=16,Fault=cancel?"NONE":"VISION_TIMEOUT"} |
| 121 | conditional-expression | 조건에 따라 결과식을 선택합니다: cancel?"NONE":"VISION_TIMEOUT" |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string[]>() |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 122 | local-declaration | 지역 변수를 선언합니다: var active=new List<string[]>(); |
| 122 | local-declaration | 지역 변수를 선언합니다: var measured=new List<string>(); |
| 122 | using-declaration | 정리할 자원을 선언합니다: using var cancellation=new CancellationTokenSource(); |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: cancellation=new CancellationTokenSource() |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: active=new List<string[]>() |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: measured=new List<string>() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.Add(value.Key) |
| 123 | await | 비동기 완료를 기다립니다: await Throws(()=>replay.ExecuteFlyingAsync(source,keys,value=>measured.Add(value.Key),_=>{},current=> {active.Add(current.ToArray());if(cancel&&current.Count>0)cancellation.Cancel();},cancellation.Token)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>replay.ExecuteFlyingAsync(source,keys,value=>measured.Add(value.Key),_=>{},current=> {active.Add(current.ToArray());if(cancel&&current.Count>0)cancellation.Cancel();},cancellation.Token)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: replay.ExecuteFlyingAsync(source,keys,value=>measured.Add(value.Key),_=>{},current=> {active.Add(current.ToArray());if(cancel&&current.Count>0)cancellation.Cancel();},cancellation.Token) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Add(current.ToArray()) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.ToArray() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Cancel() |
| 124 | if | 조건에 따라 분기합니다: if (cancel&&current.Count>0) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(active.Count>=2&&active[^1].Length==0&&active.All(batch=>batch.Length<=1)&&measured.Count==(cancel?0:1)) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.All(batch=>batch.Length<=1) |
| 125 | conditional-expression | 조건에 따라 결과식을 선택합니다: cancel?0:1 |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(active.Where(batch=>batch.Length>0).SelectMany(batch=>batch).All(key=>key!=keys[2])) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Where(batch=>batch.Length>0).SelectMany(batch=>batch).All(key=>key!=keys[2]) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Where(batch=>batch.Length>0).SelectMany(batch=>batch) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Where(batch=>batch.Length>0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunRetryVisibilityChecks"]
 N0["L40 foreach"]
 M -->|포함| N0
 N1["L73 if"]
 M -->|포함| N1
 N2["L73 if"]
 M -->|포함| N2
 N3["L89 if"]
 M -->|포함| N3
 N4["L117 foreach"]
 M -->|포함| N4
 N5["L124 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `FailSecond` · L11–12

[tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:11–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L11-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task FailSecond(Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController) |
| 접근/수식자 | Private / static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:150:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.FakeBackend | None | False /  |
| c | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 12 | assignment | 값을 대상에 대입합니다: f.FailKey=null |
| 12 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
