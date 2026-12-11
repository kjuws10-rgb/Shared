# tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | e3bc3a9fd6c784bd5f6ad505ef88f5185088aed7e8a54412378e3b3ee5dcd2bd |
| 파일 분류 | code |
| 원본 크기/행 | 10,753 bytes / 93 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/83e58667710b95fea6b4.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–93 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunRepresentativeApplyChecks | MethodDeclaration | L8–92 | System.Threading.Tasks.Task Program.RunRepresentativeApplyChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunRepresentativeApplyChecks` · L8–92

[tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs:8–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs#L8-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunRepresentativeApplyChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | Check | candidate | OverloadResolutionFailure |
| 12 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | True | candidate | OverloadResolutionFailure |
| 13 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 13 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | True | candidate | OverloadResolutionFailure |
| 14 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 15 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | True | candidate | OverloadResolutionFailure |
| 17 | Check | candidate | OverloadResolutionFailure |
| 19 | CorrectionFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 20 | True | candidate | OverloadResolutionFailure |
| 21 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:107 |
| 21 | True | candidate | OverloadResolutionFailure |
| 21 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 23 | Check | candidate | OverloadResolutionFailure |
| 25 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 26 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 27 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 28 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | True | candidate | OverloadResolutionFailure |
| 28 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 28 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 30 | Check | candidate | OverloadResolutionFailure |
| 32 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 32 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 32 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 32 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 32 | Do | candidate | OverloadResolutionFailure |
| 33 | Do | candidate | OverloadResolutionFailure |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | Do | candidate | OverloadResolutionFailure |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | c.Snapshot.Points.Single | unresolved | None |
| 35 | c.Snapshot.Points.Single | unresolved | None |
| 37 | Check | candidate | OverloadResolutionFailure |
| 39 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 40 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 41 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | True | candidate | OverloadResolutionFailure |
| 43 | Check | candidate | OverloadResolutionFailure |
| 45 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 45 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 46 | True | candidate | OverloadResolutionFailure |
| 47 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | True | candidate | OverloadResolutionFailure |
| 47 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 48 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | True | candidate | OverloadResolutionFailure |
| 50 | Check | candidate | OverloadResolutionFailure |
| 52 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",OriginalMeasurement=null,ErrorXUm=null,ErrorYUm=null,IsMeasurementOffsetInitialized=true}:p).ToArray | unresolved | None |
| 52 | f.Source.Points.Select | unresolved | None |
| 52 | Do | candidate | OverloadResolutionFailure |
| 53 | Throws | candidate | OverloadResolutionFailure |
| 53 | Do | candidate | OverloadResolutionFailure |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | c.Snapshot.Points.Single | unresolved | None |
| 54 | Do | candidate | OverloadResolutionFailure |
| 55 | Do | candidate | OverloadResolutionFailure |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | c.Snapshot.Points.Single | unresolved | None |
| 55 | c.Snapshot.Points.Single | unresolved | None |
| 57 | Check | candidate | OverloadResolutionFailure |
| 59 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | f.Source.Points.Select(p=>p.Key=="P1"?p with{Source="IMPORTED",OriginalMeasurement=p.OriginalMeasurement! with{RunId="FOREIGN",CoordinateSignature="OLD"}}:p).ToArray | unresolved | None |
| 59 | f.Source.Points.Select | unresolved | None |
| 59 | Do | candidate | OverloadResolutionFailure |
| 60 | Do | candidate | OverloadResolutionFailure |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | c.Snapshot.Points.Single | unresolved | None |
| 60 | Do | candidate | OverloadResolutionFailure |
| 61 | Do | candidate | OverloadResolutionFailure |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | c.Snapshot.Points.Single | unresolved | None |
| 62 | c.EnsureLoaded | unresolved | None |
| 62 | True | candidate | OverloadResolutionFailure |
| 62 | c.Snapshot.Points.Single | unresolved | None |
| 64 | Check | candidate | OverloadResolutionFailure |
| 66 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | True | candidate | OverloadResolutionFailure |
| 68 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 70 | Check | candidate | OverloadResolutionFailure |
| 72 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | True | candidate | OverloadResolutionFailure |
| 73 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 73 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 74 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | new | unresolved | None |
| 74 | Do | candidate | OverloadResolutionFailure |
| 74 | Do | candidate | OverloadResolutionFailure |
| 74 | Throws | candidate | OverloadResolutionFailure |
| 74 | Do | candidate | OverloadResolutionFailure |
| 74 | True | candidate | OverloadResolutionFailure |
| 76 | Check | candidate | OverloadResolutionFailure |
| 78 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | True | candidate | OverloadResolutionFailure |
| 79 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 80 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | True | candidate | OverloadResolutionFailure |
| 80 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 80 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 82 | Check | candidate | OverloadResolutionFailure |
| 84 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 85 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | True | candidate | OverloadResolutionFailure |
| 87 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 88 | True | candidate | OverloadResolutionFailure |
| 88 | returned.Details.Contains | resolved | bool string.Contains(string) |
| 89 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | True | candidate | OverloadResolutionFailure |
| 90 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | await | 비동기 완료를 기다립니다: await Check("copy_confirmation_dispatch_saves_known_final_and_refreshes_final_snapshot_without_motion",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1", |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_confirmation_dispatch_saves_known_final_and_refreshes_final_snapshot_without_motion",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="… |
| 12 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 12 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 12 | assignment | 값을 대상에 대입합니다: Reason="explicit confirmed representative" |
| 12 | await | 비동기 완료를 기다립니다: await Loaded() |
| 12 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="explicit confirmed representative"}) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="explicit confirmed representative"}) |
| 13 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.Points.Single(p=>p.Key=="P2").WorkingXUm==3) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Executed.Count==0&&c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm==3&&c.Snapshot.UndoOffsetCount==1) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 15 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 15 | assignment | 값을 대상에 대입합니다: Reason="same residual again" |
| 15 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="same residual again"})) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="same residual again"})) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="same residual again"}) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 17 | await | 비동기 완료를 기다립니다: await Check("copy_saved_known_offset_with_no_residual_is_applied_as_absolute_f_not_fake_raw",async()=> { var(f,c)=CorrectionFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await Do(c,EN_MANUAL_INSPECTION_UI_ |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_saved_known_offset_with_no_residual_is_applied_as_absolute_f_not_fake_raw",async()=> { var(f,c)=CorrectionFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await Do(c,EN_MANUAL_INSPECTION… |
| 19 | assignment | 값을 대상에 대입합니다: var(f,c)=CorrectionFixture() |
| 19 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 19 | assignment | 값을 대상에 대입합니다: Reason="known persisted F" |
| 19 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 19 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="known persisted F"}) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CorrectionFixture() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="known persisted F"}) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&target.WorkingJudge=="UNMEASURED"&&target.OriginalXUm is null&&target.WorkingXUm is null&&target.BaseXUm==0&&target.IsMeasurementStateCleared) |
| 20 | local-declaration | 지역 변수를 선언합니다: var target=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: target=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 21 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p=>p.Key=="P2").ReferenceFinalXUm is null&&f.Saves==0) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 23 | await | 비동기 완료를 기다립니다: await Check("copy_ng_and_empty_states_never_save_until_a_separate_operator_acceptance",async()=> { var(f,c)=await Loaded(ngReference:true);var original=c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm; await Do(c,EN_MANUAL_INS |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_ng_and_empty_states_never_save_until_a_separate_operator_acceptance",async()=> { var(f,c)=await Loaded(ngReference:true);var original=c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm; await Do(c,EN_MANUAL… |
| 25 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded(ngReference:true) |
| 25 | await | 비동기 완료를 기다립니다: await Loaded(ngReference:true) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded(ngReference:true) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 25 | local-declaration | 지역 변수를 선언합니다: var original=c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm; |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: original=c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm |
| 26 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 26 | assignment | 값을 대상에 대입합니다: Reason="NG copy" |
| 26 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="NG copy"}) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="NG copy"}) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.Points.Single(p=>p.Key=="P2").WorkingJudge=="NG") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 27 | assignment | 값을 대상에 대입합니다: Reason="operator visually accepted" |
| 27 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P2"],r=>r with{Reason="operator visually accepted"}) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P2"],r=>r with{Reason="operator visually accepted"}) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.Points.Single(p=>p.Key=="P2").IsOperatorResult) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 28 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm==original&&c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalJudge=="OK") |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 30 | await | 비동기 완료를 기다립니다: await Check("copy_numeric_invalid_target_is_excluded_while_valid_target_is_saved",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(0,0)},{"P2",new(-50,0)},{"P3",new(0,0 |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_numeric_invalid_target_is_excluded_while_valid_target_is_saved",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(0,0)},{"P2",new(-50,0)},{"P3",new… |
| 32 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 32 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(0,0)},{"P2",new(-50,0)},{"P3",new(0,0)}}} |
| 32 | assignment | 값을 대상에 대입합니다: Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(0,0)},{"P2",new(-50,0)},{"P3",new(0,0)}} |
| 32 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(0,0)},{"P2",new(-50,0)},{"P3",new(0,0)}} |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0,0) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-50,0) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0,0) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 33 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 33 | assignment | 값을 대상에 대입합니다: Reason="per-target numeric exclusion" |
| 33 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2","P3"],r=>r with{ReferenceKey="P1",Reason="per-target numeric exclusion"}) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2","P3"],r=>r with{ReferenceKey="P1",Reason="per-target numeric exclusion"}) |
| 34 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm==-47&&c.Snapshot.Points.Single(p=>p.Key=="P3").BaseXUm==3) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 37 | await | 비동기 완료를 기다립니다: await Check("copy_write_failure_keeps_working_proxy_and_allows_one_explicit_retry_without_motion",async()=> { var(f,c)=await Loaded();f.FailSave=true;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{Referen |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_write_failure_keeps_working_proxy_and_allows_one_explicit_retry_without_motion",async()=> { var(f,c)=await Loaded();f.FailSave=true;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{Ref… |
| 39 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 39 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 39 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 39 | assignment | 값을 대상에 대입합니다: Reason="write failure" |
| 39 | await | 비동기 완료를 기다립니다: await Loaded() |
| 39 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="write failure"}) |
| 39 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="write failure"}) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.Points.Single(p=>p.Key=="P2").IsProxy&&c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm==0&&!c.IsBusy) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 41 | assignment | 값을 대상에 대입합니다: f.FailSave=false |
| 41 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Executed.Count==0) |
| 43 | await | 비동기 완료를 기다립니다: await Check("operator_ng_raw_is_preserved_while_manual_ok_is_separately_saved",async()=> { var(f,c)=await Loaded(ngReference:true);var raw=c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm;await Do(c,EN_MANUAL_INSPECTION_UI_ACT |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_ng_raw_is_preserved_while_manual_ok_is_separately_saved",async()=> { var(f,c)=await Loaded(ngReference:true);var raw=c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm;await Do(c,EN_MANUAL_INSPECTION_UI… |
| 45 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded(ngReference:true) |
| 45 | assignment | 값을 대상에 대입합니다: Reason="surface verified" |
| 45 | await | 비동기 완료를 기다립니다: await Loaded(ngReference:true) |
| 45 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="surface verified"}) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded(ngReference:true) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="surface verified"}) |
| 45 | local-declaration | 지역 변수를 선언합니다: var raw=c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm; |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: raw=c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&p.IsOperatorResult&&p.OriginalJudge=="NG"&&p.WorkingJudge=="OK"&&p.OriginalXUm==raw&&p.OperatorReason=="surface verified") |
| 46 | local-declaration | 지역 변수를 선언합니다: var p=c.Snapshot.Points.Single(p=>p.Key=="P1"); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: p=c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 47 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalJudge=="NG") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 48 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 50 | await | 비동기 완료를 기다립니다: await Check("operator_empty_requires_keypad_pair_and_explicit_zero_is_manual_not_camera_measurement",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Sour |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_empty_requires_keypad_pair_and_explicit_zero_is_manual_not_camera_measurement",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",… |
| 52 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 52 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",OriginalMeasurement=null,ErrorXUm=null,ErrorYUm=null,IsMeasurementOffsetInitialized=true}:p).ToArray()} |
| 52 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",OriginalMeasurement=null,ErrorXUm=null,ErrorYUm=null,IsMeasurementOffsetInitialized=true}:p).ToArray() |
| 52 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 52 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 52 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 52 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 52 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 52 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 52 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",OriginalMeasurement=null,ErrorXUm=null,ErrorYUm=null,IsMeasurementOffsetInitialized=true}:p).ToArray() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",OriginalMeasurement=null,ErrorXUm=null,ErrorYUm=null,IsMeasurementOffsetInitialized=true}:p) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 52 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P1"?p with{Judge="UNMEASURED",Source="KEPT",OriginalMeasurement=null,ErrorXUm=null,ErrorYUm=null,IsMeasurementOffsetInitialized=true}:p |
| 53 | assignment | 값을 대상에 대입합니다: ForcedXUm=pair.Item1 |
| 53 | assignment | 값을 대상에 대입합니다: ForcedYUm=pair.Item2 |
| 53 | assignment | 값을 대상에 대입합니다: Reason="input" |
| 53 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=pair.Item1,ForcedYUm=pair.Item2,Reason="input"})) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=pair.Item1,ForcedYUm=pair.Item2,Reason="input"})) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=pair.Item1,ForcedYUm=pair.Item2,Reason="input"}) |
| 53 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in new (double?,double?)[]{(null,null),(1,null),(double.NaN,0)}) |
| 54 | assignment | 값을 대상에 대입합니다: ForcedXUm=0 |
| 54 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 54 | assignment | 값을 대상에 대입합니다: Reason="explicit zero" |
| 54 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=0,ForcedYUm=0,Reason="explicit zero"}) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.Points.Single(p=>p.Key=="P1").IsOperatorResult&&f.Saves==0) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=0,ForcedYUm=0,Reason="explicit zero"}) |
| 55 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm is null&&!c.Snapshot.Points.Single(p=>p.Key=="P1").IsMeasurementOffsetInitialized) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 57 | await | 비동기 완료를 기다립니다: await Check("operator_unadopted_import_acceptance_keeps_foreign_raw_and_current_context_metadata",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Source="IMPORTED",Original |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_unadopted_import_acceptance_keeps_foreign_raw_and_current_context_metadata",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Source="IMPORTED",Orig… |
| 59 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 59 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Source="IMPORTED",OriginalMeasurement=p.OriginalMeasurement! with{RunId="FOREIGN",CoordinateSignature="OLD"}}:p).ToArray()} |
| 59 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P1"?p with{Source="IMPORTED",OriginalMeasurement=p.OriginalMeasurement! with{RunId="FOREIGN",CoordinateSignature="OLD"}}:p).ToArray() |
| 59 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 59 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=p.OriginalMeasurement! with{RunId="FOREIGN",CoordinateSignature="OLD"} |
| 59 | assignment | 값을 대상에 대입합니다: RunId="FOREIGN" |
| 59 | assignment | 값을 대상에 대입합니다: CoordinateSignature="OLD" |
| 59 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with{Source="IMPORTED",OriginalMeasurement=p.OriginalMeasurement! with{RunId="FOREIGN",CoordinateSignature="OLD"}}:p).ToArray() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with{Source="IMPORTED",OriginalMeasurement=p.OriginalMeasurement! with{RunId="FOREIGN",CoordinateSignature="OLD"}}:p) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 59 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P1"?p with{Source="IMPORTED",OriginalMeasurement=p.OriginalMeasurement! with{RunId="FOREIGN",CoordinateSignature="OLD"}}:p |
| 60 | assignment | 값을 대상에 대입합니다: Reason="operator accepts current displayed values" |
| 60 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 60 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="operator accepts current displayed values"}) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==0) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="operator accepts current displayed values"}) |
| 61 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==2&&c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm==3) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 62 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsReadOnly&&c.Snapshot.Points.Single(p=>p.Key=="P1").IsOperatorResult) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 64 | await | 비동기 완료를 기다립니다: await Check("operator_initial_invalid_multi_request_preserves_remaining_queue_then_explicit_input_can_supersede",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[ |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_initial_invalid_multi_request_preserves_remaining_queue_then_explicit_input_can_supersede",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasu… |
| 66 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 66 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 66 | await | 비동기 완료를 기다립니다: await Loaded() |
| 66 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 67 | assignment | 값을 대상에 대입합니다: Reason="missing current response" |
| 67 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P2"],r=>r with{Reason="missing current response"})) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P2"],r=>r with{Reason="missing current response"})) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P2"],r=>r with{Reason="missing current response"}) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete&&c.Snapshot.RemainingCount==1) |
| 68 | assignment | 값을 대상에 대입합니다: ForcedXUm=1 |
| 68 | assignment | 값을 대상에 대입합니다: ForcedYUm=-1 |
| 68 | assignment | 값을 대상에 대입합니다: Reason="explicit operator numbers" |
| 68 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P2"],r=>r with{ForcedXUm=1,ForcedYUm=-1,Reason="explicit operator numbers"}) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P2"],r=>r with{ForcedXUm=1,ForcedYUm=-1,Reason="explicit operator numbers"}) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete&&f.Saves==0&&c.Snapshot.Points.Single(p=>p.Key=="P2").IsOperatorResult) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 70 | await | 비동기 완료를 기다립니다: await Check("operator_numeric_limits_are_excluded_per_row_but_field_and_shared_shot_stay_atomic",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=31,ForcedYU |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_numeric_limits_are_excluded_per_row_but_field_and_shared_shot_stay_atomic",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=31,Forc… |
| 72 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 72 | assignment | 값을 대상에 대입합니다: ForcedXUm=31 |
| 72 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 72 | assignment | 값을 대상에 대입합니다: Reason="large observed deviation" |
| 72 | await | 비동기 완료를 기다립니다: await Loaded() |
| 72 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=31,ForcedYUm=0,Reason="large observed deviation"}) |
| 72 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1","P2"]) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=31,ForcedYUm=0,Reason="large observed deviation"}) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1","P2"]) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==0&&c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm==1) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 74 | assignment | 값을 대상에 대입합니다: var(g,d)=Fixture() |
| 74 | assignment | 값을 대상에 대입합니다: g.Source=g.Source with{FieldEvaluator=(_,_,_)=>new(false,"protected actual field")} |
| 74 | assignment | 값을 대상에 대입합니다: FieldEvaluator=(_,_,_)=>new(false,"protected actual field") |
| 74 | assignment | 값을 대상에 대입합니다: ForcedXUm=1 |
| 74 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 74 | assignment | 값을 대상에 대입합니다: Reason="field remains protected" |
| 74 | await | 비동기 완료를 기다립니다: await Do(d,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 74 | await | 비동기 완료를 기다립니다: await Do(d,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=1,ForcedYUm=0,Reason="field remains protected"}) |
| 74 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(d,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false,"protected actual field") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(d,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(d,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=1,ForcedYUm=0,Reason="field remains protected"}) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(d,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(d,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(g.Saves==0) |
| 76 | await | 비동기 완료를 기다립니다: await Check("operator_explicit_repeated_values_after_save_do_not_accumulate_twice_and_fresh_camera_replaces_manual",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Fo |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_explicit_repeated_values_after_save_do_not_accumulate_twice_and_fresh_camera_replaces_manual",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r wit… |
| 78 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 78 | assignment | 값을 대상에 대입합니다: ForcedXUm=2 |
| 78 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 78 | assignment | 값을 대상에 대입합니다: Reason="manual two" |
| 78 | await | 비동기 완료를 기다립니다: await Loaded() |
| 78 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="manual two"}) |
| 78 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="manual two"}) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 79 | assignment | 값을 대상에 대입합니다: ForcedXUm=2 |
| 79 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 79 | assignment | 값을 대상에 대입합니다: Reason="same two" |
| 79 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="same two"}) |
| 79 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="same two"}) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==2) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 80 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.Points.Single(p=>p.Key=="P1").IsOperatorResult&&f.Executed.SequenceEqual(["P1"])) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 82 | await | 비동기 완료를 기다립니다: await Check("operator_file_return_after_external_base_change_preserves_info_but_requires_new_acceptance",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=2,F |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_file_return_after_external_base_change_preserves_info_but_requires_new_acceptance",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm… |
| 84 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 84 | assignment | 값을 대상에 대입합니다: ForcedXUm=2 |
| 84 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 84 | assignment | 값을 대상에 대입합니다: Reason="old native operator value" |
| 84 | await | 비동기 완료를 기다립니다: await Loaded() |
| 84 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="old native operator value"}) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="old native operator value"}) |
| 85 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 85 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"operator-file",8) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 85 | local-declaration | 지역 변수를 선언합니다: var oldRaw=c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm; |
| 85 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"operator-file",8); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: oldRaw=c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"operator-file",8) |
| 86 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P3"]) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P3"]) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 87 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 87 | local-declaration | 지역 변수를 선언합니다: var returned=c.Snapshot.Points.Single(p=>p.Key=="P1"); |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: returned=c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!returned.IsOperatorResult&&returned.Source=="IMPORTED"&&returned.OriginalXUm==oldRaw&&returned.WorkingXUm==2&&returned.Details.Contains("old native operator value")) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: returned.Details.Contains("old native operator value") |
| 89 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 90 | assignment | 값을 대상에 대입합니다: Reason="accepted against returned current base" |
| 90 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="accepted against returned current base"}) |
| 90 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="accepted against returned current base"}) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunRepresentativeApplyChecks"]
 N0["L53 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/RepresentativeApplyCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
