# tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | f8a923f9cc8a3a8f18d365feb70d8600087547b1e9944841907ef0c0930f2e9e |
| 파일 분류 | code |
| 원본 크기/행 | 12,124 bytes / 112 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/f76806a1c9e4c2e193a5.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 9–112 | Program |
| CsvWriterSeam | ClassDeclaration | 70–111 | CsvWriterSeam:IManualInspectionBackend |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunRepresentativeApplyCsvChecks | MethodDeclaration | L14–68 | System.Threading.Tasks.Task Program.RunRepresentativeApplyCsvChecks() |
| Dispatch | LocalFunctionStatement | L16–21 | System.Threading.Tasks.Task Dispatch(Drilling.UI.Menu.Menus.CManualInspectionController, Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| Matrix | LocalFunctionStatement | L22–23 | string Matrix(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| IsSimulation | PropertyDeclaration | L72–72 | bool Program.CsvWriterSeam.IsSimulation |
| StateDirectory | PropertyDeclaration | L73–73 | string Program.CsvWriterSeam.StateDirectory |
| WatchRoots | PropertyDeclaration | L74–74 | System.Collections.Generic.IReadOnlyList<string> Program.CsvWriterSeam.WatchRoots |
| LastSavedValues | PropertyDeclaration | L75–75 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Program.CsvWriterSeam.LastSavedValues |
| get_LastSavedValues | GetAccessorDeclaration | L75–75 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Program.CsvWriterSeam.LastSavedValues.get |
| set_LastSavedValues | SetAccessorDeclaration | L75–75 | void Program.CsvWriterSeam.LastSavedValues.set |
| ConsumedMeasurements | PropertyDeclaration | L76–76 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Program.CsvWriterSeam.ConsumedMeasurements |
| LastSource | PropertyDeclaration | L77–77 | Drilling.UI.Menu.Menus.CManualInspectionSource? Program.CsvWriterSeam.LastSource |
| get_LastSource | GetAccessorDeclaration | L77–77 | Drilling.UI.Menu.Menus.CManualInspectionSource? Program.CsvWriterSeam.LastSource.get |
| set_LastSource | SetAccessorDeclaration | L77–77 | void Program.CsvWriterSeam.LastSource.set |
| SuccessfulSaves | FieldDeclaration | L78–78 | int Program.CsvWriterSeam.SuccessfulSaves |
| DeviceCalls | FieldDeclaration | L78–78 | int Program.CsvWriterSeam.DeviceCalls |
| SyntheticGuards | FieldDeclaration | L78–78 | int Program.CsvWriterSeam.SyntheticGuards |
| LastReceiptPath | PropertyDeclaration | L79–79 | string Program.CsvWriterSeam.LastReceiptPath |
| get_LastReceiptPath | GetAccessorDeclaration | L79–79 | string Program.CsvWriterSeam.LastReceiptPath.get |
| set_LastReceiptPath | SetAccessorDeclaration | L79–79 | void Program.CsvWriterSeam.LastReceiptPath.set |
| LastDrivingRows | PropertyDeclaration | L80–80 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> Program.CsvWriterSeam.LastDrivingRows |
| get_LastDrivingRows | GetAccessorDeclaration | L80–80 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> Program.CsvWriterSeam.LastDrivingRows.get |
| set_LastDrivingRows | SetAccessorDeclaration | L80–80 | void Program.CsvWriterSeam.LastDrivingRows.set |
| LastCompanionTokens | PropertyDeclaration | L81–81 | System.Collections.Generic.IReadOnlyDictionary<string, string> Program.CsvWriterSeam.LastCompanionTokens |
| get_LastCompanionTokens | GetAccessorDeclaration | L81–81 | System.Collections.Generic.IReadOnlyDictionary<string, string> Program.CsvWriterSeam.LastCompanionTokens.get |
| set_LastCompanionTokens | SetAccessorDeclaration | L81–81 | void Program.CsvWriterSeam.LastCompanionTokens.set |
| BeforeWrite | FieldDeclaration | L82–82 | System.Func<System.Threading.Tasks.Task>? Program.CsvWriterSeam.BeforeWrite |
| LoadAsync | MethodDeclaration | L83–84 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.CsvWriterSeam.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| ReadSavedOffsetSnapshotAsync | MethodDeclaration | L85–86 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.CsvWriterSeam.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| EnsureCurrentAsync | MethodDeclaration | L87–87 | System.Threading.Tasks.Task Program.CsvWriterSeam.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| GuardOperation | MethodDeclaration | L88–88 | void Program.CsvWriterSeam.GuardOperation() |
| ExecutePointAsync | MethodDeclaration | L89–90 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.CsvWriterSeam.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L91–92 | System.Threading.Tasks.Task Program.CsvWriterSeam.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| Stop | MethodDeclaration | L93–93 | void Program.CsvWriterSeam.Stop() |
| SaveAsync | MethodDeclaration | L94–110 | System.Threading.Tasks.Task<string> Program.CsvWriterSeam.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunRepresentativeApplyCsvChecks` · L14–68

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:14–68](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L14-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunRepresentativeApplyCsvChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:215:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | Check | candidate | OverloadResolutionFailure |
| 26 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | initial.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 27 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 27 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | System.IO.File.ReadAllBytesAsync | candidate | OverloadResolutionFailure |
| 28 | Path.GetDirectoryName | candidate | OverloadResolutionFailure |
| 28 | Directory.GetFiles | candidate | OverloadResolutionFailure |
| 29 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 29 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 30 | c.Snapshot.Points.Where(p=>!p.IsMasked&&p.ShotNo!=reference.ShotNo).Take(2).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 30 | c.Snapshot.Points.Where(p=>!p.IsMasked&&p.ShotNo!=reference.ShotNo).Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 30 | c.Snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 30 | True | candidate | OverloadResolutionFailure |
| 31 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | targets.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 31 | targets.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 32 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 32 | True | candidate | OverloadResolutionFailure |
| 32 | Directory.GetFiles | candidate | OverloadResolutionFailure |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | candidate | OverloadResolutionFailure |
| 33 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 33 | saved.Rows.Single | unresolved | None |
| 33 | saved.Rows.Single | unresolved | None |
| 33 | saved.Rows.Single | unresolved | None |
| 34 | True | candidate | OverloadResolutionFailure |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 35 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 35 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 36 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | targets.Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 37 | targets.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | Directory.GetFiles | candidate | OverloadResolutionFailure |
| 38 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | candidate | OverloadResolutionFailure |
| 38 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 40 | Check | candidate | OverloadResolutionFailure |
| 42 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | source.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 43 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 43 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | System.IO.File.ReadAllBytesAsync | candidate | OverloadResolutionFailure |
| 44 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 44 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 44 | c.Snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 45 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 47 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 48 | backend.LastSource!.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 48 | saved.Rows.Single | unresolved | None |
| 48 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | True | candidate | OverloadResolutionFailure |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | saved.Rows.Single | unresolved | None |
| 50 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | candidate | OverloadResolutionFailure |
| 50 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 51 | True | candidate | OverloadResolutionFailure |
| 51 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:30 |
| 51 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 52 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 52 | True | candidate | OverloadResolutionFailure |
| 52 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 53 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 56 | Check | candidate | OverloadResolutionFailure |
| 58 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | initial.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 59 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 59 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | System.IO.File.ReadAllBytesAsync | candidate | OverloadResolutionFailure |
| 60 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 60 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 60 | c.Snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 61 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 61 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | True | candidate | OverloadResolutionFailure |
| 65 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Dispatch | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | latest.Rows.Single | unresolved | None |
| 66 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | candidate | OverloadResolutionFailure |
| 66 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | await | 비동기 완료를 기다립니다: await Check("csv_seam_controller_saved_B_without_deviation_copies_only_empty_state_and_never_writes_fake_measurement",async()=> { var f=new Fixture();var initial=await f.Backend.LoadAsync(null,default);var reference=initial.Points |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("csv_seam_controller_saved_B_without_deviation_copies_only_empty_state_and_never_writes_fake_measurement",async()=> { var f=new Fixture();var initial=await f.Backend.LoadAsync(null,default);var reference=initial.Po… |
| 26 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>!p.Masked) |
| 26 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 26 | local-declaration | 지역 변수를 선언합니다: var initial=await f.Backend.LoadAsync(null,default); |
| 26 | local-declaration | 지역 변수를 선언합니다: var reference=initial.Points.First(p=>!p.Masked); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: initial=await f.Backend.LoadAsync(null,default) |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: reference=initial.Points.First(p=>!p.Masked) |
| 27 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 27 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.007,-.003){IsDesignCoordinate=true}]) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.007,-.003){IsDesignCoordinate=true}]) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(reference.CellNo,Matrix(f,reference),.007,-.003){IsDesignCoordinate=true} |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,reference) |
| 27 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.007,-.003){IsDesignCoordinate=true}]); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.007,-.003){IsDesignCoordinate=true}]) |
| 28 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllBytesAsync(old.FilePath) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytesAsync(old.FilePath) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(old.FilePath) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(directory,"*.csv") |
| 28 | local-declaration | 지역 변수를 선언합니다: var oldBytes=await System.IO.File.ReadAllBytesAsync(old.FilePath); |
| 28 | local-declaration | 지역 변수를 선언합니다: var directory=Path.GetDirectoryName(old.FilePath)!; |
| 28 | local-declaration | 지역 변수를 선언합니다: var count=Directory.GetFiles(directory,"*.csv").Length; |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: oldBytes=await System.IO.File.ReadAllBytesAsync(old.FilePath) |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: directory=Path.GetDirectoryName(old.FilePath)! |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: count=Directory.GetFiles(directory,"*.csv").Length |
| 29 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(backend) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 29 | local-declaration | 지역 변수를 선언합니다: var backend=new CsvWriterSeam(f); |
| 29 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(backend); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: backend=new CsvWriterSeam(f) |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(backend) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>!p.IsMasked&&p.ShotNo!=reference.ShotNo).Take(2).ToArray() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>!p.IsMasked&&p.ShotNo!=reference.ShotNo).Take(2) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>!p.IsMasked&&p.ShotNo!=reference.ShotNo) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(targets.Length==2) |
| 30 | local-declaration | 지역 변수를 선언합니다: var targets=c.Snapshot.Points.Where(p=>!p.IsMasked&&p.ShotNo!=reference.ShotNo).Take(2).ToArray(); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: targets=c.Snapshot.Points.Where(p=>!p.IsMasked&&p.ShotNo!=reference.ShotNo).Take(2).ToArray() |
| 31 | assignment | 값을 대상에 대입합니다: ReferenceKey=reference.Key |
| 31 | assignment | 값을 대상에 대입합니다: Reason="saved B is not a residual" |
| 31 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,targets.Select(p=>p.Key).ToArray(),r=>r with{ReferenceKey=reference.Key,Reason="saved B is not a residual"}) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,targets.Select(p=>p.Key).ToArray(),r=>r with{ReferenceKey=reference.Key,Reason="saved B is not a residual"}) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(p=>p.Key).ToArray() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(p=>p.Key) |
| 32 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(backend.SuccessfulSaves==0&&backend.DeviceCalls==0&&saved.FilePath==old.FilePath&&Directory.GetFiles(directory,"*.csv").Length==count) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(directory,"*.csv") |
| 32 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(oldBytes)&&saved.Rows.Count==1&&saved.Rows.Single().IsDesignCoordinate&&saved.Rows.Single().ReviewOffsetX==.007&&saved.Rows.Single().ReviewOffsetY==-.003) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(oldBytes) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasFinalOffsetSnapshot&&c.Snapshot.FinalOffsetFileName==saved.FileName&&c.Snapshot.FinalOffsetRevisionId==backend.LastSource!.Context.RevisionId) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(x=>x.Key==p.Key).MeasurementXUm is null&&c.Snapshot.Points.Single(x=>x.Key==p.Key).WorkingJudge=="UNMEASURED"&&c.Snapshot.Points.Single(x=>x.Key==p.Key).BaseXUm==0) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(x=>x.Key==p.Key) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(x=>x.Key==p.Key) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(x=>x.Key==p.Key) |
| 35 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in targets) |
| 36 | await | 비동기 완료를 기다립니다: await Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 37 | assignment | 값을 대상에 대입합니다: ReferenceKey=reference.Key |
| 37 | assignment | 값을 대상에 대입합니다: Reason="repeat empty measurement state" |
| 37 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,targets.Select(p=>p.Key).ToArray(),r=>r with{ReferenceKey=reference.Key,Reason="repeat empty measurement state"}) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,targets.Select(p=>p.Key).ToArray(),r=>r with{ReferenceKey=reference.Key,Reason="repeat empty measurement state"}) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(p=>p.Key).ToArray() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(p=>p.Key) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(backend.SuccessfulSaves==0&&backend.DeviceCalls==0&&Directory.GetFiles(directory,"*.csv").Length==count&&System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(oldBytes)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(directory,"*.csv") |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(oldBytes) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 40 | await | 비동기 완료를 기다립니다: await Check("csv_seam_controller_keypad_manual_result_roundtrips_design_values_and_preserves_old_csv",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var first=source.Points.First(p=>!p.Masked);  |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("csv_seam_controller_keypad_manual_result_roundtrips_design_values_and_preserves_old_csv",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var first=source.Points.First(p=>!p.Maske… |
| 42 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.First(p=>!p.Masked) |
| 42 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 42 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 42 | local-declaration | 지역 변수를 선언합니다: var first=source.Points.First(p=>!p.Masked); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: first=source.Points.First(p=>!p.Masked) |
| 43 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 43 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(first.CellNo,Matrix(f,first),.003,.001){IsDesignCoordinate=true}]) |
| 43 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllBytesAsync(old.FilePath) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(first.CellNo,Matrix(f,first),.003,.001){IsDesignCoordinate=true}]) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(first.CellNo,Matrix(f,first),.003,.001){IsDesignCoordinate=true} |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,first) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytesAsync(old.FilePath) |
| 43 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[new(first.CellNo,Matrix(f,first),.003,.001){IsDesignCoordinate=true}]); |
| 43 | local-declaration | 지역 변수를 선언합니다: var bytes=await System.IO.File.ReadAllBytesAsync(old.FilePath); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[new(first.CellNo,Matrix(f,first),.003,.001){IsDesignCoordinate=true}]) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: bytes=await System.IO.File.ReadAllBytesAsync(old.FilePath) |
| 44 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(backend) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.First(p=>!p.IsMasked&&p.ShotNo!=first.ShotNo) |
| 44 | local-declaration | 지역 변수를 선언합니다: var backend=new CsvWriterSeam(f); |
| 44 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(backend); |
| 44 | local-declaration | 지역 변수를 선언합니다: var target=c.Snapshot.Points.First(p=>!p.IsMasked&&p.ShotNo!=first.ShotNo); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: backend=new CsvWriterSeam(f) |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(backend) |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: target=c.Snapshot.Points.First(p=>!p.IsMasked&&p.ShotNo!=first.ShotNo) |
| 45 | assignment | 값을 대상에 대입합니다: ForcedXUm=2.5 |
| 45 | assignment | 값을 대상에 대입합니다: ForcedYUm=-1.25 |
| 45 | assignment | 값을 대상에 대입합니다: Reason="synthetic keypad values" |
| 45 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[target.Key],r=>r with{ForcedXUm=2.5,ForcedYUm=-1.25,Reason="synthetic keypad values"}) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[target.Key],r=>r with{ForcedXUm=2.5,ForcedYUm=-1.25,Reason="synthetic keypad values"}) |
| 45 | local-declaration | 지역 변수를 선언합니다: var original=target.OriginalXUm; |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: original=target.OriginalXUm |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(backend.SuccessfulSaves==0&&c.Snapshot.Points.Single(p=>p.Key==target.Key).IsOperatorResult) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key==target.Key) |
| 47 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,[target.Key]) |
| 47 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,[target.Key]) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 47 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.LastSource!.Points.Single(p=>p.Key==target.Key) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single(r=>r.CellId==actualTarget.CellNo&&r.ShotId==Matrix(f,actualTarget)) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,actualTarget) |
| 48 | local-declaration | 지역 변수를 선언합니다: var actualTarget=backend.LastSource!.Points.Single(p=>p.Key==target.Key); |
| 48 | local-declaration | 지역 변수를 선언합니다: var row=saved.Rows.Single(r=>r.CellId==actualTarget.CellNo&&r.ShotId==Matrix(f,actualTarget)); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: actualTarget=backend.LastSource!.Points.Single(p=>p.Key==target.Key) |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: row=saved.Rows.Single(r=>r.CellId==actualTarget.CellNo&&r.ShotId==Matrix(f,actualTarget)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(backend.SuccessfulSaves==1&&backend.DeviceCalls==0&&row.IsDesignCoordinate&&!row.IsMeasurementOffsetInitialized&&row.ReviewOffsetX==.0025&&row.ReviewOffsetY==-.00125) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(saved.Rows.Single(r=>r.ShotId==Matrix(f,first)).ReviewOffsetX==.003&&System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single(r=>r.ShotId==Matrix(f,first)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,first) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.FinalOffsetFileName==saved.FileName&&c.Snapshot.FinalOffsetPoints[target.Key]==new CManualInspectionUiOffset(2.5,-1.25)&&c.Snapshot.Points.Single(p=>p.Key==target.Key).OriginalXUm==original) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(2.5,-1.25) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key==target.Key) |
| 52 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p=>p.Key==target.Key).IsOperatorResult) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key==target.Key) |
| 53 | assignment | 값을 대상에 대입합니다: ForcedXUm=2.5 |
| 53 | assignment | 값을 대상에 대입합니다: ForcedYUm=-1.25 |
| 53 | assignment | 값을 대상에 대입합니다: Reason="repeat keypad values" |
| 53 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[target.Key],r=>r with{ForcedXUm=2.5,ForcedYUm=-1.25,Reason="repeat keypad values"}) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[target.Key],r=>r with{ForcedXUm=2.5,ForcedYUm=-1.25,Reason="repeat keypad values"}) |
| 54 | await | 비동기 완료를 기다립니다: await Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,[target.Key])) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,[target.Key])) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,[target.Key]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(backend.SuccessfulSaves==1&&backend.DeviceCalls==0) |
| 56 | await | 비동기 완료를 기다립니다: await Check("csv_seam_actual_cas_refuses_concurrent_file_change_without_overwriting_or_claiming_device_guard",async()=> { var f=new Fixture();var initial=await f.Backend.LoadAsync(null,default);var reference=initial.Points.First(p |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("csv_seam_actual_cas_refuses_concurrent_file_change_without_overwriting_or_claiming_device_guard",async()=> { var f=new Fixture();var initial=await f.Backend.LoadAsync(null,default);var reference=initial.Points.Fir… |
| 58 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>!p.Masked) |
| 58 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 58 | local-declaration | 지역 변수를 선언합니다: var initial=await f.Backend.LoadAsync(null,default); |
| 58 | local-declaration | 지역 변수를 선언합니다: var reference=initial.Points.First(p=>!p.Masked); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: initial=await f.Backend.LoadAsync(null,default) |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: reference=initial.Points.First(p=>!p.Masked) |
| 59 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 59 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.004,.002){IsDesignCoordinate=true}]) |
| 59 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllBytesAsync(old.FilePath) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.004,.002){IsDesignCoordinate=true}]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(reference.CellNo,Matrix(f,reference),.004,.002){IsDesignCoordinate=true} |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,reference) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytesAsync(old.FilePath) |
| 59 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.004,.002){IsDesignCoordinate=true}]); |
| 59 | local-declaration | 지역 변수를 선언합니다: var bytes=await System.IO.File.ReadAllBytesAsync(old.FilePath); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.004,.002){IsDesignCoordinate=true}]) |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: bytes=await System.IO.File.ReadAllBytesAsync(old.FilePath) |
| 60 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(backend) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.First(p=>!p.IsMasked&&p.ShotNo!=reference.ShotNo) |
| 60 | local-declaration | 지역 변수를 선언합니다: var backend=new CsvWriterSeam(f); |
| 60 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(backend); |
| 60 | local-declaration | 지역 변수를 선언합니다: var target=c.Snapshot.Points.First(p=>!p.IsMasked&&p.ShotNo!=reference.ShotNo); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: backend=new CsvWriterSeam(f) |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(backend) |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: target=c.Snapshot.Points.First(p=>!p.IsMasked&&p.ShotNo!=reference.ShotNo) |
| 61 | assignment | 값을 대상에 대입합니다: backend.BeforeWrite=async()=>{var external=await f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.011,.009){IsDesignCoordinate=true}]);externalPath=external.FilePath;} |
| 61 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 61 | assignment | 값을 대상에 대입합니다: externalPath=external.FilePath |
| 61 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.011,.009){IsDesignCoordinate=true}]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.011,.009){IsDesignCoordinate=true}]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(reference.CellNo,Matrix(f,reference),.011,.009){IsDesignCoordinate=true} |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(f,reference) |
| 61 | local-declaration | 지역 변수를 선언합니다: string? externalPath=null; |
| 61 | local-declaration | 지역 변수를 선언합니다: var external=await f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.011,.009){IsDesignCoordinate=true}]); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: externalPath=null |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: external=await f.Offsets.SaveNew("QA",[new(reference.CellNo,Matrix(f,reference),.011,.009){IsDesignCoordinate=true}]) |
| 62 | assignment | 값을 대상에 대입합니다: ForcedXUm=3 |
| 62 | assignment | 값을 대상에 대입합니다: ForcedYUm=1 |
| 62 | assignment | 값을 대상에 대입합니다: Reason="synthetic numeric source for CAS race" |
| 62 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[reference.Key],r=>r with{ForcedXUm=3,ForcedYUm=1,Reason="synthetic numeric source for CAS race"}) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,[reference.Key],r=>r with{ForcedXUm=3,ForcedYUm=1,Reason="synthetic numeric source for CAS race"}) |
| 63 | assignment | 값을 대상에 대입합니다: ReferenceKey=reference.Key |
| 63 | assignment | 값을 대상에 대입합니다: Reason="synthetic CAS stage" |
| 63 | await | 비동기 완료를 기다립니다: await Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],r=>r with{ReferenceKey=reference.Key,Reason="synthetic CAS stage"}) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target.Key],r=>r with{ReferenceKey=reference.Key,Reason="synthetic CAS stage"}) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(backend.SuccessfulSaves==0&&externalPath is null) |
| 65 | await | 비동기 완료를 기다립니다: await Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[])) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatch(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[]) |
| 66 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(backend.SuccessfulSaves==0&&backend.DeviceCalls==0&&latest.FilePath==externalPath&&latest.Rows.Single().ReviewOffsetX==.011&&System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latest.Rows.Single() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 66 | local-declaration | 지역 변수를 선언합니다: var latest=await f.Offsets.LoadLatest("QA"); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: latest=await f.Offsets.LoadLatest("QA") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunRepresentativeApplyCsvChecks"]
 N0["L35 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Dispatch` · L16–21

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:16–21](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L16-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Dispatch(Drilling.UI.Menu.Menus.CManualInspectionController, Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>?) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:215:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| change | System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 20 | controller.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:426 |
| 20 | .Invoke | resolved · 동적 구현 선택 가능 | Drilling.UI.Views.CManualInspectionUiRequest System.Func<Drilling.UI.Views.CManualInspectionUiRequest, Drilling.UI.Views.CManualInspectionUiRequest>.Invoke(Drilling.UI.Views.CManualInspectionUiRequest) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | assignment | 값을 대상에 대입합니다: ExpectedVersion=controller.Snapshot.Version |
| 19 | assignment | 값을 대상에 대입합니다: Keys=keys |
| 19 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=controller.Snapshot.Version,Keys=keys,CurrentCellNo=1} |
| 19 | local-declaration | 지역 변수를 선언합니다: var request=new CManualInspectionUiRequest{ExpectedVersion=controller.Snapshot.Version,Keys=keys,CurrentCellNo=1}; |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: request=new CManualInspectionUiRequest{ExpectedVersion=controller.Snapshot.Version,Keys=keys,CurrentCellNo=1} |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.ExecuteAsync(action,change?.Invoke(request)??request) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(request) |
| 20 | return | 호출자에게 값 또는 제어를 반환합니다: return controller.ExecuteAsync(action,change?.Invoke(request)??request); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Matrix` · L22–23

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:22–23](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L22-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Matrix(Program.Fixture, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:215:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| fixture | Program.Fixture | None | False /  |
| point | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | fixture.Review.CreateAllPlan(fixture.Recipe,point.BeamNo).Points.Single | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Single<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 23 | fixture.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fixture.Review.CreateAllPlan(fixture.Recipe,point.BeamNo).Points.Single(p=>p.CellNo==point.CellNo&&p.ShotNo==point.ShotNo) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fixture.Review.CreateAllPlan(fixture.Recipe,point.BeamNo) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(point.ShotNo,p.PixelCountX) |
| 23 | local-declaration | 지역 변수를 선언합니다: var p=fixture.Review.CreateAllPlan(fixture.Recipe,point.BeamNo).Points.Single(p=>p.CellNo==point.CellNo&&p.ShotNo==point.ShotNo); |
| 23 | return | 호출자에게 값 또는 제어를 반환합니다: return CReviewShotNameFormatter.ToMatrixName(point.ShotNo,p.PixelCountX); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: p=fixture.Review.CreateAllPlan(fixture.Recipe,point.BeamNo).Points.Single(p=>p.CellNo==point.CellNo&&p.ShotNo==point.ShotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L72–72

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.CsvWriterSeam.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L73–73

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.CsvWriterSeam.StateDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WatchRoots` · L74–74

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Program.CsvWriterSeam.WatchRoots |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSavedValues` · L75–75

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Program.CsvWriterSeam.LastSavedValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 75 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastSavedValues` · L75–75

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Program.CsvWriterSeam.LastSavedValues.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LastSavedValues` · L75–75

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.CsvWriterSeam.LastSavedValues.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ConsumedMeasurements` · L76–76

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> Program.CsvWriterSeam.ConsumedMeasurements |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSource` · L77–77

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource? Program.CsvWriterSeam.LastSource |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource? |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastSource` · L77–77

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource? Program.CsvWriterSeam.LastSource.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource? |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LastSource` · L77–77

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.CsvWriterSeam.LastSource.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Menu.Menus.CManualInspectionSource? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SuccessfulSaves` · L78–78

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.CsvWriterSeam.SuccessfulSaves |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `DeviceCalls` · L78–78

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.CsvWriterSeam.DeviceCalls |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SyntheticGuards` · L78–78

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.CsvWriterSeam.SyntheticGuards |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastReceiptPath` · L79–79

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.CsvWriterSeam.LastReceiptPath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastReceiptPath` · L79–79

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.CsvWriterSeam.LastReceiptPath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LastReceiptPath` · L79–79

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.CsvWriterSeam.LastReceiptPath.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastDrivingRows` · L80–80

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> Program.CsvWriterSeam.LastDrivingRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastDrivingRows` · L80–80

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> Program.CsvWriterSeam.LastDrivingRows.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LastDrivingRows` · L80–80

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.CsvWriterSeam.LastDrivingRows.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastCompanionTokens` · L81–81

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Program.CsvWriterSeam.LastCompanionTokens |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 81 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastCompanionTokens` · L81–81

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Program.CsvWriterSeam.LastCompanionTokens.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LastCompanionTokens` · L81–81

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.CsvWriterSeam.LastCompanionTokens.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `BeforeWrite` · L82–82

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Threading.Tasks.Task>? Program.CsvWriterSeam.BeforeWrite |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<System.Threading.Tasks.Task>? |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAsync` · L83–84

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:83–84](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L83-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Program.CsvWriterSeam.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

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
| 84 | fixture.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 84 | assignment | 값을 대상에 대입합니다: LastSource=await fixture.Backend.LoadAsync(path,token,displayKeys) |
| 84 | await | 비동기 완료를 기다립니다: await fixture.Backend.LoadAsync(path,token,displayKeys) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fixture.Backend.LoadAsync(path,token,displayKeys) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSavedOffsetSnapshotAsync` · L85–86

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:85–86](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L85-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> Program.CsvWriterSeam.ReadSavedOffsetSnapshotAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSavedOffsetSnapshot?> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 86 | fixture.Backend.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fixture.Backend.ReadSavedOffsetSnapshotAsync(source,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L87–87

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.CsvWriterSeam.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 87 | fixture.Backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fixture.Backend.EnsureCurrentAsync(source,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardOperation` · L88–88

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.CsvWriterSeam.GuardOperation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L89–90

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:89–90](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L89-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Program.CsvWriterSeam.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| key | string | None | False /  |
| kind | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND | None | False /  |
| progress | System.Action<string> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 90 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("No-device CSV seam does not execute equipment.") |
| 90 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("No-device CSV seam does not execute equipment."); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L91–92

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:91–92](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L91-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.CsvWriterSeam.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 92 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("No-device CSV seam does not execute equipment.") |
| 92 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("No-device CSV seam does not execute equipment."); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L93–93

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.CsvWriterSeam.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 93 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("No-device CSV seam does not stop equipment.") |
| 93 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("No-device CSV seam does not stop equipment."); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L94–110

[tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:94–110](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs#L94-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Program.CsvWriterSeam.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs:7650:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| identity | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumedMeasurements | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 96 | fixture.Backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | type.GetMethod("ValidateWorkingValues",flags)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 98 | type.GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 99 | type.GetMethod("SourceWithSaveState",BindingFlags.NonPublic&#124;BindingFlags.Static)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 99 | type.GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 100 | type.GetMethod("BuildWorkingRows",flags)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 100 | type.GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 101 | type.GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 102 | converted.Values.Select(row=>(ST_REVIEW_OFFSET_ROW)written.Invoke(null,[row])!).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 102 | converted.Values.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Select<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>) |
| 102 | written.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 103 | fixture.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 104 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 104 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 104 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 104 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 104 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 104 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 105 | before | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 106 | fixture.Offsets.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 107 | rows.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 107 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) |
| 107 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 108 | fixture.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 96 | await | 비동기 완료를 기다립니다: await fixture.Backend.EnsureCurrentAsync(source,token) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fixture.Backend.EnsureCurrentAsync(source,token) |
| 97 | local-declaration | 지역 변수를 선언합니다: var type=typeof(CManualInspectionBackend); |
| 97 | local-declaration | 지역 변수를 선언합니다: var flags=BindingFlags.NonPublic&#124;BindingFlags.Instance; |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: type=typeof(CManualInspectionBackend) |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: flags=BindingFlags.NonPublic&#124;BindingFlags.Instance |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.GetMethod("ValidateWorkingValues",flags)!.Invoke(fixture.Backend,[source,values]) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.GetMethod("ValidateWorkingValues",flags) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.GetMethod("SourceWithSaveState",BindingFlags.NonPublic&#124;BindingFlags.Static)!.Invoke(null,[source,identity]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.GetMethod("SourceWithSaveState",BindingFlags.NonPublic&#124;BindingFlags.Static) |
| 99 | local-declaration | 지역 변수를 선언합니다: var state=(CManualInspectionSource)type.GetMethod("SourceWithSaveState",BindingFlags.NonPublic&#124;BindingFlags.Static)!.Invoke(null,[source,identity])!; |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: state=(CManualInspectionSource)type.GetMethod("SourceWithSaveState",BindingFlags.NonPublic&#124;BindingFlags.Static)!.Invoke(null,[source,identity])! |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.GetMethod("BuildWorkingRows",flags)!.Invoke(fixture.Backend,[state,values,false]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.GetMethod("BuildWorkingRows",flags) |
| 100 | local-declaration | 지역 변수를 선언합니다: var converted=(Dictionary<string,ST_REVIEW_OFFSET_ROW>)type.GetMethod("BuildWorkingRows",flags)!.Invoke(fixture.Backend,[state,values,false])!; |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: converted=(Dictionary<string,ST_REVIEW_OFFSET_ROW>)type.GetMethod("BuildWorkingRows",flags)!.Invoke(fixture.Backend,[state,values,false])! |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.GetMethod("WrittenRow",BindingFlags.NonPublic&#124;BindingFlags.Static) |
| 101 | local-declaration | 지역 변수를 선언합니다: var written=type.GetMethod("WrittenRow",BindingFlags.NonPublic&#124;BindingFlags.Static)!; |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: written=type.GetMethod("WrittenRow",BindingFlags.NonPublic&#124;BindingFlags.Static)! |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: converted.Values.Select(row=>(ST_REVIEW_OFFSET_ROW)written.Invoke(null,[row])!).ToArray() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: converted.Values.Select(row=>(ST_REVIEW_OFFSET_ROW)written.Invoke(null,[row])!) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: written.Invoke(null,[row]) |
| 102 | local-declaration | 지역 변수를 선언합니다: var finalRows=converted.Values.Select(row=>(ST_REVIEW_OFFSET_ROW)written.Invoke(null,[row])!).ToArray(); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: finalRows=converted.Values.Select(row=>(ST_REVIEW_OFFSET_ROW)written.Invoke(null,[row])!).ToArray() |
| 103 | await | 비동기 완료를 기다립니다: await fixture.Offsets.LoadLatest(source.Context.RecipeId,token) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fixture.Offsets.LoadLatest(source.Context.RecipeId,token) |
| 103 | local-declaration | 지역 변수를 선언합니다: var previous=await fixture.Offsets.LoadLatest(source.Context.RecipeId,token); |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: previous=await fixture.Offsets.LoadLatest(source.Context.RecipeId,token) |
| 104 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(receipt,identity,token) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory,"SyntheticCsvSeam",Guid.NewGuid().ToString("N")+".json") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(receipt)!) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(receipt) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(receipt,identity,token) |
| 104 | local-declaration | 지역 변수를 선언합니다: var receipt=Path.Combine(StateDirectory,"SyntheticCsvSeam",Guid.NewGuid().ToString("N")+".json"); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: receipt=Path.Combine(StateDirectory,"SyntheticCsvSeam",Guid.NewGuid().ToString("N")+".json") |
| 105 | assignment | 값을 대상에 대입합니다: BeforeWrite=null |
| 105 | await | 비동기 완료를 기다립니다: await before() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before() |
| 105 | if | 조건에 따라 분기합니다: if (BeforeWrite is { } before) |
| 106 | await | 비동기 완료를 기다립니다: await fixture.Offsets.SaveNewIfUnchanged(source.Context.RecipeId,previous.FilePath,finalRows,receipt,token,expectedLatestContentSha256:previous.ContentSha256) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fixture.Offsets.SaveNewIfUnchanged(source.Context.RecipeId,previous.FilePath,finalRows,receipt,token,expectedLatestContentSha256:previous.ContentSha256) |
| 106 | local-declaration | 지역 변수를 선언합니다: var saved=await fixture.Offsets.SaveNewIfUnchanged(source.Context.RecipeId,previous.FilePath,finalRows,receipt,token,expectedLatestContentSha256:previous.ContentSha256); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: saved=await fixture.Offsets.SaveNewIfUnchanged(source.Context.RecipeId,previous.FilePath,finalRows,receipt,token,expectedLatestContentSha256:previous.ContentSha256) |
| 107 | assignment | 값을 대상에 대입합니다: LastReceiptPath=receipt |
| 107 | assignment | 값을 대상에 대입합니다: LastDrivingRows=rows.ToArray() |
| 107 | assignment | 값을 대상에 대입합니다: LastCompanionTokens=new Dictionary<string,string>(consumedMeasurements??new Dictionary<string,string>()) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.ToArray() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>(consumedMeasurements??new Dictionary<string,string>()) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>() |
| 108 | assignment | 값을 대상에 대입합니다: LastSource=await fixture.Backend.LoadAsync(null,token) |
| 108 | assignment | 값을 대상에 대입합니다: LastSavedValues=LastSource.Values |
| 108 | await | 비동기 완료를 기다립니다: await fixture.Backend.LoadAsync(null,token) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fixture.Backend.LoadAsync(null,token) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(saved.FilePath==LastSource.SavedOffsets!.FilePath) |
| 109 | return | 호출자에게 값 또는 제어를 반환합니다: return LastSource.Context.RevisionId; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveAsync"]
 N0["L105 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/RepresentativeApplyCsvCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
