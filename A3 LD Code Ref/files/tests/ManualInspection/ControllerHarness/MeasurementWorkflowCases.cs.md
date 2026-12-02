# tests/ManualInspection/ControllerHarness/MeasurementWorkflowCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 8660e2d9e6cb8cf7a9f97cf581320cda97c092ea1ae5dd351de9206c3b420035 |
| 파일 분류 | code |
| 원본 크기/행 | 9,494 bytes / 105 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/MeasurementWorkflowCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/9ed2ee9048fd95090626.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 5–105 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunMeasurementWorkflowChecks | MethodDeclaration | L7–104 | System.Threading.Tasks.Task Program.RunMeasurementWorkflowChecks() |
| ScopedFixture | LocalFunctionStatement | L9–14 | (Program.FakeBackend F, Drilling.UI.Menu.Menus.CManualInspectionController C) ScopedFixture() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunMeasurementWorkflowChecks` · L7–104

[tests/ManualInspection/ControllerHarness/MeasurementWorkflowCases.cs:7–104](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/MeasurementWorkflowCases.cs#L7-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunMeasurementWorkflowChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/MeasurementWorkflowCases.cs:107:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | Check | candidate | OverloadResolutionFailure |
| 17 | ScopedFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | c.Snapshot.Points.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 18 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | c.Snapshot.CandidateRows.Where(r=>f.Source.Points.Single(p=>p.Key==r.Key).CellNo==1).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.All<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Func<Drilling.UI.Views.CManualInspectionUiCandidateRow, bool>) |
| 19 | c.Snapshot.CandidateRows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.Where<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Func<Drilling.UI.Views.CManualInspectionUiCandidateRow, bool>) |
| 19 | f.Source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | c.Snapshot.CandidateRows.Where(r=>f.Source.Points.Single(p=>p.Key==r.Key).CellNo==2).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.All<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Func<Drilling.UI.Views.CManualInspectionUiCandidateRow, bool>) |
| 20 | c.Snapshot.CandidateRows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.Where<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Func<Drilling.UI.Views.CManualInspectionUiCandidateRow, bool>) |
| 20 | f.Source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 21 | True | candidate | OverloadResolutionFailure |
| 21 | f.Source.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 21 | f.Source.Values.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 21 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 23 | Check | candidate | OverloadResolutionFailure |
| 25 | ScopedFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | c.Snapshot.CandidateRows.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.All<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Func<Drilling.UI.Views.CManualInspectionUiCandidateRow, bool>) |
| 26 | affected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 28 | Check | candidate | OverloadResolutionFailure |
| 30 | ScopedFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 31 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 31 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 31 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 31 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 32 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 35 | Check | candidate | OverloadResolutionFailure |
| 37 | ScopedFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | True | candidate | OverloadResolutionFailure |
| 39 | c.Snapshot.Points.Where(p=>p.CellNo==1).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 39 | c.Snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 39 | c.Snapshot.Points.Where(p=>p.CellNo==2).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 39 | c.Snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | f.SourceIds.Single().Contains | resolved | bool string.Contains(string) |
| 40 | f.SourceIds.Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 40 | f.SourceIds.Single().Contains | resolved | bool string.Contains(string) |
| 40 | f.SourceIds.Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 42 | Check | candidate | OverloadResolutionFailure |
| 44 | ScopedFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | f.Source.Values.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 47 | Check | candidate | OverloadResolutionFailure |
| 49 | ScopedFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | c.Snapshot.Points.Where(p=>p.CellNo==1).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 50 | c.Snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 50 | c.Snapshot.Points.Where(p=>p.CellNo==2).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 50 | c.Snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 52 | Check | candidate | OverloadResolutionFailure |
| 54 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | True | candidate | OverloadResolutionFailure |
| 57 | Check | candidate | OverloadResolutionFailure |
| 59 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | c.Snapshot.LastMeasurementText.Contains | resolved | bool string.Contains(string) |
| 60 | c.Snapshot.LastMeasurementText.Contains | resolved | bool string.Contains(string) |
| 61 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | c.Snapshot.LastMeasurementText.Contains | resolved | bool string.Contains(string) |
| 68 | Check | candidate | OverloadResolutionFailure |
| 70 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | c.Snapshot.LastMeasurementText.Contains | resolved | bool string.Contains(string) |
| 73 | Check | candidate | OverloadResolutionFailure |
| 75 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | True | candidate | OverloadResolutionFailure |
| 77 | Check | candidate | OverloadResolutionFailure |
| 79 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | True | candidate | OverloadResolutionFailure |
| 82 | Check | candidate | OverloadResolutionFailure |
| 84 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | True | candidate | OverloadResolutionFailure |
| 85 | f.FlyingKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 87 | Check | candidate | OverloadResolutionFailure |
| 89 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | True | candidate | OverloadResolutionFailure |
| 90 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | True | candidate | OverloadResolutionFailure |
| 92 | Check | candidate | OverloadResolutionFailure |
| 94 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | True | candidate | OverloadResolutionFailure |
| 95 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 97 | Check | candidate | OverloadResolutionFailure |
| 99 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | System.Text.Json.JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 101 | f.SourceIds.Last | resolved | string System.Collections.Generic.IEnumerable<string>.Last<string>() |
| 101 | json.RootElement.GetProperty("InitializationOffsetKeys").EnumerateArray().Select(x=>x.GetString()).ToHashSet | resolved | System.Collections.Generic.HashSet<string?> System.Collections.Generic.IEnumerable<string?>.ToHashSet<string?>() |
| 101 | json.RootElement.GetProperty("InitializationOffsetKeys").EnumerateArray().Select | resolved | System.Collections.Generic.IEnumerable<string?> System.Collections.Generic.IEnumerable<System.Text.Json.JsonElement>.Select<System.Text.Json.JsonElement, string?>(System.Func<System.Text.Json.JsonElement, string?>) |
| 101 | json.RootElement.GetProperty("InitializationOffsetKeys").EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 101 | json.RootElement.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 101 | x.GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 102 | True | candidate | OverloadResolutionFailure |
| 102 | keys.Contains | resolved | bool System.Collections.Generic.HashSet<string?>.Contains(string?) |
| 102 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | await | 비동기 완료를 기다립니다: await Check("cell_init_stages_only_cell_and_all_shared_shot_beams",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);var originals=c.Snapshot.Points.ToArray(); await StageLegacyInitD |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("cell_init_stages_only_cell_and_all_shared_shot_beams",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);var originals=c.Snapshot.Points.ToArray(); await StageLegacyI… |
| 17 | assignment | 값을 대상에 대입합니다: var(f,c)=ScopedFixture() |
| 17 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScopedFixture() |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.ToArray() |
| 17 | local-declaration | 지역 변수를 선언합니다: var originals=c.Snapshot.Points.ToArray(); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: originals=c.Snapshot.Points.ToArray() |
| 18 | assignment | 값을 대상에 대입합니다: OffsetInitScope="CELL" |
| 18 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo=1 |
| 18 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsOffsetEditPending&&c.Snapshot.OffsetInitPending&&c.Snapshot.CandidateRows.Where(r=>f.Source.Points.Single(p=>p.Key==r.Key).CellNo==1).All(r=>r.FinalXUm==0&&r.FinalYUm==0)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.Where(r=>f.Source.Points.Single(p=>p.Key==r.Key).CellNo==1).All(r=>r.FinalXUm==0&&r.FinalYUm==0) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.Where(r=>f.Source.Points.Single(p=>p.Key==r.Key).CellNo==1) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Single(p=>p.Key==r.Key) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CandidateRows.Where(r=>f.Source.Points.Single(p=>p.Key==r.Key).CellNo==2).All(r=>r.FinalXUm==8&&r.FinalYUm==-5)&&f.Saves==0&&f.Executed.Count==0) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.Where(r=>f.Source.Points.Single(p=>p.Key==r.Key).CellNo==2).All(r=>r.FinalXUm==8&&r.FinalYUm==-5) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.Where(r=>f.Source.Points.Single(p=>p.Key==r.Key).CellNo==2) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Single(p=>p.Key==r.Key) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Source.Points.All(p=>!p.IsMeasurementOffsetInitialized)&&f.Source.Values.Values.All(v=>v==new ST_MANUAL_OFFSET(8,-5))) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.All(p=>!p.IsMeasurementOffsetInitialized) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Values.All(v=>v==new ST_MANUAL_OFFSET(8,-5)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(8,-5) |
| 23 | await | 비동기 완료를 기다립니다: await Check("manual_init_uses_current_cell_including_all_heads_and_shared_beams",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c,null,r=>r with{OffsetI |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_init_uses_current_cell_including_all_heads_and_shared_beams",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c,null,r=>r with{Off… |
| 25 | assignment | 값을 대상에 대입합니다: var(f,c)=ScopedFixture() |
| 25 | assignment | 값을 대상에 대입합니다: OffsetInitScope="HEAD" |
| 25 | assignment | 값을 대상에 대입합니다: OffsetInitHeadNo=1 |
| 25 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 25 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="HEAD",OffsetInitHeadNo=1}) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScopedFixture() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="HEAD",OffsetInitHeadNo=1}) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>{"P1","P1B","P2"} |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CandidateRows.All(r=>affected.Contains(r.Key)?r.FinalXUm==0:r.FinalXUm==8)&&f.Saves==0) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.All(r=>affected.Contains(r.Key)?r.FinalXUm==0:r.FinalXUm==8) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: affected.Contains(r.Key) |
| 26 | conditional-expression | 조건에 따라 결과식을 선택합니다: affected.Contains(r.Key)?r.FinalXUm==0:r.FinalXUm==8 |
| 26 | local-declaration | 지역 변수를 선언합니다: var affected=new HashSet<string>{"P1","P1B","P2"}; |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: affected=new HashSet<string>{"P1","P1B","P2"} |
| 28 | await | 비동기 완료를 기다립니다: await Check("scoped_init_missing_unknown_or_unsupported_scope_rejects_without_draft",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); foreach(var request in new[]{new CManualInspec |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_missing_unknown_or_unsupported_scope_rejects_without_draft",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); foreach(var request in new[]{new CManualIn… |
| 30 | assignment | 값을 대상에 대입합니다: var(f,c)=ScopedFixture() |
| 30 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScopedFixture() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 31 | assignment | 값을 대상에 대입합니다: OffsetInitScope="CELL" |
| 31 | assignment | 값을 대상에 대입합니다: OffsetInitScope="HEAD" |
| 31 | assignment | 값을 대상에 대입합니다: OffsetInitScope="CELL" |
| 31 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo=99 |
| 31 | assignment | 값을 대상에 대입합니다: OffsetInitScope="HEAD" |
| 31 | assignment | 값을 대상에 대입합니다: OffsetInitHeadNo=99 |
| 31 | assignment | 값을 대상에 대입합니다: OffsetInitScope="INVALID" |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{OffsetInitScope="CELL"} |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){OffsetInitScope="HEAD"} |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){OffsetInitScope="CELL",OffsetInitCellNo=99} |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){OffsetInitScope="HEAD",OffsetInitHeadNo=99} |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){OffsetInitScope="INVALID"} |
| 31 | foreach | 컬렉션 요소를 순회합니다: foreach (var request in new[]{new CManualInspectionUiRequest{OffsetInitScope="CELL"},new(){OffsetInitScope="HEAD"},new(){OffsetInitScope="CELL",OffsetInitCellNo=99},new(){OffsetInitScope="HEAD",OffsetInitHeadNo=99},new(){OffsetIni |
| 32 | assignment | 값을 대상에 대입합니다: ExpectedVersion=r.ExpectedVersion |
| 32 | await | 비동기 완료를 기다립니다: await Throws(()=>StageLegacyInitDraft(c,null,r=>request with{ExpectedVersion=r.ExpectedVersion})) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>StageLegacyInitDraft(c,null,r=>request with{ExpectedVersion=r.ExpectedVersion})) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>request with{ExpectedVersion=r.ExpectedVersion}) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&f.Saves==0&&f.Executed.Count==0) |
| 35 | await | 비동기 완료를 기다립니다: await Check("scoped_init_save_carries_metadata_and_keeps_outside_values",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_save_carries_metadata_and_keeps_outside_values",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c,null,r=>r with{OffsetInitS… |
| 37 | assignment | 값을 대상에 대입합니다: var(f,c)=ScopedFixture() |
| 37 | assignment | 값을 대상에 대입합니다: OffsetInitScope="CELL" |
| 37 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo=1 |
| 37 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 37 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScopedFixture() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 38 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 38 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized&&p.BaseXUm==0)&&c.Snapshot.Points.Where(p=>p.CellNo==2).All(p=>!p.IsMeasurementOffsetInitialized&&p.BaseXUm==8)) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized&&p.BaseXUm==0) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==2).All(p=>!p.IsMeasurementOffsetInitialized&&p.BaseXUm==8) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==2) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.SourceIds.Single().Contains("InitializationOffsetKeys")&#124;&#124;f.SourceIds.Single().Contains("initializationOffsetKeys")) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SourceIds.Single().Contains("InitializationOffsetKeys") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SourceIds.Single() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SourceIds.Single().Contains("initializationOffsetKeys") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SourceIds.Single() |
| 42 | await | 비동기 완료를 기다립니다: await Check("scoped_init_save_failure_preserves_native_baseline_and_draft_scope",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c,null,r=>r with{OffsetI |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_save_failure_preserves_native_baseline_and_draft_scope",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c,null,r=>r with{Off… |
| 44 | assignment | 값을 대상에 대입합니다: var(f,c)=ScopedFixture() |
| 44 | assignment | 값을 대상에 대입합니다: OffsetInitScope="HEAD" |
| 44 | assignment | 값을 대상에 대입합니다: OffsetInitHeadNo=1 |
| 44 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 44 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 44 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="HEAD",OffsetInitHeadNo=1}) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScopedFixture() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="HEAD",OffsetInitHeadNo=1}) |
| 45 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsOffsetEditPending&&c.Snapshot.OffsetInitPending&&f.Saves==0&&f.Source.Values.Values.All(v=>v.XUm==8)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Values.All(v=>v.XUm==8) |
| 47 | await | 비동기 완료를 기다립니다: await Check("scoped_init_saved_reload_retains_initialized_gray_state_without_clearing_other_raw",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c,null,r |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_saved_reload_retains_initialized_gray_state_without_clearing_other_raw",async()=> { var(f,c)=ScopedFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c,nu… |
| 49 | assignment | 값을 대상에 대입합니다: var(f,c)=ScopedFixture() |
| 49 | assignment | 값을 대상에 대입합니다: OffsetInitScope="CELL" |
| 49 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo=1 |
| 49 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 49 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 49 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 49 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScopedFixture() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized&&!p.HasMeasurementHistory)&&c.Snapshot.Points.Where(p=>p.CellNo==2).All(p=>!p.IsMeasurementOffsetInitialized&&p.HasMeasurementHistory)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized&&!p.HasMeasurementHistory) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==2).All(p=>!p.IsMeasurementOffsetInitialized&&p.HasMeasurementHistory) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==2) |
| 52 | await | 비동기 완료를 기다립니다: await Check("initial_load_and_move_only_never_create_latest_measurement_notice",async()=> { var(f,c)=await Loaded();True(c.Snapshot.MeasurementSequence==0&&c.Snapshot.LastMeasuredPointKey is null&&c.Snapshot.LastMeasurementText.Le |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("initial_load_and_move_only_never_create_latest_measurement_notice",async()=> { var(f,c)=await Loaded();True(c.Snapshot.MeasurementSequence==0&&c.Snapshot.LastMeasuredPointKey is null&&c.Snapshot.LastMeasurementTex… |
| 54 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 54 | await | 비동기 완료를 기다립니다: await Loaded() |
| 54 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.MeasurementSequence==0&&c.Snapshot.LastMeasuredPointKey is null&&c.Snapshot.LastMeasurementText.Length==0) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.MeasurementSequence==0&&c.Snapshot.LastMeasuredPointKey is null&&f.Saves==0) |
| 57 | await | 비동기 완료를 기다립니다: await Check("move_then_measure_immediately_publishes_zero_ok_result_without_saving",async()=> { var(f,c)=await Loaded();f.NewX=0;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]); True(c.Snapshot.MeasurementSequence==1 |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("move_then_measure_immediately_publishes_zero_ok_result_without_saving",async()=> { var(f,c)=await Loaded();f.NewX=0;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]); True(c.Snapshot.MeasurementSequenc… |
| 59 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 59 | assignment | 값을 대상에 대입합니다: f.NewX=0 |
| 59 | await | 비동기 완료를 기다립니다: await Loaded() |
| 59 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.MeasurementSequence==1&&c.Snapshot.LastMeasuredPointKey=="P1"&&c.Snapshot.LastMeasurementText.Contains("OK")&&c.Snapshot.LastMeasurementText.Contains("0")&&f.Saves==0) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.LastMeasurementText.Contains("OK") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.LastMeasurementText.Contains("0") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P1").WorkingXUm!.Value,0) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 63 | await | 비동기 완료를 기다립니다: await Check("multi_target_measure_publishes_each_result_and_last_target",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]); True(c.Snapshot.MeasurementSequence==2&&c.Snapshot.La |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("multi_target_measure_publishes_each_result_and_last_target",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]); True(c.Snapshot.MeasurementSequence==2&&c.Snapsho… |
| 65 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 65 | await | 비동기 완료를 기다립니다: await Loaded() |
| 65 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.MeasurementSequence==2&&c.Snapshot.LastMeasuredPointKey=="P2"&&c.Snapshot.LastMeasurementText.Contains("2")&&f.Saves==0) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.LastMeasurementText.Contains("2") |
| 68 | await | 비동기 완료를 기다립니다: await Check("ng_response_updates_latest_notice_without_automatic_correction",async()=> { var(f,c)=await Loaded();f.NewJudge="NG";await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]); True(c.Snapshot.MeasurementSequence==1 |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("ng_response_updates_latest_notice_without_automatic_correction",async()=> { var(f,c)=await Loaded();f.NewJudge="NG";await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]); True(c.Snapshot.MeasurementSequenc… |
| 70 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 70 | assignment | 값을 대상에 대입합니다: f.NewJudge="NG" |
| 70 | await | 비동기 완료를 기다립니다: await Loaded() |
| 70 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.MeasurementSequence==1&&c.Snapshot.LastMeasuredPointKey=="P1"&&c.Snapshot.LastMeasurementText.Contains("NG")&&c.Snapshot.Points[0].WorkingJudge=="NG"&&f.Saves==0) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.LastMeasurementText.Contains("NG") |
| 73 | await | 비동기 완료를 기다립니다: await Check("failed_response_does_not_publish_fabricated_latest_measurement",async()=> { var(f,c)=await Loaded();f.FailKey="P1";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]));True(c.Snapshot.MeasurementS |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("failed_response_does_not_publish_fabricated_latest_measurement",async()=> { var(f,c)=await Loaded();f.FailKey="P1";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]));True(c.Snapshot.Measurem… |
| 75 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 75 | assignment | 값을 대상에 대입합니다: f.FailKey="P1" |
| 75 | await | 비동기 완료를 기다립니다: await Loaded() |
| 75 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"])) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"])) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.MeasurementSequence==0&&c.Snapshot.LastMeasuredPointKey is null&&f.Saves==0) |
| 77 | await | 비동기 완료를 기다립니다: await Check("partial_batch_latest_notice_is_only_successful_completed_point",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])); True(c.Snapshot.Measur |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("partial_batch_latest_notice_is_only_successful_completed_point",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])); True(c.Snapshot.Me… |
| 79 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 79 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 79 | await | 비동기 완료를 기다립니다: await Loaded() |
| 79 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.MeasurementSequence==1&&c.Snapshot.LastMeasuredPointKey=="P1"&&c.Snapshot.HasIncomplete&&f.Saves==0) |
| 82 | await | 비동기 완료를 기다립니다: await Check("flying_callbacks_publish_latest_measurement_for_each_completed_point",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"],r=>r with{MeasurementMode="FLYING"}); True(c.Snaps |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("flying_callbacks_publish_latest_measurement_for_each_completed_point",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"],r=>r with{MeasurementMode="FLYING"}); True(c.S… |
| 84 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 84 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 84 | await | 비동기 완료를 기다립니다: await Loaded() |
| 84 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"],r=>r with{MeasurementMode="FLYING"}) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"],r=>r with{MeasurementMode="FLYING"}) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.MeasurementSequence==2&&c.Snapshot.LastMeasuredPointKey=="P2"&&f.FlyingKeys.SequenceEqual(["P1","P2"])&&f.Saves==0) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.FlyingKeys.SequenceEqual(["P1","P2"]) |
| 87 | await | 비동기 완료를 기다립니다: await Check("refresh_and_existing_file_import_do_not_advance_actual_measurement_sequence",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]);var sequence=c.Snapshot.MeasurementSequenc |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("refresh_and_existing_file_import_do_not_advance_actual_measurement_sequence",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]);var sequence=c.Snapshot.MeasurementSeq… |
| 89 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 89 | await | 비동기 완료를 기다립니다: await Loaded() |
| 89 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 89 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.MeasurementSequence==sequence) |
| 89 | local-declaration | 지역 변수를 선언합니다: var sequence=c.Snapshot.MeasurementSequence; |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: sequence=c.Snapshot.MeasurementSequence |
| 90 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 90 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"latest-notice-file",7) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.MeasurementSequence==sequence&&f.Executed.Count==1) |
| 90 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"latest-notice-file",7); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"latest-notice-file",7) |
| 92 | await | 비동기 완료를 기다립니다: await Check("current_position_measure_publishes_result_after_existing_arrival_without_moving_again",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]);await Do(c,EN_MANUAL_INSPECTION_UI_ACTI |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("current_position_measure_publishes_result_after_existing_arrival_without_moving_again",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]);await Do(c,EN_MANUAL_INSPECTION_UI_… |
| 94 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 94 | await | 비동기 완료를 기다립니다: await Loaded() |
| 94 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 94 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Measure,["P1"]) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.MeasurementSequence==1&&c.Snapshot.LastMeasuredPointKey=="P1"&&f.Executed.SequenceEqual(["P1","P1"])&&f.Saves==0) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1","P1"]) |
| 97 | await | 비동기 완료를 기다립니다: await Check("rollback_to_initialized_zero_renews_reset_boundary_in_persisted_identity",async()=> { var(f,c)=await Loaded();await StageLegacyInitDraft(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply); await Do(c,EN_MANUAL_INSPEC |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("rollback_to_initialized_zero_renews_reset_boundary_in_persisted_identity",async()=> { var(f,c)=await Loaded();await StageLegacyInitDraft(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply); await Do(c,EN_MANUAL_IN… |
| 99 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 99 | await | 비동기 완료를 기다립니다: await Loaded() |
| 99 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 99 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 100 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 100 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 100 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 100 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Rollback) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Rollback) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Json.JsonDocument.Parse(f.SourceIds.Last()) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SourceIds.Last() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.RootElement.GetProperty("InitializationOffsetKeys").EnumerateArray().Select(x=>x.GetString()).ToHashSet() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.RootElement.GetProperty("InitializationOffsetKeys").EnumerateArray().Select(x=>x.GetString()) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.RootElement.GetProperty("InitializationOffsetKeys").EnumerateArray() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.RootElement.GetProperty("InitializationOffsetKeys") |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.GetString() |
| 101 | local-declaration | 지역 변수를 선언합니다: var keys=json.RootElement.GetProperty("InitializationOffsetKeys").EnumerateArray().Select(x=>x.GetString()).ToHashSet(); |
| 101 | using-declaration | 정리할 자원을 선언합니다: using var json=System.Text.Json.JsonDocument.Parse(f.SourceIds.Last()); |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: json=System.Text.Json.JsonDocument.Parse(f.SourceIds.Last()) |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: keys=json.RootElement.GetProperty("InitializationOffsetKeys").EnumerateArray().Select(x=>x.GetString()).ToHashSet() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(keys.Contains("C1/S1")&&c.Snapshot.Points.Single(p=>p.Key=="P1").IsMeasurementOffsetInitialized&&f.Saves==3) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains("C1/S1") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunMeasurementWorkflowChecks"]
 N0["L31 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ScopedFixture` · L9–14

