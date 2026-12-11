# tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | cd435b8fa6ec6297cdbeebe95f4f9e396926d255b619f79989e963895eb3ab9f |
| 파일 분류 | code |
| 원본 크기/행 | 9,161 bytes / 89 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/a2e3bd79dd4487cb2f95.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–89 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunReplacementWorkflowChecks | MethodDeclaration | L8–88 | System.Threading.Tasks.Task Program.RunReplacementWorkflowChecks() |
| TwoCells | LocalFunctionStatement | L10–11 | void TwoCells(Program.FakeBackend) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunReplacementWorkflowChecks` · L8–88

[tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs:8–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs#L8-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunReplacementWorkflowChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | Check | candidate | OverloadResolutionFailure |
| 14 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 16 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 16 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 16 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 17 | f.Source.Points.Select(p=>p.Key=="P1"?p:p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,MeasurementVersion=0}).ToArray | unresolved | None |
| 17 | f.Source.Points.Select | unresolved | None |
| 19 | c.EnsureLoaded | unresolved | None |
| 19 | Do | candidate | OverloadResolutionFailure |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 20 | Do | candidate | OverloadResolutionFailure |
| 21 | True | candidate | OverloadResolutionFailure |
| 21 | c.Snapshot.Points.Single | unresolved | None |
| 21 | Do | candidate | OverloadResolutionFailure |
| 22 | True | candidate | OverloadResolutionFailure |
| 22 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 23 | Throws | candidate | OverloadResolutionFailure |
| 23 | Do | candidate | OverloadResolutionFailure |
| 24 | Do | candidate | OverloadResolutionFailure |
| 25 | Do | candidate | OverloadResolutionFailure |
| 25 | True | candidate | OverloadResolutionFailure |
| 25 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 26 | Throws | candidate | OverloadResolutionFailure |
| 26 | Do | candidate | OverloadResolutionFailure |
| 26 | True | candidate | OverloadResolutionFailure |
| 28 | Check | candidate | OverloadResolutionFailure |
| 30 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | TwoCells | candidate | OverloadResolutionFailure |
| 30 | c.EnsureLoaded | unresolved | None |
| 30 | c.Snapshot.Points.Single | unresolved | None |
| 31 | Do | candidate | OverloadResolutionFailure |
| 32 | c.Snapshot.Points.Single | unresolved | None |
| 32 | True | candidate | OverloadResolutionFailure |
| 33 | Do | candidate | OverloadResolutionFailure |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | c.Snapshot.Points.Single | unresolved | None |
| 33 | c.Snapshot.Points.Single | unresolved | None |
| 33 | c.Snapshot.Points.Single | unresolved | None |
| 34 | Throws | candidate | OverloadResolutionFailure |
| 34 | Do | candidate | OverloadResolutionFailure |
| 34 | True | candidate | OverloadResolutionFailure |
| 36 | Check | candidate | OverloadResolutionFailure |
| 38 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | TwoCells | candidate | OverloadResolutionFailure |
| 38 | c.EnsureLoaded | unresolved | None |
| 38 | c.Snapshot.Points.Single | unresolved | None |
| 39 | f.Source.Points.ToDictionary | unresolved | None |
| 39 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 39 | Do | candidate | OverloadResolutionFailure |
| 40 | c.Snapshot.Points.Single | unresolved | None |
| 40 | True | candidate | OverloadResolutionFailure |
| 41 | True | candidate | OverloadResolutionFailure |
| 41 | c.Snapshot.Points.Single | unresolved | None |
| 41 | c.Snapshot.Points.Single | unresolved | None |
| 42 | Throws | candidate | OverloadResolutionFailure |
| 42 | Do | candidate | OverloadResolutionFailure |
| 42 | True | candidate | OverloadResolutionFailure |
| 43 | Do | candidate | OverloadResolutionFailure |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | f.CumulativeInitializations.SequenceEqual | unresolved | None |
| 45 | Check | candidate | OverloadResolutionFailure |
| 47 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | TwoCells | candidate | OverloadResolutionFailure |
| 47 | c.EnsureLoaded | unresolved | None |
| 47 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | c.Snapshot.Points.Where(p=>p.CellNo==1).All | unresolved | None |
| 48 | c.Snapshot.Points.Where | unresolved | None |
| 49 | Do | candidate | OverloadResolutionFailure |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | f.CumulativeInitializations.Single | unresolved | None |
| 49 | c.Snapshot.Points.Where(p=>p.CellNo==1).All | unresolved | None |
| 49 | c.Snapshot.Points.Where | unresolved | None |
| 49 | c.Snapshot.Points.Single | unresolved | None |
| 51 | Check | candidate | OverloadResolutionFailure |
| 55 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | TwoCells | candidate | OverloadResolutionFailure |
| 55 | c.EnsureLoaded | unresolved | None |
| 55 | Do | candidate | OverloadResolutionFailure |
| 56 | Throws | candidate | OverloadResolutionFailure |
| 56 | Do | candidate | OverloadResolutionFailure |
| 56 | True | candidate | OverloadResolutionFailure |
| 57 | Do | candidate | OverloadResolutionFailure |
| 57 | True | candidate | OverloadResolutionFailure |
| 60 | Check | candidate | OverloadResolutionFailure |
| 62 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | TwoCells | candidate | OverloadResolutionFailure |
| 62 | c.EnsureLoaded | unresolved | None |
| 62 | typeof(CManualInspectionController).GetField("_engine",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance)!.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 62 | typeof(CManualInspectionController).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 63 | engine.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 63 | Throws | candidate | OverloadResolutionFailure |
| 63 | Do | candidate | OverloadResolutionFailure |
| 63 | True | candidate | OverloadResolutionFailure |
| 64 | Do | candidate | OverloadResolutionFailure |
| 64 | True | candidate | OverloadResolutionFailure |
| 66 | Check | candidate | OverloadResolutionFailure |
| 68 | CorrectionFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:107 |
| 68 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 68 | True | candidate | OverloadResolutionFailure |
| 69 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | True | candidate | OverloadResolutionFailure |
| 70 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 71 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 73 | Check | candidate | OverloadResolutionFailure |
| 75 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | f.Source.Points.ToDictionary | unresolved | None |
| 75 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 75 | c.EnsureLoaded | unresolved | None |
| 76 | Do | candidate | OverloadResolutionFailure |
| 77 | Throws | candidate | OverloadResolutionFailure |
| 77 | Do | candidate | OverloadResolutionFailure |
| 77 | True | candidate | OverloadResolutionFailure |
| 77 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 78 | Do | candidate | OverloadResolutionFailure |
| 78 | Throws | candidate | OverloadResolutionFailure |
| 78 | Do | candidate | OverloadResolutionFailure |
| 78 | True | candidate | OverloadResolutionFailure |
| 80 | Check | candidate | OverloadResolutionFailure |
| 82 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | TwoCells | candidate | OverloadResolutionFailure |
| 82 | c.EnsureLoaded | unresolved | None |
| 82 | Do | candidate | OverloadResolutionFailure |
| 83 | Path.Combine | candidate | OverloadResolutionFailure |
| 83 | Do | candidate | OverloadResolutionFailure |
| 84 | new CManualInspectionController | candidate | OverloadResolutionFailure |
| 84 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | True | candidate | OverloadResolutionFailure |
| 85 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 85 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 86 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | await | 비동기 완료를 기다립니다: await Check("manual_saved_source_keeps_residual_for_new_targets_but_each_target_can_consume_it_only_once",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)},{"P |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_saved_source_keeps_residual_for_new_targets_but_each_target_can_consume_it_only_once",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)}… |
| 14 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 14 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)},{"P2",new(20,5)},{"P3",new(30,8)}}, Points=f.Source.Points.Select(p=>p.Key=="P1"?p:p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,Err |
| 16 | assignment | 값을 대상에 대입합니다: Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)},{"P2",new(20,5)},{"P3",new(30,8)}} |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(10,-2)},{"P2",new(20,5)},{"P3",new(30,8)}} |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(30,8) |
| 17 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P1"?p:p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,MeasurementVersion=0}).ToArray() |
| 17 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 17 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 17 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 17 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 17 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 17 | assignment | 값을 대상에 대입합니다: MeasurementVersion=0 |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p:p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,MeasurementVersion=0}).ToArray() |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p:p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,MeasurementVersion=0}) |
| 17 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P1"?p:p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,MeasurementVersion=0} |
| 19 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 19 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Source.Values["P1"]==new ST_MANUAL_OFFSET(13,-3)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(13,-3) |
| 20 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 20 | assignment | 값을 대상에 대입합니다: Reason="same residual is new for target P2" |
| 20 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="same residual is new for target P2"}) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="same residual is new for target P2"}) |
| 21 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P2").WorkingXUm==3) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==2&&f.Source.Values["P1"].XUm==13&&f.Source.Values["P2"]==new ST_MANUAL_OFFSET(23,4)) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(23,4) |
| 23 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 23 | assignment | 값을 대상에 대입합니다: Reason="same residual already consumed by P2" |
| 23 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="same residual already consumed by P2"})) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="same residual already consumed by P2"})) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="same residual already consumed by P2"}) |
| 24 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 24 | assignment | 값을 대상에 대입합니다: Reason="same residual is new for target P3" |
| 24 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P3"],r=>r with{ReferenceKey="P1",Reason="same residual is new for target P3"}) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P3"],r=>r with{ReferenceKey="P1",Reason="same residual is new for target P3"}) |
| 25 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==3&&f.Source.Values["P3"]==new ST_MANUAL_OFFSET(33,7)&&f.Source.Values["P2"].XUm==23) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(33,7) |
| 26 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==3&&f.Executed.Count==0) |
| 28 | await | 비동기 완료를 기다립니다: await Check("manual_copy_stages_current_error_and_current_cell_bulk_adds_once_to_each_base",async()=> { var(f,c)=Fixture();TwoCells(f);await c.EnsureLoaded();var original=c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm; await |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_copy_stages_current_error_and_current_cell_bulk_adds_once_to_each_base",async()=> { var(f,c)=Fixture();TwoCells(f);await c.EnsureLoaded();var original=c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm; a… |
| 30 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 30 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells(f) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 30 | local-declaration | 지역 변수를 선언합니다: var original=c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm; |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: original=c.Snapshot.Points.Single(p=>p.Key=="P2").OriginalXUm |
| 31 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 31 | assignment | 값을 대상에 대입합니다: Reason="staged XY replacement" |
| 31 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="staged XY replacement"}) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="staged XY replacement"}) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&p.WorkingXUm==3&&p.ReferenceFinalXUm==3&&p.BaseXUm==10&&p.OriginalXUm==original&&c.Snapshot.CandidateRows.Count==0) |
| 32 | local-declaration | 지역 변수를 선언합니다: var p=c.Snapshot.Points.Single(p=>p.Key=="P2"); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: p=c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 33 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==23&&c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm==13&&c.Snapshot.Points.Single(p=>p.Key=="P3").BaseXUm==222) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 34 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 36 | await | 비동기 완료를 기다립니다: await Check("manual_current_cell_csv_stage_displays_file_values_without_fabricating_raw_then_bulk_saves_only_scope",async()=> { var(f,c)=Fixture();TwoCells(f);await c.EnsureLoaded();var outside=c.Snapshot.Points.Single(p=>p.Key==" |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_current_cell_csv_stage_displays_file_values_without_fabricating_raw_then_bulk_saves_only_scope",async()=> { var(f,c)=Fixture();TwoCells(f);await c.EnsureLoaded();var outside=c.Snapshot.Points.Single(p=>p.Ke… |
| 38 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 38 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells(f) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 38 | local-declaration | 지역 변수를 선언합니다: var outside=c.Snapshot.Points.Single(p=>p.Key=="P3"); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: outside=c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 39 | assignment | 값을 대상에 대입합니다: f.ImportedBundleValues=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(7,-1)) |
| 39 | assignment | 값을 대상에 대입합니다: ResultPath="synthetic.csv" |
| 39 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,[],r=>r with{ResultPath="synthetic.csv"}) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(7,-1)) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(7,-1) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,[],r=>r with{ResultPath="synthetic.csv"}) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.PendingOffsetCellNo==1&&p.Source=="OFFSET_FILE"&&p.WorkingXUm==7&&p.OriginalXUm==3&&f.Saves==0&&c.Snapshot.CanBulkApply) |
| 40 | local-declaration | 지역 변수를 선언합니다: var p=c.Snapshot.Points.Single(p=>p.Key=="P1"); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: p=c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p=>p.Key=="P3").WorkingXUm==outside.WorkingXUm&&c.Snapshot.Points.Single(p=>p.Key=="P3").BaseXUm==222) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 42 | assignment | 값을 대상에 대입합니다: CurrentCellNo=2 |
| 42 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=2})) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=2})) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,[],r=>r with{CurrentCellNo=2}) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.IsOffsetEditPending) |
| 43 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.CumulativeInitializations.SequenceEqual([false])&&f.Source.Values["P1"].XUm==7&&f.Source.Values["P3"].XUm==222&&!c.Snapshot.IsOffsetEditPending) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CumulativeInitializations.SequenceEqual([false]) |
| 45 | await | 비동기 완료를 기다립니다: await Check("manual_current_cell_init_is_gray_draft_saved_by_the_common_bulk_only",async()=> { var(f,c)=Fixture();TwoCells(f);await c.EnsureLoaded();await StageLegacyInitDraft(c); True(c.Snapshot.PendingOffsetCellNo==1&&c.Snapshot |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_current_cell_init_is_gray_draft_saved_by_the_common_bulk_only",async()=> { var(f,c)=Fixture();TwoCells(f);await c.EnsureLoaded();await StageLegacyInitDraft(c); True(c.Snapshot.PendingOffsetCellNo==1&&c.Snap… |
| 47 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 47 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 47 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells(f) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.PendingOffsetCellNo==1&&c.Snapshot.CellBulkEligibleCounts[1]==2&&c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.MeasurementXUm is null)&&f.Saves==0) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.MeasurementXUm is null) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1) |
| 49 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.CumulativeInitializations.Single()==false&&c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized)&&c.Snapshot.Points.Single(p=>p.CellNo==2).BaseXUm==222) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CumulativeInitializations.Single() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.CellNo==2) |
| 51 | await | 비동기 완료를 기다립니다: await Check("manual_legacy_save_endpoints_require_explicit_cell_and_forward_to_whole_current_cell",async()=> { foreach(var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,EN_MANUAL_INSPECTION_UI_ACTION.Apply})  |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_legacy_save_endpoints_require_explicit_cell_and_forward_to_whole_current_cell",async()=> { foreach(var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,EN_MANUAL_INSPECTION_UI_ACTION.Appl… |
| 53 | foreach | 컬렉션 요소를 순회합니다: foreach (var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,EN_MANUAL_INSPECTION_UI_ACTION.Apply}) |
| 55 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 55 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 55 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells(f) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["P1"]) |
| 55 | if | 조건에 따라 분기합니다: if (action==EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 56 | assignment | 값을 대상에 대입합니다: CurrentCellNo=null |
| 56 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,action,["P3"],r=>r with{CurrentCellNo=null})) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,action,["P3"],r=>r with{CurrentCellNo=null})) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,action,["P3"],r=>r with{CurrentCellNo=null}) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 57 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 57 | await | 비동기 완료를 기다립니다: await Do(c,action,["P3"],r=>r with{CurrentCellNo=1}) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,action,["P3"],r=>r with{CurrentCellNo=1}) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Source.Values["P1"].XUm==23&&f.Source.Values["P2"].XUm==11&&f.Source.Values["P3"].XUm==222) |
| 60 | await | 비동기 완료를 기다립니다: await Check("manual_old_accumulation_candidate_cannot_use_the_legacy_apply_endpoint",async()=> { var(f,c)=Fixture();TwoCells(f);await c.EnsureLoaded();var engine=(CManualInspectionWorkspace)typeof(CManualInspectionController).GetF |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_old_accumulation_candidate_cannot_use_the_legacy_apply_endpoint",async()=> { var(f,c)=Fixture();TwoCells(f);await c.EnsureLoaded();var engine=(CManualInspectionWorkspace)typeof(CManualInspectionController).… |
| 62 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 62 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells(f) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionController).GetField("_engine",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance)!.GetValue(c) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionController).GetField("_engine",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance) |
| 62 | local-declaration | 지역 변수를 선언합니다: var engine=(CManualInspectionWorkspace)typeof(CManualInspectionController).GetField("_engine",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance)!.GetValue(c)!; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: engine=(CManualInspectionWorkspace)typeof(CManualInspectionController).GetField("_engine",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Instance)!.GetValue(c)! |
| 63 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BuildDirectCandidate(["P1"]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Source.Values["P1"].XUm==20) |
| 64 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Source.Values["P1"].XUm==23) |
| 66 | await | 비동기 완료를 기다립니다: await Check("manual_saved_base_without_error_stays_gray_and_needs_explicit_xy_before_force",async()=> { var(f,c)=CorrectionFixture();await c.EnsureLoaded();var p=c.Snapshot.Points.Single(p=>p.Key=="P1");True(!p.HasWorkingMeasureme |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_saved_base_without_error_stays_gray_and_needs_explicit_xy_before_force",async()=> { var(f,c)=CorrectionFixture();await c.EnsureLoaded();var p=c.Snapshot.Points.Single(p=>p.Key=="P1");True(!p.HasWorkingMeasu… |
| 68 | assignment | 값을 대상에 대입합니다: var(f,c)=CorrectionFixture() |
| 68 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CorrectionFixture() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!p.HasWorkingMeasurement&&p.MeasurementXUm is null&&p.ReferenceFinalXUm is null&&p.CanCopyReferenceState) |
| 68 | local-declaration | 지역 변수를 선언합니다: var p=c.Snapshot.Points.Single(p=>p.Key=="P1"); |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: p=c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 69 | assignment | 값을 대상에 대입합니다: Reason="no XY cannot approve B" |
| 69 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="no XY cannot approve B"})) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="no XY cannot approve B"})) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="no XY cannot approve B"}) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 70 | assignment | 값을 대상에 대입합니다: ForcedXUm=5 |
| 70 | assignment | 값을 대상에 대입합니다: ForcedYUm=-1 |
| 70 | assignment | 값을 대상에 대입합니다: Reason="explicit input" |
| 70 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=5,ForcedYUm=-1,Reason="explicit input"}) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=5,ForcedYUm=-1,Reason="explicit input"}) |
| 71 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p=>p.Key=="P1").OriginalXUm is null) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Source.Values["P1"]==new ST_MANUAL_OFFSET(12,-3)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(12,-3) |
| 73 | await | 비동기 완료를 기다립니다: await Check("manual_large_prior_base_and_repeated_operator_xy_remain_excluded_by_total_limit",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Values=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(500,-700))};a |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_large_prior_base_and_repeated_operator_xy_remain_excluded_by_total_limit",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Values=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(500,-700)… |
| 75 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 75 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Values=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(500,-700))} |
| 75 | assignment | 값을 대상에 대입합니다: Values=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(500,-700)) |
| 75 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(500,-700)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(500,-700) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 76 | assignment | 값을 대상에 대입합니다: ForcedXUm=5 |
| 76 | assignment | 값을 대상에 대입합니다: ForcedYUm=1 |
| 76 | assignment | 값을 대상에 대입합니다: Reason="residual cannot bypass total limit" |
| 76 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=5,ForcedYUm=1,Reason="residual cannot bypass total limit"}) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=5,ForcedYUm=1,Reason="residual cannot bypass total limit"}) |
| 77 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Source.Values["P1"]==new ST_MANUAL_OFFSET(500,-700)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(500,-700) |
| 78 | assignment | 값을 대상에 대입합니다: ForcedXUm=5 |
| 78 | assignment | 값을 대상에 대입합니다: ForcedYUm=1 |
| 78 | assignment | 값을 대상에 대입합니다: Reason="same values again" |
| 78 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=5,ForcedYUm=1,Reason="same values again"}) |
| 78 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=5,ForcedYUm=1,Reason="same values again"}) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 80 | await | 비동기 완료를 기다립니다: await Check("manual_staged_copy_session_reopens_without_saving_then_uses_current_target_base",async()=> { var(f,c)=Fixture();TwoCells(f);await c.EnsureLoaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r wi |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_staged_copy_session_reopens_without_saving_then_uses_current_target_base",async()=> { var(f,c)=Fixture();TwoCells(f);await c.EnsureLoaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>… |
| 82 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 82 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 82 | assignment | 값을 대상에 대입합니다: Reason="persist staged measurement" |
| 82 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 82 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="persist staged measurement"}) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TwoCells(f) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with{ReferenceKey="P1",Reason="persist staged measurement"}) |
| 83 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,_)=>path |
| 83 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"replacement-session.json") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 83 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.StateDirectory,"replacement-session.json"); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.StateDirectory,"replacement-session.json") |
| 84 | assignment | 값을 대상에 대입합니다: ChooseFile=(_,_)=>path |
| 84 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f){ChooseFile=(_,_)=>path} |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 84 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f){ChooseFile=(_,_)=>path}; |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f){ChooseFile=(_,_)=>path} |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&reopened.Snapshot.Points.Single(p=>p.Key=="P2").ReferenceFinalXUm==3&&reopened.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm==10) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P2") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P2") |
| 86 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Source.Values["P2"].XUm==13) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunReplacementWorkflowChecks"]
 N0["L53 foreach"]
 M -->|포함| N0
 N1["L55 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `TwoCells` · L10–11

[tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs:10–11](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs#L10-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void TwoCells(Program.FakeBackend) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.FakeBackend | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 11 | f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2}:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 11 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 11 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 11 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 11 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 11 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 11 | f.Source.Points.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 11 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2}:p).ToArray(),Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(20,5)},{"P2",new(10,-2)},{"P3",new(222,-333)}},AppliedOffsetKeys=f.Source.P |
| 11 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2}:p).ToArray() |
| 11 | assignment | 값을 대상에 대입합니다: CellNo=2 |
| 11 | assignment | 값을 대상에 대입합니다: Values=new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(20,5)},{"P2",new(10,-2)},{"P3",new(222,-333)}} |
| 11 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys=f.Source.Points.Select(p=>p.Key).ToHashSet() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2}:p).ToArray() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2}:p) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{"P1",new(20,5)},{"P2",new(10,-2)},{"P3",new(222,-333)}} |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(222,-333) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key).ToHashSet() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key) |
| 11 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P3"?p with{CellNo=2}:p |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/ReplacementWorkflowCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
