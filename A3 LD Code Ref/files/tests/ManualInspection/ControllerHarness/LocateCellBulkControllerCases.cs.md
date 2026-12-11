# tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | f05728e61dcb91efd2c4ac862a01dc99c2282449a0c003db478486af858e618e |
| 파일 분류 | code |
| 원본 크기/행 | 11,654 bytes / 122 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/dee7db31f04f2cd7bfe8.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–122 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunLocateAndMultiCellChecks | MethodDeclaration | L8–113 | System.Threading.Tasks.Task Program.RunLocateAndMultiCellChecks() |
| MultiCellControllerFixture | MethodDeclaration | L114–121 | (Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController) Program.MultiCellControllerFixture() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunLocateAndMultiCellChecks` · L8–113

[tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:8–113](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L8-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunLocateAndMultiCellChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | Check | candidate | OverloadResolutionFailure |
| 12 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | c.Snapshot.Points.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 13 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions")).ToDictionary | candidate | OverloadResolutionFailure |
| 13 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string) |
| 13 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 14 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | True | candidate | OverloadResolutionFailure |
| 15 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | True | candidate | OverloadResolutionFailure |
| 18 | True | candidate | OverloadResolutionFailure |
| 18 | c.Snapshot.Points.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 18 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string) |
| 18 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 18 | files.All | unresolved | None |
| 18 | File.ReadAllBytes(p.Key).SequenceEqual | unresolved | None |
| 18 | File.ReadAllBytes | unresolved | None |
| 20 | Check | candidate | OverloadResolutionFailure |
| 22 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | True | candidate | OverloadResolutionFailure |
| 23 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | True | candidate | OverloadResolutionFailure |
| 25 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | double.IsNaN | resolved | bool double.IsNaN(double) |
| 26 | double.IsNaN | resolved | bool double.IsNaN(double) |
| 28 | Check | candidate | OverloadResolutionFailure |
| 32 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | f.Source.Points.Select(p=>p.Key=="P2"?p with{Masked=true}:p).ToArray | unresolved | None |
| 32 | f.Source.Points.Select | unresolved | None |
| 32 | c.EnsureLoaded | unresolved | None |
| 33 | new | unresolved | None |
| 33 | Do | candidate | OverloadResolutionFailure |
| 34 | new | unresolved | None |
| 34 | new | unresolved | None |
| 34 | new | unresolved | None |
| 34 | new | unresolved | None |
| 35 | Throws | candidate | OverloadResolutionFailure |
| 35 | Do | candidate | OverloadResolutionFailure |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | double.IsNaN | candidate | OverloadResolutionFailure |
| 36 | double.IsNaN | candidate | OverloadResolutionFailure |
| 39 | Check | candidate | OverloadResolutionFailure |
| 43 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | True | candidate | OverloadResolutionFailure |
| 48 | Check | candidate | OverloadResolutionFailure |
| 50 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 51 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 51 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 52 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 52 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 52 | cancelled.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 53 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | c.StopAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1391 |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | cleanup.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | double.IsNaN | resolved | bool double.IsNaN(double) |
| 57 | Check | candidate | OverloadResolutionFailure |
| 59 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 59 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 60 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 60 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 61 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | True | candidate | OverloadResolutionFailure |
| 62 | double.IsNaN | resolved | bool double.IsNaN(double) |
| 64 | Check | candidate | OverloadResolutionFailure |
| 66 | MultiCellControllerFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:107 |
| 66 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 67 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 68 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 69 | True | candidate | OverloadResolutionFailure |
| 69 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 69 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 70 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | True | candidate | OverloadResolutionFailure |
| 71 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 71 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 72 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | True | candidate | OverloadResolutionFailure |
| 74 | Check | candidate | OverloadResolutionFailure |
| 78 | MultiCellControllerFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:107 |
| 78 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | True | candidate | OverloadResolutionFailure |
| 81 | MultiCellControllerFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | d.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:107 |
| 81 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | True | candidate | OverloadResolutionFailure |
| 82 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | True | candidate | OverloadResolutionFailure |
| 84 | Check | candidate | OverloadResolutionFailure |
| 86 | MultiCellControllerFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:107 |
| 86 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | True | candidate | OverloadResolutionFailure |
| 87 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 89 | Check | candidate | OverloadResolutionFailure |
| 91 | MultiCellControllerFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG",OriginalMeasurement=p.OriginalMeasurement! with{Judge="NG"}}:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 91 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 92 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:107 |
| 92 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 92 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 93 | True | candidate | OverloadResolutionFailure |
| 95 | Check | candidate | OverloadResolutionFailure |
| 99 | MultiCellControllerFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 100 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:107 |
| 100 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | True | candidate | OverloadResolutionFailure |
| 101 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 102 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | True | candidate | OverloadResolutionFailure |
| 105 | Check | candidate | OverloadResolutionFailure |
| 107 | MultiCellControllerFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:107 |
| 107 | f.Source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 107 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 108 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | True | candidate | OverloadResolutionFailure |
| 110 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | True | candidate | OverloadResolutionFailure |
| 111 | f.CumulativeInitializations.Single | resolved | bool System.Collections.Generic.IEnumerable<bool>.Single<bool>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | await | 비동기 완료를 기다립니다: await Check("locate_reads_fresh_feedback_each_time_without_catalog_device_save_or_checkpoint",async()=> { var(f,c)=await Loaded();var loads=f.Loads;var checks=f.Ensures;var raw=c.Snapshot.Points.ToArray(); var files=Directory.GetF |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("locate_reads_fresh_feedback_each_time_without_catalog_device_save_or_checkpoint",async()=> { var(f,c)=await Loaded();var loads=f.Loads;var checks=f.Ensures;var raw=c.Snapshot.Points.ToArray(); var files=Directory.… |
| 12 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 12 | await | 비동기 완료를 기다립니다: await Loaded() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.ToArray() |
| 12 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 12 | local-declaration | 지역 변수를 선언합니다: var checks=f.Ensures; |
| 12 | local-declaration | 지역 변수를 선언합니다: var raw=c.Snapshot.Points.ToArray(); |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: checks=f.Ensures |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: raw=c.Snapshot.Points.ToArray() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions")).ToDictionary(p=>p,File.ReadAllBytes) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions")) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 13 | local-declaration | 지역 변수를 선언합니다: var files=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions")).ToDictionary(p=>p,File.ReadAllBytes); |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: files=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions")).ToDictionary(p=>p,File.ReadAllBytes) |
| 14 | assignment | 값을 대상에 대입합니다: f.Position=new("P2",.234,1.25) |
| 14 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("P2",.234,1.25) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CurrentPositionPointKey=="P2") |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.StageXmm,.234) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.StageYmm,1.25) |
| 16 | assignment | 값을 대상에 대입합니다: f.Position=new("P3",.45,3.25) |
| 16 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("P3",.45,3.25) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CurrentPositionPointKey=="P3"&&f.PositionReads==2&&f.Ensures==checks+2&&f.Loads==loads&&f.Executed.Count==0&&f.Saves==0) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.SequenceEqual(raw)&&files.Count==Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions")).Length&&files.All(p=>File.ReadAllBytes(p.Key).SequenceEqual(p.Value))) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.SequenceEqual(raw) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions")) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.All(p=>File.ReadAllBytes(p.Key).SequenceEqual(p.Value)) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(p.Key).SequenceEqual(p.Value) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(p.Key) |
| 20 | await | 비동기 완료를 기다립니다: await Check("locate_unknown_feedback_clears_recent_point_without_fabricating_nearest_match",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]);True(c.Snapshot.CurrentPositionPointKey=="P1"); |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("locate_unknown_feedback_clears_recent_point_without_fabricating_nearest_match",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]);True(c.Snapshot.CurrentPositionPointKey=="P… |
| 22 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 22 | await | 비동기 완료를 기다립니다: await Loaded() |
| 22 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CurrentPositionPointKey=="P1") |
| 23 | assignment | 값을 대상에 대입합니다: f.Position=new(null,50,60) |
| 23 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null,50,60) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CurrentPositionPointKey is null&&c.Snapshot.StageXmm==50&&c.Snapshot.StageYmm==60&&f.Executed.Count==1&&f.Saves==0) |
| 25 | assignment | 값을 대상에 대입합니다: f.Position=new(null,double.NaN,double.NaN) |
| 25 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null,double.NaN,double.NaN) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CurrentPositionPointKey is null&&double.IsNaN(c.Snapshot.StageXmm)&&double.IsNaN(c.Snapshot.StageYmm)&&f.PositionReads==2) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(c.Snapshot.StageXmm) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(c.Snapshot.StageYmm) |
| 28 | await | 비동기 완료를 기다립니다: await Check("locate_unknown_masked_and_nonfinite_point_responses_never_publish_old_highlight",async()=> { foreach(var kind in new[]{"unknown","masked","nan","infinity"}) { var(f,c)=Fixture();if(kind=="masked")f.Source=f.Source wit |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("locate_unknown_masked_and_nonfinite_point_responses_never_publish_old_highlight",async()=> { foreach(var kind in new[]{"unknown","masked","nan","infinity"}) { var(f,c)=Fixture();if(kind=="masked")f.Source=f.Source… |
| 30 | foreach | 컬렉션 요소를 순회합니다: foreach (var kind in new[]{"unknown","masked","nan","infinity"}) |
| 32 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 32 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{Masked=true}:p).ToArray()} |
| 32 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{Masked=true}:p).ToArray() |
| 32 | assignment | 값을 대상에 대입합니다: Masked=true |
| 32 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with{Masked=true}:p).ToArray() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with{Masked=true}:p) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 32 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P2"?p with{Masked=true}:p |
| 32 | if | 조건에 따라 분기합니다: if (kind=="masked") |
| 33 | assignment | 값을 대상에 대입합니다: f.Position=new("P1",1,2) |
| 33 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("P1",1,2) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 34 | assignment | 값을 대상에 대입합니다: f.Position=kind switch{"unknown"=>new("absent",1,2),"masked"=>new("P2",1,2),"nan"=>new("P1",double.NaN,2),_=>new("P1",1,double.PositiveInfinity)} |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("absent",1,2) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("P2",1,2) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("P1",double.NaN,2) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("P1",1,double.PositiveInfinity) |
| 34 | switch-expression | 값별 결과식을 선택합니다: kind switch{"unknown"=>new("absent",1,2),"masked"=>new("P2",1,2),"nan"=>new("P1",double.NaN,2),_=>new("P1",1,double.PositiveInfinity)} |
| 35 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CurrentPositionPointKey is null&&double.IsNaN(c.Snapshot.StageXmm)&&double.IsNaN(c.Snapshot.StageYmm)&&!c.IsBusy&&f.Saves==0&&f.Executed.Count==0) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(c.Snapshot.StageXmm) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(c.Snapshot.StageYmm) |
| 39 | await | 비동기 완료를 기다립니다: await Check("locate_stale_authority_or_equipment_interlock_rejects_before_position_reader",async()=> { foreach(var interlock in new[]{false,true}) { var(f,c)=await Loaded();f.Position=new("P1",1,2);if(interlock)f.RejectGuard=true; |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("locate_stale_authority_or_equipment_interlock_rejects_before_position_reader",async()=> { foreach(var interlock in new[]{false,true}) { var(f,c)=await Loaded();f.Position=new("P1",1,2);if(interlock)f.RejectGuard=t… |
| 41 | foreach | 컬렉션 요소를 순회합니다: foreach (var interlock in new[]{false,true}) |
| 43 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 43 | assignment | 값을 대상에 대입합니다: f.Position=new("P1",1,2) |
| 43 | assignment | 값을 대상에 대입합니다: f.RejectGuard=true |
| 43 | assignment | 값을 대상에 대입합니다: f.Stale=true |
| 43 | await | 비동기 완료를 기다립니다: await Loaded() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("P1",1,2) |
| 43 | else | 앞 조건이 거짓인 경로입니다: else |
| 43 | if | 조건에 따라 분기합니다: if (interlock) |
| 44 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.PositionReads==0&&f.Executed.Count==0&&f.Saves==0&&c.Snapshot.CurrentPositionPointKey is null&&!c.IsBusy) |
| 48 | await | 비동기 완료를 기다립니다: await Check("locate_cancellation_waits_for_fresh_reader_cleanup_and_does_not_restore_previous_point",async()=> { var(f,c)=await Loaded();f.Position=new("P1",1,2);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition); va |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("locate_cancellation_waits_for_fresh_reader_cleanup_and_does_not_restore_previous_point",async()=> { var(f,c)=await Loaded();f.Position=new("P1",1,2);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition)… |
| 50 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 50 | assignment | 값을 대상에 대입합니다: f.Position=new("P1",1,2) |
| 50 | await | 비동기 완료를 기다립니다: await Loaded() |
| 50 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("P1",1,2) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 51 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 51 | local-declaration | 지역 변수를 선언합니다: var cancelled=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 51 | local-declaration | 지역 변수를 선언합니다: var cleanup=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: cancelled=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: cleanup=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 52 | assignment | 값을 대상에 대입합니다: f.PositionHook=async token=>{entered.TrySetResult();try{await Task.Delay(Timeout.Infinite,token);}catch(OperationCanceledException){cancelled.TrySetResult();await cleanup.Task;throw;}} |
| 52 | await | 비동기 완료를 기다립니다: await Task.Delay(Timeout.Infinite,token) |
| 52 | await | 비동기 완료를 기다립니다: await cleanup.Task |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(Timeout.Infinite,token) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancelled.TrySetResult() |
| 52 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 52 | throw | 예외를 발생/전달합니다: throw; |
| 52 | try | 예외 처리 범위입니다: try |
| 53 | await | 비동기 완료를 기다립니다: await entered.Task |
| 53 | await | 비동기 완료를 기다립니다: await cancelled.Task |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.StopAsync() |
| 53 | local-declaration | 지역 변수를 선언합니다: var read=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition); |
| 53 | local-declaration | 지역 변수를 선언합니다: var stop=c.StopAsync(); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: read=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: stop=c.StopAsync() |
| 54 | await | 비동기 완료를 기다립니다: await stop |
| 54 | await | 비동기 완료를 기다립니다: await read |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy&&!stop.IsCompleted&&c.Snapshot.CurrentPositionPointKey is null) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cleanup.TrySetResult() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&f.PositionReads==2&&f.StopCalls==0&&f.Executed.Count==0&&f.Saves==0&&c.Snapshot.CurrentPositionPointKey is null&&double.IsNaN(c.Snapshot.StageXmm)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(c.Snapshot.StageXmm) |
| 57 | await | 비동기 완료를 기다립니다: await Check("locate_delayed_old_frame_feedback_is_rejected_without_recent_result_fallback",async()=> { var(f,c)=await Loaded();f.Position=new("P1",1,2);var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsync |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("locate_delayed_old_frame_feedback_is_rejected_without_recent_result_fallback",async()=> { var(f,c)=await Loaded();f.Position=new("P1",1,2);var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsA… |
| 59 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 59 | assignment | 값을 대상에 대입합니다: f.Position=new("P1",1,2) |
| 59 | await | 비동기 완료를 기다립니다: await Loaded() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("P1",1,2) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 59 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 59 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 60 | assignment | 값을 대상에 대입합니다: f.PositionHook=async _=>{entered.TrySetResult();await release.Task;} |
| 60 | await | 비동기 완료를 기다립니다: await release.Task |
| 60 | await | 비동기 완료를 기다립니다: await entered.Task |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 60 | local-declaration | 지역 변수를 선언합니다: var read=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: read=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 61 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Context=f.Source.Context with{RunId="NEXT-RUN"}} |
| 61 | assignment | 값을 대상에 대입합니다: Context=f.Source.Context with{RunId="NEXT-RUN"} |
| 61 | assignment | 값을 대상에 대입합니다: RunId="NEXT-RUN" |
| 61 | await | 비동기 완료를 기다립니다: await Throws(()=>read) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.TrySetResult() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>read) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CurrentPositionPointKey is null&&double.IsNaN(c.Snapshot.StageXmm)&&f.Executed.Count==0&&f.Saves==0&&!c.IsBusy) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(c.Snapshot.StageXmm) |
| 64 | await | 비동기 완료를 기다립니다: await Check("overview_selected_cells_use_one_combined_csv_and_one_undo_redo_with_outside_large_raw_preserved",async()=> { var(f,c)=MultiCellControllerFixture();await c.EnsureLoaded();var outside=c.Snapshot.Points.Single(p=>p.Key== |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("overview_selected_cells_use_one_combined_csv_and_one_undo_redo_with_outside_large_raw_preserved",async()=> { var(f,c)=MultiCellControllerFixture();await c.EnsureLoaded();var outside=c.Snapshot.Points.Single(p=>p.K… |
| 66 | assignment | 값을 대상에 대입합니다: var(f,c)=MultiCellControllerFixture() |
| 66 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MultiCellControllerFixture() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 66 | local-declaration | 지역 변수를 선언합니다: var outside=c.Snapshot.Points.Single(p=>p.Key=="P3"); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: outside=c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 67 | assignment | 값을 대상에 대입합니다: CurrentCellNo=null |
| 67 | assignment | 값을 대상에 대입합니다: CellNos=[2,1,2] |
| 67 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1"],r=>r with{CurrentCellNo=null,CellNos=[2,1,2]}) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1"],r=>r with{CurrentCellNo=null,CellNos=[2,1,2]}) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.UndoOffsetCount==1&&c.Snapshot.RedoOffsetCount==0&&f.Source.Values["P1"]==new ST_MANUAL_OFFSET(13,-3)&&f.Source.Values["P2"]==new ST_MANUAL_OFFSET(21,4)) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(13,-3) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(21,4) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p=>p.Key=="P3")==outside&&f.Source.Values["P3"]==new ST_MANUAL_OFFSET(500,-700)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(500,-700) |
| 70 | assignment | 값을 대상에 대입합니다: CurrentCellNo=null |
| 70 | assignment | 값을 대상에 대입합니다: CellNos=[1,2] |
| 70 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,2]})) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,2]})) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,2]}) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 71 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==2&&f.Source.Values["P1"]==new ST_MANUAL_OFFSET(10,-2)&&f.Source.Values["P2"]==new ST_MANUAL_OFFSET(20,5)&&c.Snapshot.UndoOffsetCount==0&&c.Snapshot.RedoOffsetCount==1) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(10,-2) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(20,5) |
| 72 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==3&&f.Source.Values["P1"].XUm==13&&f.Source.Values["P2"].XUm==21&&f.Source.Values["P3"].XUm==500&&f.Executed.Count==0) |
| 74 | await | 비동기 완료를 기다립니다: await Check("overview_bulk_requires_explicit_positive_existing_cells_and_rejects_open_cell_conflict",async()=> { foreach(var cells in new int[][]{[],[0],[-1],[99],[1,99],[1,-2]}) { var(f,c)=MultiCellControllerFixture();await c.Ens |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("overview_bulk_requires_explicit_positive_existing_cells_and_rejects_open_cell_conflict",async()=> { foreach(var cells in new int[][]{[],[0],[-1],[99],[1,99],[1,-2]}) { var(f,c)=MultiCellControllerFixture();await c… |
| 76 | foreach | 컬렉션 요소를 순회합니다: foreach (var cells in new int[][]{[],[0],[-1],[99],[1,99],[1,-2]}) |
| 78 | assignment | 값을 대상에 대입합니다: var(f,c)=MultiCellControllerFixture() |
| 78 | assignment | 값을 대상에 대입합니다: CurrentCellNo=null |
| 78 | assignment | 값을 대상에 대입합니다: CellNos=cells |
| 78 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 78 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=cells})) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MultiCellControllerFixture() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=cells})) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=cells}) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Source.Values["P1"].XUm==10&&f.Source.Values["P2"].XUm==20&&!c.Snapshot.IsOffsetEditPending&&!c.IsBusy) |
| 81 | assignment | 값을 대상에 대입합니다: var(g,d)=MultiCellControllerFixture() |
| 81 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 81 | assignment | 값을 대상에 대입합니다: CellNos=[1,2] |
| 81 | await | 비동기 완료를 기다립니다: await d.EnsureLoaded() |
| 81 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(d,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=1,CellNos=[1,2]})) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MultiCellControllerFixture() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: d.EnsureLoaded() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(d,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=1,CellNos=[1,2]})) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(d,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=1,CellNos=[1,2]}) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(g.Saves==0) |
| 82 | assignment | 값을 대상에 대입합니다: CurrentCellNo=-1 |
| 82 | assignment | 값을 대상에 대입합니다: CellNos=[1] |
| 82 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(d,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=-1,CellNos=[1]})) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(d,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=-1,CellNos=[1]})) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(d,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=-1,CellNos=[1]}) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(g.Saves==0) |
| 84 | await | 비동기 완료를 기다립니다: await Check("overview_single_explicit_cell_does_not_expand_to_selected_keys_or_other_cells",async()=> { var(f,c)=MultiCellControllerFixture();await c.EnsureLoaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1","P3"],r |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("overview_single_explicit_cell_does_not_expand_to_selected_keys_or_other_cells",async()=> { var(f,c)=MultiCellControllerFixture();await c.EnsureLoaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1","P3… |
| 86 | assignment | 값을 대상에 대입합니다: var(f,c)=MultiCellControllerFixture() |
| 86 | assignment | 값을 대상에 대입합니다: CurrentCellNo=0 |
| 86 | assignment | 값을 대상에 대입합니다: CellNos=[2] |
| 86 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 86 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1","P3"],r=>r with{CurrentCellNo=0,CellNos=[2]}) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MultiCellControllerFixture() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1","P3"],r=>r with{CurrentCellNo=0,CellNos=[2]}) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Source.Values["P1"].XUm==10&&f.Source.Values["P2"]==new ST_MANUAL_OFFSET(21,4)&&f.Source.Values["P3"].XUm==500&&c.Snapshot.UndoOffsetCount==1) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(21,4) |
| 89 | await | 비동기 완료를 기다립니다: await Check("overview_multi_cell_excludes_ng_without_changing_raw_or_unselected_cells",async()=> { var(f,c)=MultiCellControllerFixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG",Origina |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("overview_multi_cell_excludes_ng_without_changing_raw_or_unselected_cells",async()=> { var(f,c)=MultiCellControllerFixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG",Ori… |
| 91 | assignment | 값을 대상에 대입합니다: var(f,c)=MultiCellControllerFixture() |
| 91 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG",OriginalMeasurement=p.OriginalMeasurement! with{Judge="NG"}}:p).ToArray()} |
| 91 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG",OriginalMeasurement=p.OriginalMeasurement! with{Judge="NG"}}:p).ToArray() |
| 91 | assignment | 값을 대상에 대입합니다: Judge="NG" |
| 91 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=p.OriginalMeasurement! with{Judge="NG"} |
| 91 | assignment | 값을 대상에 대입합니다: Judge="NG" |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MultiCellControllerFixture() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG",OriginalMeasurement=p.OriginalMeasurement! with{Judge="NG"}}:p).ToArray() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG",OriginalMeasurement=p.OriginalMeasurement! with{Judge="NG"}}:p) |
| 91 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P2"?p with{Judge="NG",OriginalMeasurement=p.OriginalMeasurement! with{Judge="NG"}}:p |
| 92 | assignment | 값을 대상에 대입합니다: CurrentCellNo=null |
| 92 | assignment | 값을 대상에 대입합니다: CellNos=[1,2] |
| 92 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 92 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,2]}) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,2]}) |
| 92 | local-declaration | 지역 변수를 선언합니다: var raw=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: raw=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Source.Values["P1"].XUm==13&&f.Source.Values["P2"].XUm==20&&ng.OriginalJudge=="NG"&&ng.OriginalXUm==raw.OriginalXUm&&ng.WorkingJudge=="NG"&&f.Source.Values["P3"].XUm==500) |
| 93 | local-declaration | 지역 변수를 선언합니다: var ng=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: ng=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 95 | await | 비동기 완료를 기다립니다: await Check("overview_multi_cell_field_or_csv_failure_is_atomic_and_can_retry_without_consuming_raw",async()=> { foreach(var invalidField in new[]{false,true}) { var(f,c)=MultiCellControllerFixture();if(invalidField)f.Source=f.Sou |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("overview_multi_cell_field_or_csv_failure_is_atomic_and_can_retry_without_consuming_raw",async()=> { foreach(var invalidField in new[]{false,true}) { var(f,c)=MultiCellControllerFixture();if(invalidField)f.Source=f… |
| 97 | foreach | 컬렉션 요소를 순회합니다: foreach (var invalidField in new[]{false,true}) |
| 99 | assignment | 값을 대상에 대입합니다: var(f,c)=MultiCellControllerFixture() |
| 99 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{FieldEvaluator=(point,_,_)=>new(point.CellNo!=2,"synthetic cell2 field failure")} |
| 99 | assignment | 값을 대상에 대입합니다: FieldEvaluator=(point,_,_)=>new(point.CellNo!=2,"synthetic cell2 field failure") |
| 99 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MultiCellControllerFixture() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo!=2,"synthetic cell2 field failure") |
| 99 | else | 앞 조건이 거짓인 경로입니다: else |
| 99 | if | 조건에 따라 분기합니다: if (invalidField) |
| 100 | assignment | 값을 대상에 대입합니다: CurrentCellNo=null |
| 100 | assignment | 값을 대상에 대입합니다: CellNos=[1,2] |
| 100 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 100 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,2]})) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,2]})) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,2]}) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.UndoOffsetCount==0&&f.Source.Values["P1"].XUm==10&&f.Source.Values["P2"].XUm==20&&c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm==3&&!c.IsBusy) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 102 | assignment | 값을 대상에 대입합니다: f.FailSave=false |
| 102 | assignment | 값을 대상에 대입합니다: CurrentCellNo=null |
| 102 | assignment | 값을 대상에 대입합니다: CellNos=[1,2] |
| 102 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,2]}) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,2]}) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Source.Values["P1"].XUm==13&&f.Source.Values["P2"].XUm==21) |
| 102 | if | 조건에 따라 분기합니다: if (!invalidField) |
| 105 | await | 비동기 완료를 기다립니다: await Check("overview_pending_csv_is_exactly_its_single_cell_and_never_expands_to_multiple_cells",async()=> { var(f,c)=MultiCellControllerFixture();await c.EnsureLoaded();f.ImportedBundleValues=f.Source.Points.ToDictionary(p=>p.Ke |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("overview_pending_csv_is_exactly_its_single_cell_and_never_expands_to_multiple_cells",async()=> { var(f,c)=MultiCellControllerFixture();await c.EnsureLoaded();f.ImportedBundleValues=f.Source.Points.ToDictionary(p=>… |
| 107 | assignment | 값을 대상에 대입합니다: var(f,c)=MultiCellControllerFixture() |
| 107 | assignment | 값을 대상에 대입합니다: f.ImportedBundleValues=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(7,-1)) |
| 107 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MultiCellControllerFixture() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(7,-1)) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(7,-1) |
| 108 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 108 | assignment | 값을 대상에 대입합니다: ResultPath="synthetic.csv" |
| 108 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,[],r=>r with{CurrentCellNo=1,ResultPath="synthetic.csv"}) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,[],r=>r with{CurrentCellNo=1,ResultPath="synthetic.csv"}) |
| 109 | assignment | 값을 대상에 대입합니다: CurrentCellNo=null |
| 109 | assignment | 값을 대상에 대입합니다: CellNos=cells |
| 109 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=cells})) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=cells})) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=cells}) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.IsOffsetEditPending&&c.Snapshot.PendingOffsetCellNo==1) |
| 109 | foreach | 컬렉션 요소를 순회합니다: foreach (var cells in new int[][]{[1,2],[2]}) |
| 110 | assignment | 값을 대상에 대입합니다: CurrentCellNo=null |
| 110 | assignment | 값을 대상에 대입합니다: CellNos=[1,1] |
| 110 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,1]}) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=null,CellNos=[1,1]}) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&!c.Snapshot.IsOffsetEditPending&&f.Source.Values["P1"].XUm==7&&f.Source.Values["P2"].XUm==20&&f.Source.Values["P3"].XUm==500&&c.Snapshot.UndoOffsetCount==1&&f.CumulativeInitializations.Single()==false) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CumulativeInitializations.Single() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunLocateAndMultiCellChecks"]
 N0["L30 foreach"]
 M -->|포함| N0
 N1["L32 if"]
 N0 -->|포함| N1
 N2["L34 switch-expression"]
 N0 -->|포함| N2
 N3["L41 foreach"]
 M -->|포함| N3
 N4["L43 else"]
 N3 -->|포함| N4
 N5["L43 if"]
 N3 -->|포함| N5
 N6["L52 catch"]
 M -->|포함| N6
 N7["L52 try"]
 M -->|포함| N7
 N8["L76 foreach"]
 M -->|포함| N8
 N9["L97 foreach"]
 M -->|포함| N9
 N10["L99 else"]
 N9 -->|포함| N10
 N11["L99 if"]
 N9 -->|포함| N11
 N12["L102 if"]
 N9 -->|포함| N12
 N13["L109 foreach"]
 M -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MultiCellControllerFixture` · L114–121

[tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:114–121](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs#L114-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController) Program.MultiCellControllerFixture() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController) |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 116 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | f.Source.Points.Select((p,index)=>p with{CellNo=index+1}).ToArray | unresolved | None |
| 118 | f.Source.Points.Select | unresolved | None |
| 119 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 119 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 119 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 119 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 116 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Points=f.Source.Points.Select((p,index)=>p with{CellNo=index+1}).ToArray(), Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)},{"P2",new(20,5)},{"P3",new(500,-700)}} } |
| 118 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select((p,index)=>p with{CellNo=index+1}).ToArray() |
| 118 | assignment | 값을 대상에 대입합니다: CellNo=index+1 |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select((p,index)=>p with{CellNo=index+1}).ToArray() |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select((p,index)=>p with{CellNo=index+1}) |
| 119 | assignment | 값을 대상에 대입합니다: Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)},{"P2",new(20,5)},{"P3",new(500,-700)}} |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)},{"P2",new(20,5)},{"P3",new(500,-700)}} |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(500,-700) |
| 120 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,c); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/LocateCellBulkControllerCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