[tests/ManualInspection/ControllerHarness/MeasurementWorkflowCases.cs:9–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/MeasurementWorkflowCases.cs#L9-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Program.FakeBackend F, Drilling.UI.Menu.Menus.CManualInspectionController C) ScopedFixture() |
| 접근/수식자 | Private / static |
| 반환/값 타입 | (Program.FakeBackend F, Drilling.UI.Menu.Menus.CManualInspectionController C) |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/MeasurementWorkflowCases.cs:107:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 11 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | points.ToDictionary | resolved | System.Collections.Generic.Dictionary<, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<>.ToDictionary<, , Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<, >, System.Func<, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 13 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 13 | points.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<> System.Collections.Generic.IEnumerable<>.ToHashSet<>() |
| 13 | points.Select | resolved | System.Collections.Generic.IEnumerable<> System.Collections.Generic.IEnumerable<>.Select<, >(System.Func<, >) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 11 | assignment | 값을 대상에 대입합니다: HeadNo=2 |
| 11 | assignment | 값을 대상에 대입합니다: CellNo=2 |
| 11 | assignment | 값을 대상에 대입합니다: HeadNo=2 |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 11 | local-declaration | 지역 변수를 선언합니다: var p1=f.Source.Points[0]; |
| 11 | local-declaration | 지역 변수를 선언합니다: var p2=f.Source.Points[1] with{HeadNo=2}; |
| 11 | local-declaration | 지역 변수를 선언합니다: var p3=f.Source.Points[2] with{CellNo=2,HeadNo=2}; |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: p1=f.Source.Points[0] |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: p2=f.Source.Points[1] with{HeadNo=2} |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: p3=f.Source.Points[2] with{CellNo=2,HeadNo=2} |
| 12 | assignment | 값을 대상에 대입합니다: Key="P1B" |
| 12 | assignment | 값을 대상에 대입합니다: BeamNo=1 |
| 12 | assignment | 값을 대상에 대입합니다: HeadNo=2 |
| 12 | assignment | 값을 대상에 대입합니다: Key="P4" |
| 12 | assignment | 값을 대상에 대입합니다: HeadNo=1 |
| 12 | assignment | 값을 대상에 대입합니다: ShotNo=4 |
| 12 | local-declaration | 지역 변수를 선언합니다: var sibling=p1 with{Key="P1B",BeamNo=1,HeadNo=2}; |
| 12 | local-declaration | 지역 변수를 선언합니다: var p4=p3 with{Key="P4",HeadNo=1,ShotNo=4}; |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: sibling=p1 with{Key="P1B",BeamNo=1,HeadNo=2} |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: p4=p3 with{Key="P4",HeadNo=1,ShotNo=4} |
| 13 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=points,Values=points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(8,-5)),AppliedOffsetKeys=points.Select(p=>p.Key).ToHashSet()} |
| 13 | assignment | 값을 대상에 대입합니다: Points=points |
| 13 | assignment | 값을 대상에 대입합니다: Values=points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(8,-5)) |
| 13 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys=points.Select(p=>p.Key).ToHashSet() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(8,-5)) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(8,-5) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p=>p.Key).ToHashSet() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p=>p.Key) |
| 13 | local-declaration | 지역 변수를 선언합니다: var points=new[]{p1,sibling,p2,p3,p4}; |
| 13 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,c); |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: points=new[]{p1,sibling,p2,p3,p4} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/MeasurementWorkflowCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
