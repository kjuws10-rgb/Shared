# tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | ce01bdbb9b227c24c4c676405dd9f5cff7dc209b9e68f39cb0b0fb58bc3c3110 |
| 파일 분류 | code |
| 원본 크기/행 | 9,922 bytes / 94 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/e25a31fb09e5e19b822d.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 5–94 | Program |
| ControllerCsvBackend | ClassDeclaration | 77–93 | ControllerCsvBackend:IManualInspectionBackend |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunCellCsvWorkflowChecks | MethodDeclaration | L7–75 | System.Threading.Tasks.Task Program.RunCellCsvWorkflowChecks() |
| TwoCells | LocalFunctionStatement | L9–12 | (Program.FakeBackend Fake, Drilling.UI.Menu.Menus.CManualInspectionController Controller) TwoCells() |
| IsSimulation | PropertyDeclaration | L79–79 | bool Program.ControllerCsvBackend.IsSimulation |
| StateDirectory | PropertyDeclaration | L79–79 | string Program.ControllerCsvBackend.StateDirectory |
| CsvExports | FieldDeclaration | L79–79 | int Program.ControllerCsvBackend.CsvExports |
| FailExport | FieldDeclaration | L79–79 | bool Program.ControllerCsvBackend.FailExport |
| ExportPath | FieldDeclaration | L79–79 | string? Program.ControllerCsvBackend.ExportPath |
| ImportPath | FieldDeclaration | L79–79 | string? Program.ControllerCsvBackend.ImportPath |
| ImportedOffsetDescription | PropertyDeclaration | L80–80 | string Program.ControllerCsvBackend.ImportedOffsetDescription |
| LoadAsync | MethodDeclaration | L81–81 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.ControllerCsvBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| EnsureCurrentAsync | MethodDeclaration | L82–82 | System.Threading.Tasks.Task Program.ControllerCsvBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ReadSavedOffsetSnapshotAsync | MethodDeclaration | L83–84 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.ControllerCsvBackend.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ExportCurrentOffsetCsvAsync | MethodDeclaration | L85–86 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.ControllerCsvBackend.ExportCurrentOffsetCsvAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken, bool) |
| ImportOffsetBundleAsync | MethodDeclaration | L87–88 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Program.ControllerCsvBackend.ImportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| GuardOperation | MethodDeclaration | L89–89 | void Program.ControllerCsvBackend.GuardOperation() |
| Stop | MethodDeclaration | L89–89 | void Program.ControllerCsvBackend.Stop() |
| ExecutePointAsync | MethodDeclaration | L90–90 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.ControllerCsvBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L91–91 | System.Threading.Tasks.Task Program.ControllerCsvBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| SaveAsync | MethodDeclaration | L92–92 | System.Threading.Tasks.Task<string> Program.ControllerCsvBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunCellCsvWorkflowChecks` · L7–75

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7–75](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L7-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunCellCsvWorkflowChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:107:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | Check | candidate | OverloadResolutionFailure |
| 15 | TwoCells | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 15 | True | candidate | OverloadResolutionFailure |
| 16 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 16 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | True | candidate | OverloadResolutionFailure |
| 17 | f.SavedConsumption.Select(p=>p.Key).ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 17 | f.SavedConsumption.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 17 | f.SavedConsumption.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Select<System.Collections.Generic.KeyValuePair<string, string>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>) |
| 18 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 18 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 19 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 19 | True | candidate | OverloadResolutionFailure |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 21 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | True | candidate | OverloadResolutionFailure |
| 23 | Check | candidate | OverloadResolutionFailure |
| 25 | TwoCells | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 26 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | True | candidate | OverloadResolutionFailure |
| 29 | Check | candidate | OverloadResolutionFailure |
| 31 | TwoCells | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | f.Source.Points.Select(p=>p.CellNo==1?p with{Judge="NG"}:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 31 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 31 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 32 | True | candidate | OverloadResolutionFailure |
| 32 | c.Snapshot.CellBulkSummaryTexts[1].Contains | resolved | bool string.Contains(string) |
| 33 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 35 | Check | candidate | OverloadResolutionFailure |
| 37 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 37 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 37 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 37 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 37 | c.EnsureLoaded | unresolved | None |
| 38 | c.Snapshot.Points.Single | unresolved | None |
| 38 | True | candidate | OverloadResolutionFailure |
| 39 | Do | candidate | OverloadResolutionFailure |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | Do | candidate | OverloadResolutionFailure |
| 41 | Near | candidate | OverloadResolutionFailure |
| 41 | c.Snapshot.Points.Single | unresolved | None |
| 41 | Near | candidate | OverloadResolutionFailure |
| 42 | True | candidate | OverloadResolutionFailure |
| 43 | Throws | candidate | OverloadResolutionFailure |
| 43 | Do | candidate | OverloadResolutionFailure |
| 43 | True | candidate | OverloadResolutionFailure |
| 45 | Check | candidate | OverloadResolutionFailure |
| 47 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | new ControllerCsvBackend | candidate | OverloadResolutionFailure |
| 47 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 47 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 47 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | c.Snapshot.CandidateRows.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 48 | System.IO.Path.Combine | candidate | OverloadResolutionFailure |
| 49 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | c.Snapshot.CandidateRows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 51 | True | candidate | OverloadResolutionFailure |
| 51 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 53 | Check | candidate | OverloadResolutionFailure |
| 55 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | new ControllerCsvBackend | candidate | OverloadResolutionFailure |
| 55 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 55 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 56 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | True | candidate | OverloadResolutionFailure |
| 57 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | True | candidate | OverloadResolutionFailure |
| 60 | Check | candidate | OverloadResolutionFailure |
| 62 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Saved | candidate | OverloadResolutionFailure |
| 62 | System.IO.Path.Combine | candidate | OverloadResolutionFailure |
| 63 | typeof(CManualInspectionController).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 64 | factory.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 65 | dialog.Filter.Contains | unresolved | None |
| 65 | dialog.DefaultExt.TrimStart | unresolved | None |
| 66 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 67 | True | candidate | OverloadResolutionFailure |
| 69 | Check | candidate | OverloadResolutionFailure |
| 71 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | new ControllerCsvBackend | candidate | OverloadResolutionFailure |
| 71 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 71 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 72 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | True | candidate | OverloadResolutionFailure |
| 73 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | await | 비동기 완료를 기다립니다: await Check("bulk_current_cell_applies_all_its_points_even_if_request_selection_is_other_cell",async()=> { var(f,c)=TwoCells();await c.EnsureLoaded();True(c.Snapshot.CellBulkEligibleCounts[1]==2&&c.Snapshot.CellBulkEligibleCounts[ |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_current_cell_applies_all_its_points_even_if_request_selection_is_other_cell",async()=> { var(f,c)=TwoCells();await c.EnsureLoaded();True(c.Snapshot.CellBulkEligibleCounts[1]==2&&c.Snapshot.CellBulkEligibleCou… |
| 15 | assignment | 값을 대상에 대입합니다: var(f,c)=TwoCells() |
| 15 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CellBulkEligibleCounts[1]==2&&c.Snapshot.CellBulkEligibleCounts[2]==1) |
| 16 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 16 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P3"],r=>r with{CurrentCellNo=1}) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P3"],r=>r with{CurrentCellNo=1}) |
| 16 | local-declaration | 지역 변수를 선언합니다: var other=c.Snapshot.Points.Single(p=>p.Key=="P3"); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: other=c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Executed.Count==0&&f.SavedConsumption.Select(p=>p.Key).ToHashSet().SetEquals(["P1","P2"])) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SavedConsumption.Select(p=>p.Key).ToHashSet().SetEquals(["P1","P2"]) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SavedConsumption.Select(p=>p.Key).ToHashSet() |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SavedConsumption.Select(p=>p.Key) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm,3) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm,1) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(after.BaseXUm==other.BaseXUm&&after.OriginalXUm==other.OriginalXUm&&after.WorkingXUm==other.WorkingXUm) |
| 19 | local-declaration | 지역 변수를 선언합니다: var after=c.Snapshot.Points.Single(p=>p.Key=="P3"); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: after=c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CellBulkEligibleCounts[1]==0&&c.Snapshot.CellBulkEligibleCounts[2]==1&&c.Snapshot.StatusText.Contains("Cell #1")) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("Cell #1") |
| 21 | assignment | 값을 대상에 대입합니다: CurrentCellNo=2 |
| 21 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=2}) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=2}) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==2&&c.Snapshot.CellBulkEligibleCounts[2]==0) |
| 23 | await | 비동기 완료를 기다립니다: await Check("bulk_requires_explicit_existing_positive_cell_and_never_infers_focus_or_selection",async()=> { var(f,c)=TwoCells();await c.EnsureLoaded();foreach(var cell in new int?[]{null,0,-1,99}) await Throws(()=>Do(c,EN_MANUAL_I |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_requires_explicit_existing_positive_cell_and_never_infers_focus_or_selection",async()=> { var(f,c)=TwoCells();await c.EnsureLoaded();foreach(var cell in new int?[]{null,0,-1,99}) await Throws(()=>Do(c,EN_MANU… |
| 25 | assignment | 값을 대상에 대입합니다: var(f,c)=TwoCells() |
| 25 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 25 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in new int?[]{null,0,-1,99}) |
| 26 | assignment | 값을 대상에 대입합니다: CurrentCellNo=cell |
| 26 | assignment | 값을 대상에 대입합니다: FocusKey="P1" |
| 26 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1"],r=>r with{CurrentCellNo=cell,FocusKey="P1"})) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1"],r=>r with{CurrentCellNo=cell,FocusKey="P1"})) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1"],r=>r with{CurrentCellNo=cell,FocusKey="P1"}) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Executed.Count==0&&c.Snapshot.CandidateRows.Count==0&&c.Snapshot.CellBulkEligibleCounts[1]==2) |
| 29 | await | 비동기 완료를 기다립니다: await Check("bulk_empty_current_cell_does_not_apply_another_eligible_cell",async()=> { var(f,c)=TwoCells();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.CellNo==1?p with{Judge="NG"}:p).ToArray()};await c.EnsureLoaded() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_empty_current_cell_does_not_apply_another_eligible_cell",async()=> { var(f,c)=TwoCells();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.CellNo==1?p with{Judge="NG"}:p).ToArray()};await c.EnsureLoad… |
| 31 | assignment | 값을 대상에 대입합니다: var(f,c)=TwoCells() |
| 31 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.CellNo==1?p with{Judge="NG"}:p).ToArray()} |
| 31 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.CellNo==1?p with{Judge="NG"}:p).ToArray() |
| 31 | assignment | 값을 대상에 대입합니다: Judge="NG" |
| 31 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.CellNo==1?p with{Judge="NG"}:p).ToArray() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.CellNo==1?p with{Judge="NG"}:p) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 31 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.CellNo==1?p with{Judge="NG"}:p |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CellBulkEligibleCounts[1]==0&&c.Snapshot.CellBulkEligibleCounts[2]==1&&c.Snapshot.CellBulkSummaryTexts[1].Contains("NG 2")) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CellBulkSummaryTexts[1].Contains("NG 2") |
| 33 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 33 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=1})) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=1})) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=1}) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.Points.All(p=>p.BaseXUm==0)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.BaseXUm==0) |
| 35 | await | 비동기 완료를 기다립니다: await Check("representative_residual_adds_once_to_each_nonzero_target_and_repeated_copy_does_not_save_twice",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)},{" |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("representative_residual_adds_once_to_each_nonzero_target_and_repeated_copy_does_not_save_twice",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)… |
| 37 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 37 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)},{"P2",new(20,5)},{"P3",new(0,0)}}} |
| 37 | assignment | 값을 대상에 대입합니다: Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)},{"P2",new(20,5)},{"P3",new(0,0)}} |
| 37 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)},{"P2",new(20,5)},{"P3",new(0,0)}} |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0,0) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(reference.ReferenceFinalXUm==3&&reference.ReferenceFinalYUm==-1) |
| 38 | local-declaration | 지역 변수를 선언합니다: var reference=c.Snapshot.Points.Single(p=>p.Key=="P1"); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: reference=c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 39 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 39 | assignment | 값을 대상에 대입합니다: Reason="copy residual into target working state" |
| 39 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="copy residual into target working state"}) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="copy residual into target working state"}) |
| 40 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Source.Values["P2"].XUm==20) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm,23) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(f.Source.Values["P2"].YUm,4) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Source.Values["P2"].XUm==23&&f.Source.Values["P2"].XUm!=33&&f.Source.Values["P2"].XUm!=13) |
| 43 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 43 | assignment | 값을 대상에 대입합니다: Reason="same residual already used" |
| 43 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="same residual already used"})) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="same residual already used"})) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="same residual already used"}) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 45 | await | 비동기 완료를 기다립니다: await Check("current_offset_csv_export_uses_latest_saved_api_and_preserves_pending_init_draft",async()=> { var(f,_)=Fixture();var b=new ControllerCsvBackend(f);var c=new CManualInspectionController(b);await c.EnsureLoaded();await  |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("current_offset_csv_export_uses_latest_saved_api_and_preserves_pending_init_draft",async()=> { var(f,_)=Fixture();var b=new ControllerCsvBackend(f);var c=new CManualInspectionController(b);await c.EnsureLoaded();aw… |
| 47 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 47 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 47 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ControllerCsvBackend(f) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 47 | local-declaration | 지역 변수를 선언합니다: var b=new ControllerCsvBackend(f); |
| 47 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: b=new ControllerCsvBackend(f) |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.ToArray() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.Path.Combine(f.StateDirectory,"saved_export.csv") |
| 48 | local-declaration | 지역 변수를 선언합니다: var candidate=c.Snapshot.CandidateRows.ToArray(); |
| 48 | local-declaration | 지역 변수를 선언합니다: var guards=f.Guards; |
| 48 | local-declaration | 지역 변수를 선언합니다: var file=System.IO.Path.Combine(f.StateDirectory,"saved_export.csv"); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: candidate=c.Snapshot.CandidateRows.ToArray() |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: guards=f.Guards |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: file=System.IO.Path.Combine(f.StateDirectory,"saved_export.csv") |
| 49 | assignment | 값을 대상에 대입합니다: ResultPath=file |
| 49 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv,[],r=>r with{ResultPath=file}) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv,[],r=>r with{ResultPath=file}) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.CsvExports==1&&b.ExportPath==file&&c.Snapshot.IsOffsetEditPending&&c.Snapshot.CandidateRows.SequenceEqual(candidate)&&f.Saves==0&&f.Guards==guards&&f.Executed.Count==0) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.SequenceEqual(candidate) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.StatusText.Contains("미저장 작업값")&&c.Snapshot.FinalOffsetRevisionId==f.Source.Context.RevisionId) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("미저장 작업값") |
| 53 | await | 비동기 완료를 기다립니다: await Check("current_offset_csv_export_cancel_or_failure_does_not_mutate_model_or_saved_confirmation",async()=> { var(f,_)=Fixture();var b=new ControllerCsvBackend(f);var c=new CManualInspectionController(b);await c.EnsureLoaded() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("current_offset_csv_export_cancel_or_failure_does_not_mutate_model_or_saved_confirmation",async()=> { var(f,_)=Fixture();var b=new ControllerCsvBackend(f);var c=new CManualInspectionController(b);await c.EnsureLoad… |
| 55 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 55 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,ext)=>{filter=ext;return null;} |
| 55 | assignment | 값을 대상에 대입합니다: filter=ext |
| 55 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ControllerCsvBackend(f) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 55 | local-declaration | 지역 변수를 선언합니다: var b=new ControllerCsvBackend(f); |
| 55 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 55 | local-declaration | 지역 변수를 선언합니다: string? filter=null; |
| 55 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: b=new ControllerCsvBackend(f) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: filter=null |
| 56 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(filter=="csv"&&b.CsvExports==0&&f.Saves==0) |
| 57 | assignment | 값을 대상에 대입합니다: b.FailExport=true |
| 57 | assignment | 값을 대상에 대입합니다: ResultPath="rejected.csv" |
| 57 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv,[],r=>r with{ResultPath="rejected.csv"})) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv,[],r=>r with{ResultPath="rejected.csv"})) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv,[],r=>r with{ResultPath="rejected.csv"}) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Executed.Count==0&&c.Snapshot.HasFinalOffsetSnapshot&&c.Snapshot.LastSaveVerificationCode=="NONE"&&!c.IsBusy) |
| 60 | await | 비동기 완료를 기다립니다: await Check("native_offset_csv_dialog_defaults_to_current_directory_safe_export_name_and_explicit_overwrite_prompt_without_showing_dialog",async()=> { var(f,_)=Fixture();var saved=Saved(f.Source,"CURRENT",0) with{FilePath=System.I |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_offset_csv_dialog_defaults_to_current_directory_safe_export_name_and_explicit_overwrite_prompt_without_showing_dialog",async()=> { var(f,_)=Fixture();var saved=Saved(f.Source,"CURRENT",0) with{FilePath=Syst… |
| 62 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 62 | assignment | 값을 대상에 대입합니다: FilePath=System.IO.Path.Combine(f.StateDirectory,"20261124_120000_reviewoffset.csv") |
| 62 | assignment | 값을 대상에 대입합니다: FileName="20261124_120000_reviewoffset.csv" |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"CURRENT",0) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.Path.Combine(f.StateDirectory,"20261124_120000_reviewoffset.csv") |
| 62 | local-declaration | 지역 변수를 선언합니다: var saved=Saved(f.Source,"CURRENT",0) with{FilePath=System.IO.Path.Combine(f.StateDirectory,"20261124_120000_reviewoffset.csv"),FileName="20261124_120000_reviewoffset.csv"}; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: saved=Saved(f.Source,"CURRENT",0) with{FilePath=System.IO.Path.Combine(f.StateDirectory,"20261124_120000_reviewoffset.csv"),FileName="20261124_120000_reviewoffset.csv"} |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionController).GetMethod("CreateCurrentOffsetCsvSaveDialog",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Static) |
| 63 | local-declaration | 지역 변수를 선언합니다: var factory=typeof(CManualInspectionController).GetMethod("CreateCurrentOffsetCsvSaveDialog",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Static)!; |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: factory=typeof(CManualInspectionController).GetMethod("CreateCurrentOffsetCsvSaveDialog",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Static)! |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: factory.Invoke(null,[saved]) |
| 64 | local-declaration | 지역 변수를 선언합니다: var dialog=(Microsoft.Win32.SaveFileDialog)factory.Invoke(null,[saved])!; |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: dialog=(Microsoft.Win32.SaveFileDialog)factory.Invoke(null,[saved])! |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.Filter.Contains("*.csv") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.DefaultExt.TrimStart('.') |
| 65 | if | 조건에 따라 분기합니다: if (dialog.InitialDirectory!=f.StateDirectory&#124;&#124;dialog.FileName!="20261124_120000_reviewoffset_export.csv"&#124;&#124;!dialog.Filter.Contains("*.csv")&#124;&#124;dialog.DefaultExt.TrimStart('.')!="csv"&#124;&#124;!dialog.AddExtension&#124;&#124;!dialog.OverwritePro…) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"CSV dialog defaults mismatch: dir={dialog.InitialDirectory}, file={dialog.FileName}, ext={dialog.DefaultExt}, add={dialog.AddExtension}, overwrite={dialog.OverwritePrompt}") |
| 66 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"CSV dialog defaults mismatch: dir={dialog.InitialDirectory}, file={dialog.FileName}, ext={dialog.DefaultExt}, add={dialog.AddExtension}, overwrite={dialog.OverwritePrompt}"); |
| 67 | await | 비동기 완료를 기다립니다: await Task.CompletedTask |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Executed.Count==0) |
| 69 | await | 비동기 완료를 기다립니다: await Check("combined_offset_import_entry_accepts_csv_and_surfaces_unsigned_model_draft_explanation",async()=> { var(f,_)=Fixture();var b=new ControllerCsvBackend(f);var c=new CManualInspectionController(b);await c.EnsureLoaded(); |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("combined_offset_import_entry_accepts_csv_and_surfaces_unsigned_model_draft_explanation",async()=> { var(f,_)=Fixture();var b=new ControllerCsvBackend(f);var c=new CManualInspectionController(b);await c.EnsureLoade… |
| 71 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 71 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ControllerCsvBackend(f) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 71 | local-declaration | 지역 변수를 선언합니다: var b=new ControllerCsvBackend(f); |
| 71 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 71 | local-declaration | 지역 변수를 선언합니다: string? chooserKind=null; |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: b=new ControllerCsvBackend(f) |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: chooserKind=null |
| 72 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,kind)=>{chooserKind=kind;return "external.csv";} |
| 72 | assignment | 값을 대상에 대입합니다: chooserKind=kind |
| 72 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle) |
| 72 | return | 호출자에게 값 또는 제어를 반환합니다: return "external.csv"; |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(chooserKind=="offset"&&b.ImportPath=="external.csv"&&c.Snapshot.IsOffsetEditPending&&c.Snapshot.StatusText.Contains("모델 정보 없음")&&f.Saves==0&&f.Executed.Count==0) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("모델 정보 없음") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunCellCsvWorkflowChecks"]
 N0["L25 foreach"]
 M -->|포함| N0
 N1["L65 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `TwoCells` · L9–12

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:9–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L9-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Program.FakeBackend Fake, Drilling.UI.Menu.Menus.CManualInspectionController Controller) TwoCells() |
| 접근/수식자 | Private / static |
| 반환/값 타입 | (Program.FakeBackend Fake, Drilling.UI.Menu.Menus.CManualInspectionController Controller) |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:107:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 11 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2}:p).ToArray | unresolved | None |
| 11 | f.Source.Points.Select | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 11 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2}:p).ToArray()} |
| 11 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2}:p).ToArray() |
| 11 | assignment | 값을 대상에 대입합니다: CellNo=2 |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2}:p).ToArray() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2}:p) |
| 11 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P3"?p with{CellNo=2}:p |
| 11 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,c); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L79–79

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.ControllerCsvBackend.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L79–79

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.ControllerCsvBackend.StateDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CsvExports` · L79–79

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.ControllerCsvBackend.CsvExports |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FailExport` · L79–79

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.ControllerCsvBackend.FailExport |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ExportPath` · L79–79

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Program.ControllerCsvBackend.ExportPath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ImportPath` · L79–79

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Program.ControllerCsvBackend.ImportPath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ImportedOffsetDescription` · L80–80

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.ControllerCsvBackend.ImportedOffsetDescription |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAsync` · L81–81

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.ControllerCsvBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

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
| 81 | inner.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.LoadAsync(path,token,displayKeys) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L82–82

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.ControllerCsvBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 82 | inner.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.EnsureCurrentAsync(s,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSavedOffsetSnapshotAsync` · L83–84

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:83–84](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L83-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.ControllerCsvBackend.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 84 | Task.FromResult<CManualInspectionSavedOffsetSnapshot?> | resolved | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> System.Threading.Tasks.Task.FromResult<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?>(Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?) |
| 84 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 84 | assignment | 값을 대상에 대입합니다: ValuesByPointKey=inner.Source.Values |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult<CManualInspectionSavedOffsetSnapshot?>(Saved(inner.Source,inner.Source.Context.RevisionId,0) with{ValuesByPointKey=inner.Source.Values}) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(inner.Source,inner.Source.Context.RevisionId,0) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExportCurrentOffsetCsvAsync` · L85–86

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:85–86](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L85-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.ControllerCsvBackend.ExportCurrentOffsetCsvAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken, bool) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| overwriteConfirmed | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 86 | True | candidate | OverloadResolutionFailure |
| 86 | new System.IO.IOException | resolved | System.IO.IOException.IOException(string?) |
| 86 | inner.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 86 | assignment | 값을 대상에 대입합니다: ExportPath=path |
| 86 | await | 비동기 완료를 기다립니다: await inner.EnsureCurrentAsync(s,token) |
| 86 | await | 비동기 완료를 기다립니다: await ReadSavedOffsetSnapshotAsync(s,token) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!overwriteConfirmed) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new System.IO.IOException("synthetic CSV export failure") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.EnsureCurrentAsync(s,token) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSavedOffsetSnapshotAsync(s,token) |
| 86 | if | 조건에 따라 분기합니다: if (FailExport) |
| 86 | return | 호출자에게 값 또는 제어를 반환합니다: return await ReadSavedOffsetSnapshotAsync(s,token); |
| 86 | throw | 예외를 발생/전달합니다: throw new System.IO.IOException("synthetic CSV export failure"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExportCurrentOffsetCsvAsync"]
 N0["L86 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ImportOffsetBundleAsync` · L87–88

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:87–88](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L87-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> Program.ControllerCsvBackend.ImportOffsetBundleAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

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
| 88 | Task.FromResult | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> System.Threading.Tasks.Task.FromResult<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | assignment | 값을 대상에 대입합니다: ImportPath=path |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(s.Values) |
| 88 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.FromResult(s.Values); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardOperation` · L89–89

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.ControllerCsvBackend.GuardOperation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | inner.GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.GuardOperation() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L89–89

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.ControllerCsvBackend.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | inner.Stop | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.Stop() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L90–90

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.ControllerCsvBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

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
| 90 | inner.ExecutePointAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.ExecutePointAsync(s,key,kind,progress,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L91–91

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.ControllerCsvBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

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
| 91 | inner.ExecuteFlyingAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.ExecuteFlyingAsync(s,keys,measured,progress,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L92–92

[tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Program.ControllerCsvBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs:7354:ClassDeclaration |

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
| 92 | inner.SaveAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.SaveAsync(s,values,identity,rows,token,consumed) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/CellCsvWorkflowCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
