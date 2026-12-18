# tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 6d6b32dc762009c52a92207671689945e1412eb127f3803e59d6002aad33d929 |
| 파일 분류 | code |
| 원본 크기/행 | 28,795 bytes / 246 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/93b0122f179dab031ab8.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 13–246 | Program |
| ReplacementCsvSeam | ClassDeclaration | 228–245 | ReplacementCsvSeam:IManualInspectionBackend |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunReplacementWorkflowCsvChecks | MethodDeclaration | L15–226 | System.Threading.Tasks.Task Program.RunReplacementWorkflowCsvChecks() |
| TwoCells | LocalFunctionStatement | L17–17 | Program.Fixture TwoCells() |
| CellPoints | LocalFunctionStatement | L18–18 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] CellPoints(Drilling.UI.Menu.Menus.CManualInspectionSource, int) |
| Matrix | LocalFunctionStatement | L19–19 | string Matrix(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| Row | LocalFunctionStatement | L20–20 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Row(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, double, double) |
| Stored | LocalFunctionStatement | L21–21 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Stored(Program.Fixture, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| Send | LocalFunctionStatement | L22–23 | System.Threading.Tasks.Task Send(Drilling.UI.Menu.Menus.CManualInspectionController, Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>?, int?, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| Ui | LocalFunctionStatement | L24–24 | Drilling.UI.Views.CManualInspectionUiPoint Ui(Drilling.UI.Menu.Menus.CManualInspectionController, string) |
| SameObservation | LocalFunctionStatement | L25–28 | void SameObservation(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint) |
| Monitor | LocalFunctionStatement | L29–42 | System.Threading.Tasks.Task Monitor(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, double?, double?) |
| GeneratedScript | LocalFunctionStatement | L43–76 | System.Threading.Tasks.Task<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> GeneratedScript(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string) |
| Number | LocalFunctionStatement | L67–67 | double Number(string) |
| Value | LocalFunctionStatement | L71–71 | string Value(double) |
| Responses | FieldDeclaration | L230–230 | System.Collections.Generic.Dictionary<string, (string Judge, double X, double Y)> Program.ReplacementCsvSeam.Responses |
| IsSimulation | PropertyDeclaration | L231–231 | bool Program.ReplacementCsvSeam.IsSimulation |
| StateDirectory | PropertyDeclaration | L231–231 | string Program.ReplacementCsvSeam.StateDirectory |
| LastSavedValues | PropertyDeclaration | L232–232 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Program.ReplacementCsvSeam.LastSavedValues |
| ConsumedMeasurements | PropertyDeclaration | L233–233 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Program.ReplacementCsvSeam.ConsumedMeasurements |
| ImportedInitializedOffsetKeys | PropertyDeclaration | L234–234 | System.Collections.Generic.IReadOnlySet<string> Program.ReplacementCsvSeam.ImportedInitializedOffsetKeys |
| ImportedOffsetDescription | PropertyDeclaration | L235–235 | string Program.ReplacementCsvSeam.ImportedOffsetDescription |
| LoadAsync | MethodDeclaration | L236–236 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.ReplacementCsvSeam.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| EnsureCurrentAsync | MethodDeclaration | L237–237 | System.Threading.Tasks.Task Program.ReplacementCsvSeam.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ReadSavedOffsetSnapshotAsync | MethodDeclaration | L238–238 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.ReplacementCsvSeam.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ImportOffsetBundleAsync | MethodDeclaration | L239–239 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Program.ReplacementCsvSeam.ImportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| GuardOperation | MethodDeclaration | L240–240 | void Program.ReplacementCsvSeam.GuardOperation() |
| Stop | MethodDeclaration | L240–240 | void Program.ReplacementCsvSeam.Stop() |
| ExecutePointAsync | MethodDeclaration | L241–242 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.ReplacementCsvSeam.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L243–243 | System.Threading.Tasks.Task Program.ReplacementCsvSeam.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| SaveAsync | MethodDeclaration | L244–244 | System.Threading.Tasks.Task<string> Program.ReplacementCsvSeam.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunReplacementWorkflowCsvChecks` · L15–226

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:15–226](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L15-L226)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunReplacementWorkflowCsvChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 77 | Check | candidate | OverloadResolutionFailure |
| 79 | TwoCells | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 80 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 81 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | new ReplacementCsvSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 82 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 83 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | True | candidate | OverloadResolutionFailure |
| 85 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 85 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | True | candidate | OverloadResolutionFailure |
| 86 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | SameObservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 88 | True | candidate | OverloadResolutionFailure |
| 88 | Stored | candidate | OverloadResolutionFailure |
| 88 | Stored | candidate | OverloadResolutionFailure |
| 88 | Stored | candidate | OverloadResolutionFailure |
| 89 | True | candidate | OverloadResolutionFailure |
| 89 | Stored | candidate | OverloadResolutionFailure |
| 89 | Stored | candidate | OverloadResolutionFailure |
| 89 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:30 |
| 90 | SameObservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | True | candidate | OverloadResolutionFailure |
| 90 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 90 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 91 | Monitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | True | candidate | OverloadResolutionFailure |
| 93 | Check | candidate | OverloadResolutionFailure |
| 95 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 96 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 96 | new ReplacementCsvSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 97 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | True | candidate | OverloadResolutionFailure |
| 98 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 100 | True | candidate | OverloadResolutionFailure |
| 100 | Stored | candidate | OverloadResolutionFailure |
| 100 | Stored | candidate | OverloadResolutionFailure |
| 101 | True | candidate | OverloadResolutionFailure |
| 101 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Monitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Check | candidate | OverloadResolutionFailure |
| 105 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | True | candidate | OverloadResolutionFailure |
| 106 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 106 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | new ReplacementCsvSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 108 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 109 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | True | candidate | OverloadResolutionFailure |
| 110 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 112 | True | candidate | OverloadResolutionFailure |
| 112 | Stored | candidate | OverloadResolutionFailure |
| 112 | Stored | candidate | OverloadResolutionFailure |
| 112 | Stored | candidate | OverloadResolutionFailure |
| 112 | Stored | candidate | OverloadResolutionFailure |
| 112 | Stored | candidate | OverloadResolutionFailure |
| 113 | True | candidate | OverloadResolutionFailure |
| 113 | file.Rows.Any | unresolved | None |
| 113 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Check | candidate | OverloadResolutionFailure |
| 117 | TwoCells | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | new ST_REVIEW_OFFSET_ROW | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | new ST_REVIEW_OFFSET_ROW | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 119 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 120 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 121 | System.IO.File.Copy | candidate | OverloadResolutionFailure |
| 121 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 122 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | new ReplacementCsvSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 123 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 124 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | True | candidate | OverloadResolutionFailure |
| 127 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | SameObservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | SameObservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 130 | True | candidate | OverloadResolutionFailure |
| 130 | Stored | candidate | OverloadResolutionFailure |
| 130 | Stored | candidate | OverloadResolutionFailure |
| 131 | True | candidate | OverloadResolutionFailure |
| 131 | Stored | candidate | OverloadResolutionFailure |
| 131 | Stored | candidate | OverloadResolutionFailure |
| 131 | Stored | candidate | OverloadResolutionFailure |
| 131 | Stored | candidate | OverloadResolutionFailure |
| 131 | Stored | candidate | OverloadResolutionFailure |
| 132 | True | candidate | OverloadResolutionFailure |
| 132 | file.Rows.Single | unresolved | None |
| 132 | old.Rows.Single | unresolved | None |
| 132 | file.Rows.Single | unresolved | None |
| 132 | old.Rows.Single | unresolved | None |
| 133 | SameObservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | SameObservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | True | candidate | OverloadResolutionFailure |
| 133 | System.IO.File.ReadAllBytes(path).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 133 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 134 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 135 | True | candidate | OverloadResolutionFailure |
| 135 | Stored | candidate | OverloadResolutionFailure |
| 135 | Stored | candidate | OverloadResolutionFailure |
| 135 | Stored | candidate | OverloadResolutionFailure |
| 135 | Stored | candidate | OverloadResolutionFailure |
| 136 | Monitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | Check | candidate | OverloadResolutionFailure |
| 140 | TwoCells | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 141 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | new ReplacementCsvSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 143 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 143 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 144 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 144 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | True | candidate | OverloadResolutionFailure |
| 146 | SameObservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | SameObservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 147 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 148 | True | candidate | OverloadResolutionFailure |
| 148 | file.Rows.Where(r=>r.CellId==1).All | unresolved | None |
| 148 | file.Rows.Where | unresolved | None |
| 149 | True | candidate | OverloadResolutionFailure |
| 149 | Stored | candidate | OverloadResolutionFailure |
| 149 | Stored | candidate | OverloadResolutionFailure |
| 149 | Stored | candidate | OverloadResolutionFailure |
| 149 | Stored | candidate | OverloadResolutionFailure |
| 149 | Stored | candidate | OverloadResolutionFailure |
| 149 | file.Rows.Single | unresolved | None |
| 149 | old.Rows.Single | unresolved | None |
| 150 | SameObservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | SameObservation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | True | candidate | OverloadResolutionFailure |
| 150 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | Monitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | Monitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | Check | candidate | OverloadResolutionFailure |
| 157 | TwoCells | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 158 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 159 | legacy.Load | candidate | OverloadResolutionFailure |
| 160 | legacy.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:273 |
| 161 | legacy.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:249 |
| 161 | new ST_MANUAL_MEASUREMENT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 162 | legacy.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:771 |
| 162 | legacy.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:808 |
| 163 | True | candidate | OverloadResolutionFailure |
| 163 | legacy.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:149 |
| 163 | legacy.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:956 |
| 164 | new CManualInspectionController.SessionBundle | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle.SessionBundle(int, bool, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, bool, string, double[], string[]) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1806 |
| 164 | legacy.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1427 |
| 165 | Path.Combine | candidate | OverloadResolutionFailure |
| 165 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 165 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 165 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 165 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 165 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle>(Drilling.UI.Menu.Menus.CManualInspectionController.SessionBundle, System.Text.Json.JsonSerializerOptions?) |
| 166 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 166 | new ReplacementCsvSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 167 | True | candidate | OverloadResolutionFailure |
| 167 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 169 | True | candidate | OverloadResolutionFailure |
| 169 | Stored | candidate | OverloadResolutionFailure |
| 169 | Stored | candidate | OverloadResolutionFailure |
| 169 | Stored | candidate | OverloadResolutionFailure |
| 170 | True | candidate | OverloadResolutionFailure |
| 170 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 170 | Monitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | Check | candidate | OverloadResolutionFailure |
| 175 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 175 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 176 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 177 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 178 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 179 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 179 | new ReplacementCsvSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 180 | GeneratedScript | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 180 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 181 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 182 | GeneratedScript | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 182 | True | candidate | OverloadResolutionFailure |
| 183 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | GeneratedScript | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 184 | True | candidate | OverloadResolutionFailure |
| 184 | Math.Abs | resolved | double System.Math.Abs(double) |
| 185 | Math.Abs | resolved | double System.Math.Abs(double) |
| 186 | Math.Abs | resolved | double System.Math.Abs(double) |
| 186 | Math.Abs | resolved | double System.Math.Abs(double) |
| 187 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 187 | True | candidate | OverloadResolutionFailure |
| 187 | Stored | candidate | OverloadResolutionFailure |
| 187 | Stored | candidate | OverloadResolutionFailure |
| 188 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 188 | GeneratedScript | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 188 | True | candidate | OverloadResolutionFailure |
| 189 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 189 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 189 | True | candidate | OverloadResolutionFailure |
| 190 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | GeneratedScript | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | True | candidate | OverloadResolutionFailure |
| 191 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 191 | GeneratedScript | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 191 | True | candidate | OverloadResolutionFailure |
| 192 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 192 | True | candidate | OverloadResolutionFailure |
| 192 | Stored | candidate | OverloadResolutionFailure |
| 192 | Stored | candidate | OverloadResolutionFailure |
| 192 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 192 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 194 | Check | candidate | OverloadResolutionFailure |
| 196 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 196 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 196 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 198 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 199 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 199 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 199 | new ReplacementCsvSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 199 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 200 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 200 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 201 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 202 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 202 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 203 | True | candidate | OverloadResolutionFailure |
| 203 | Stored | candidate | OverloadResolutionFailure |
| 203 | Stored | candidate | OverloadResolutionFailure |
| 204 | writer.LastDrivingRows.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 205 | True | candidate | OverloadResolutionFailure |
| 205 | writer.LastCompanionTokens.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 206 | writer.LastCompanionTokens.Concat(driving).Distinct().ToArray | resolved | System.Collections.Generic.KeyValuePair<string, string>[] System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.ToArray<System.Collections.Generic.KeyValuePair<string, string>>() |
| 206 | writer.LastCompanionTokens.Concat(driving).Distinct | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Distinct<System.Collections.Generic.KeyValuePair<string, string>>() |
| 206 | writer.LastCompanionTokens.Concat | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Concat<System.Collections.Generic.KeyValuePair<string, string>>(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) |
| 207 | True | candidate | OverloadResolutionFailure |
| 207 | receipts.Count | resolved | int System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Count<System.Collections.Generic.KeyValuePair<string, string>>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, bool>) |
| 207 | f.Offsets.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 209 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 209 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 209 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 210 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 210 | Path.Combine | candidate | OverloadResolutionFailure |
| 210 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 210 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string SourcePath, string BaseRevision, string RunId, string PointKey, string MeasurementToken>>(<anonymous type: string SourcePath, string BaseRevision, string RunId, string PointKey, string MeasurementToken>, System.Text.Json.JsonSerializerOptions?) |
| 211 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | True | candidate | OverloadResolutionFailure |
| 211 | receipts.All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.All<System.Collections.Generic.KeyValuePair<string, string>>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, bool>) |
| 211 | f.Backend.ConsumedMeasurements.Contains | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Contains<System.Collections.Generic.KeyValuePair<string, string>>(System.Collections.Generic.KeyValuePair<string, string>) |
| 212 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 212 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 212 | new ReplacementCsvSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 212 | reopened.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 213 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 213 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 214 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 214 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | True | candidate | OverloadResolutionFailure |
| 215 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 215 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 215 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 217 | Check | candidate | OverloadResolutionFailure |
| 219 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | CellPoints | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 220 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | new ReplacementCsvSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 221 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 221 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 221 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 222 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | True | candidate | OverloadResolutionFailure |
| 223 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Ui | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 224 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 224 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 224 | True | candidate | OverloadResolutionFailure |
| 224 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | await | 비동기 완료를 기다립니다: await Check("replacement_csv_copy_only_stages_original_delta_then_current_cell_bulk_adds_once_to_each_B",async()=> { var f=TwoCells();var s=await f.Backend.LoadAsync(null,default);var points=CellPoints(s,1);var reference=points[0] |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("replacement_csv_copy_only_stages_original_delta_then_current_cell_bulk_adds_once_to_each_B",async()=> { var f=TwoCells();var s=await f.Backend.LoadAsync(null,default);var points=CellPoints(s,1);var reference=point… |
| 79 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(s,1) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(s,2) |
| 79 | local-declaration | 지역 변수를 선언합니다: var f=TwoCells(); |
| 79 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 79 | local-declaration | 지역 변수를 선언합니다: var points=CellPoints(s,1); |
| 79 | local-declaration | 지역 변수를 선언합니다: var reference=points[0]; |
| 79 | local-declaration | 지역 변수를 선언합니다: var target=points[1]; |
| 79 | local-declaration | 지역 변수를 선언합니다: var other=CellPoints(s,2)[0]; |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: f=TwoCells() |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: points=CellPoints(s,1) |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: reference=points[0] |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: target=points[1] |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: other=CellPoints(s,2)[0] |
| 80 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5),Row(f,other,37,-8)]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5),Row(f,other,37,-8)]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,reference,10,-2) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,target,20,5) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,other,37,-8) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 80 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5),Row(f,other,37,-8)]); |
| 80 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(old.FilePath); |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5),Row(f,other,37,-8)]) |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(old.FilePath) |
| 81 | assignment | 값을 대상에 대입합니다: backend.Responses[other.Key]=("OK",7,-2) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReplacementCsvSeam(f,writer) |
| 81 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 81 | local-declaration | 지역 변수를 선언합니다: var backend=new ReplacementCsvSeam(f,writer); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: backend=new ReplacementCsvSeam(f,writer) |
| 82 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(backend) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 82 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(backend); |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(backend) |
| 83 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[reference.Key]) |
| 83 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[other.Key]) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[reference.Key]) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[other.Key]) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,other.Key) |
| 83 | local-declaration | 지역 변수를 선언합니다: var untouched=Ui(c,other.Key); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: untouched=Ui(c,other.Key) |
| 84 | assignment | 값을 대상에 대입합니다: ReferenceKey=reference.Key |
| 84 | assignment | 값을 대상에 대입합니다: Reason="stage raw deviation only" |
| 84 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],edit:r=>r with{ReferenceKey=reference.Key,Reason="stage raw deviation only"}) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],edit:r=>r with{ReferenceKey=reference.Key,Reason="stage raw deviation only"}) |
| 85 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==0&&(await f.Offsets.LoadLatest("QA")).FilePath==old.FilePath&&Ui(c,target.Key).WorkingXUm==3&&Ui(c,target.Key).WorkingYUm==1) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,target.Key) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,target.Key) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Ui(c,target.Key).OriginalXUm is null&&Ui(c,reference.Key).OriginalXUm==3) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,target.Key) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,reference.Key) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameObservation(untouched,Ui(c,other.Key)) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,other.Key) |
| 87 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 87 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 87 | local-declaration | 지역 변수를 선언합니다: var final=await f.Offsets.LoadLatest("QA"); |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: final=await f.Offsets.LoadLatest("QA") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1&&Stored(f,final,reference).ReviewOffsetX==.013&&Stored(f,final,target).ReviewOffsetX==.023&&Stored(f,final,target).ReviewOffsetY==.006) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,final,reference) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,final,target) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,final,target) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Stored(f,final,other)==Stored(f,old,other)&&c.Snapshot.FinalOffsetPoints[target.Key]==new CManualInspectionUiOffset(23,6)) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,final,other) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,old,other) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(23,6) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameObservation(untouched,Ui(c,other.Key)) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,other.Key) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CellBulkEligibleCounts[2]==1&&System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes)) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 91 | await | 비동기 완료를 기다립니다: await Monitor(f,target,23,6) |
| 91 | await | 비동기 완료를 기다립니다: await Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Monitor(f,target,23,6) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1) |
| 93 | await | 비동기 완료를 기다립니다: await Check("replacement_csv_operator_delta_cannot_bypass_total_limit_with_legacy_B500",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var p=CellPoints(s,1)[0]; var old=await f.Offsets.SaveNew("QA",[ |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("replacement_csv_operator_delta_cannot_bypass_total_limit_with_legacy_B500",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var p=CellPoints(s,1)[0]; var old=await f.Offsets.SaveNew("Q… |
| 95 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(s,1) |
| 95 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 95 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 95 | local-declaration | 지역 변수를 선언합니다: var p=CellPoints(s,1)[0]; |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: p=CellPoints(s,1)[0] |
| 96 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[Row(f,p,500,-400)]) |
| 96 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[Row(f,p,500,-400)]) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,p,500,-400) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(new ReplacementCsvSeam(f,writer)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReplacementCsvSeam(f,writer) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 96 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[Row(f,p,500,-400)]); |
| 96 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 96 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(new ReplacementCsvSeam(f,writer)); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[Row(f,p,500,-400)]) |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(new ReplacementCsvSeam(f,writer)) |
| 97 | assignment | 값을 대상에 대입합니다: ForcedXUm=5 |
| 97 | assignment | 값을 대상에 대입합니다: ForcedYUm=-4 |
| 97 | assignment | 값을 대상에 대입합니다: Reason="explicit raw correction value" |
| 97 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],edit:r=>r with{ForcedXUm=5,ForcedYUm=-4,Reason="explicit raw correction value"}) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],edit:r=>r with{ForcedXUm=5,ForcedYUm=-4,Reason="explicit raw correction value"}) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Ui(c,p.Key).OriginalXUm is null&&Ui(c,p.Key).WorkingXUm==5&&writer.SuccessfulSaves==0) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,p.Key) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,p.Key) |
| 99 | await | 비동기 완료를 기다립니다: await Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 99 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 99 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==0&&saved.FilePath==old.FilePath&&Stored(f,saved,p).ReviewOffsetX==.500&&Stored(f,saved,p).ReviewOffsetY==-.400) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,saved,p) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,saved,p) |
| 101 | await | 비동기 완료를 기다립니다: await Monitor(f,p,500,-400) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Ui(c,p.Key).BaseXUm==500&&Ui(c,p.Key).OriginalXUm is null&&Ui(c,p.Key).WorkingXUm==5&&c.Snapshot.FinalOffsetPoints[p.Key].XUm==500) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,p.Key) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,p.Key) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,p.Key) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Monitor(f,p,500,-400) |
| 103 | await | 비동기 완료를 기다립니다: await Check("replacement_csv_ng_missing_and_saved_B_only_do_not_become_fake_raw_or_new_corrections",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var a=CellPoints(s,1);True(a.Length>=4); var old=awa |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("replacement_csv_ng_missing_and_saved_B_only_do_not_become_fake_raw_or_new_corrections",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var a=CellPoints(s,1);True(a.Length>=4); var old… |
| 105 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(s,1) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(a.Length>=4) |
| 105 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 105 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 105 | local-declaration | 지역 변수를 선언합니다: var a=CellPoints(s,1); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: a=CellPoints(s,1) |
| 106 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[Row(f,a[0],10,1),Row(f,a[1],9,2),Row(f,a[2],12,3)]) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[Row(f,a[0],10,1),Row(f,a[1],9,2),Row(f,a[2],12,3)]) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,a[0],10,1) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,a[1],9,2) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,a[2],12,3) |
| 106 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[Row(f,a[0],10,1),Row(f,a[1],9,2),Row(f,a[2],12,3)]); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[Row(f,a[0],10,1),Row(f,a[1],9,2),Row(f,a[2],12,3)]) |
| 107 | assignment | 값을 대상에 대입합니다: backend.Responses[a[1].Key]=("NG",50,60) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReplacementCsvSeam(f,writer) |
| 107 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 107 | local-declaration | 지역 변수를 선언합니다: var backend=new ReplacementCsvSeam(f,writer); |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: backend=new ReplacementCsvSeam(f,writer) |
| 108 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(backend) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 108 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(backend); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(backend) |
| 109 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[a[0].Key]) |
| 109 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[a[1].Key]) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[a[0].Key]) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[a[1].Key]) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Ui(c,a[2].Key).MeasurementXUm is null&&Ui(c,a[2].Key).OriginalXUm is null&&Ui(c,a[3].Key).MeasurementXUm is null) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,a[2].Key) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,a[2].Key) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,a[3].Key) |
| 111 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 111 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 111 | local-declaration | 지역 변수를 선언합니다: var file=await f.Offsets.LoadLatest("QA"); |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: file=await f.Offsets.LoadLatest("QA") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1&&Stored(f,file,a[0]).ReviewOffsetX==.013&&Stored(f,file,a[1])==Stored(f,old,a[1])&&Stored(f,file,a[2])==Stored(f,old,a[2])) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,file,a[0]) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,file,a[1]) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,old,a[1]) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,file,a[2]) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,old,a[2]) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!file.Rows.Any(r=>r.CellId==a[3].CellNo&&r.ShotId==Matrix(f,a[3]))&&Ui(c,a[1].Key).WorkingJudge=="NG"&&Ui(c,a[1].Key).OriginalXUm==50) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Any(r=>r.CellId==a[3].CellNo&&r.ShotId==Matrix(f,a[3])) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,a[3]) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,a[1].Key) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,a[1].Key) |
| 115 | await | 비동기 완료를 기다립니다: await Check("replacement_csv_import_stages_current_cell_only_and_bulk_preserves_other_cell_measured_zero_raw_ledger_and_hidden_rows",async()=> { var f=TwoCells();var s=await f.Backend.LoadAsync(null,default);var one=CellPoints(s,1 |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("replacement_csv_import_stages_current_cell_only_and_bulk_preserves_other_cell_measured_zero_raw_ledger_and_hidden_rows",async()=> { var f=TwoCells();var s=await f.Backend.LoadAsync(null,default);var one=CellPoints… |
| 117 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells() |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(s,1) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(s,2) |
| 117 | local-declaration | 지역 변수를 선언합니다: var f=TwoCells(); |
| 117 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 117 | local-declaration | 지역 변수를 선언합니다: var one=CellPoints(s,1); |
| 117 | local-declaration | 지역 변수를 선언합니다: var two=CellPoints(s,2); |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: f=TwoCells() |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: one=CellPoints(s,1) |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: two=CellPoints(s,2) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_ROW(1,"Z99",.123456,-.234567) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_ROW(99,"Z99",.345678,-.456789) |
| 118 | local-declaration | 지역 변수를 선언합니다: var hiddenInside=new ST_REVIEW_OFFSET_ROW(1,"Z99",.123456,-.234567); |
| 118 | local-declaration | 지역 변수를 선언합니다: var hiddenOutside=new ST_REVIEW_OFFSET_ROW(99,"Z99",.345678,-.456789); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: hiddenInside=new ST_REVIEW_OFFSET_ROW(1,"Z99",.123456,-.234567) |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: hiddenOutside=new ST_REVIEW_OFFSET_ROW(99,"Z99",.345678,-.456789) |
| 119 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[Row(f,one[0],10,-2),Row(f,one[1],15,4),Row(f,two[0],22,5),Row(f,two[1],0,0),hiddenInside,hiddenOutside]) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[Row(f,one[0],10,-2),Row(f,one[1],15,4),Row(f,two[0],22,5),Row(f,two[1],0,0),hiddenInside,hiddenOutside]) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,one[0],10,-2) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,one[1],15,4) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,two[0],22,5) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,two[1],0,0) |
| 119 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[Row(f,one[0],10,-2),Row(f,one[1],15,4),Row(f,two[0],22,5),Row(f,two[1],0,0),hiddenInside,hiddenOutside]); |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[Row(f,one[0],10,-2),Row(f,one[1],15,4),Row(f,two[0],22,5),Row(f,two[1],0,0),hiddenInside,hiddenOutside]) |
| 120 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 120 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("PORTABLE",[Row(f,one[0],7,-3),Row(f,two[0],99,33),Row(f,two[1],0,0) with{IsMeasurementOffsetInitialized=true},hiddenInside,hiddenOutside]) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("PORTABLE",[Row(f,one[0],7,-3),Row(f,two[0],99,33),Row(f,two[1],0,0) with{IsMeasurementOffsetInitialized=true},hiddenInside,hiddenOutside]) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,one[0],7,-3) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,two[0],99,33) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,two[1],0,0) |
| 120 | local-declaration | 지역 변수를 선언합니다: var portable=await f.Offsets.SaveNew("PORTABLE",[Row(f,one[0],7,-3),Row(f,two[0],99,33),Row(f,two[1],0,0) with{IsMeasurementOffsetInitialized=true},hiddenInside,hiddenOutside]); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: portable=await f.Offsets.SaveNew("PORTABLE",[Row(f,one[0],7,-3),Row(f,two[0],99,33),Row(f,two[1],0,0) with{IsMeasurementOffsetInitialized=true},hiddenInside,hiddenOutside]) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"user-import.csv") |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Copy(portable.FilePath,path) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(path) |
| 121 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"user-import.csv"); |
| 121 | local-declaration | 지역 변수를 선언합니다: var input=System.IO.File.ReadAllBytes(path); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"user-import.csv") |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: input=System.IO.File.ReadAllBytes(path) |
| 122 | assignment | 값을 대상에 대입합니다: backend.Responses[two[0].Key]=("OK",7,-2) |
| 122 | assignment | 값을 대상에 대입합니다: backend.Responses[two[1].Key]=("NG",99,88) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReplacementCsvSeam(f,writer) |
| 122 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 122 | local-declaration | 지역 변수를 선언합니다: var backend=new ReplacementCsvSeam(f,writer); |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: backend=new ReplacementCsvSeam(f,writer) |
| 123 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(backend) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 123 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(backend); |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(backend) |
| 124 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[one[0].Key]) |
| 124 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[two[0].Key]) |
| 124 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[two[1].Key]) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[one[0].Key]) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[two[0].Key]) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[two[1].Key]) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[0].Key) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[1].Key) |
| 125 | local-declaration | 지역 변수를 선언합니다: var outside=Ui(c,two[0].Key); |
| 125 | local-declaration | 지역 변수를 선언합니다: var zeroOutside=Ui(c,two[1].Key); |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: outside=Ui(c,two[0].Key) |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: zeroOutside=Ui(c,two[1].Key) |
| 126 | assignment | 값을 대상에 대입합니다: ResultPath=path |
| 126 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,edit:r=>r with{ResultPath=path}) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,edit:r=>r with{ResultPath=path}) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==0&&Ui(c,one[0].Key).WorkingXUm==7&&Ui(c,one[0].Key).Source=="OFFSET_FILE"&&Ui(c,one[0].Key).OriginalXUm==3) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,one[0].Key) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,one[0].Key) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,one[0].Key) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameObservation(outside,Ui(c,two[0].Key)) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[0].Key) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameObservation(zeroOutside,Ui(c,two[1].Key)) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[1].Key) |
| 129 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 129 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 129 | local-declaration | 지역 변수를 선언합니다: var file=await f.Offsets.LoadLatest("QA"); |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: file=await f.Offsets.LoadLatest("QA") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1&&Stored(f,file,one[0]).ReviewOffsetX==.007&&Stored(f,file,one[1]).IsMeasurementOffsetInitialized) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,file,one[0]) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,file,one[1]) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Stored(f,file,two[0])==Stored(f,old,two[0])&&Stored(f,file,two[1])==Stored(f,old,two[1])&&!Stored(f,file,two[1]).IsMeasurementOffsetInitialized) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,file,two[0]) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,old,two[0]) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,file,two[1]) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,old,two[1]) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,file,two[1]) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(file.Rows.Single(r=>r.CellId==1&&r.ShotId=="Z99")==old.Rows.Single(r=>r.CellId==1&&r.ShotId=="Z99")&&file.Rows.Single(r=>r.CellId==99)==old.Rows.Single(r=>r.CellId==99)) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Single(r=>r.CellId==1&&r.ShotId=="Z99") |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Rows.Single(r=>r.CellId==1&&r.ShotId=="Z99") |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Single(r=>r.CellId==99) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Rows.Single(r=>r.CellId==99) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameObservation(outside,Ui(c,two[0].Key)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[0].Key) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameObservation(zeroOutside,Ui(c,two[1].Key)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[1].Key) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&c.Snapshot.CellBulkEligibleCounts[2]==1&&System.IO.File.ReadAllBytes(path).SequenceEqual(input)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(path).SequenceEqual(input) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(path) |
| 134 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,cell:2) |
| 134 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,cell:2) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 134 | local-declaration | 지역 변수를 선언합니다: var next=await f.Offsets.LoadLatest("QA"); |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: next=await f.Offsets.LoadLatest("QA") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==2&&Stored(f,next,two[0]).ReviewOffsetX==.029&&Stored(f,next,two[1])==Stored(f,old,two[1])&&Stored(f,next,one[0]).ReviewOffsetX==.007) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,next,two[0]) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,next,two[1]) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,old,two[1]) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,next,one[0]) |
| 136 | await | 비동기 완료를 기다립니다: await Monitor(f,one[0],7,-3) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Monitor(f,one[0],7,-3) |
| 138 | await | 비동기 완료를 기다립니다: await Check("replacement_csv_current_cell_init_immediately_saves_without_resetting_other_cell_measured_zero_or_hidden_history",async()=> { var f=TwoCells();var s=await f.Backend.LoadAsync(null,default);var one=CellPoints(s,1);var  |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("replacement_csv_current_cell_init_immediately_saves_without_resetting_other_cell_measured_zero_or_hidden_history",async()=> { var f=TwoCells();var s=await f.Backend.LoadAsync(null,default);var one=CellPoints(s,1);… |
| 140 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(s,1) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(s,2) |
| 140 | local-declaration | 지역 변수를 선언합니다: var f=TwoCells(); |
| 140 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 140 | local-declaration | 지역 변수를 선언합니다: var one=CellPoints(s,1); |
| 140 | local-declaration | 지역 변수를 선언합니다: var two=CellPoints(s,2); |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: f=TwoCells() |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: one=CellPoints(s,1) |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: two=CellPoints(s,2) |
| 141 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[Row(f,one[0],500,-400),Row(f,two[0],222,5),Row(f,two[1],0,0),new(1,"Z99",.123,-.234),new(99,"Z99",.345,-.456)]) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[Row(f,one[0],500,-400),Row(f,two[0],222,5),Row(f,two[1],0,0),new(1,"Z99",.123,-.234),new(99,"Z99",.345,-.456)]) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,one[0],500,-400) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,two[0],222,5) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,two[1],0,0) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"Z99",.123,-.234) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99,"Z99",.345,-.456) |
| 141 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[Row(f,one[0],500,-400),Row(f,two[0],222,5),Row(f,two[1],0,0),new(1,"Z99",.123,-.234),new(99,"Z99",.345,-.456)]); |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[Row(f,one[0],500,-400),Row(f,two[0],222,5),Row(f,two[1],0,0),new(1,"Z99",.123,-.234),new(99,"Z99",.345,-.456)]) |
| 142 | assignment | 값을 대상에 대입합니다: backend.Responses[two[0].Key]=("OK",7,-2) |
| 142 | assignment | 값을 대상에 대입합니다: backend.Responses[two[1].Key]=("NG",99,88) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReplacementCsvSeam(f,writer) |
| 142 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 142 | local-declaration | 지역 변수를 선언합니다: var backend=new ReplacementCsvSeam(f,writer); |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: backend=new ReplacementCsvSeam(f,writer) |
| 143 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 143 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[two[0].Key]) |
| 143 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[two[1].Key]) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(backend) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[two[0].Key]) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[two[1].Key]) |
| 143 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(backend); |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(backend) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[0].Key) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[1].Key) |
| 144 | local-declaration | 지역 변수를 선언합니다: var outside=Ui(c,two[0].Key); |
| 144 | local-declaration | 지역 변수를 선언합니다: var zero=Ui(c,two[1].Key); |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: outside=Ui(c,two[0].Key) |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: zero=Ui(c,two[1].Key) |
| 145 | assignment | 값을 대상에 대입합니다: OffsetInitScope="CELL" |
| 145 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo=1 |
| 145 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets,edit:r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets,edit:r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1&&!c.Snapshot.IsOffsetEditPending) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameObservation(outside,Ui(c,two[0].Key)) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[0].Key) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameObservation(zero,Ui(c,two[1].Key)) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[1].Key) |
| 147 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 147 | local-declaration | 지역 변수를 선언합니다: var file=await f.Offsets.LoadLatest("QA"); |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: file=await f.Offsets.LoadLatest("QA") |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1&&file.Rows.Where(r=>r.CellId==1).All(r=>r.ReviewOffsetX==0&&r.ReviewOffsetY==0&&r.IsMeasurementOffsetInitialized)) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Where(r=>r.CellId==1).All(r=>r.ReviewOffsetX==0&&r.ReviewOffsetY==0&&r.IsMeasurementOffsetInitialized) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Where(r=>r.CellId==1) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Stored(f,file,two[0])==Stored(f,old,two[0])&&Stored(f,file,two[1])==Stored(f,old,two[1])&&!Stored(f,file,two[1]).IsMeasurementOffsetInitialized&&file.Rows.Single(r=>r.CellId==99)==old.Rows.Single(r=>r.CellId==99)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,file,two[0]) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,old,two[0]) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,file,two[1]) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,old,two[1]) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,file,two[1]) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Single(r=>r.CellId==99) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Rows.Single(r=>r.CellId==99) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameObservation(outside,Ui(c,two[0].Key)) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[0].Key) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameObservation(zero,Ui(c,two[1].Key)) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,two[1].Key) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CellBulkEligibleCounts[2]==0&&Ui(c,one[0].Key).MeasurementXUm is null) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,one[0].Key) |
| 151 | await | 비동기 완료를 기다립니다: await Monitor(f,one[0],null,null) |
| 151 | await | 비동기 완료를 기다립니다: await Monitor(f,two[1],0,0) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Monitor(f,one[0],null,null) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Monitor(f,two[1],0,0) |
| 153 | foreach | 컬렉션 요소를 순회합니다: foreach (var operatorSource in new[]{false,true}) |
| 155 | conditional-expression | 조건에 따라 결과식을 선택합니다: operatorSource?"operator":"measured" |
| 155 | await | 비동기 완료를 기다립니다: await Check("replacement_csv_legacy_generic_"+(operatorSource?"operator":"measured")+"_session_adds_captured_error_to_target_B_not_source_final_or_other_cell_candidate",async()=> { var f=TwoCells();var initial=await f.Backend.Load |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("replacement_csv_legacy_generic_"+(operatorSource?"operator":"measured")+"_session_adds_captured_error_to_target_B_not_source_final_or_other_cell_candidate",async()=> { var f=TwoCells();var initial=await f.Backend.… |
| 157 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(initial,1) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(initial,2) |
| 157 | local-declaration | 지역 변수를 선언합니다: var f=TwoCells(); |
| 157 | local-declaration | 지역 변수를 선언합니다: var initial=await f.Backend.LoadAsync(null,default); |
| 157 | local-declaration | 지역 변수를 선언합니다: var one=CellPoints(initial,1); |
| 157 | local-declaration | 지역 변수를 선언합니다: var other=CellPoints(initial,2)[0]; |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: f=TwoCells() |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: initial=await f.Backend.LoadAsync(null,default) |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: one=CellPoints(initial,1) |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: other=CellPoints(initial,2)[0] |
| 158 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[Row(f,one[0],10,-2),Row(f,one[1],20,5),Row(f,other,37,-8)]) |
| 158 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[Row(f,one[0],10,-2),Row(f,one[1],20,5),Row(f,other,37,-8)]) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,one[0],10,-2) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,one[1],20,5) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,other,37,-8) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 158 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legacy.Load(source.Context,source.Points,source.Values,source.Limits,source.FieldEvaluator,source.StoredInitializedOffsetKeys) |
| 159 | local-declaration | 지역 변수를 선언합니다: var legacy=new CManualInspectionWorkspace(); |
| 159 | variable-initializer | 변수의 초기값을 지정합니다: legacy=new CManualInspectionWorkspace() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legacy.RecordOperatorResults([one[0].Key],3,1,"generic legacy input") |
| 160 | if | 조건에 따라 분기합니다: if (operatorSource) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legacy.RecordMeasurement(one[0].Key,new ST_MANUAL_MEASUREMENT("OK",3,1,"LEGACY-RAW",source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature)) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_MEASUREMENT("OK",3,1,"LEGACY-RAW",source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature) |
| 161 | else | 앞 조건이 거짓인 경로입니다: else |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legacy.PreviewReferenceCopy(one[0].Key,[one[1].Key,other.Key]) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legacy.ConfirmReferenceCopy(preview,[one[1].Key,other.Key],"legacy generic final 13") |
| 162 | local-declaration | 지역 변수를 선언합니다: var preview=legacy.PreviewReferenceCopy(one[0].Key,[one[1].Key,other.Key]); |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: preview=legacy.PreviewReferenceCopy(one[0].Key,[one[1].Key,other.Key]) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(legacy.GetPoint(one[1].Key).ProxySource!.FinalOffset.XUm==13) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legacy.GetPoint(one[1].Key) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legacy.ValidateCandidate(true) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController.SessionBundle(1,false,"recover",legacy.CaptureSession(),true,"MAX_AXIS",[5,10,20],["정상","관찰","주의","점검"]) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legacy.CaptureSession() |
| 164 | local-declaration | 지역 변수를 선언합니다: var bundle=new CManualInspectionController.SessionBundle(1,false,"recover",legacy.CaptureSession(),true,"MAX_AXIS",[5,10,20],["정상","관찰","주의","점검"]); |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: bundle=new CManualInspectionController.SessionBundle(1,false,"recover",legacy.CaptureSession(),true,"MAX_AXIS",[5,10,20],["정상","관찰","주의","점검"]) |
| 165 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,JsonSerializer.Serialize(bundle)) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Backend.StateDirectory,"Sessions",CManualInspectionBackend.Digest(source.Context.RecipeId+"&#124;"+source.Context.RunId+"&#124;"+source.Context.CoordinateSignature+"&#124;"+source.Context.RevisionId)+".json") |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest(source.Context.RecipeId+"&#124;"+source.Context.RunId+"&#124;"+source.Context.CoordinateSignature+"&#124;"+source.Context.RevisionId) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(path)!) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,JsonSerializer.Serialize(bundle)) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(bundle) |
| 165 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Backend.StateDirectory,"Sessions",CManualInspectionBackend.Digest(source.Context.RecipeId+"&#124;"+source.Context.RunId+"&#124;"+source.Context.CoordinateSignature+"&#124;"+source.Context.RevisionId)+".json"); |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Backend.StateDirectory,"Sessions",CManualInspectionBackend.Digest(source.Context.RecipeId+"&#124;"+source.Context.RunId+"&#124;"+source.Context.CoordinateSignature+"&#124;"+source.Context.RevisionId)+".json") |
| 166 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(new ReplacementCsvSeam(f,writer)) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReplacementCsvSeam(f,writer) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 166 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 166 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(new ReplacementCsvSeam(f,writer)); |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(new ReplacementCsvSeam(f,writer)) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Ui(c,one[1].Key).WorkingXUm==3&&writer.SuccessfulSaves==0) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,one[1].Key) |
| 168 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 168 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 168 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 168 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1&&Stored(f,saved,one[0]).ReviewOffsetX==.013&&Stored(f,saved,one[1]).ReviewOffsetX==.023&&Stored(f,saved,other).ReviewOffsetX==.037) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,saved,one[0]) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,saved,one[1]) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,saved,other) |
| 170 | await | 비동기 완료를 기다립니다: await Monitor(f,one[1],23,6) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Ui(c,one[1].Key).OriginalXUm is null) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,one[1].Key) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Monitor(f,one[1],23,6) |
| 173 | await | 비동기 완료를 기다립니다: await Check("replacement_csv_saved_bulk_init_undo_redo_feed_actual_station_model_and_all_four_A1_text_modes_without_execution",async()=> { var f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_ |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("replacement_csv_saved_bulk_init_undo_redo_feed_actual_station_model_and_all_four_A1_text_modes_without_execution",async()=> { var f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PI… |
| 175 | assignment | 값을 대상에 대입합니다: ["MAX_CELL_NUMBER"]="2" |
| 175 | assignment | 값을 대상에 대입합니다: ["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15" |
| 175 | assignment | 값을 대상에 대입합니다: ["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1" |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"} |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"}, settingOverrides:new(){["REVIEW_OFFSET_SCALE"]="100",["AUTOMATION1_SIMULATOR_USE"]="OFF"}… |
| 175 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"}, settingOverrides:new(){["REVIEW_OFFSET_SCALE"]="100",["AUTOMATION1_SIMULATOR_USE"]="OFF"}); |
| 175 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"}, settingOverrides:new(){["REVIEW_OFFSET_SCALE"]="100",["AUTOMATION1_SIMULATOR_USE"]="OFF"}) |
| 176 | assignment | 값을 대상에 대입합니다: ["REVIEW_OFFSET_SCALE"]="100" |
| 176 | assignment | 값을 대상에 대입합니다: ["AUTOMATION1_SIMULATOR_USE"]="OFF" |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["REVIEW_OFFSET_SCALE"]="100",["AUTOMATION1_SIMULATOR_USE"]="OFF"} |
| 177 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(initial,1) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(initial,2) |
| 177 | local-declaration | 지역 변수를 선언합니다: var initial=await f.Backend.LoadAsync(null,default); |
| 177 | local-declaration | 지역 변수를 선언합니다: var one=CellPoints(initial,1); |
| 177 | local-declaration | 지역 변수를 선언합니다: var other=CellPoints(initial,2)[0]; |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: initial=await f.Backend.LoadAsync(null,default) |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: one=CellPoints(initial,1) |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: other=CellPoints(initial,2)[0] |
| 178 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[Row(f,one[0],10,-2),Row(f,one[1],20,5),Row(f,other,37,-8)]) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[Row(f,one[0],10,-2),Row(f,one[1],20,5),Row(f,other,37,-8)]) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,one[0],10,-2) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,one[1],20,5) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,other,37,-8) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 178 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[Row(f,one[0],10,-2),Row(f,one[1],20,5),Row(f,other,37,-8)]); |
| 178 | local-declaration | 지역 변수를 선언합니다: var original=System.IO.File.ReadAllBytes(old.FilePath); |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[Row(f,one[0],10,-2),Row(f,one[1],20,5),Row(f,other,37,-8)]) |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: original=System.IO.File.ReadAllBytes(old.FilePath) |
| 179 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(new ReplacementCsvSeam(f,writer)) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReplacementCsvSeam(f,writer) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 179 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 179 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(new ReplacementCsvSeam(f,writer)); |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(new ReplacementCsvSeam(f,writer)) |
| 180 | await | 비동기 완료를 기다립니다: await GeneratedScript(f,one[1],"before") |
| 180 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[one[0].Key]) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GeneratedScript(f,one[1],"before") |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[one[0].Key]) |
| 180 | local-declaration | 지역 변수를 선언합니다: var before=await GeneratedScript(f,one[1],"before"); |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: before=await GeneratedScript(f,one[1],"before") |
| 181 | assignment | 값을 대상에 대입합니다: ReferenceKey=one[0].Key |
| 181 | assignment | 값을 대상에 대입합니다: Reason="working stage only; no A1 execution" |
| 181 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[one[1].Key],edit:r=>r with{ReferenceKey=one[0].Key,Reason="working stage only; no A1 execution"}) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[one[1].Key],edit:r=>r with{ReferenceKey=one[0].Key,Reason="working stage only; no A1 execution"}) |
| 182 | await | 비동기 완료를 기다립니다: await GeneratedScript(f,one[1],"copy-stage") |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GeneratedScript(f,one[1],"copy-stage") |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(staged.ScannerGx==before.ScannerGx&&staged.ScannerGy==before.ScannerGy&&writer.SuccessfulSaves==0) |
| 182 | local-declaration | 지역 변수를 선언합니다: var staged=await GeneratedScript(f,one[1],"copy-stage"); |
| 182 | variable-initializer | 변수의 초기값을 지정합니다: staged=await GeneratedScript(f,one[1],"copy-stage") |
| 183 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 183 | await | 비동기 완료를 기다립니다: await GeneratedScript(f,one[1],"bulk-saved") |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GeneratedScript(f,one[1],"bulk-saved") |
| 183 | local-declaration | 지역 변수를 선언합니다: var after=await GeneratedScript(f,one[1],"bulk-saved"); |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: after=await GeneratedScript(f,one[1],"bulk-saved") |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(after.ScannerGx-before.ScannerGx-(after.ReviewOffsetX-before.ReviewOffsetX)) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Math.Abs(after.ScannerGx-before.ScannerGx-(after.ReviewOffsetX-before.ReviewOffsetX))<1e-10 &&Math.Abs(after.ScannerGy-before.ScannerGy-(after.ReviewOffsetY-before.ReviewOffsetY))<1e-10 &&(Math.Abs(after.ScannerGx-b… |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(after.ScannerGy-before.ScannerGy-(after.ReviewOffsetY-before.ReviewOffsetY)) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(after.ScannerGx-before.ScannerGx) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(after.ScannerGy-before.ScannerGy) |
| 187 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Stored(f,saved,one[1]).ReviewOffsetX==.023&&Stored(f,saved,other).ReviewOffsetX==.037) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,saved,one[1]) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,saved,other) |
| 187 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 187 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 188 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 188 | await | 비동기 완료를 기다립니다: await GeneratedScript(f,one[1],"init-immediately-saved") |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GeneratedScript(f,one[1],"init-immediately-saved") |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(init.ReviewOffsetX==0&&init.ReviewOffsetY==0&&!c.Snapshot.IsOffsetEditPending&&writer.SuccessfulSaves==2) |
| 188 | local-declaration | 지역 변수를 선언합니다: var init=await GeneratedScript(f,one[1],"init-immediately-saved"); |
| 188 | variable-initializer | 변수의 초기값을 지정합니다: init=await GeneratedScript(f,one[1],"init-immediately-saved") |
| 189 | await | 비동기 완료를 기다립니다: await Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==2) |
| 190 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 190 | await | 비동기 완료를 기다립니다: await GeneratedScript(f,one[1],"undo-saved") |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GeneratedScript(f,one[1],"undo-saved") |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(undo.ScannerGx==after.ScannerGx&&undo.ScannerGy==after.ScannerGy) |
| 190 | local-declaration | 지역 변수를 선언합니다: var undo=await GeneratedScript(f,one[1],"undo-saved"); |
| 190 | variable-initializer | 변수의 초기값을 지정합니다: undo=await GeneratedScript(f,one[1],"undo-saved") |
| 191 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 191 | await | 비동기 완료를 기다립니다: await GeneratedScript(f,one[1],"redo-saved") |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GeneratedScript(f,one[1],"redo-saved") |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(redo.ScannerGx==init.ScannerGx&&redo.ScannerGy==init.ScannerGy) |
| 191 | local-declaration | 지역 변수를 선언합니다: var redo=await GeneratedScript(f,one[1],"redo-saved"); |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: redo=await GeneratedScript(f,one[1],"redo-saved") |
| 192 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Stored(f,final,other)==Stored(f,old,other)&&System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(original)&&writer.SuccessfulSaves==4) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,final,other) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,old,other) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(original) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 192 | local-declaration | 지역 변수를 선언합니다: var final=await f.Offsets.LoadLatest("QA"); |
| 192 | variable-initializer | 변수의 초기값을 지정합니다: final=await f.Offsets.LoadLatest("QA") |
| 194 | await | 비동기 완료를 기다립니다: await Check("increment_csv_restart_reads_both_target_raw_and_copy_driving_receipts_and_rejects_same_copy",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var points=CellPoints(source,1); var refe |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("increment_csv_restart_reads_both_target_raw_and_copy_driving_receipts_and_rejects_same_copy",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var points=CellPoints(source,1); var … |
| 196 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(source,1) |
| 196 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 196 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 196 | local-declaration | 지역 변수를 선언합니다: var points=CellPoints(source,1); |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: points=CellPoints(source,1) |
| 197 | local-declaration | 지역 변수를 선언합니다: var reference=points[0]; |
| 197 | local-declaration | 지역 변수를 선언합니다: var target=points[1]; |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: reference=points[0] |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: target=points[1] |
| 198 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5)]) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5)]) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,reference,10,-2) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,target,20,5) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 198 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5)]); |
| 198 | local-declaration | 지역 변수를 선언합니다: var oldBytes=System.IO.File.ReadAllBytes(old.FilePath); |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[Row(f,reference,10,-2),Row(f,target,20,5)]) |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: oldBytes=System.IO.File.ReadAllBytes(old.FilePath) |
| 199 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(new ReplacementCsvSeam(f,writer)) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReplacementCsvSeam(f,writer) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 199 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 199 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(new ReplacementCsvSeam(f,writer)); |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(new ReplacementCsvSeam(f,writer)) |
| 200 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[reference.Key]) |
| 200 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[target.Key]) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[reference.Key]) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[target.Key]) |
| 201 | assignment | 값을 대상에 대입합니다: ReferenceKey=reference.Key |
| 201 | assignment | 값을 대상에 대입합니다: Reason="capture residual, retain target original" |
| 201 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],edit:r=>r with{ReferenceKey=reference.Key,Reason="capture residual, retain target original"}) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],edit:r=>r with{ReferenceKey=reference.Key,Reason="capture residual, retain target original"}) |
| 202 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 202 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 202 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 202 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Stored(f,saved,reference).ReviewOffsetX==.013&&Stored(f,saved,target).ReviewOffsetX==.023&&writer.SuccessfulSaves==1) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,saved,reference) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stored(f,saved,target) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: writer.LastDrivingRows.ToDictionary(r=>r.Key,r=>r.MeasurementToken) |
| 204 | local-declaration | 지역 변수를 선언합니다: var driving=writer.LastDrivingRows.ToDictionary(r=>r.Key,r=>r.MeasurementToken); |
| 204 | variable-initializer | 변수의 초기값을 지정합니다: driving=writer.LastDrivingRows.ToDictionary(r=>r.Key,r=>r.MeasurementToken) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.LastCompanionTokens.TryGetValue(target.Key,out var rawToken)&&driving[target.Key]!=rawToken) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: writer.LastCompanionTokens.TryGetValue(target.Key,out var rawToken) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: writer.LastCompanionTokens.Concat(driving).Distinct().ToArray() |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: writer.LastCompanionTokens.Concat(driving).Distinct() |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: writer.LastCompanionTokens.Concat(driving) |
| 206 | local-declaration | 지역 변수를 선언합니다: var receipts=writer.LastCompanionTokens.Concat(driving).Distinct().ToArray(); |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: receipts=writer.LastCompanionTokens.Concat(driving).Distinct().ToArray() |
| 207 | await | 비동기 완료를 기다립니다: await f.Offsets.FindCommittedSourceApplication("QA",writer.LastReceiptPath) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(receipts.Count(p=>p.Key==target.Key)==2&&await f.Offsets.FindCommittedSourceApplication("QA",writer.LastReceiptPath) is not null) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: receipts.Count(p=>p.Key==target.Key) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.FindCommittedSourceApplication("QA",writer.LastReceiptPath) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(context.RunId)) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest(context.RunId) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 209 | local-declaration | 지역 변수를 선언합니다: var context=writer.LastSource!.Context; |
| 209 | local-declaration | 지역 변수를 선언합니다: var directory=Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(context.RunId)); |
| 209 | variable-initializer | 변수의 초기값을 지정합니다: context=writer.LastSource!.Context |
| 209 | variable-initializer | 변수의 초기값을 지정합니다: directory=Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(context.RunId)) |
| 210 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(Path.Combine(directory,"point-"+CManualInspectionBackend.Digest(context.RunId+pair.Key+pair.Value)+".json"),JsonSerializer.Serialize(new{SourcePath=writer.LastReceiptPath,BaseRevision=source. |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(Path.Combine(directory,"point-"+CManualInspectionBackend.Digest(context.RunId+pair.Key+pair.Value)+".json"),JsonSerializer.Serialize(new{SourcePath=writer.LastReceiptPath,BaseRevision=sou… |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory,"point-"+CManualInspectionBackend.Digest(context.RunId+pair.Key+pair.Value)+".json") |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest(context.RunId+pair.Key+pair.Value) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new{SourcePath=writer.LastReceiptPath,BaseRevision=source.Context.RevisionId,RunId=context.RunId,PointKey=pair.Key,MeasurementToken=pair.Value}) |
| 210 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in receipts) |
| 211 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(receipts.All(pair=>f.Backend.ConsumedMeasurements.Contains(pair))) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: receipts.All(pair=>f.Backend.ConsumedMeasurements.Contains(pair)) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ConsumedMeasurements.Contains(pair) |
| 212 | await | 비동기 완료를 기다립니다: await reopened.EnsureLoaded() |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(new ReplacementCsvSeam(f,nextWriter)) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReplacementCsvSeam(f,nextWriter) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.EnsureLoaded() |
| 212 | local-declaration | 지역 변수를 선언합니다: var nextWriter=new CsvWriterSeam(f); |
| 212 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(new ReplacementCsvSeam(f,nextWriter)); |
| 212 | variable-initializer | 변수의 초기값을 지정합니다: nextWriter=new CsvWriterSeam(f) |
| 212 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(new ReplacementCsvSeam(f,nextWriter)) |
| 213 | assignment | 값을 대상에 대입합니다: ReferenceKey=reference.Key |
| 213 | assignment | 값을 대상에 대입합니다: Reason="same source residual after restart" |
| 213 | await | 비동기 완료를 기다립니다: await Reject(()=>Send(reopened,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],edit:r=>r with{ReferenceKey=reference.Key,Reason="same source residual after restart"})) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Send(reopened,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],edit:r=>r with{ReferenceKey=reference.Key,Reason="same source residual after restart"})) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(reopened,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],edit:r=>r with{ReferenceKey=reference.Key,Reason="same source residual after restart"}) |
| 214 | await | 비동기 완료를 기다립니다: await Reject(()=>Send(reopened,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Send(reopened,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(reopened,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 215 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(nextWriter.SuccessfulSaves==0&&System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(oldBytes)&&(await f.Offsets.LoadLatest("QA")).FilePath==saved.FilePath) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(oldBytes) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 217 | await | 비동기 완료를 기다립니다: await Check("replacement_csv_ng_reference_copy_is_working_state_only_and_never_writes_correction",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var a=CellPoints(source,1); var old=await f.Offse |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("replacement_csv_ng_reference_copy_is_working_state_only_and_never_writes_correction",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var a=CellPoints(source,1); var old=await f.O… |
| 219 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellPoints(source,1) |
| 219 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 219 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 219 | local-declaration | 지역 변수를 선언합니다: var a=CellPoints(source,1); |
| 219 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 219 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 219 | variable-initializer | 변수의 초기값을 지정합니다: a=CellPoints(source,1) |
| 220 | assignment | 값을 대상에 대입합니다: backend.Responses[a[0].Key]=("NG",8,6) |
| 220 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[Row(f,a[0],10,1),Row(f,a[1],20,2)]) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[Row(f,a[0],10,1),Row(f,a[1],20,2)]) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,a[0],10,1) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(f,a[1],20,2) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReplacementCsvSeam(f,writer) |
| 220 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[Row(f,a[0],10,1),Row(f,a[1],20,2)]); |
| 220 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 220 | local-declaration | 지역 변수를 선언합니다: var backend=new ReplacementCsvSeam(f,writer); |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[Row(f,a[0],10,1),Row(f,a[1],20,2)]) |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: backend=new ReplacementCsvSeam(f,writer) |
| 221 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 221 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[a[0].Key]) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(backend) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[a[0].Key]) |
| 221 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(backend); |
| 221 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(backend) |
| 222 | assignment | 값을 대상에 대입합니다: ReferenceKey=a[0].Key |
| 222 | assignment | 값을 대상에 대입합니다: Reason="NG state follows without file write" |
| 222 | await | 비동기 완료를 기다립니다: await Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[a[1].Key],edit:r=>r with{ReferenceKey=a[0].Key,Reason="NG state follows without file write"}) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[a[1].Key],edit:r=>r with{ReferenceKey=a[0].Key,Reason="NG state follows without file write"}) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Ui(c,a[1].Key).WorkingJudge=="NG"&&Ui(c,a[1].Key).OriginalXUm is null&&Ui(c,a[0].Key).OriginalXUm==8&&writer.SuccessfulSaves==0) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,a[1].Key) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,a[1].Key) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ui(c,a[0].Key) |
| 224 | await | 비동기 완료를 기다립니다: await Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 224 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==0&&(await f.Offsets.LoadLatest("QA")).FilePath==old.FilePath) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunReplacementWorkflowCsvChecks"]
 N0["L153 foreach"]
 M -->|포함| N0
 N1["L160 if"]
 N0 -->|포함| N1
 N2["L161 else"]
 N1 -->|포함| N2
 N3["L210 foreach"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `TwoCells` · L17–17

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Program.Fixture TwoCells() |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Program.Fixture |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | assignment | 값을 대상에 대입합니다: ["MAX_CELL_NUMBER"]="2" |
| 17 | assignment | 값을 대상에 대입합니다: ["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15" |
| 17 | assignment | 값을 대상에 대입합니다: ["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1" |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"}) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CellPoints` · L18–18

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] CellPoints(Drilling.UI.Menu.Menus.CManualInspectionSource, int) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| cell | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | s.Points.Where(p=>p.CellNo==cell&&!p.Masked).GroupBy(p=>p.ShotNo).Select(g=>g.First()).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 18 | s.Points.Where(p=>p.CellNo==cell&&!p.Masked).GroupBy(p=>p.ShotNo).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>.Select<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 18 | s.Points.Where(p=>p.CellNo==cell&&!p.Masked).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int>) |
| 18 | s.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 18 | g.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Where(p=>p.CellNo==cell&&!p.Masked).GroupBy(p=>p.ShotNo).Select(g=>g.First()).ToArray() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Where(p=>p.CellNo==cell&&!p.Masked).GroupBy(p=>p.ShotNo).Select(g=>g.First()) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Where(p=>p.CellNo==cell&&!p.Masked).GroupBy(p=>p.ShotNo) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Where(p=>p.CellNo==cell&&!p.Masked) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.First() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Matrix` · L19–19

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Matrix(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| p | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 19 | f.Review.CreateAllPlan(f.Recipe,p.BeamNo).Points.Single | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Single<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 19 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,f.Review.CreateAllPlan(f.Recipe,p.BeamNo).Points.Single(q=>q.CellNo==p.CellNo&&q.ShotNo==p.ShotNo).PixelCountX) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,p.BeamNo).Points.Single(q=>q.CellNo==p.CellNo&&q.ShotNo==p.ShotNo) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,p.BeamNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Row` · L20–20

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Row(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, double, double) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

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

### LocalFunctionStatement `Stored` · L21–21

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Stored(Program.Fixture, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| file | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |
| p | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | file.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Single<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 21 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Single(r=>r.CellId==p.CellNo&&r.ShotId==Matrix(f,p)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,p) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Send` · L22–23

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:22–23](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L22-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Send(Drilling.UI.Menu.Menus.CManualInspectionController, Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>?, int?, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |
| a | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string>? | None | True / null |
| cell | int? | None | True / 1 |
| edit | System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 23 | c.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:426 |
| 23 | .Invoke | resolved · 동적 구현 선택 가능 | Drilling.UI.Views.CManualInspectionUiRequest System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>.Invoke(Drilling.UI.Views.CManualInspectionUiRequest) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | assignment | 값을 대상에 대입합니다: ExpectedVersion=c.Snapshot.Version |
| 23 | assignment | 값을 대상에 대입합니다: Keys=keys??[] |
| 23 | assignment | 값을 대상에 대입합니다: CurrentCellNo=cell |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys??[],CurrentCellNo=cell} |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.ExecuteAsync(a,edit?.Invoke(r)??r) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(r) |
| 23 | local-declaration | 지역 변수를 선언합니다: var r=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys??[],CurrentCellNo=cell}; |
| 23 | return | 호출자에게 값 또는 제어를 반환합니다: return c.ExecuteAsync(a,edit?.Invoke(r)??r); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: r=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys??[],CurrentCellNo=cell} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Ui` · L24–24

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint Ui(Drilling.UI.Menu.Menus.CManualInspectionController, string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key==key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SameObservation` · L25–28

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:25–28](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L25-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void SameObservation(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| a | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| b | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(a.WorkingJudge==b.WorkingJudge&&a.WorkingXUm==b.WorkingXUm&&a.WorkingYUm==b.WorkingYUm &&a.OriginalJudge==b.OriginalJudge&&a.OriginalXUm==b.OriginalXUm&&a.OriginalYUm==b.OriginalYUm &&a.BaseXUm==b.BaseXUm&&a.BaseYUm… |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Monitor` · L29–42

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:29–42](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L29-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Monitor(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, double?, double?) |
| 접근/수식자 | Private / static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| point | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |
| x | double? | None | False /  |
| y | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 31 | MonitorSta | candidate | OverloadResolutionFailure |
| 33 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | f.Recipe.Parameters.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToDictionary<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string, string>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 36 | CShotCoordinatePlanBuilder.BuildDesignShots(map).Single | resolved | Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>.Single<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>(System.Func<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT, bool>) |
| 36 | CShotCoordinatePlanBuilder.BuildDesignShots | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildDesignShots(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:283 |
| 37 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 39 | True | candidate | OverloadResolutionFailure |
| 39 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | data.ReviewSavedInfoToolTip.Contains | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | await | 비동기 완료를 기다립니다: await MonitorSta(async()=> { var monitor=ShotDetailMonitor(f);SetDisplay(monitor,"_coordinateSelectedCellNo",point.CellNo); var map=f.Recipe.Parameters.ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase); foreach(va |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async()=> { var monitor=ShotDetailMonitor(f);SetDisplay(monitor,"_coordinateSelectedCellNo",point.CellNo); var map=f.Recipe.Parameters.ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase); foreac… |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateSelectedCellNo",point.CellNo) |
| 33 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Recipe.Parameters.ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase) |
| 34 | local-declaration | 지역 변수를 선언합니다: var map=f.Recipe.Parameters.ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: map=f.Recipe.Parameters.ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase) |
| 35 | assignment | 값을 대상에 대입합니다: map[setting.Key]=setting.Value |
| 35 | foreach | 컬렉션 요소를 순회합니다: foreach (var setting in f.SettingRows) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.BuildDesignShots(map).Single(s=>s.CellNo==point.CellNo&&s.CellShotNo==point.ShotNo) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.BuildDesignShots(map) |
| 36 | local-declaration | 지역 변수를 선언합니다: var shot=CShotCoordinatePlanBuilder.BuildDesignShots(map).Single(s=>s.CellNo==point.CellNo&&s.CellShotNo==point.ShotNo); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: shot=CShotCoordinatePlanBuilder.BuildDesignShots(map).Single(s=>s.CellNo==point.CellNo&&s.CellShotNo==point.ShotNo) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateSelectedShotKey",shot.ShotKey) |
| 38 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 38 | local-declaration | 지역 변수를 선언합니다: var data=await BuildMonitorConsistencyData(monitor); |
| 38 | local-declaration | 지역 변수를 선언합니다: var row=data.CalculationRows.Single(r=>r.Key=="REVIEW"); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: data=await BuildMonitorConsistencyData(monitor) |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: row=data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.X=="—"&&row.Y=="—") |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(row,x.Value/1000,y.Value/1000) |
| 39 | else | 앞 조건이 거짓인 경로입니다: else |
| 39 | if | 조건에 따라 분기합니다: if (x is null&#124;&#124;y is null) |
| 40 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.ReviewSavedInfoToolTip.Contains(file.ContentSha256)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoToolTip.Contains(file.ContentSha256) |
| 40 | local-declaration | 지역 변수를 선언합니다: var file=await f.Offsets.LoadLatest("QA"); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: file=await f.Offsets.LoadLatest("QA") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Monitor"]
 N0["L35 foreach"]
 M -->|포함| N0
 N1["L39 else"]
 M -->|포함| N1
 N2["L39 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `GeneratedScript` · L43–76

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:43–76](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L43-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> GeneratedScript(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string) |
| 접근/수식자 | Private / static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| p | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |
| phase | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 45 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 46 | f.Recipe.Parameters.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToDictionary<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string, string>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 49 | CReviewOffsetData.ApplyToParameters | candidate | OverloadResolutionFailure |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | parameters.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, string>.ContainsKey(string) |
| 50 | parameters.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, string>.ContainsKey(string) |
| 51 | typeof(CStationProcess).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 53 | build.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 54 | model.HeadPlans.SelectMany(h=>h.Shots).Single | resolved | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.Single<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool>) |
| 54 | model.HeadPlans.SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.SelectMany<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>(System.Func<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>>) |
| 55 | current.Rows.Single | unresolved | None |
| 55 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | CReviewOffsetData.ToScanner | candidate | OverloadResolutionFailure |
| 57 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 57 | parameters.GetValueOrDefault | resolved | string System.Collections.Generic.IReadOnlyDictionary<string, string>.GetValueOrDefault<string, string>(string, string) |
| 58 | True | candidate | OverloadResolutionFailure |
| 58 | Math.Abs | resolved | double System.Math.Abs(double) |
| 58 | Math.Abs | resolved | double System.Math.Abs(double) |
| 59 | new CAutomation1ScriptFile | resolved | Drilling.File.Script.CAutomation1ScriptFile.CAutomation1ScriptFile(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:30 |
| 59 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 62 | writer.Build | resolved · 동적 구현 선택 가능 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT Drilling.File.Script.CAutomation1ScriptFile.Build(Drilling.Common.Station.ST_PROCESS_MODEL, string, System.Threading.CancellationToken) · Drilling.File/Script/CAutomation1ScriptFile.cs:54 |
| 62 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 63 | System.IO.File.ReadAllLines | resolved | string[] System.IO.File.ReadAllLines(string) |
| 63 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 64 | csv[0].TrimStart('\uFEFF').Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 64 | csv[0].TrimStart | resolved | string string.TrimStart(char) |
| 64 | header.Select((v,i)=>(v,i)).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, int> System.Collections.Generic.IEnumerable<(string v, int i)>.ToDictionary<(string v, int i), string, int>(System.Func<(string v, int i), string>, System.Func<(string v, int i), int>, System.Collections.Generic.IEqualityComparer<string>?) |
| 64 | header.Select | resolved | System.Collections.Generic.IEnumerable<(string v, int i)> System.Collections.Generic.IEnumerable<string>.Select<string, (string v, int i)>(System.Func<string, int, (string v, int i)>) |
| 65 | csv.Skip(1).Select(l=>l.Split(',')).Single | resolved | string[] System.Collections.Generic.IEnumerable<string[]>.Single<string[]>(System.Func<string[], bool>) |
| 65 | csv.Skip(1).Select | resolved | System.Collections.Generic.IEnumerable<string[]> System.Collections.Generic.IEnumerable<string>.Select<string, string[]>(System.Func<string, string[]>) |
| 65 | csv.Skip | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Skip<string>(int) |
| 65 | l.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 65 | point.CellNo.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 66 | point.GroupRow.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 66 | point.GroupColumn.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | Math.Abs | resolved | double System.Math.Abs(double) |
| 68 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Math.Abs | resolved | double System.Math.Abs(double) |
| 68 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Math.Abs | resolved | double System.Math.Abs(double) |
| 69 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Math.Abs | resolved | double System.Math.Abs(double) |
| 69 | Number | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | output.HeadScripts.Single | resolved | Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.Single<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>(System.Func<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, bool>) |
| 70 | System.IO.File.ReadAllLines | resolved | string[] System.IO.File.ReadAllLines(string) |
| 72 | True | candidate | OverloadResolutionFailure |
| 72 | script.Contains | resolved | bool System.ReadOnlySpan<string>.Contains<string>(string) |
| 72 | Value | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Value | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | True | candidate | OverloadResolutionFailure |
| 73 | model.HeadPlans.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.Sum<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>(System.Func<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, int>) |
| 73 | output.HeadScripts.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.All<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>(System.Func<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, bool>) |
| 73 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 45 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 45 | local-declaration | 지역 변수를 선언합니다: var current=await f.Offsets.LoadLatest("QA"); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: current=await f.Offsets.LoadLatest("QA") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Recipe.Parameters.ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase) |
| 46 | local-declaration | 지역 변수를 선언합니다: var parameters=f.Recipe.Parameters.ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: parameters=f.Recipe.Parameters.ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase) |
| 47 | assignment | 값을 대상에 대입합니다: parameters[setting.Key]=setting.Value |
| 47 | foreach | 컬렉션 요소를 순회합니다: foreach (var setting in f.SettingRows) |
| 48 | assignment | 값을 대상에 대입합니다: parameters["CELL77_Z99_REVIEW_OFFSET_X"]="999" |
| 48 | assignment | 값을 대상에 대입합니다: parameters["CELL77_Z99_REVIEW_OFFSET_Y"]="999" |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ApplyToParameters(parameters,current) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!parameters.ContainsKey("CELL77_Z99_REVIEW_OFFSET_X")&&!parameters.ContainsKey("CELL77_Z99_REVIEW_OFFSET_Y")) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.ContainsKey("CELL77_Z99_REVIEW_OFFSET_X") |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.ContainsKey("CELL77_Z99_REVIEW_OFFSET_Y") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CStationProcess).GetMethod("BuildProcessModel",BindingFlags.Static&#124;BindingFlags.NonPublic) |
| 51 | local-declaration | 지역 변수를 선언합니다: var build=typeof(CStationProcess).GetMethod("BuildProcessModel",BindingFlags.Static&#124;BindingFlags.NonPublic)!; |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: build=typeof(CStationProcess).GetMethod("BuildProcessModel",BindingFlags.Static&#124;BindingFlags.NonPublic)! |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: build.Invoke(null,["CSV-TEXT-QA","QA","SYNTHETIC-"+phase,"SYNTHETIC",parameters]) |
| 53 | local-declaration | 지역 변수를 선언합니다: var model=(ST_PROCESS_MODEL)build.Invoke(null,["CSV-TEXT-QA","QA","SYNTHETIC-"+phase,"SYNTHETIC",parameters])!; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: model=(ST_PROCESS_MODEL)build.Invoke(null,["CSV-TEXT-QA","QA","SYNTHETIC-"+phase,"SYNTHETIC",parameters])! |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: model.HeadPlans.SelectMany(h=>h.Shots).Single(s=>s.CellNo==p.CellNo&&s.CellShotNo==p.ShotNo) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: model.HeadPlans.SelectMany(h=>h.Shots) |
| 54 | local-declaration | 지역 변수를 선언합니다: var point=model.HeadPlans.SelectMany(h=>h.Shots).Single(s=>s.CellNo==p.CellNo&&s.CellShotNo==p.ShotNo); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: point=model.HeadPlans.SelectMany(h=>h.Shots).Single(s=>s.CellNo==p.CellNo&&s.CellShotNo==p.ShotNo) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Rows.Single(r=>r.CellId==p.CellNo&&r.ShotId==Matrix(f,p)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,p) |
| 55 | local-declaration | 지역 변수를 선언합니다: var row=current.Rows.Single(r=>r.CellId==p.CellNo&&r.ShotId==Matrix(f,p)); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: row=current.Rows.Single(r=>r.CellId==p.CellNo&&r.ShotId==Matrix(f,p)) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ToScanner(parameters,point.HeadNo,row.ReviewOffsetX,row.ReviewOffsetY,row.IsDesignCoordinate) |
| 56 | local-declaration | 지역 변수를 선언합니다: var review=CReviewOffsetData.ToScanner(parameters,point.HeadNo,row.ReviewOffsetX,row.ReviewOffsetY,row.IsDesignCoordinate); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: review=CReviewOffsetData.ToScanner(parameters,point.HeadNo,row.ReviewOffsetX,row.ReviewOffsetY,row.IsDesignCoordinate) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(parameters.GetValueOrDefault("REVIEW_OFFSET_SCALE","100"),CultureInfo.InvariantCulture) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.GetValueOrDefault("REVIEW_OFFSET_SCALE","100") |
| 57 | local-declaration | 지역 변수를 선언합니다: var scale=double.Parse(parameters.GetValueOrDefault("REVIEW_OFFSET_SCALE","100"),CultureInfo.InvariantCulture)/100; |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: scale=double.Parse(parameters.GetValueOrDefault("REVIEW_OFFSET_SCALE","100"),CultureInfo.InvariantCulture)/100 |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Math.Abs(point.ReviewOffsetX-review.X*scale)<1e-10&&Math.Abs(point.ReviewOffsetY-review.Y*scale)<1e-10) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.ReviewOffsetX-review.X*scale) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.ReviewOffsetY-review.Y*scale) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutomation1ScriptFile(Path.Combine(f.Root,"GeneratedTextOnly",phase)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"GeneratedTextOnly",phase) |
| 59 | local-declaration | 지역 변수를 선언합니다: var writer=new CAutomation1ScriptFile(Path.Combine(f.Root,"GeneratedTextOnly",phase)); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CAutomation1ScriptFile(Path.Combine(f.Root,"GeneratedTextOnly",phase)) |
| 60 | foreach | 컬렉션 요소를 순회합니다: foreach (var mode in new[]{"Standard","BufferedRun","ManualMOF/Standard","ManualMOF/Buffered"}) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: writer.Build(model,mode) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(output.FilePath) |
| 62 | local-declaration | 지역 변수를 선언합니다: var output=writer.Build(model,mode); |
| 62 | local-declaration | 지역 변수를 선언합니다: var directory=Path.GetDirectoryName(output.FilePath)!; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: output=writer.Build(model,mode) |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: directory=Path.GetDirectoryName(output.FilePath)! |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllLines(Path.Combine(directory,CAutomation1ScriptFile.ProcessShotCoordinateCsvFileName)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory,CAutomation1ScriptFile.ProcessShotCoordinateCsvFileName) |
| 63 | local-declaration | 지역 변수를 선언합니다: var csv=System.IO.File.ReadAllLines(Path.Combine(directory,CAutomation1ScriptFile.ProcessShotCoordinateCsvFileName)); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: csv=System.IO.File.ReadAllLines(Path.Combine(directory,CAutomation1ScriptFile.ProcessShotCoordinateCsvFileName)) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv[0].TrimStart('\uFEFF').Split(',') |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv[0].TrimStart('\uFEFF') |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: header.Select((v,i)=>(v,i)).ToDictionary(t=>t.v,t=>t.i,StringComparer.Ordinal) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: header.Select((v,i)=>(v,i)) |
| 64 | local-declaration | 지역 변수를 선언합니다: var header=csv[0].TrimStart('\uFEFF').Split(','); |
| 64 | local-declaration | 지역 변수를 선언합니다: var cols=header.Select((v,i)=>(v,i)).ToDictionary(t=>t.v,t=>t.i,StringComparer.Ordinal); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: header=csv[0].TrimStart('\uFEFF').Split(',') |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: cols=header.Select((v,i)=>(v,i)).ToDictionary(t=>t.v,t=>t.i,StringComparer.Ordinal) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Skip(1).Select(l=>l.Split(',')) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Skip(1) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: l.Split(',') |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.CellNo.ToString(CultureInfo.InvariantCulture) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Skip(1).Select(l=>l.Split(',')).Single(r=>r[cols["CellNo"]]==point.CellNo.ToString(CultureInfo.InvariantCulture) &&r[cols["ShotRowNo"]]==point.GroupRow.ToString(CultureInfo.InvariantCulture)&&r[cols["ShotColNo"]]==po… |
| 65 | local-declaration | 지역 변수를 선언합니다: var line=csv.Skip(1).Select(l=>l.Split(',')).Single(r=>r[cols["CellNo"]]==point.CellNo.ToString(CultureInfo.InvariantCulture) &&r[cols["ShotRowNo"]]==point.GroupRow.ToString(CultureInfo.InvariantCulture)&&r[cols["ShotColNo"]]==poi |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: line=csv.Skip(1).Select(l=>l.Split(',')).Single(r=>r[cols["CellNo"]]==point.CellNo.ToString(CultureInfo.InvariantCulture) &&r[cols["ShotRowNo"]]==point.GroupRow.ToString(CultureInfo.InvariantCulture)&&r[cols["ShotColNo"]]==point.G |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.GroupRow.ToString(CultureInfo.InvariantCulture) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.GroupColumn.ToString(CultureInfo.InvariantCulture) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(Number("ReviewOffsetX")-point.ReviewOffsetX) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number("ReviewOffsetX") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(Number("ReviewOffsetY")-point.ReviewOffsetY) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number("ReviewOffsetY") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Math.Abs(Number("ReviewOffsetX")-point.ReviewOffsetX)<.00000051&&Math.Abs(Number("ReviewOffsetY")-point.ReviewOffsetY)<.00000051 &&Math.Abs(Number("ScannerGx")-point.ScannerGx)<.00000051&&Math.Abs(Number("ScannerGy"… |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(Number("ScannerGx")-point.ScannerGx) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number("ScannerGx") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(Number("ScannerGy")-point.ScannerGy) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number("ScannerGy") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.HeadScripts.Single(h=>h.HeadNo==point.HeadNo) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllLines(head.FilePath) |
| 70 | local-declaration | 지역 변수를 선언합니다: var head=output.HeadScripts.Single(h=>h.HeadNo==point.HeadNo); |
| 70 | local-declaration | 지역 변수를 선언합니다: var script=System.IO.File.ReadAllLines(head.FilePath); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: head=output.HeadScripts.Single(h=>h.HeadNo==point.HeadNo) |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: script=System.IO.File.ReadAllLines(head.FilePath) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(script.Contains($"MoveRapid([GX,GY], [{Value(point.ScannerGx)},{Value(point.ScannerGy)}])")) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: script.Contains($"MoveRapid([GX,GY], [{Value(point.ScannerGx)},{Value(point.ScannerGy)}])") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(point.ScannerGx) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(point.ScannerGy) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(output.TotalShots==model.HeadPlans.Sum(h=>h.Shots.Count)&&output.HeadScripts.All(h=>System.IO.File.Exists(h.FilePath))) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: model.HeadPlans.Sum(h=>h.Shots.Count) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.HeadScripts.All(h=>System.IO.File.Exists(h.FilePath)) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(h.FilePath) |
| 75 | return | 호출자에게 값 또는 제어를 반환합니다: return point; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GeneratedScript"]
 N0["L47 foreach"]
 M -->|포함| N0
 N1["L60 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Number` · L67–67

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Number(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 67 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(line[cols[key]],CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Value` · L71–71

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Value(double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:328:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 71 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.######",CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Responses` · L230–230

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:230–230](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L230-L230)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, (string Judge, double X, double Y)> Program.ReplacementCsvSeam.Responses |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, (string Judge, double X, double Y)> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 230 | new | resolved | System.Collections.Generic.Dictionary<string, (string Judge, double X, double Y)>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 230 | variable-initializer | 변수의 초기값을 지정합니다: Responses=new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L231–231

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:231–231](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L231-L231)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.ReplacementCsvSeam.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L231–231

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:231–231](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L231-L231)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.ReplacementCsvSeam.StateDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSavedValues` · L232–232

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L232-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Program.ReplacementCsvSeam.LastSavedValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ConsumedMeasurements` · L233–233

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:233–233](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L233-L233)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Program.ReplacementCsvSeam.ConsumedMeasurements |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ImportedInitializedOffsetKeys` · L234–234

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L234-L234)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<string> Program.ReplacementCsvSeam.ImportedInitializedOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ImportedOffsetDescription` · L235–235

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:235–235](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L235-L235)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.ReplacementCsvSeam.ImportedOffsetDescription |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAsync` · L236–236

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L236-L236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.ReplacementCsvSeam.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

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
| 236 | inner.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.LoadAsync(path,token,keys) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L237–237

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L237-L237)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.ReplacementCsvSeam.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 237 | inner.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.EnsureCurrentAsync(s,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSavedOffsetSnapshotAsync` · L238–238

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L238-L238)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.ReplacementCsvSeam.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 238 | inner.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.ReadSavedOffsetSnapshotAsync(s,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ImportOffsetBundleAsync` · L239–239

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:239–239](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L239-L239)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Program.ReplacementCsvSeam.ImportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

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
| 239 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,path,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardOperation` · L240–240

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L240-L240)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.ReplacementCsvSeam.GuardOperation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 240 | inner.GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.GuardOperation() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L240–240

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L240-L240)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.ReplacementCsvSeam.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L241–242

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:241–242](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L241-L242)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.ReplacementCsvSeam.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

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
| 242 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 242 | s.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 242 | Responses.GetValueOrDefault | resolved | (string, double, double) System.Collections.Generic.IReadOnlyDictionary<string, (string, double, double)>.GetValueOrDefault<string, (string, double, double)>(string, (string, double, double)) |
| 242 | new ST_MANUAL_MEASUREMENT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 242 | Task.FromResult | resolved | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> System.Threading.Tasks.Task.FromResult<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>(Drilling.UI.Menu.Menus.CManualInspectionMeasurement) |
| 242 | new CManualInspectionMeasurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 242 | assignment | 값을 대상에 대입합니다: RawData="Synthetic raw deviation; never device data" |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Single(p=>p.Key==key) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Responses.GetValueOrDefault(key,("OK",3d,1d)) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_MEASUREMENT(r.Item1,r.Item2,r.Item3,"REPLACEMENT-RAW-"+key,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic raw deviation; never device data"} |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(new CManualInspectionMeasurement(key,raw,p.XMm,p.YMm)) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionMeasurement(key,raw,p.XMm,p.YMm) |
| 242 | local-declaration | 지역 변수를 선언합니다: var p=s.Points.Single(p=>p.Key==key); |
| 242 | local-declaration | 지역 변수를 선언합니다: var r=Responses.GetValueOrDefault(key,("OK",3d,1d)); |
| 242 | local-declaration | 지역 변수를 선언합니다: var raw=new ST_MANUAL_MEASUREMENT(r.Item1,r.Item2,r.Item3,"REPLACEMENT-RAW-"+key,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic raw deviation; never device data"}; |
| 242 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.FromResult(new CManualInspectionMeasurement(key,raw,p.XMm,p.YMm)); |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: p=s.Points.Single(p=>p.Key==key) |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: r=Responses.GetValueOrDefault(key,("OK",3d,1d)) |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: raw=new ST_MANUAL_MEASUREMENT(r.Item1,r.Item2,r.Item3,"REPLACEMENT-RAW-"+key,s.Context.RecipeId,s.Context.RunId,s.Context.CoordinateSignature){RawData="Synthetic raw deviation; never device data"} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L243–243

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:243–243](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L243-L243)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.ReplacementCsvSeam.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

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
| 243 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException("No equipment in this CSV seam") |
| 243 | throw | 예외를 발생/전달합니다: throw new NotSupportedException("No equipment in this CSV seam") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L244–244

[tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L244-L244)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Program.ReplacementCsvSeam.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:26118:ClassDeclaration |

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
| 244 | inner.SaveAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.SaveAsync(s,values,identity,rows,token,consumed) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
