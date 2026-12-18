# tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 5153999f553cd85698f5cee46f60f9c35b63de351ea6981826fab240c0a9f5f8 |
| 파일 분류 | code |
| 원본 크기/행 | 11,245 bytes / 91 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/5b857b6d3100fd8dcbed.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 9–91 | Program |
| CellCsvMeasurementSeam | ClassDeclaration | 79–90 | CellCsvMeasurementSeam:IManualInspectionBackend |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunCellCsvWorkflowCsvChecks | MethodDeclaration | L13–77 | System.Threading.Tasks.Task Program.RunCellCsvWorkflowCsvChecks() |
| Send | LocalFunctionStatement | L15–17 | System.Threading.Tasks.Task Send(Drilling.UI.Menu.Menus.CManualInspectionController, Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| Matrix | LocalFunctionStatement | L18–19 | string Matrix(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| Row | LocalFunctionStatement | L20–20 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Row(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, double, double) |
| SavedRow | LocalFunctionStatement | L21–21 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW SavedRow(Program.Fixture, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| IsSimulation | PropertyDeclaration | L81–81 | bool Program.CellCsvMeasurementSeam.IsSimulation |
| StateDirectory | PropertyDeclaration | L81–81 | string Program.CellCsvMeasurementSeam.StateDirectory |
| LastSavedValues | PropertyDeclaration | L81–81 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Program.CellCsvMeasurementSeam.LastSavedValues |
| LoadAsync | MethodDeclaration | L82–82 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.CellCsvMeasurementSeam.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| EnsureCurrentAsync | MethodDeclaration | L83–83 | System.Threading.Tasks.Task Program.CellCsvMeasurementSeam.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ReadSavedOffsetSnapshotAsync | MethodDeclaration | L84–84 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.CellCsvMeasurementSeam.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| GuardOperation | MethodDeclaration | L85–85 | void Program.CellCsvMeasurementSeam.GuardOperation() |
| Stop | MethodDeclaration | L85–85 | void Program.CellCsvMeasurementSeam.Stop() |
| ExecutePointAsync | MethodDeclaration | L86–87 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.CellCsvMeasurementSeam.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L88–88 | System.Threading.Tasks.Task Program.CellCsvMeasurementSeam.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| SaveAsync | MethodDeclaration | L89–89 | System.Threading.Tasks.Task<string> Program.CellCsvMeasurementSeam.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunCellCsvWorkflowCsvChecks` · L13–77

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:13–77](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L13-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunCellCsvWorkflowCsvChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:214:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 25 | Check | candidate | OverloadResolutionFailure |
| 25 | kind.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 27 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | initial.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 28 | initial.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 29 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 29 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 29 | Path.GetDirectoryName | candidate | OverloadResolutionFailure |
| 29 | Directory.GetFiles | candidate | OverloadResolutionFailure |
| 30 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | new CellCsvMeasurementSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 30 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 31 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 36 | True | candidate | OverloadResolutionFailure |
| 37 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 39 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | SavedRow | candidate | OverloadResolutionFailure |
| 41 | SavedRow | candidate | OverloadResolutionFailure |
| 41 | Directory.GetFiles | candidate | OverloadResolutionFailure |
| 41 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 41 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 42 | traces.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 45 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:30 |
| 45 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:30 |
| 46 | True | candidate | OverloadResolutionFailure |
| 47 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 48 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 49 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 49 | SavedRow | candidate | OverloadResolutionFailure |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | Math.Abs | resolved | double System.Math.Abs(double) |
| 50 | Math.Abs | resolved | double System.Math.Abs(double) |
| 51 | True | candidate | OverloadResolutionFailure |
| 52 | True | candidate | OverloadResolutionFailure |
| 52 | Directory.GetFiles | candidate | OverloadResolutionFailure |
| 52 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 52 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 52 | SavedRow | candidate | OverloadResolutionFailure |
| 53 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | Directory.GetFiles | candidate | OverloadResolutionFailure |
| 55 | traces.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 58 | Check | candidate | OverloadResolutionFailure |
| 60 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 61 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | source.Points.Where(p=>!p.Masked&&p.CellNo==1).GroupBy(p=>p.ShotNo).Take(2).Select(g=>g.First()).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 61 | source.Points.Where(p=>!p.Masked&&p.CellNo==1).GroupBy(p=>p.ShotNo).Take(2).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>.Select<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 61 | source.Points.Where(p=>!p.Masked&&p.CellNo==1).GroupBy(p=>p.ShotNo).Take | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>.Take<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>(int) |
| 61 | source.Points.Where(p=>!p.Masked&&p.CellNo==1).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 61 | source.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 61 | g.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 62 | source.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 62 | True | candidate | OverloadResolutionFailure |
| 63 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 63 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 64 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 64 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 65 | cell1.Append | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Append<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 65 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | True | candidate | OverloadResolutionFailure |
| 67 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 67 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | SavedRow | candidate | OverloadResolutionFailure |
| 68 | SavedRow | candidate | OverloadResolutionFailure |
| 69 | True | candidate | OverloadResolutionFailure |
| 69 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 69 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 70 | True | candidate | OverloadResolutionFailure |
| 70 | SavedRow | candidate | OverloadResolutionFailure |
| 70 | SavedRow | candidate | OverloadResolutionFailure |
| 70 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 70 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 70 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 71 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 72 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 73 | True | candidate | OverloadResolutionFailure |
| 73 | SavedRow | candidate | OverloadResolutionFailure |
| 73 | SavedRow | candidate | OverloadResolutionFailure |
| 73 | c.Snapshot.CellBulkEligibleCounts.Values.All | resolved | bool System.Collections.Generic.IEnumerable<int>.All<int>(System.Func<int, bool>) |
| 74 | traces.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 76 | Environment.GetEnvironmentVariable | resolved | string? System.Environment.GetEnvironmentVariable(string) |
| 76 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 76 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 76 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 76 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 76 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 76 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.List<object>>(System.Collections.Generic.List<object>, System.Text.Json.JsonSerializerOptions?) |
| 76 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 22 | local-declaration | 지역 변수를 선언합니다: var traces=new List<object>(); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: traces=new List<object>() |
| 23 | foreach | 컬렉션 요소를 순회합니다: foreach (var kind in new[]{"MEASURED","APPLIED_OFFSET","OPERATOR"}) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: kind.ToLowerInvariant() |
| 25 | await | 비동기 완료를 기다립니다: await Check("csv_incremental_reference_"+kind.ToLowerInvariant()+"_adds_captured_residual_once_to_each_nonzero_target",async()=> { var f=new Fixture();var initial=await f.Backend.LoadAsync(null,default);var reference=initial.Point |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("csv_incremental_reference_"+kind.ToLowerInvariant()+"_adds_captured_residual_once_to_each_nonzero_target",async()=> { var f=new Fixture();var initial=await f.Backend.LoadAsync(null,default);var reference=initial.P… |
| 27 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>!p.Masked) |
| 27 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 27 | local-declaration | 지역 변수를 선언합니다: var initial=await f.Backend.LoadAsync(null,default); |
| 27 | local-declaration | 지역 변수를 선언합니다: var reference=initial.Points.First(p=>!p.Masked); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: initial=await f.Backend.LoadAsync(null,default) |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: reference=initial.Points.First(p=>!p.Masked) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>!p.Masked&&p.ShotNo!=reference.ShotNo) |
| 28 | local-declaration | 지역 변수를 선언합니다: var target=initial.Points.First(p=>!p.Masked&&p.ShotNo!=reference.ShotNo); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: target=initial.Points.First(p=>!p.Masked&&p.ShotNo!=reference.ShotNo) |
| 29 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5)]) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5)]) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,reference,10,-2) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,target,20,5) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(old.FilePath) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(directory,"*.csv") |
| 29 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5)]); |
| 29 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(old.FilePath); |
| 29 | local-declaration | 지역 변수를 선언합니다: var directory=Path.GetDirectoryName(old.FilePath)!; |
| 29 | local-declaration | 지역 변수를 선언합니다: var files=Directory.GetFiles(directory,"*.csv").Length; |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5)]) |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(old.FilePath) |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: directory=Path.GetDirectoryName(old.FilePath)! |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: files=Directory.GetFiles(directory,"*.csv").Length |
| 30 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CellCsvMeasurementSeam(writer) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(adapter) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 30 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 30 | local-declaration | 지역 변수를 선언합니다: var adapter=new CellCsvMeasurementSeam(writer); |
| 30 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(adapter); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: adapter=new CellCsvMeasurementSeam(writer) |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(adapter) |
| 31 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[reference.Key]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[reference.Key]) |
| 31 | if | 조건에 따라 분기합니다: if (kind=="MEASURED") |
| 32 | assignment | 값을 대상에 대입합니다: ForcedXUm=3 |
| 32 | assignment | 값을 대상에 대입합니다: ForcedYUm=1 |
| 32 | assignment | 값을 대상에 대입합니다: Reason="synthetic typed representative" |
| 32 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[reference.Key],r=>r with{ForcedXUm=3,ForcedYUm=1,Reason="synthetic typed representative"}) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[reference.Key],r=>r with{ForcedXUm=3,ForcedYUm=1,Reason="synthetic typed representative"}) |
| 32 | if | 조건에 따라 분기합니다: if (kind=="OPERATOR") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key==reference.Key) |
| 33 | local-declaration | 지역 변수를 선언합니다: var shown=c.Snapshot.Points.Single(p=>p.Key==reference.Key); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: shown=c.Snapshot.Points.Single(p=>p.Key==reference.Key) |
| 34 | if | 조건에 따라 분기합니다: if (kind=="APPLIED_OFFSET") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(shown.ReferenceFinalXUm is null&&shown.ReferenceFinalYUm is null&&shown.MeasurementXUm is null&&shown.OriginalXUm is null&&shown.CanCopyReferenceState) |
| 37 | assignment | 값을 대상에 대입합니다: ReferenceKey=reference.Key |
| 37 | assignment | 값을 대상에 대입합니다: Reason="B-only is not a measured deviation" |
| 37 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],r=>r with{ReferenceKey=reference.Key,Reason="B-only is not a measured deviation"}) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],r=>r with{ReferenceKey=reference.Key,Reason="B-only is not a measured deviation"}) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==0&&c.Snapshot.Points.Single(p=>p.Key==target.Key).MeasurementXUm is null) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key==target.Key) |
| 39 | await | 비동기 완료를 기다립니다: await Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 39 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 39 | local-declaration | 지역 변수를 선언합니다: var unchanged=await f.Offsets.LoadLatest("QA"); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: unchanged=await f.Offsets.LoadLatest("QA") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedRow(f,unchanged,target) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==0&&writer.DeviceCalls==0&&unchanged.FilePath==old.FilePath&&SavedRow(f,unchanged,target).ReviewOffsetX==.020 &&SavedRow(f,unchanged,reference).ReviewOffsetX==.010&&Directory.GetFiles(director… |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedRow(f,unchanged,reference) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(directory,"*.csv") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: traces.Add(new{sourceKind=kind,sourceBaseUm=new[]{10d,-2},sourceUnappliedDeltaUm=(double[]?)null,targetBeforeAndAfterUm=new[]{20d,5},saves=0,oldCsvBytesUnchanged=true,noDeviationInvented=true}) |
| 43 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(13,-1) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(23,6) |
| 45 | local-declaration | 지역 변수를 선언합니다: var sourceExpected=new CManualInspectionUiOffset(13,-1); |
| 45 | local-declaration | 지역 변수를 선언합니다: var expected=new CManualInspectionUiOffset(23,6); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: sourceExpected=new CManualInspectionUiOffset(13,-1) |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: expected=new CManualInspectionUiOffset(23,6) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(shown.ReferenceFinalXUm==3&&shown.ReferenceFinalYUm==1&&shown.ReferenceValueKind==kind) |
| 47 | assignment | 값을 대상에 대입합니다: ReferenceKey=reference.Key |
| 47 | assignment | 값을 대상에 대입합니다: Reason="stage original measurement deviation" |
| 47 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],r=>r with{ReferenceKey=reference.Key,Reason="stage original measurement deviation"}) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],r=>r with{ReferenceKey=reference.Key,Reason="stage original measurement deviation"}) |
| 48 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==0&&(await f.Offsets.LoadLatest("QA")).FilePath==old.FilePath&&c.Snapshot.Points.Single(p=>p.Key==target.Key).MeasurementXUm==3) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key==target.Key) |
| 49 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 49 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedRow(f,saved,target) |
| 49 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 49 | local-declaration | 지역 변수를 선언합니다: var row=SavedRow(f,saved,target); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: row=SavedRow(f,saved,target) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1&&writer.DeviceCalls==0&&row.IsDesignCoordinate&&Math.Abs(row.ReviewOffsetX*1000-expected.XUm)<1e-8&&Math.Abs(row.ReviewOffsetY*1000-expected.YUm)<1e-8) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(row.ReviewOffsetX*1000-expected.XUm) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(row.ReviewOffsetY*1000-expected.YUm) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.ReviewOffsetX*1000==20+3&&row.ReviewOffsetX*1000!=20+sourceExpected.XUm&&c.Snapshot.FinalOffsetPoints[target.Key]==expected&&c.Snapshot.LastSaveVerificationCode=="VERIFIED") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Directory.GetFiles(directory,"*.csv").Length==files+1&&System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes)&&SavedRow(f,saved,reference).ReviewOffsetX==.013) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(directory,"*.csv") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedRow(f,saved,reference) |
| 53 | assignment | 값을 대상에 대입합니다: ReferenceKey=reference.Key |
| 53 | assignment | 값을 대상에 대입합니다: Reason="repeat same measurement deviation" |
| 53 | await | 비동기 완료를 기다립니다: await Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],r=>r with{ReferenceKey=reference.Key,Reason="repeat same measurement deviation"})) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],r=>r with{ReferenceKey=reference.Key,Reason="repeat same measurement deviation"})) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],r=>r with{ReferenceKey=reference.Key,Reason="repeat same measurement deviation"}) |
| 54 | await | 비동기 완료를 기다립니다: await Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1&&Directory.GetFiles(directory,"*.csv").Length==files+1) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(directory,"*.csv") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: traces.Add(new{sourceKind=kind,sourceBaseUm=new[]{10d,-2},sourceUnappliedDeltaUm=new[]{3d,1},displayedReferenceResidualUm=new[]{3d,1},sourceSavedFUm=new[]{sourceExpected.XUm,sourceExpected.YUm},targetBeforeUm=new[]{20d,5… |
| 58 | await | 비동기 완료를 기다립니다: await Check("csv_current_cell_bulk_updates_its_whole_population_but_preserves_other_cell_base_raw_and_new_measurement_eligibility",async()=> { var f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PI |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("csv_current_cell_bulk_updates_its_whole_population_but_preserves_other_cell_base_raw_and_new_measurement_eligibility",async()=> { var f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1S… |
| 60 | assignment | 값을 대상에 대입합니다: ["MAX_CELL_NUMBER"]="2" |
| 60 | assignment | 값을 대상에 대입합니다: ["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15" |
| 60 | assignment | 값을 대상에 대입합니다: ["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1" |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"}) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"} |
| 60 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"}); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"}) |
| 61 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked&&p.CellNo==1).GroupBy(p=>p.ShotNo).Take(2).Select(g=>g.First()).ToArray() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked&&p.CellNo==1).GroupBy(p=>p.ShotNo).Take(2).Select(g=>g.First()) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked&&p.CellNo==1).GroupBy(p=>p.ShotNo).Take(2) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked&&p.CellNo==1).GroupBy(p=>p.ShotNo) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked&&p.CellNo==1) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.First() |
| 61 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 61 | local-declaration | 지역 변수를 선언합니다: var cell1=source.Points.Where(p=>!p.Masked&&p.CellNo==1).GroupBy(p=>p.ShotNo).Take(2).Select(g=>g.First()).ToArray(); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: cell1=source.Points.Where(p=>!p.Masked&&p.CellNo==1).GroupBy(p=>p.ShotNo).Take(2).Select(g=>g.First()).ToArray() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.First(p=>!p.Masked&&p.CellNo==2) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(cell1.Length==2) |
| 62 | local-declaration | 지역 변수를 선언합니다: var other=source.Points.First(p=>!p.Masked&&p.CellNo==2); |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: other=source.Points.First(p=>!p.Masked&&p.CellNo==2) |
| 63 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[Row(f,cell1[0],10,-2),Row(f,other,20,5)]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[Row(f,cell1[0],10,-2),Row(f,other,20,5)]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,cell1[0],10,-2) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,other,20,5) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 63 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[Row(f,cell1[0],10,-2),Row(f,other,20,5)]); |
| 63 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(old.FilePath); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[Row(f,cell1[0],10,-2),Row(f,other,20,5)]) |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(old.FilePath) |
| 64 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(writer) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 64 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 64 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(writer); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(writer) |
| 65 | assignment | 값을 대상에 대입합니다: ForcedXUm=2 |
| 65 | assignment | 값을 대상에 대입합니다: ForcedYUm=1 |
| 65 | assignment | 값을 대상에 대입합니다: Reason="synthetic current-cell input" |
| 65 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=2,ForcedYUm=1,Reason="synthetic current-cell input"}) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell1.Append(other) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=2,ForcedYUm=1,Reason="synthetic current-cell input"}) |
| 65 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in cell1.Append(other)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CellBulkEligibleCounts[1]==2&&c.Snapshot.CellBulkEligibleCounts[2]==1) |
| 67 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[other.Key]) |
| 67 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key==other.Key) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[other.Key]) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 67 | local-declaration | 지역 변수를 선언합니다: var oldOther=c.Snapshot.Points.Single(p=>p.Key==other.Key); |
| 67 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: oldOther=c.Snapshot.Points.Single(p=>p.Key==other.Key) |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1&&writer.DeviceCalls==0&&SavedRow(f,saved,other).ReviewOffsetX==.020&&SavedRow(f,saved,other).ReviewOffsetY==.005) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedRow(f,saved,other) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedRow(f,saved,other) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p=>p.Key==other.Key).BaseXUm==oldOther.BaseXUm&&c.Snapshot.Points.Single(p=>p.Key==other.Key).WorkingXUm==oldOther.WorkingXUm&&c.Snapshot.CellBulkEligibleCounts[2]==1) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key==other.Key) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key==other.Key) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(SavedRow(f,saved,cell1[0]).ReviewOffsetX==.012&&SavedRow(f,saved,cell1[1]).ReviewOffsetX==.002&&c.Snapshot.StatusText.Contains("Cell #1")&&c.Snapshot.LastSaveVerificationCode=="VERIFIED"&&System.IO.File.ReadAllBytes… |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedRow(f,saved,cell1[0]) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedRow(f,saved,cell1[1]) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("Cell #1") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 71 | assignment | 값을 대상에 대입합니다: CurrentCellNo=null |
| 71 | await | 비동기 완료를 기다립니다: await Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null})) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null})) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null}) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1&&c.Snapshot.CellBulkEligibleCounts[2]==1) |
| 72 | assignment | 값을 대상에 대입합니다: CurrentCellNo=2 |
| 72 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=2}) |
| 72 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=2}) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 72 | local-declaration | 지역 변수를 선언합니다: var final=await f.Offsets.LoadLatest("QA"); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: final=await f.Offsets.LoadLatest("QA") |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==2&&SavedRow(f,final,other).ReviewOffsetX==.022&&SavedRow(f,final,cell1[0]).ReviewOffsetX==.012&&c.Snapshot.CellBulkEligibleCounts.Values.All(n=>n==0)) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedRow(f,final,other) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedRow(f,final,cell1[0]) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CellBulkEligibleCounts.Values.All(n=>n==0) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: traces.Add(new{sourceKind="CURRENT_CELL_BULK",cell1Eligible=2,cell2Eligible=1,firstScope=1,unrelatedCell2SavedBeforeAndAfterUm=20,cell2EligibleAfterFirst=1,secondScope=2,saves=writer.SuccessfulSaves,unscopedRequestSaved=… |
| 76 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 76 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(output,JsonSerializer.Serialize(traces,new JsonSerializerOptions{WriteIndented=true})) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Environment.GetEnvironmentVariable("A3_CELL_CSV_TRACE") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(output) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(Path.GetFullPath(output))!) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(Path.GetFullPath(output)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(output) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(output,JsonSerializer.Serialize(traces,new JsonSerializerOptions{WriteIndented=true})) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(traces,new JsonSerializerOptions{WriteIndented=true}) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 76 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(output)) |
| 76 | local-declaration | 지역 변수를 선언합니다: var output=Environment.GetEnvironmentVariable("A3_CELL_CSV_TRACE"); |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: output=Environment.GetEnvironmentVariable("A3_CELL_CSV_TRACE") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunCellCsvWorkflowCsvChecks"]
 N0["L23 foreach"]
 M -->|포함| N0
 N1["L31 if"]
 N0 -->|포함| N1
 N2["L32 if"]
 N0 -->|포함| N2
 N3["L34 if"]
 N0 -->|포함| N3
 N4["L65 foreach"]
 M -->|포함| N4
 N5["L76 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Send` · L15–17

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:15–17](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L15-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Send(Drilling.UI.Menu.Menus.CManualInspectionController, Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:214:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| edit | System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 17 | c.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:426 |
| 17 | .Invoke | resolved · 동적 구현 선택 가능 | Drilling.UI.Views.CManualInspectionUiRequest System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>.Invoke(Drilling.UI.Views.CManualInspectionUiRequest) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | assignment | 값을 대상에 대입합니다: ExpectedVersion=c.Snapshot.Version |
| 17 | assignment | 값을 대상에 대입합니다: Keys=keys |
| 17 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys,CurrentCellNo=1} |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.ExecuteAsync(action,edit?.Invoke(r)??r) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(r) |
| 17 | local-declaration | 지역 변수를 선언합니다: var r=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys,CurrentCellNo=1}; |
| 17 | return | 호출자에게 값 또는 제어를 반환합니다: return c.ExecuteAsync(action,edit?.Invoke(r)??r); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: r=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys,CurrentCellNo=1} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Matrix` · L18–19

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:18–19](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L18-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Matrix(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:214:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| p | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | f.Review.CreateAllPlan(f.Recipe,p.BeamNo).Points.Single | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Single<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 19 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,p.BeamNo).Points.Single(x=>x.CellNo==p.CellNo&&x.ShotNo==p.ShotNo) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,p.BeamNo) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,target.PixelCountX) |
| 19 | local-declaration | 지역 변수를 선언합니다: var target=f.Review.CreateAllPlan(f.Recipe,p.BeamNo).Points.Single(x=>x.CellNo==p.CellNo&&x.ShotNo==p.ShotNo); |
| 19 | return | 호출자에게 값 또는 제어를 반환합니다: return CReviewShotNameFormatter.ToMatrixName(p.ShotNo,target.PixelCountX); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: target=f.Review.CreateAllPlan(f.Recipe,p.BeamNo).Points.Single(x=>x.CellNo==p.CellNo&&x.ShotNo==p.ShotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Row` · L20–20

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Row(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, double, double) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:214:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| p | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.CellNo,Matrix(f,p),x/1000,y/1000){IsDesignCoordinate=true} |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,p) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SavedRow` · L21–21

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW SavedRow(Program.Fixture, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:214:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| saved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |
| p | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | saved.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Single<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 21 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single(r=>r.CellId==p.CellNo&&r.ShotId==Matrix(f,p)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,p) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L81–81

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.CellCsvMeasurementSeam.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:9281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L81–81

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.CellCsvMeasurementSeam.StateDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:9281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSavedValues` · L81–81

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Program.CellCsvMeasurementSeam.LastSavedValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:9281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAsync` · L82–82

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.CellCsvMeasurementSeam.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:9281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 82 | inner.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.LoadAsync(path,token,keys) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L83–83

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.CellCsvMeasurementSeam.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:9281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 83 | inner.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.EnsureCurrentAsync(s,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSavedOffsetSnapshotAsync` · L84–84

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.CellCsvMeasurementSeam.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:9281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 84 | inner.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.ReadSavedOffsetSnapshotAsync(s,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardOperation` · L85–85

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.CellCsvMeasurementSeam.GuardOperation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:9281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 85 | inner.GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.GuardOperation() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L85–85

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.CellCsvMeasurementSeam.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:9281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L86–87

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:86–87](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L86-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.CellCsvMeasurementSeam.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:9281:ClassDeclaration |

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
| 87 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 87 | s.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 87 | new ST_MANUAL_MEASUREMENT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 87 | Task.FromResult | resolved | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> System.Threading.Tasks.Task.FromResult<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>(Drilling.UI.Menu.Menus.CManualInspectionMeasurement) |
| 87 | new CManualInspectionMeasurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 87 | assignment | 값을 대상에 대입합니다: RawData="Synthetic DESIGN micrometre response; no device" |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Single(p=>p.Key==key) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_MEASUREMENT("OK",3,1,"SYNTHETIC-CURRENT-RAW-"+key,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic DESIGN micrometre response; no device"} |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(new CManualInspectionMeasurement(key,m,p.XMm,p.YMm)) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionMeasurement(key,m,p.XMm,p.YMm) |
| 87 | local-declaration | 지역 변수를 선언합니다: var p=s.Points.Single(p=>p.Key==key); |
| 87 | local-declaration | 지역 변수를 선언합니다: var m=new ST_MANUAL_MEASUREMENT("OK",3,1,"SYNTHETIC-CURRENT-RAW-"+key,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic DESIGN micrometre response; no device"}; |
| 87 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.FromResult(new CManualInspectionMeasurement(key,m,p.XMm,p.YMm)); |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: p=s.Points.Single(p=>p.Key==key) |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: m=new ST_MANUAL_MEASUREMENT("OK",3,1,"SYNTHETIC-CURRENT-RAW-"+key,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic DESIGN micrometre response; no device"} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L88–88

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.CellCsvMeasurementSeam.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:9281:ClassDeclaration |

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
| 88 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException("No equipment or flying simulation in this test.") |
| 88 | throw | 예외를 발생/전달합니다: throw new NotSupportedException("No equipment or flying simulation in this test.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L89–89

[tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Program.CellCsvMeasurementSeam.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs:9281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| id | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumed | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | inner.SaveAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.SaveAsync(s,values,id,rows,token,consumed) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/CellCsvWorkflowCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
