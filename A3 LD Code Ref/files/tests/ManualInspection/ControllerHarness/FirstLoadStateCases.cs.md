# tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 20a441347217b84192a09e3d8d6a3f4ca3b8306a754884fdc1756b9c7d1a1530 |
| 파일 분류 | code |
| 원본 크기/행 | 13,982 bytes / 123 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/0ccb7b654f67930fb5ec.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 8–123 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunFirstLoadStateChecks | MethodDeclaration | L10–122 | System.Threading.Tasks.Task Program.RunFirstLoadStateChecks() |
| Empty | LocalFunctionStatement | L12–14 | void Empty(Program.FakeBackend) |
| Copy | LocalFunctionStatement | L15–15 | System.Threading.Tasks.Task Copy(Drilling.UI.Menu.Menus.CManualInspectionController, string, string) |
| Checkpoint | LocalFunctionStatement | L16–16 | string Checkpoint(Program.FakeBackend) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunFirstLoadStateChecks` · L10–122

[tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:10–122](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L10-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunFirstLoadStateChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:181:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | Check | candidate | OverloadResolutionFailure |
| 19 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Empty | candidate | OverloadResolutionFailure |
| 19 | Do | candidate | OverloadResolutionFailure |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | c.Snapshot.Points.All | unresolved | None |
| 20 | Copy | candidate | OverloadResolutionFailure |
| 20 | c.Snapshot.Points.Single | unresolved | None |
| 21 | True | candidate | OverloadResolutionFailure |
| 22 | Throws | candidate | OverloadResolutionFailure |
| 22 | Do | candidate | OverloadResolutionFailure |
| 22 | True | candidate | OverloadResolutionFailure |
| 24 | Check | candidate | OverloadResolutionFailure |
| 26 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | f.Source.Points.Select(p=>p.Key=="P1"?blank:p).ToArray | unresolved | None |
| 27 | f.Source.Points.Select | unresolved | None |
| 27 | f.Source.Values.ToDictionary | unresolved | None |
| 27 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 27 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 28 | Do | candidate | OverloadResolutionFailure |
| 28 | c.Snapshot.Points.Single | unresolved | None |
| 28 | Copy | candidate | OverloadResolutionFailure |
| 29 | c.Snapshot.Points.Single | unresolved | None |
| 29 | True | candidate | OverloadResolutionFailure |
| 30 | Do | candidate | OverloadResolutionFailure |
| 30 | True | candidate | OverloadResolutionFailure |
| 30 | c.Snapshot.Points.Single | unresolved | None |
| 32 | Check | candidate | OverloadResolutionFailure |
| 34 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Empty | candidate | OverloadResolutionFailure |
| 34 | Do | candidate | OverloadResolutionFailure |
| 34 | Copy | candidate | OverloadResolutionFailure |
| 35 | new CManualInspectionController | candidate | OverloadResolutionFailure |
| 35 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 36 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 37 | True | candidate | OverloadResolutionFailure |
| 39 | Check | candidate | OverloadResolutionFailure |
| 41 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Checkpoint | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | File.ReadAllBytesAsync | unresolved | None |
| 42 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 42 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 43 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | File.ReadAllBytes(backups[0]).SequenceEqual | unresolved | None |
| 44 | File.ReadAllBytes | unresolved | None |
| 44 | File.ReadAllBytes(checkpoint).SequenceEqual | unresolved | None |
| 44 | File.ReadAllBytes | unresolved | None |
| 45 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 45 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 45 | True | candidate | OverloadResolutionFailure |
| 46 | File.ReadAllTextAsync | unresolved | None |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | json.Contains | unresolved | None |
| 46 | json.Contains | unresolved | None |
| 47 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | True | candidate | OverloadResolutionFailure |
| 47 | f.Executed.Last | resolved | string System.Collections.Generic.IEnumerable<string>.Last<string>() |
| 49 | Check | candidate | OverloadResolutionFailure |
| 51 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 52 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 52 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 53 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 56 | Check | candidate | OverloadResolutionFailure |
| 58 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 59 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Do | candidate | OverloadResolutionFailure |
| 60 | True | candidate | OverloadResolutionFailure |
| 61 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 61 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Checkpoint | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | File.ReadAllBytesAsync | unresolved | None |
| 66 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 66 | File.WriteAllTextAsync | unresolved | None |
| 66 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 67 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | File.ReadAllBytes(checkpoint).SequenceEqual | unresolved | None |
| 67 | File.ReadAllBytes | unresolved | None |
| 68 | File.Delete | unresolved | None |
| 68 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 70 | Check | candidate | OverloadResolutionFailure |
| 74 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Checkpoint | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | JsonNode.Parse | candidate | OverloadResolutionFailure |
| 74 | File.ReadAllTextAsync | unresolved | None |
| 75 | new JsonObject | resolved | System.Text.Json.Nodes.JsonObject.JsonObject(System.Text.Json.Nodes.JsonNodeOptions?) |
| 75 | new JsonArray | resolved | System.Text.Json.Nodes.JsonArray.JsonArray(params System.ReadOnlySpan<System.Text.Json.Nodes.JsonNode?>) |
| 76 | File.WriteAllTextAsync | unresolved | None |
| 76 | node.ToJsonString | resolved | string System.Text.Json.Nodes.JsonNode.ToJsonString(System.Text.Json.JsonSerializerOptions?) |
| 76 | File.ReadAllBytesAsync | unresolved | None |
| 76 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 76 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | True | candidate | OverloadResolutionFailure |
| 77 | File.ReadAllBytes(checkpoint).SequenceEqual | unresolved | None |
| 77 | File.ReadAllBytes | unresolved | None |
| 77 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 77 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 80 | Check | candidate | OverloadResolutionFailure |
| 82 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Checkpoint | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 83 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 83 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |
| 84 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | True | candidate | OverloadResolutionFailure |
| 85 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | True | candidate | OverloadResolutionFailure |
| 85 | File.ReadAllText(checkpoint).Contains | unresolved | None |
| 85 | File.ReadAllText | unresolved | None |
| 87 | Check | candidate | OverloadResolutionFailure |
| 89 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 90 | True | candidate | OverloadResolutionFailure |
| 92 | Check | candidate | OverloadResolutionFailure |
| 94 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | True | candidate | OverloadResolutionFailure |
| 95 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | True | candidate | OverloadResolutionFailure |
| 97 | Check | candidate | OverloadResolutionFailure |
| 99 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Empty | candidate | OverloadResolutionFailure |
| 99 | Do | candidate | OverloadResolutionFailure |
| 99 | Copy | candidate | OverloadResolutionFailure |
| 100 | Do | candidate | OverloadResolutionFailure |
| 101 | True | candidate | OverloadResolutionFailure |
| 101 | c.Snapshot.Points.All | unresolved | None |
| 103 | Check | candidate | OverloadResolutionFailure |
| 105 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p).ToArray | unresolved | None |
| 105 | f.Source.Points.Select | unresolved | None |
| 106 | Do | candidate | OverloadResolutionFailure |
| 106 | Copy | candidate | OverloadResolutionFailure |
| 106 | c.Snapshot.Points.Single | unresolved | None |
| 107 | Archive | candidate | OverloadResolutionFailure |
| 107 | OpenFile | candidate | OverloadResolutionFailure |
| 107 | Do | candidate | OverloadResolutionFailure |
| 108 | Do | candidate | OverloadResolutionFailure |
| 108 | c.Snapshot.Points.Single | unresolved | None |
| 109 | True | candidate | OverloadResolutionFailure |
| 109 | c.Snapshot.Points.Single | unresolved | None |
| 110 | new CManualInspectionController | candidate | OverloadResolutionFailure |
| 110 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | True | candidate | OverloadResolutionFailure |
| 110 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 112 | Check | candidate | OverloadResolutionFailure |
| 116 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p).ToArray | unresolved | None |
| 116 | f.Source.Points.Select | unresolved | None |
| 116 | f.Source.Values.ToDictionary | unresolved | None |
| 116 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 116 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 117 | Do | candidate | OverloadResolutionFailure |
| 117 | Copy | candidate | OverloadResolutionFailure |
| 117 | Throws | candidate | OverloadResolutionFailure |
| 117 | Do | candidate | OverloadResolutionFailure |
| 118 | new | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:67 |
| 118 | Do | candidate | OverloadResolutionFailure |
| 118 | Copy | candidate | OverloadResolutionFailure |
| 118 | c.Snapshot.Points.Single | unresolved | None |
| 118 | c.Snapshot.Points.Single | unresolved | None |
| 119 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | await | 비동기 완료를 기다립니다: await Check("first_load_empty_reference_copies_absent_state_without_save_motion_or_fake_zero",async()=> { var(f,c)=Fixture();Empty(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);True(c.Snapshot.Points.All(p=>p.Can |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_empty_reference_copies_absent_state_without_save_motion_or_fake_zero",async()=> { var(f,c)=Fixture();Empty(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);True(c.Snapshot.Points.All(p=>p… |
| 19 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 19 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Empty(f) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.All(p=>p.CanCopyReferenceState&&!p.CanCopyAsReference)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.CanCopyReferenceState&&!p.CanCopyAsReference) |
| 20 | await | 비동기 완료를 기다립니다: await Copy(c) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(c) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 20 | local-declaration | 지역 변수를 선언합니다: var p=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: p=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.IsMeasurementStateCleared&&p.WorkingJudge=="UNMEASURED"&&p.MeasurementXUm is null&&p.MeasurementYUm is null&&!p.HasMeasurementHistory&&p.AppliedLevel is null&&!c.Snapshot.CanBulkApply&&f.Saves==0&&f.Executed.Count… |
| 22 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"])) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"])) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 24 | await | 비동기 완료를 기다립니다: await Check("first_load_blank_state_preserves_existing_nonzero_base_and_original_then_undo",async()=> { var(f,c)=Fixture();var blank=f.Source.Points[0] with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeas |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_blank_state_preserves_existing_nonzero_base_and_original_then_undo",async()=> { var(f,c)=Fixture();var blank=f.Source.Points[0] with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,Original… |
| 26 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 26 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 26 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 26 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 26 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 26 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 26 | local-declaration | 지역 변수를 선언합니다: var blank=f.Source.Points[0] with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}; |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: blank=f.Source.Points[0] with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null} |
| 27 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P1"?blank:p).ToArray(),Values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key=="P2"?new ST_MANUAL_OFFSET(13,-8):p.Value),AppliedOffsetKeys=new HashSet<string>{"P2"}} |
| 27 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P1"?blank:p).ToArray() |
| 27 | assignment | 값을 대상에 대입합니다: Values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key=="P2"?new ST_MANUAL_OFFSET(13,-8):p.Value) |
| 27 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys=new HashSet<string>{"P2"} |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?blank:p).ToArray() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?blank:p) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key=="P2"?new ST_MANUAL_OFFSET(13,-8):p.Value) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(13,-8) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>{"P2"} |
| 27 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P1"?blank:p |
| 27 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P2"?new ST_MANUAL_OFFSET(13,-8):p.Value |
| 28 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 28 | await | 비동기 완료를 기다립니다: await Copy(c) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(c) |
| 28 | local-declaration | 지역 변수를 선언합니다: var original=c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm; |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: original=c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.IsMeasurementStateCleared&&!p.IsMeasurementOffsetInitialized&&p.BaseXUm==13&&p.BaseYUm==-8&&p.OriginalXUm==original&&!p.UsesAppliedMeasurement&&p.MeasurementXUm is null) |
| 29 | local-declaration | 지역 변수를 선언합니다: var p=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: p=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 30 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoCopy) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoCopy) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.Points.Single(p=>p.Key=="P2").IsMeasurementStateCleared&&f.Saves==0) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 32 | await | 비동기 완료를 기다립니다: await Check("first_load_state_copy_roundtrip_and_fresh_actual_zero_measurement",async()=> { var(f,c)=Fixture();Empty(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await Copy(c); var reopened=new CManualInspection |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_state_copy_roundtrip_and_fresh_actual_zero_measurement",async()=> { var(f,c)=Fixture();Empty(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await Copy(c); var reopened=new CManualInspec… |
| 34 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 34 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 34 | await | 비동기 완료를 기다립니다: await Copy(c) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Empty(f) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(c) |
| 35 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(reopened.Snapshot.Points.Single(p=>p.Key=="P2").IsMeasurementStateCleared) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P2") |
| 35 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 36 | assignment | 값을 대상에 대입합니다: f.NewX=f.NewY=0 |
| 36 | assignment | 값을 대상에 대입합니다: f.NewY=0 |
| 36 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P2") |
| 36 | local-declaration | 지역 변수를 선언합니다: var p=reopened.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: p=reopened.Snapshot.Points.Single(p=>p.Key=="P2") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!p.IsMeasurementStateCleared&&p.WorkingJudge=="OK"&&p.WorkingXUm==0&&p.WorkingYUm==0&&p.HasWorkingMeasurement&&reopened.Snapshot.CanBulkApply&&f.Saves==0) |
| 39 | await | 비동기 완료를 기다립니다: await Check("first_load_auto_incomplete_recovery_backs_up_exact_bytes_and_starts_idle",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var checkpoin |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_auto_incomplete_recovery_backs_up_exact_bytes_and_starts_idle",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var check… |
| 41 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 41 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 41 | await | 비동기 완료를 기다립니다: await Loaded() |
| 41 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 41 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(checkpoint) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Checkpoint(f) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(checkpoint) |
| 41 | local-declaration | 지역 변수를 선언합니다: var checkpoint=Checkpoint(f); |
| 41 | local-declaration | 지역 변수를 선언합니다: var original=await File.ReadAllBytesAsync(checkpoint); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: checkpoint=Checkpoint(f) |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: original=await File.ReadAllBytesAsync(checkpoint) |
| 42 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 42 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"incomplete-operation-*.json") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 43 | local-declaration | 지역 변수를 선언합니다: var backups=Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"incomplete-operation-*.json"); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: backups=Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"incomplete-operation-*.json") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(backups.Length==1&&File.ReadAllBytes(backups[0]).SequenceEqual(original)&&!File.ReadAllBytes(checkpoint).SequenceEqual(original)&&!reopened.Snapshot.HasIncomplete&&!reopened.Snapshot.IsOffsetEditPending&&f.Executed.… |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(backups[0]).SequenceEqual(original) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(backups[0]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(checkpoint).SequenceEqual(original) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(checkpoint) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P1") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P2") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p1.WorkingXUm==f.NewX&&p2.WorkingJudge=="UNMEASURED"&&p2.OriginalXUm==1&&!p2.HasWorkingMeasurement) |
| 45 | local-declaration | 지역 변수를 선언합니다: var p1=reopened.Snapshot.Points.Single(p=>p.Key=="P1"); |
| 45 | local-declaration | 지역 변수를 선언합니다: var p2=reopened.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: p1=reopened.Snapshot.Points.Single(p=>p.Key=="P1") |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: p2=reopened.Snapshot.Points.Single(p=>p.Key=="P2") |
| 46 | await | 비동기 완료를 기다립니다: await File.ReadAllTextAsync(checkpoint) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllTextAsync(checkpoint) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(json.Contains("OP_RECOVERED_IDLE")&&json.Contains("RemainingKeys")) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.Contains("OP_RECOVERED_IDLE") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.Contains("RemainingKeys") |
| 46 | local-declaration | 지역 변수를 선언합니다: var json=await File.ReadAllTextAsync(checkpoint); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: json=await File.ReadAllTextAsync(checkpoint) |
| 47 | assignment | 값을 대상에 대입합니다: f.FailKey=null |
| 47 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Last()=="P3"&&!reopened.Snapshot.HasIncomplete) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.Last() |
| 49 | await | 비동기 완료를 기다립니다: await Check("first_load_auto_recovery_preserves_completed_consumption_and_offset_history",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]);var b=c.Snapshot.Points.Single(p= |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_auto_recovery_preserves_completed_consumption_and_offset_history",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]);var b=c.Snapshot.Points.Singl… |
| 51 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 51 | await | 비동기 완료를 기다립니다: await Loaded() |
| 51 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 51 | local-declaration | 지역 변수를 선언합니다: var b=c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm; |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: b=c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm |
| 52 | assignment | 값을 대상에 대입합니다: f.FailKey="P3" |
| 52 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2","P3"])) |
| 52 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2","P3"])) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2","P3"]) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 52 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!reopened.Snapshot.HasIncomplete&&reopened.Snapshot.UndoOffsetCount==1&&reopened.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==b&&reopened.Snapshot.Points.Single(p=>p.Key=="P2").WorkingXUm==f.NewX&&f.Saves==1) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P1") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P2") |
| 54 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==2&&reopened.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==b) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P1") |
| 56 | await | 비동기 완료를 기다립니다: await Check("first_load_explicit_session_and_same_workspace_reload_keep_incomplete_queue",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])); var file= |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_explicit_session_and_same_workspace_reload_keep_incomplete_queue",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])); var f… |
| 58 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 58 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 58 | await | 비동기 완료를 기다립니다: await Loaded() |
| 58 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 59 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,_)=>file |
| 59 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"explicit-incomplete.json") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 59 | local-declaration | 지역 변수를 선언합니다: var file=Path.Combine(f.StateDirectory,"explicit-incomplete.json"); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: file=Path.Combine(f.StateDirectory,"explicit-incomplete.json") |
| 60 | assignment | 값을 대상에 대입합니다: var(g,other)=Fixture() |
| 60 | assignment | 값을 대상에 대입합니다: g.Source=f.Source |
| 60 | assignment | 값을 대상에 대입합니다: other.ChooseFile=(_,_)=>file |
| 60 | await | 비동기 완료를 기다립니다: await Do(other,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(other,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(other.Snapshot.HasIncomplete&&g.Executed.Count==0) |
| 61 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete&&c.Snapshot.RemainingCount==1&&f.Executed.Count==2&&!Directory.Exists(Path.Combine(f.StateDirectory,"Recovery"))) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(Path.Combine(f.StateDirectory,"Recovery")) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 63 | await | 비동기 완료를 기다립니다: await Check("first_load_recovery_backup_failure_never_overwrites_checkpoint_or_executes",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var checkpo |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_recovery_backup_failure_never_overwrites_checkpoint_or_executes",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var che… |
| 65 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 65 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 65 | await | 비동기 완료를 기다립니다: await Loaded() |
| 65 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 65 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(checkpoint) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Checkpoint(f) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(checkpoint) |
| 65 | local-declaration | 지역 변수를 선언합니다: var checkpoint=Checkpoint(f); |
| 65 | local-declaration | 지역 변수를 선언합니다: var original=await File.ReadAllBytesAsync(checkpoint); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: checkpoint=Checkpoint(f) |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: original=await File.ReadAllBytesAsync(checkpoint) |
| 66 | await | 비동기 완료를 기다립니다: await File.WriteAllTextAsync(blocker,"directory blocker") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllTextAsync(blocker,"directory blocker") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 66 | local-declaration | 지역 변수를 선언합니다: var blocker=Path.Combine(f.StateDirectory,"Recovery"); |
| 66 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: blocker=Path.Combine(f.StateDirectory,"Recovery") |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 67 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(File.ReadAllBytes(checkpoint).SequenceEqual(original)&&f.Executed.Count==2&&f.Saves==0) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(checkpoint).SequenceEqual(original) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(checkpoint) |
| 67 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=0; i<2; i++) |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: i=0 |
| 68 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Delete(blocker) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!reopened.Snapshot.HasIncomplete&&Directory.GetFiles(blocker,"incomplete-operation-*.json").Length==1) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(blocker,"incomplete-operation-*.json") |
| 70 | await | 비동기 완료를 기다립니다: await Check("first_load_corrupt_operation_is_validated_before_archive_or_idle_release",async()=> { foreach(var bad in new[]{"missingVersion","foreignKey","foreignCoordinate"}) { var(f,c)=await Loaded();f.FailKey="P2";await Throws( |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_corrupt_operation_is_validated_before_archive_or_idle_release",async()=> { foreach(var bad in new[]{"missingVersion","foreignKey","foreignCoordinate"}) { var(f,c)=await Loaded();f.FailKey="P2";await Thr… |
| 72 | foreach | 컬렉션 요소를 순회합니다: foreach (var bad in new[]{"missingVersion","foreignKey","foreignCoordinate"}) |
| 74 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 74 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 74 | await | 비동기 완료를 기다립니다: await Loaded() |
| 74 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 74 | await | 비동기 완료를 기다립니다: await File.ReadAllTextAsync(checkpoint) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Checkpoint(f) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonNode.Parse(await File.ReadAllTextAsync(checkpoint)) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllTextAsync(checkpoint) |
| 74 | local-declaration | 지역 변수를 선언합니다: var checkpoint=Checkpoint(f); |
| 74 | local-declaration | 지역 변수를 선언합니다: var node=JsonNode.Parse(await File.ReadAllTextAsync(checkpoint))!; |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: checkpoint=Checkpoint(f) |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: node=JsonNode.Parse(await File.ReadAllTextAsync(checkpoint))! |
| 75 | assignment | 값을 대상에 대입합니다: operation["MeasurementVersionsBefore"]=new JsonObject() |
| 75 | assignment | 값을 대상에 대입합니다: operation["RemainingKeys"]=new JsonArray("UNKNOWN") |
| 75 | assignment | 값을 대상에 대입합니다: operation["CoordinateSignature"]="FOREIGN" |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonObject() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonArray("UNKNOWN") |
| 75 | else | 앞 조건이 거짓인 경로입니다: else |
| 75 | else | 앞 조건이 거짓인 경로입니다: else |
| 75 | if | 조건에 따라 분기합니다: if (bad=="missingVersion") |
| 75 | if | 조건에 따라 분기합니다: if (bad=="foreignKey") |
| 75 | local-declaration | 지역 변수를 선언합니다: var operation=node["Session"]!["Operation"]!; |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: operation=node["Session"]!["Operation"]! |
| 76 | await | 비동기 완료를 기다립니다: await File.WriteAllTextAsync(checkpoint,node.ToJsonString()) |
| 76 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(checkpoint) |
| 76 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllTextAsync(checkpoint,node.ToJsonString()) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: node.ToJsonString() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(checkpoint) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 76 | local-declaration | 지역 변수를 선언합니다: var original=await File.ReadAllBytesAsync(checkpoint); |
| 76 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: original=await File.ReadAllBytesAsync(checkpoint) |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(File.ReadAllBytes(checkpoint).SequenceEqual(original)&&!Directory.Exists(Path.Combine(f.StateDirectory,"Recovery"))&&f.Executed.Count==2&&f.Saves==0) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(checkpoint).SequenceEqual(original) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(checkpoint) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(Path.Combine(f.StateDirectory,"Recovery")) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 80 | await | 비동기 완료를 기다립니다: await Check("first_load_explicit_invalid_copy_or_init_does_not_discard_incomplete_queue",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var checkpo |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_explicit_invalid_copy_or_init_does_not_discard_incomplete_queue",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));var che… |
| 82 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 82 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 82 | await | 비동기 완료를 기다립니다: await Loaded() |
| 82 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Checkpoint(f) |
| 82 | local-declaration | 지역 변수를 선언합니다: var checkpoint=Checkpoint(f); |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: checkpoint=Checkpoint(f) |
| 83 | assignment | 값을 대상에 대입합니다: ReferenceKey="MISSING" |
| 83 | assignment | 값을 대상에 대입합니다: Keys=["P3"] |
| 83 | assignment | 값을 대상에 대입합니다: Reason="bad" |
| 83 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 83 | assignment | 값을 대상에 대입합니다: Keys=["MISSING"] |
| 83 | assignment | 값을 대상에 대입합니다: Reason="bad" |
| 83 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 83 | assignment | 값을 대상에 대입합니다: Keys=["P3"] |
| 83 | assignment | 값을 대상에 대입합니다: Reason=" " |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ReferenceKey="MISSING",Keys=["P3"],Reason="bad"} |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){ReferenceKey="P1",Keys=["MISSING"],Reason="bad"} |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){ReferenceKey="P1",Keys=["P3"],Reason=" "} |
| 83 | foreach | 컬렉션 요소를 순회합니다: foreach (var request in new[]{new CManualInspectionUiRequest{ReferenceKey="MISSING",Keys=["P3"],Reason="bad"},new(){ReferenceKey="P1",Keys=["MISSING"],Reason="bad"},new(){ReferenceKey="P1",Keys=["P3"],Reason=" "}}) |
| 84 | assignment | 값을 대상에 대입합니다: ExpectedVersion=r.ExpectedVersion |
| 84 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,request.Keys,r=>request with{ExpectedVersion=r.ExpectedVersion})) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,request.Keys,r=>request with{ExpectedVersion=r.ExpectedVersion})) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,request.Keys,r=>request with{ExpectedVersion=r.ExpectedVersion}) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete&&c.Snapshot.RemainingCount==1) |
| 85 | assignment | 값을 대상에 대입합니다: CurrentCellNo=99 |
| 85 | await | 비동기 완료를 기다립니다: await Throws(()=>StageLegacyInitDraft(c,null,r=>r with{CurrentCellNo=99})) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>StageLegacyInitDraft(c,null,r=>r with{CurrentCellNo=99})) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>r with{CurrentCellNo=99}) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete&&!c.Snapshot.IsOffsetEditPending&&!File.ReadAllText(checkpoint).Contains("OP_RECOVERED_IDLE")) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(checkpoint).Contains("OP_RECOVERED_IDLE") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(checkpoint) |
| 87 | await | 비동기 완료를 기다립니다: await Check("first_load_explicit_copy_preflights_post_retirement_reference_and_never_uses_old_raw",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));a |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_explicit_copy_preflights_post_retirement_reference_and_never_uses_old_raw",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]… |
| 89 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 89 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 89 | await | 비동기 완료를 기다립니다: await Loaded() |
| 89 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 89 | await | 비동기 완료를 기다립니다: await Copy(c,"P2","P3") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(c,"P2","P3") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete&&p.IsMeasurementStateCleared&&p.WorkingJudge=="UNMEASURED"&&p.CandidateXUm is null&&p.OriginalXUm==1&&f.Saves==0&&f.Executed.Count==2) |
| 90 | local-declaration | 지역 변수를 선언합니다: var p=c.Snapshot.Points.Single(p=>p.Key=="P3"); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: p=c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 92 | await | 비동기 완료를 기다립니다: await Check("first_load_explicit_init_can_leave_stopped_queue_but_does_not_save_or_change_base",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));awai |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_explicit_init_can_leave_stopped_queue_but_does_not_save_or_change_base",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]));… |
| 94 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 94 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 94 | await | 비동기 완료를 기다립니다: await Loaded() |
| 94 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 94 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 95 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete&&c.Snapshot.IsOffsetEditPending&&f.Saves==0&&f.Executed.Count==2) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&!c.Snapshot.HasIncomplete) |
| 97 | await | 비동기 완료를 기다립니다: await Check("first_load_foreign_model_does_not_import_captured_blank_state",async()=> { var(f,c)=Fixture();Empty(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await Copy(c);var previous=c.Snapshot; f.Source=f.Sou |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_foreign_model_does_not_import_captured_blank_state",async()=> { var(f,c)=Fixture();Empty(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await Copy(c);var previous=c.Snapshot; f.Source=f… |
| 99 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 99 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 99 | await | 비동기 완료를 기다립니다: await Copy(c) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Empty(f) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(c) |
| 99 | local-declaration | 지역 변수를 선언합니다: var previous=c.Snapshot; |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: previous=c.Snapshot |
| 100 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Context=f.Source.Context with{RecipeId="OTHER",RunId="OTHER-RUN",CoordinateSignature="OTHER-COORD"}} |
| 100 | assignment | 값을 대상에 대입합니다: Context=f.Source.Context with{RecipeId="OTHER",RunId="OTHER-RUN",CoordinateSignature="OTHER-COORD"} |
| 100 | assignment | 값을 대상에 대입합니다: RecipeId="OTHER" |
| 100 | assignment | 값을 대상에 대입합니다: RunId="OTHER-RUN" |
| 100 | assignment | 값을 대상에 대입합니다: CoordinateSignature="OTHER-COORD" |
| 100 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.RecipeId=="OTHER"&&c.Snapshot.Points.All(p=>!p.IsMeasurementStateCleared)&&f.Saves==0) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>!p.IsMeasurementStateCleared) |
| 103 | await | 비동기 완료를 기다립니다: await Check("first_load_file_return_after_other_shot_save_keeps_captured_absence_and_new_base",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KE |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_file_return_after_other_shot_save_keeps_captured_absence_and_new_base",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source… |
| 105 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 105 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p).ToArray()} |
| 105 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p).ToArray() |
| 105 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 105 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 105 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 105 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 105 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p).ToArray() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p) |
| 105 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p |
| 106 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 106 | await | 비동기 완료를 기다립니다: await Copy(c) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(c) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 106 | local-declaration | 지역 변수를 선언합니다: var old=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: old=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 107 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 107 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 107 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P3"]) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"blank-state-return",2) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P3"]) |
| 107 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"blank-state-return",2); |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"blank-state-return",2) |
| 108 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 108 | local-declaration | 지역 변수를 선언합니다: var actual=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: actual=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(actual.IsMeasurementStateCleared&&actual.Source=="MANUAL_STATE"&&actual.WorkingXUm is null&&actual.OriginalXUm==old.OriginalXUm&&c.Snapshot.Points.Single(p=>p.Key=="P3").BaseXUm==2&&f.Saves==1) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 110 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(reopened.Snapshot.Points.Single(p=>p.Key=="P2").IsMeasurementStateCleared) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P2") |
| 110 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 112 | await | 비동기 완료를 기다립니다: await Check("first_load_failed_cleared_point_stays_empty_after_explicit_copy_and_startup_recovery",async()=> { foreach(var reopen in new[]{false,true}) { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("first_load_failed_cleared_point_stays_empty_after_explicit_copy_and_startup_recovery",async()=> { foreach(var reopen in new[]{false,true}) { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(… |
| 114 | foreach | 컬렉션 요소를 순회합니다: foreach (var reopen in new[]{false,true}) |
| 116 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 116 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p).ToArray(),Values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key== |
| 116 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p).ToArray() |
| 116 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 116 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 116 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 116 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 116 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 116 | assignment | 값을 대상에 대입합니다: Values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key=="P2"?new ST_MANUAL_OFFSET(13,-8):p.Value) |
| 116 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys=new HashSet<string>{"P2"} |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p).ToArray() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key=="P2"?new ST_MANUAL_OFFSET(13,-8):p.Value) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(13,-8) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>{"P2"} |
| 116 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null}:p |
| 116 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P2"?new ST_MANUAL_OFFSET(13,-8):p.Value |
| 117 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 117 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 117 | await | 비동기 완료를 기다립니다: await Copy(c) |
| 117 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"])) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(c) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"])) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"]) |
| 118 | assignment | 값을 대상에 대입합니다: c=new(f) |
| 118 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 118 | await | 비동기 완료를 기다립니다: await Copy(c,"P2","P3") |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(f) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(c,"P2","P3") |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 118 | if | 조건에 따라 분기합니다: if (reopen) |
| 118 | local-declaration | 지역 변수를 선언합니다: var p2=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 118 | local-declaration | 지역 변수를 선언합니다: var p3=c.Snapshot.Points.Single(p=>p.Key=="P3"); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: p2=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: p3=c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete&&p2.IsMeasurementStateCleared&&!p2.UsesAppliedMeasurement&&p2.BaseXUm==13&&p2.MeasurementXUm is null&&p3.IsMeasurementStateCleared&&p3.WorkingXUm is null&&p3.CandidateXUm is null&&f.Saves==… |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunFirstLoadStateChecks"]
 N0["L67 for"]
 M -->|포함| N0
 N1["L72 foreach"]
 M -->|포함| N1
 N2["L75 else"]
 N1 -->|포함| N2
 N3["L75 else"]
 N1 -->|포함| N3
 N4["L75 if"]
 N1 -->|포함| N4
 N5["L75 if"]
 N1 -->|포함| N5
 N6["L83 foreach"]
 M -->|포함| N6
 N7["L114 foreach"]
 M -->|포함| N7
 N8["L118 if"]
 N7 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Empty` · L12–14

[tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:12–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L12-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Empty(Program.FakeBackend) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:181:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.FakeBackend | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true,MeasurementVersion=0}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 13 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 14 | f.Source.Points.Select(p=>p.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 14 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{ Points=f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true,MeasurementVersion=0}).ToArray(), StoredInit |
| 13 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true,MeasurementVersion=0}).ToArray() |
| 13 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 13 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 13 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 13 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 13 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 13 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 13 | assignment | 값을 대상에 대입합니다: MeasurementVersion=0 |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true,MeasurementVersion=0}).ToArray() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true,MeasurementVersion=0}) |
| 14 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=f.Source.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.OffsetKey) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Copy` · L15–15

[tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Copy(Drilling.UI.Menu.Menus.CManualInspectionController, string, string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:181:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |
| source | string | None | True / "P1" |
| target | string | None | True / "P2" |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | assignment | 값을 대상에 대입합니다: ReferenceKey=source |
| 15 | assignment | 값을 대상에 대입합니다: Reason="copy captured absence" |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,[target],r=>r with{ReferenceKey=source,Reason="copy captured absence"}) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Checkpoint` · L16–16

[tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Checkpoint(Program.FakeBackend) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:181:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.FakeBackend | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 16 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 16 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
