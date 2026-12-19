# tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 1850e661dee5cfd950d4b0e0a7ac0109f1f7c2ee31c019fc7b1c94fa22fe49d4 |
| 파일 분류 | code |
| 원본 크기/행 | 12,409 bytes / 103 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/7f70d97420971c83ec4b.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 9–103 | Program |
| BulkSavedReadSeam | ClassDeclaration | 87–102 | BulkSavedReadSeam:IManualInspectionBackend |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| BulkFinalTrace | FieldDeclaration | L11–11 | System.Collections.Generic.List<object> Program.BulkFinalTrace |
| RunBulkFinalConsistencyCsvChecks | MethodDeclaration | L12–86 | System.Threading.Tasks.Task Program.RunBulkFinalConsistencyCsvChecks() |
| Dispatch | LocalFunctionStatement | L14–16 | System.Threading.Tasks.Task Dispatch(Drilling.UI.Menu.Menus.CManualInspectionController, Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| Matrix | LocalFunctionStatement | L17–18 | string Matrix(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| Scaled | LocalFunctionStatement | L19–19 | Program.Fixture Scaled() |
| MonitorReview | LocalFunctionStatement | L20–25 | (double X, double Y) MonitorReview(Program.Fixture, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| FailAfterSave | FieldDeclaration | L89–89 | bool Program.BulkSavedReadSeam.FailAfterSave |
| AfterSave | FieldDeclaration | L90–90 | System.Func<System.Threading.Tasks.Task>? Program.BulkSavedReadSeam.AfterSave |
| IsSimulation | PropertyDeclaration | L91–91 | bool Program.BulkSavedReadSeam.IsSimulation |
| StateDirectory | PropertyDeclaration | L91–91 | string Program.BulkSavedReadSeam.StateDirectory |
| LastSavedValues | PropertyDeclaration | L92–92 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Program.BulkSavedReadSeam.LastSavedValues |
| LoadAsync | MethodDeclaration | L93–93 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.BulkSavedReadSeam.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| EnsureCurrentAsync | MethodDeclaration | L94–94 | System.Threading.Tasks.Task Program.BulkSavedReadSeam.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ReadSavedOffsetSnapshotAsync | MethodDeclaration | L95–96 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.BulkSavedReadSeam.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| GuardOperation | MethodDeclaration | L97–97 | void Program.BulkSavedReadSeam.GuardOperation() |
| Stop | MethodDeclaration | L97–97 | void Program.BulkSavedReadSeam.Stop() |
| ExecutePointAsync | MethodDeclaration | L98–98 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.BulkSavedReadSeam.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L99–99 | System.Threading.Tasks.Task Program.BulkSavedReadSeam.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| SaveAsync | MethodDeclaration | L100–101 | System.Threading.Tasks.Task<string> Program.BulkSavedReadSeam.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `BulkFinalTrace` · L11–11

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<object> Program.BulkFinalTrace |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.List<object> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:220:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: BulkFinalTrace=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBulkFinalConsistencyCsvChecks` · L12–86

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:12–86](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L12-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunBulkFinalConsistencyCsvChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:220:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | Check | candidate | OverloadResolutionFailure |
| 28 | Scaled | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | initial.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 29 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 29 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 30 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 30 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 31 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 32 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |
| 33 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 33 | saved.Rows.Single | unresolved | None |
| 33 | MonitorReview | candidate | OverloadResolutionFailure |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:30 |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 35 | Math.Abs | resolved | double System.Math.Abs(double) |
| 35 | Math.Abs | resolved | double System.Math.Abs(double) |
| 35 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 35 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |
| 37 | BulkFinalTrace.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 39 | Check | candidate | OverloadResolutionFailure |
| 41 | Scaled | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | initial.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 42 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 42 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 43 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 43 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 43 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:30 |
| 45 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 45 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 48 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 50 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:30 |
| 52 | BulkFinalTrace.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 54 | Check | candidate | OverloadResolutionFailure |
| 56 | Scaled | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | initial.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 57 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 57 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 57 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 58 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 58 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 61 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 62 | BulkFinalTrace.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 62 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 64 | Check | candidate | OverloadResolutionFailure |
| 66 | Scaled | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | initial.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 67 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 67 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | new BulkSavedReadSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 67 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 68 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 69 | True | candidate | OverloadResolutionFailure |
| 69 | saved.Rows.Single | unresolved | None |
| 69 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 70 | True | candidate | OverloadResolutionFailure |
| 70 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 70 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | True | candidate | OverloadResolutionFailure |
| 71 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 71 | True | candidate | OverloadResolutionFailure |
| 72 | BulkFinalTrace.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 74 | Check | candidate | OverloadResolutionFailure |
| 76 | Scaled | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | initial.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 77 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 77 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | new BulkSavedReadSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 77 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 78 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 79 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | True | candidate | OverloadResolutionFailure |
| 80 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 81 | True | candidate | OverloadResolutionFailure |
| 81 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 81 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 82 | BulkFinalTrace.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 84 | Environment.GetEnvironmentVariable | resolved | string? System.Environment.GetEnvironmentVariable(string) |
| 85 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 85 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 85 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 85 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 85 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 85 | System.Text.Json.JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.List<object>>(System.Collections.Generic.List<object>, System.Text.Json.JsonSerializerOptions?) |
| 85 | new System.Text.Json.JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | await | 비동기 완료를 기다립니다: await Check("bulk_csv_operator_edit_then_bulk_matches_actual_csv_final_and_monitor_review_component",async()=> { var f=Scaled();var initial=await f.Backend.LoadAsync(null,default);var p=initial.Points.First(p=>!p.Masked); var old= |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_csv_operator_edit_then_bulk_matches_actual_csv_final_and_monitor_review_component",async()=> { var f=Scaled();var initial=await f.Backend.LoadAsync(null,default);var p=initial.Points.First(p=>!p.Masked); var … |
| 28 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scaled() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>!p.Masked) |
| 28 | local-declaration | 지역 변수를 선언합니다: var f=Scaled(); |
| 28 | local-declaration | 지역 변수를 선언합니다: var initial=await f.Backend.LoadAsync(null,default); |
| 28 | local-declaration | 지역 변수를 선언합니다: var p=initial.Points.First(p=>!p.Masked); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: f=Scaled() |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: initial=await f.Backend.LoadAsync(null,default) |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: p=initial.Points.First(p=>!p.Masked) |
| 29 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 29 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.018,-.003){IsDesignCoordinate=true}]) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.018,-.003){IsDesignCoordinate=true}]) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.CellNo,Matrix(f,p),.018,-.003){IsDesignCoordinate=true} |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,p) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 29 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.018,-.003){IsDesignCoordinate=true}]); |
| 29 | local-declaration | 지역 변수를 선언합니다: var original=System.IO.File.ReadAllBytes(old.FilePath); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.018,-.003){IsDesignCoordinate=true}]) |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: original=System.IO.File.ReadAllBytes(old.FilePath) |
| 30 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 30 | local-declaration | 지역 변수를 선언합니다: var b=new CsvWriterSeam(f); |
| 30 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: b=new CsvWriterSeam(f) |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 31 | assignment | 값을 대상에 대입합니다: ForcedXUm=5 |
| 31 | assignment | 값을 대상에 대입합니다: ForcedYUm=1 |
| 31 | assignment | 값을 대상에 대입합니다: Reason="synthetic edit then bulk" |
| 31 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=5,ForcedYUm=1,Reason="synthetic edit then bulk"}) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=5,ForcedYUm=1,Reason="synthetic edit then bulk"}) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(x=>x.Key==p.Key) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(working.MeasurementXUm,working.MeasurementYUm,c.Snapshot.LevelMetric,c.Snapshot.LevelBoundsUm) |
| 32 | local-declaration | 지역 변수를 선언합니다: var working=c.Snapshot.Points.Single(x=>x.Key==p.Key); |
| 32 | local-declaration | 지역 변수를 선언합니다: var workingLevel=CManualInspectionLevels.Evaluate(working.MeasurementXUm,working.MeasurementYUm,c.Snapshot.LevelMetric,c.Snapshot.LevelBoundsUm); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: working=c.Snapshot.Points.Single(x=>x.Key==p.Key) |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: workingLevel=CManualInspectionLevels.Evaluate(working.MeasurementXUm,working.MeasurementYUm,c.Snapshot.LevelMetric,c.Snapshot.LevelBoundsUm) |
| 33 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 33 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorReview(f,saved,p) |
| 33 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 33 | local-declaration | 지역 변수를 선언합니다: var row=saved.Rows.Single(); |
| 33 | local-declaration | 지역 변수를 선언합니다: var final=c.Snapshot.FinalOffsetPoints[p.Key]; |
| 33 | local-declaration | 지역 변수를 선언합니다: var monitor=MonitorReview(f,saved,p); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: row=saved.Rows.Single() |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: final=c.Snapshot.FinalOffsetPoints[p.Key] |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: monitor=MonitorReview(f,saved,p) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.SuccessfulSaves==1&&b.DeviceCalls==0&&row.ReviewOffsetX==.023&&row.ReviewOffsetY==-.002&&final==new CManualInspectionUiOffset(23,-2)) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(23,-2) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(x=>x.Key==p.Key).BaseXUm==23&&Math.Abs(monitor.X-23)<1e-7&&Math.Abs(monitor.Y+2)<1e-7&&System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(original)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(x=>x.Key==p.Key) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(monitor.X-23) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(monitor.Y+2) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(original) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(workingLevel==0&&CManualInspectionLevels.Evaluate(final.XUm,final.YUm,c.Snapshot.LevelMetric,c.Snapshot.LevelBoundsUm)==3&&c.Snapshot.LastSaveVerificationCode=="VERIFIED") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(final.XUm,final.YUm,c.Snapshot.LevelMetric,c.Snapshot.LevelBoundsUm) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalTrace.Add(new{scenario="measurement_deviation_is_added_once_to_current_B",baseUm=new[]{18d,-3},deltaUm=new[]{5d,1},workingLevel=workingLevel+1,finalUm=new[]{final.XUm,final.YUm},csvMm=new[]{row.ReviewOffsetX,row… |
| 39 | await | 비동기 완료를 기다립니다: await Check("bulk_csv_existing_over_limit_base_excludes_increment_without_changing_saved_final",async()=> { var f=Scaled();var initial=await f.Backend.LoadAsync(null,default);var p=initial.Points.First(p=>!p.Masked); var old=await |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_csv_existing_over_limit_base_excludes_increment_without_changing_saved_final",async()=> { var f=Scaled();var initial=await f.Backend.LoadAsync(null,default);var p=initial.Points.First(p=>!p.Masked); var old=a… |
| 41 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scaled() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>!p.Masked) |
| 41 | local-declaration | 지역 변수를 선언합니다: var f=Scaled(); |
| 41 | local-declaration | 지역 변수를 선언합니다: var initial=await f.Backend.LoadAsync(null,default); |
| 41 | local-declaration | 지역 변수를 선언합니다: var p=initial.Points.First(p=>!p.Masked); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: f=Scaled() |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: initial=await f.Backend.LoadAsync(null,default) |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: p=initial.Points.First(p=>!p.Masked) |
| 42 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 42 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.500,-.700){IsDesignCoordinate=true}]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.500,-.700){IsDesignCoordinate=true}]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.CellNo,Matrix(f,p),.500,-.700){IsDesignCoordinate=true} |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,p) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 42 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.500,-.700){IsDesignCoordinate=true}]); |
| 42 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(old.FilePath); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.500,-.700){IsDesignCoordinate=true}]) |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(old.FilePath) |
| 43 | assignment | 값을 대상에 대입합니다: ForcedXUm=5 |
| 43 | assignment | 값을 대상에 대입합니다: ForcedYUm=1 |
| 43 | assignment | 값을 대상에 대입합니다: Reason="residual must not bypass final-value limit" |
| 43 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 43 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=5,ForcedYUm=1,Reason="residual must not bypass final-value limit"}) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=5,ForcedYUm=1,Reason="residual must not bypass final-value limit"}) |
| 43 | local-declaration | 지역 변수를 선언합니다: var b=new CsvWriterSeam(f); |
| 43 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: b=new CsvWriterSeam(f) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 44 | await | 비동기 완료를 기다립니다: await Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.BulkEligibleCount==0&&c.Snapshot.TotalLimitUm==200) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.SuccessfulSaves==0&&c.Snapshot.FinalOffsetPoints[p.Key]==new CManualInspectionUiOffset(500,-700)&&System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(500,-700) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 46 | foreach | 컬렉션 요소를 순회합니다: foreach (var invalid in new[]{31d,201d}) |
| 48 | assignment | 값을 대상에 대입합니다: ForcedXUm=invalid |
| 48 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 48 | assignment | 값을 대상에 대입합니다: Reason="invalid measured deviation remains excluded" |
| 48 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=invalid,ForcedYUm=0,Reason="invalid measured deviation remains excluded"}) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=invalid,ForcedYUm=0,Reason="invalid measured deviation remains excluded"}) |
| 49 | await | 비동기 완료를 기다립니다: await Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.BulkEligibleCount==0) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.SuccessfulSaves==0&&c.Snapshot.StatusText.Contains("수치한계 1")&&c.Snapshot.FinalOffsetPoints[p.Key]==new CManualInspectionUiOffset(500,-700)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("수치한계 1") |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(500,-700) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalTrace.Add(new{scenario="legacy_large_B_and_invalid_inputs_are_excluded",baseUm=new[]{500d,-700},deltaUm=new[]{5d,1},invalidInputsUm=new[]{31d,201d},saves=b.SuccessfulSaves,status=c.Snapshot.StatusText}) |
| 54 | await | 비동기 완료를 기다립니다: await Check("bulk_csv_stale_current_reconnect_reads_actual_latest_final_before_rejecting_old_operator",async()=> { var f=Scaled();var initial=await f.Backend.LoadAsync(null,default);var p=initial.Points.First(p=>!p.Masked); await  |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_csv_stale_current_reconnect_reads_actual_latest_final_before_rejecting_old_operator",async()=> { var f=Scaled();var initial=await f.Backend.LoadAsync(null,default);var p=initial.Points.First(p=>!p.Masked); aw… |
| 56 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scaled() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>!p.Masked) |
| 56 | local-declaration | 지역 변수를 선언합니다: var f=Scaled(); |
| 56 | local-declaration | 지역 변수를 선언합니다: var initial=await f.Backend.LoadAsync(null,default); |
| 56 | local-declaration | 지역 변수를 선언합니다: var p=initial.Points.First(p=>!p.Masked); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: f=Scaled() |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: initial=await f.Backend.LoadAsync(null,default) |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: p=initial.Points.First(p=>!p.Masked) |
| 57 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 57 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.018,0){IsDesignCoordinate=true}]) |
| 57 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.018,0){IsDesignCoordinate=true}]) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.CellNo,Matrix(f,p),.018,0){IsDesignCoordinate=true} |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,p) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 57 | local-declaration | 지역 변수를 선언합니다: var b=new CsvWriterSeam(f); |
| 57 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: b=new CsvWriterSeam(f) |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 58 | assignment | 값을 대상에 대입합니다: ForcedXUm=5 |
| 58 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 58 | assignment | 값을 대상에 대입합니다: Reason="old basis edit" |
| 58 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 58 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=5,ForcedYUm=0,Reason="old basis edit"}) |
| 58 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.030,0){IsDesignCoordinate=true}]) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=5,ForcedYUm=0,Reason="old basis edit"}) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.030,0){IsDesignCoordinate=true}]) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.CellNo,Matrix(f,p),.030,0){IsDesignCoordinate=true} |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,p) |
| 58 | local-declaration | 지역 변수를 선언합니다: var newer=await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.030,0){IsDesignCoordinate=true}]); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: newer=await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.030,0){IsDesignCoordinate=true}]) |
| 59 | await | 비동기 완료를 기다립니다: await Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.SuccessfulSaves==0&&c.Snapshot.FinalOffsetFileName==newer.FileName&&c.Snapshot.FinalOffsetPoints[p.Key].XUm==30&&c.Snapshot.Points.Single(x=>x.Key==p.Key).BaseXUm==30) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(x=>x.Key==p.Key) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.Points.Single(x=>x.Key==p.Key).IsOperatorResult&&c.Snapshot.StatusText.Contains("바뀌어")) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(x=>x.Key==p.Key) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("바뀌어") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalTrace.Add(new{scenario="stale_reconnect_rejected",saves=b.SuccessfulSaves,finalUm=c.Snapshot.FinalOffsetPoints[p.Key].XUm,activeUm=c.Snapshot.Points.Single(x=>x.Key==p.Key).BaseXUm,status=c.Snapshot.StatusText}) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(x=>x.Key==p.Key) |
| 64 | await | 비동기 완료를 기다립니다: await Check("bulk_csv_readback_failure_keeps_committed_values_and_reports_unverified_without_second_save",async()=> { var f=Scaled();var initial=await f.Backend.LoadAsync(null,default);var p=initial.Points.First(p=>!p.Masked); awa |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_csv_readback_failure_keeps_committed_values_and_reports_unverified_without_second_save",async()=> { var f=Scaled();var initial=await f.Backend.LoadAsync(null,default);var p=initial.Points.First(p=>!p.Masked);… |
| 66 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scaled() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>!p.Masked) |
| 66 | local-declaration | 지역 변수를 선언합니다: var f=Scaled(); |
| 66 | local-declaration | 지역 변수를 선언합니다: var initial=await f.Backend.LoadAsync(null,default); |
| 66 | local-declaration | 지역 변수를 선언합니다: var p=initial.Points.First(p=>!p.Masked); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: f=Scaled() |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: initial=await f.Backend.LoadAsync(null,default) |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: p=initial.Points.First(p=>!p.Masked) |
| 67 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 67 | assignment | 값을 대상에 대입합니다: FailAfterSave=true |
| 67 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.010,0){IsDesignCoordinate=true}]) |
| 67 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.010,0){IsDesignCoordinate=true}]) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.CellNo,Matrix(f,p),.010,0){IsDesignCoordinate=true} |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,p) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new BulkSavedReadSeam(inner){FailAfterSave=true} |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 67 | local-declaration | 지역 변수를 선언합니다: var inner=new CsvWriterSeam(f); |
| 67 | local-declaration | 지역 변수를 선언합니다: var b=new BulkSavedReadSeam(inner){FailAfterSave=true}; |
| 67 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: inner=new CsvWriterSeam(f) |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: b=new BulkSavedReadSeam(inner){FailAfterSave=true} |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 68 | assignment | 값을 대상에 대입합니다: ForcedXUm=2 |
| 68 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 68 | assignment | 값을 대상에 대입합니다: Reason="saved but read failed" |
| 68 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="saved but read failed"}) |
| 68 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="saved but read failed"}) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 69 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(inner.SuccessfulSaves==1&&saved.Rows.Single().ReviewOffsetX==.012&&c.Snapshot.Points.Single(x=>x.Key==p.Key).BaseXUm==12&&c.Snapshot.UndoOffsetCount==1) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(x=>x.Key==p.Key) |
| 69 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 70 | await | 비동기 완료를 기다립니다: await Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.LastSaveVerificationCode=="READ_FAILED"&&!c.Snapshot.HasFinalOffsetSnapshot&&c.Snapshot.StatusText.Contains("재확인 실패")) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("재확인 실패") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(inner.SuccessfulSaves==1) |
| 71 | assignment | 값을 대상에 대입합니다: b.FailAfterSave=false |
| 71 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.LastSaveVerificationCode=="VERIFIED"&&c.Snapshot.FinalOffsetPoints[p.Key].XUm==12) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalTrace.Add(new{scenario="saved_readback_failed_then_recovered",saves=inner.SuccessfulSaves,finalUm=c.Snapshot.FinalOffsetPoints[p.Key].XUm,verification=c.Snapshot.LastSaveVerificationCode}) |
| 74 | await | 비동기 완료를 기다립니다: await Check("bulk_csv_followup_external_write_is_superseded_not_an_unsaved_retry",async()=> { var f=Scaled();var initial=await f.Backend.LoadAsync(null,default);var p=initial.Points.First(p=>!p.Masked); await f.Offsets.SaveNew("QA |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_csv_followup_external_write_is_superseded_not_an_unsaved_retry",async()=> { var f=Scaled();var initial=await f.Backend.LoadAsync(null,default);var p=initial.Points.First(p=>!p.Masked); await f.Offsets.SaveNew… |
| 76 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scaled() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>!p.Masked) |
| 76 | local-declaration | 지역 변수를 선언합니다: var f=Scaled(); |
| 76 | local-declaration | 지역 변수를 선언합니다: var initial=await f.Backend.LoadAsync(null,default); |
| 76 | local-declaration | 지역 변수를 선언합니다: var p=initial.Points.First(p=>!p.Masked); |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: f=Scaled() |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: initial=await f.Backend.LoadAsync(null,default) |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: p=initial.Points.First(p=>!p.Masked) |
| 77 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 77 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.010,0){IsDesignCoordinate=true}]) |
| 77 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.010,0){IsDesignCoordinate=true}]) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.CellNo,Matrix(f,p),.010,0){IsDesignCoordinate=true} |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,p) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new BulkSavedReadSeam(inner) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 77 | local-declaration | 지역 변수를 선언합니다: var inner=new CsvWriterSeam(f); |
| 77 | local-declaration | 지역 변수를 선언합니다: var b=new BulkSavedReadSeam(inner); |
| 77 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: inner=new CsvWriterSeam(f) |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: b=new BulkSavedReadSeam(inner) |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 78 | assignment | 값을 대상에 대입합니다: ForcedXUm=2 |
| 78 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 78 | assignment | 값을 대상에 대입합니다: Reason="our save before another write" |
| 78 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="our save before another write"}) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[p.Key],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="our save before another write"}) |
| 79 | assignment | 값을 대상에 대입합니다: b.AfterSave=async()=>{await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.025,0){IsDesignCoordinate=true}]);} |
| 79 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 79 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.025,0){IsDesignCoordinate=true}]) |
| 79 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(p.CellNo,Matrix(f,p),.025,0){IsDesignCoordinate=true}]) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.CellNo,Matrix(f,p),.025,0){IsDesignCoordinate=true} |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,p) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(inner.SuccessfulSaves==1&&c.Snapshot.LastSaveVerificationCode=="SUPERSEDED"&&c.Snapshot.FinalOffsetPoints[p.Key].XUm==25&&c.Snapshot.Points.Single(x=>x.Key==p.Key).BaseXUm==12&&c.Snapshot.UndoOffsetCount==1) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(x=>x.Key==p.Key) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.StatusText.Contains("最新")&#124;&#124;c.Snapshot.StatusText.Contains("최신값 변경")) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("最新") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("최신값 변경") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalTrace.Add(new{scenario="saved_then_other_csv",saves=inner.SuccessfulSaves,ourCommittedUm=12,latestFinalUm=c.Snapshot.FinalOffsetPoints[p.Key].XUm,verification=c.Snapshot.LastSaveVerificationCode}) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Environment.GetEnvironmentVariable("A3_BULK_FINAL_TRACE") |
| 84 | local-declaration | 지역 변수를 선언합니다: var tracePath=Environment.GetEnvironmentVariable("A3_BULK_FINAL_TRACE"); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: tracePath=Environment.GetEnvironmentVariable("A3_BULK_FINAL_TRACE") |
| 85 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 85 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(tracePath,System.Text.Json.JsonSerializer.Serialize(BulkFinalTrace,new System.Text.Json.JsonSerializerOptions{WriteIndented=true})) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(tracePath) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(Path.GetFullPath(tracePath))!) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(Path.GetFullPath(tracePath)) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(tracePath) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(tracePath,System.Text.Json.JsonSerializer.Serialize(BulkFinalTrace,new System.Text.Json.JsonSerializerOptions{WriteIndented=true})) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Json.JsonSerializer.Serialize(BulkFinalTrace,new System.Text.Json.JsonSerializerOptions{WriteIndented=true}) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new System.Text.Json.JsonSerializerOptions{WriteIndented=true} |
| 85 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(tracePath)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBulkFinalConsistencyCsvChecks"]
 N0["L46 foreach"]
 M -->|포함| N0
 N1["L85 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Dispatch` · L14–16

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:14–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L14-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Dispatch(Drilling.UI.Menu.Menus.CManualInspectionController, Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:220:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| change | System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 16 | c.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:466 |
| 16 | .Invoke | resolved · 동적 구현 선택 가능 | Drilling.UI.Views.CManualInspectionUiRequest System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>.Invoke(Drilling.UI.Views.CManualInspectionUiRequest) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | assignment | 값을 대상에 대입합니다: ExpectedVersion=c.Snapshot.Version |
| 16 | assignment | 값을 대상에 대입합니다: Keys=keys |
| 16 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys,CurrentCellNo=1} |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.ExecuteAsync(action,change?.Invoke(r)??r) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(r) |
| 16 | local-declaration | 지역 변수를 선언합니다: var r=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys,CurrentCellNo=1}; |
| 16 | return | 호출자에게 값 또는 제어를 반환합니다: return c.ExecuteAsync(action,change?.Invoke(r)??r); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: r=new CManualInspectionUiRequest{ExpectedVersion=c.Snapshot.Version,Keys=keys,CurrentCellNo=1} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Matrix` · L17–18

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:17–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L17-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Matrix(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:220:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| point | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | f.Review.CreateAllPlan(f.Recipe,point.BeamNo).Points.Single | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Single<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 18 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,point.BeamNo).Points.Single(p=>p.CellNo==point.CellNo&&p.ShotNo==point.ShotNo) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,point.BeamNo) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(point.ShotNo,p.PixelCountX) |
| 18 | local-declaration | 지역 변수를 선언합니다: var p=f.Review.CreateAllPlan(f.Recipe,point.BeamNo).Points.Single(p=>p.CellNo==point.CellNo&&p.ShotNo==point.ShotNo); |
| 18 | return | 호출자에게 값 또는 제어를 반환합니다: return CReviewShotNameFormatter.ToMatrixName(point.ShotNo,p.PixelCountX); |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: p=f.Review.CreateAllPlan(f.Recipe,point.BeamNo).Points.Single(p=>p.CellNo==point.CellNo&&p.ShotNo==point.ShotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Scaled` · L19–19

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Program.Fixture Scaled() |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Program.Fixture |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:220:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | assignment | 값을 대상에 대입합니다: ["REVIEW_OFFSET_SCALE"]="100" |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]="100"}) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["REVIEW_OFFSET_SCALE"]="100"} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MonitorReview` · L20–25

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:20–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L20-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double X, double Y) MonitorReview(Program.Fixture, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | (double X, double Y) |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:220:ClassDeclaration |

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
| 22 | typeof(CManualInspectionBackend).GetField("_parameters",System.Reflection.BindingFlags.Instance&#124;System.Reflection.BindingFlags.NonPublic)!.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 22 | typeof(CManualInspectionBackend).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 23 | CReviewOffsetDisplaySnapshot.Create("QA",file).ApplyToCopy | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.ApplyToCopy(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:48 |
| 23 | CReviewOffsetDisplaySnapshot.Create | resolved | Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.Create(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:38 |
| 23 | CShotCoordinatePlanBuilder.Build(map).Shots.Single | resolved | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.Single<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool>) |
| 23 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 24 | CScannerAxisTransform.ScannerOffsetToDesign | resolved | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.ScannerOffsetToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetField("_parameters",System.Reflection.BindingFlags.Instance&#124;System.Reflection.BindingFlags.NonPublic)!.GetValue(f.Backend) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetField("_parameters",System.Reflection.BindingFlags.Instance&#124;System.Reflection.BindingFlags.NonPublic) |
| 22 | local-declaration | 지역 변수를 선언합니다: var parameters=(Dictionary<string,string>)typeof(CManualInspectionBackend).GetField("_parameters",System.Reflection.BindingFlags.Instance&#124;System.Reflection.BindingFlags.NonPublic)!.GetValue(f.Backend)!; |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: parameters=(Dictionary<string,string>)typeof(CManualInspectionBackend).GetField("_parameters",System.Reflection.BindingFlags.Instance&#124;System.Reflection.BindingFlags.NonPublic)!.GetValue(f.Backend)! |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetDisplaySnapshot.Create("QA",file).ApplyToCopy(parameters) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetDisplaySnapshot.Create("QA",file) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(map).Shots.Single(s=>s.CellNo==p.CellNo&&s.CellShotNo==p.ShotNo) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(map) |
| 23 | local-declaration | 지역 변수를 선언합니다: var map=CReviewOffsetDisplaySnapshot.Create("QA",file).ApplyToCopy(parameters); |
| 23 | local-declaration | 지역 변수를 선언합니다: var shot=CShotCoordinatePlanBuilder.Build(map).Shots.Single(s=>s.CellNo==p.CellNo&&s.CellShotNo==p.ShotNo); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: map=CReviewOffsetDisplaySnapshot.Create("QA",file).ApplyToCopy(parameters) |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: shot=CShotCoordinatePlanBuilder.Build(map).Shots.Single(s=>s.CellNo==p.CellNo&&s.CellShotNo==p.ShotNo) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.ScannerOffsetToDesign(map,shot.HeadNo,shot.ReviewOffsetX,shot.ReviewOffsetY) |
| 24 | local-declaration | 지역 변수를 선언합니다: var review=CScannerAxisTransform.ScannerOffsetToDesign(map,shot.HeadNo,shot.ReviewOffsetX,shot.ReviewOffsetY); |
| 24 | return | 호출자에게 값 또는 제어를 반환합니다: return(review.X*1000,review.Y*1000); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: review=CScannerAxisTransform.ScannerOffsetToDesign(map,shot.HeadNo,shot.ReviewOffsetX,shot.ReviewOffsetY) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FailAfterSave` · L89–89

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.BulkSavedReadSeam.FailAfterSave |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `AfterSave` · L90–90

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Threading.Tasks.Task>? Program.BulkSavedReadSeam.AfterSave |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<System.Threading.Tasks.Task>? |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L91–91

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.BulkSavedReadSeam.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L91–91

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.BulkSavedReadSeam.StateDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSavedValues` · L92–92

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Program.BulkSavedReadSeam.LastSavedValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAsync` · L93–93

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.BulkSavedReadSeam.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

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
| 93 | inner.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.LoadAsync(path,token,displayKeys) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L94–94

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.BulkSavedReadSeam.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 94 | inner.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.EnsureCurrentAsync(source,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSavedOffsetSnapshotAsync` · L95–96

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:95–96](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L95-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.BulkSavedReadSeam.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 96 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 96 | inner.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("synthetic final CSV read failed") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.ReadSavedOffsetSnapshotAsync(source,token) |
| 96 | conditional-expression | 조건에 따라 결과식을 선택합니다: FailAfterSave&&inner.SuccessfulSaves>0?throw new IOException("synthetic final CSV read failed"):inner.ReadSavedOffsetSnapshotAsync(source,token) |
| 96 | throw | 예외를 발생/전달합니다: throw new IOException("synthetic final CSV read failed") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardOperation` · L97–97

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.BulkSavedReadSeam.GuardOperation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 97 | inner.GuardOperation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.GuardOperation() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L97–97

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.BulkSavedReadSeam.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 97 | inner.Stop | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.Stop() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L98–98

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.BulkSavedReadSeam.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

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
| 98 | inner.ExecutePointAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.ExecutePointAsync(s,key,kind,progress,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L99–99

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.BulkSavedReadSeam.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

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
| 99 | inner.ExecuteFlyingAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.ExecuteFlyingAsync(s,keys,measured,progress,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L100–101

[tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:100–101](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L100-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Program.BulkSavedReadSeam.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:10382:ClassDeclaration |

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
| 101 | inner.SaveAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | after | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | assignment | 값을 대상에 대입합니다: AfterSave=null |
| 101 | await | 비동기 완료를 기다립니다: await inner.SaveAsync(s,values,identity,rows,token,consumed) |
| 101 | await | 비동기 완료를 기다립니다: await after() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inner.SaveAsync(s,values,identity,rows,token,consumed) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: after() |
| 101 | if | 조건에 따라 분기합니다: if (AfterSave is { } after) |
| 101 | local-declaration | 지역 변수를 선언합니다: var revision=await inner.SaveAsync(s,values,identity,rows,token,consumed); |
| 101 | return | 호출자에게 값 또는 제어를 반환합니다: return revision; |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: revision=await inner.SaveAsync(s,values,identity,rows,token,consumed) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveAsync"]
 N0["L101 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
