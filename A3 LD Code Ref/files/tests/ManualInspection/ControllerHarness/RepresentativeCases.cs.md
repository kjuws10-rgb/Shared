# tests/ManualInspection/ControllerHarness/RepresentativeCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 636f1a8c7a76c65ec1a6edc23aaaf740834f9ae02a52dd4fa4ec903e204b4d81 |
| 파일 분류 | code |
| 원본 크기/행 | 6,496 bytes / 76 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/ControllerHarness/RepresentativeCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/f8d3d00f9c4f43ebdef8.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–76 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunRepresentativeChecks | MethodDeclaration | L8–75 | System.Threading.Tasks.Task Program.RunRepresentativeChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunRepresentativeChecks` · L8–75

[tests/ManualInspection/ControllerHarness/RepresentativeCases.cs:8–75](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/ControllerHarness/RepresentativeCases.cs#L8-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunRepresentativeChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/RepresentativeCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | Check | candidate | OverloadResolutionFailure |
| 12 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | f.Source.Points.Select(p=>p.Key=="P1"?p with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=p.OriginalMeasurement! with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null } }:p).ToArray | unresolved | None |
| 12 | f.Source.Points.Select | unresolved | None |
| 17 | Do | candidate | OverloadResolutionFailure |
| 19 | True | candidate | OverloadResolutionFailure |
| 22 | Check | candidate | OverloadResolutionFailure |
| 24 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | f.Source.Points.Select(p=>p.Key switch { "P1"=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null }, "P2"=>p with { Source="IMPORTED",AdoptedFileMeasurement=null },_=>p with { Masked=true } }).ToArray | unresolved | None |
| 24 | f.Source.Points.Select | unresolved | None |
| 27 | Do | candidate | OverloadResolutionFailure |
| 28 | True | candidate | OverloadResolutionFailure |
| 28 | c.Snapshot.Points.All | unresolved | None |
| 30 | True | candidate | OverloadResolutionFailure |
| 31 | Throws | candidate | OverloadResolutionFailure |
| 31 | Do | candidate | OverloadResolutionFailure |
| 32 | True | candidate | OverloadResolutionFailure |
| 34 | Check | candidate | OverloadResolutionFailure |
| 36 | CorrectionFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | True | candidate | OverloadResolutionFailure |
| 38 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | True | candidate | OverloadResolutionFailure |
| 40 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | True | candidate | OverloadResolutionFailure |
| 42 | Check | candidate | OverloadResolutionFailure |
| 44 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | True | candidate | OverloadResolutionFailure |
| 47 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | True | candidate | OverloadResolutionFailure |
| 49 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 52 | Check | candidate | OverloadResolutionFailure |
| 54 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | True | candidate | OverloadResolutionFailure |
| 58 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | True | candidate | OverloadResolutionFailure |
| 60 | Check | candidate | OverloadResolutionFailure |
| 62 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | f.Source.Points.Select(p=>p.Key=="P1"?p with { Masked=true }:p).ToArray | unresolved | None |
| 62 | f.Source.Points.Select | unresolved | None |
| 63 | Do | candidate | OverloadResolutionFailure |
| 64 | Do | candidate | OverloadResolutionFailure |
| 65 | True | candidate | OverloadResolutionFailure |
| 65 | Do | candidate | OverloadResolutionFailure |
| 66 | Throws | candidate | OverloadResolutionFailure |
| 66 | Do | candidate | OverloadResolutionFailure |
| 67 | Throws | candidate | OverloadResolutionFailure |
| 67 | Do | candidate | OverloadResolutionFailure |
| 67 | True | candidate | OverloadResolutionFailure |
| 69 | Check | candidate | OverloadResolutionFailure |
| 71 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | f.Source.Points.Select(p=>p.Key=="P1"?p with { HeadNo=0,Masked=true }:p).ToArray | unresolved | None |
| 71 | f.Source.Points.Select | unresolved | None |
| 72 | Do | candidate | OverloadResolutionFailure |
| 72 | True | candidate | OverloadResolutionFailure |
| 73 | Throws | candidate | OverloadResolutionFailure |
| 73 | Do | candidate | OverloadResolutionFailure |
| 73 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | await | 비동기 완료를 기다립니다: await Check("reference_error_without_numeric_error_projects_no_value_without_exception_control_flow",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { Judge="ERROR",Error |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_error_without_numeric_error_projects_no_value_without_exception_control_flow",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { Judge="ERROR",E… |
| 12 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 12 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=p.OriginalMeasurement! with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null } }:p).ToArray()  |
| 12 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=p.OriginalMeasurement! with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null } }:p).ToArray() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=p.OriginalMeasurement! with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null } }:p).ToArray() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=p.OriginalMeasurement! with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null } }:p) |
| 12 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P1"?p with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=p.OriginalMeasurement! with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null } }:p |
| 13 | assignment | 값을 대상에 대입합니다: Judge="ERROR" |
| 13 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 13 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 13 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=p.OriginalMeasurement! with { Judge="ERROR",ErrorXUm=null,ErrorYUm=null } |
| 13 | assignment | 값을 대상에 대입합니다: Judge="ERROR" |
| 13 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 13 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 14 | local-declaration | 지역 변수를 선언합니다: var exceptions=0; |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: exceptions=0 |
| 14 | local-declaration | 지역 변수를 선언합니다: EventHandler<System.Runtime.ExceptionServices.FirstChanceExceptionEventArgs> observer=(_,e)=> { if(e.Exception is InvalidOperationException)exceptions++; }; |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: observer=(_,e)=> { if(e.Exception is InvalidOperationException)exceptions++; } |
| 15 | if | 조건에 따라 분기합니다: if (e.Exception is InvalidOperationException) |
| 16 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: AppDomain.CurrentDomain.FirstChanceException+=observer |
| 17 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 17 | try | 예외 처리 범위입니다: try |
| 18 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: AppDomain.CurrentDomain.FirstChanceException-=observer |
| 18 | finally | 종료 정리 구간입니다: finally |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(exceptions==0&&c.Snapshot.Points[0].CanBeReference&&!c.Snapshot.Points[0].CanCopyAsReference &&c.Snapshot.Points[0].ReferenceFinalXUm is null) |
| 22 | await | 비동기 완료를 기다립니다: await Check("reference_projection_marks_missing_imported_and_masked_points_without_faking_copy_values",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key switch { "P1"=>p with { Judge="U |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_projection_marks_missing_imported_and_masked_points_without_faking_copy_values",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key switch { "P1"=>p with { Judg… |
| 24 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 24 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key switch { "P1"=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null }, "P2"=>p with { Source="IMPORTED",AdoptedFileMeasureme |
| 24 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key switch { "P1"=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null }, "P2"=>p with { Source="IMPORTED",AdoptedFileMeasurement=null },_=>p with { Mas |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key switch { "P1"=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null }, "P2"=>p with { Source="IMPORTED",AdoptedFileMeasurement=null },_=>p with { … |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key switch { "P1"=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null }, "P2"=>p with { Source="IMPORTED",AdoptedFileMeasurement=null },_=>p with { … |
| 24 | switch-expression | 값별 결과식을 선택합니다: p.Key switch { "P1"=>p with { Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null }, "P2"=>p with { Source="IMPORTED",AdoptedFileMeasurement=null },_=>p with { Masked=true } } |
| 25 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 25 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 25 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 25 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 25 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 26 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 26 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 26 | assignment | 값을 대상에 대입합니다: Masked=true |
| 27 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.CanBeReference) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.All(p=>p.CanBeReference)&&!c.Snapshot.Points[0].CanCopyAsReference &&!c.Snapshot.Points[1].CanCopyAsReference&&c.Snapshot.Points[2].CanCopyAsReference) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[0].ReferenceFinalXUm is null&&c.Snapshot.Points[1].ReferenceFinalXUm is null) |
| 31 | assignment | 값을 대상에 대입합니다: ReferenceKey="P2" |
| 31 | assignment | 값을 대상에 대입합니다: Reason="unadopted" |
| 31 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P3"],r=>r with { ReferenceKey="P2",Reason="unadopted" })) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P3"],r=>r with { ReferenceKey="P2",Reason="unadopted" })) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P3"],r=>r with { ReferenceKey="P2",Reason="unadopted" }) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Executed.Count==0) |
| 34 | await | 비동기 완료를 기다립니다: await Check("reference_projection_stored_base_is_known_correction_without_fabricating_camera_raw",async()=> { var(f,c)=CorrectionFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); var source=c.Snapshot.Points[ |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_projection_stored_base_is_known_correction_without_fabricating_camera_raw",async()=> { var(f,c)=CorrectionFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); var source=c.Snapshot.Poi… |
| 36 | assignment | 값을 대상에 대입합니다: var(f,c)=CorrectionFixture() |
| 36 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CorrectionFixture() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(source.CanBeReference&&!source.CanCopyAsReference&&source.CanCopyReferenceState&&source.ReferenceFinalXUm is null) |
| 37 | local-declaration | 지역 변수를 선언합니다: var source=c.Snapshot.Points[0]; |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: source=c.Snapshot.Points[0] |
| 38 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 38 | assignment | 값을 대상에 대입합니다: Reason="stored base" |
| 38 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="stored base" }) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="stored base" }) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(target.WorkingJudge=="UNMEASURED"&&target.WorkingXUm is null&&target.OriginalXUm is null&&target.IsMeasurementStateCleared) |
| 39 | local-declaration | 지역 변수를 선언합니다: var target=c.Snapshot.Points[1]; |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: target=c.Snapshot.Points[1] |
| 40 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"])) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(target.BaseXUm,0) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"])) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 42 | await | 비동기 완료를 기다립니다: await Check("reference_proxy_can_supply_another_copy_after_root_changes_and_only_selected_final_is_saved",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey= |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_proxy_can_supply_another_copy_after_root_changes_and_only_selected_final_is_saved",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { Reference… |
| 44 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 44 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 44 | assignment | 값을 대상에 대입합니다: Reason="first" |
| 44 | await | 비동기 완료를 기다립니다: await Loaded() |
| 44 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="first" }) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="first" }) |
| 45 | assignment | 값을 대상에 대입합니다: f.NewX=9 |
| 45 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 45 | local-declaration | 지역 변수를 선언합니다: var token=c.Snapshot.Points[1].ReferenceFinalXUm; |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: token=c.Snapshot.Points[1].ReferenceFinalXUm |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[1].CanCopyAsReference&&c.Snapshot.Points[1].ReferenceFinalXUm==token) |
| 47 | assignment | 값을 대상에 대입합니다: ReferenceKey="P2" |
| 47 | assignment | 값을 대상에 대입합니다: Reason="frozen proxy" |
| 47 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P3"],r=>r with { ReferenceKey="P2",Reason="frozen proxy" }) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P3"],r=>r with { ReferenceKey="P2",Reason="frozen proxy" }) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(target.ReferenceFinalXUm!.Value,3) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(target.ReferenceKey=="P1"&&target.OriginalXUm==1&&f.Saves==0) |
| 48 | local-declaration | 지역 변수를 선언합니다: var target=c.Snapshot.Points[2]; |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: target=c.Snapshot.Points[2] |
| 49 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P3"]) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P3"]) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[2].BaseXUm,3) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[1].BaseXUm,3) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Executed.SequenceEqual(["P1"])) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 52 | await | 비동기 완료를 기다립니다: await Check("reference_ng_proxy_reverse_copy_keeps_ng_and_remains_unsavable",async()=> { var(f,c)=await Loaded(ngReference:true);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason=" |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_ng_proxy_reverse_copy_keeps_ng_and_remains_unsavable",async()=> { var(f,c)=await Loaded(ngReference:true);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reas… |
| 54 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded(ngReference:true) |
| 54 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 54 | assignment | 값을 대상에 대입합니다: Reason="A B NG" |
| 54 | await | 비동기 완료를 기다립니다: await Loaded(ngReference:true) |
| 54 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="A B NG" }) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded(ngReference:true) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="A B NG" }) |
| 55 | assignment | 값을 대상에 대입합니다: ReferenceKey="P2" |
| 55 | assignment | 값을 대상에 대입합니다: Reason="B C NG" |
| 55 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P3"],r=>r with { ReferenceKey="P2",Reason="B C NG" }) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P3"],r=>r with { ReferenceKey="P2",Reason="B C NG" }) |
| 56 | assignment | 값을 대상에 대입합니다: ReferenceKey="P3" |
| 56 | assignment | 값을 대상에 대입합니다: Reason="C B frozen NG" |
| 56 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P3",Reason="C B frozen NG" }) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P3",Reason="C B frozen NG" }) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[1].WorkingJudge=="NG"&&c.Snapshot.Points[1].CanBeReference&&c.Snapshot.Points[1].CanCopyAsReference) |
| 58 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"])) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"])) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 60 | await | 비동기 완료를 기다립니다: await Check("reference_masked_source_never_enters_masked_motion_or_masked_correction_target",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { Masked=true }:p).ToArray()  |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_masked_source_never_enters_masked_motion_or_masked_correction_target",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { Masked=true }:p).ToArra… |
| 62 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 62 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { Masked=true }:p).ToArray() } |
| 62 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { Masked=true }:p).ToArray() |
| 62 | assignment | 값을 대상에 대입합니다: Masked=true |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with { Masked=true }:p).ToArray() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with { Masked=true }:p) |
| 62 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P1"?p with { Masked=true }:p |
| 63 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 64 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 64 | assignment | 값을 대상에 대입합니다: Reason="value only, not motion" |
| 64 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="value only, not motion" }) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="value only, not motion" }) |
| 65 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P2"]) |
| 66 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"])) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"])) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 67 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Executed.Count==0) |
| 69 | await | 비동기 완료를 기다립니다: await Check("reference_unassigned_head_cannot_turn_unproven_camera_values_into_manual_offset",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { HeadNo=0,Masked=true }:p). |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_unassigned_head_cannot_turn_unproven_camera_values_into_manual_offset",async()=> { var(f,c)=Fixture();f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { HeadNo=0,Masked=true }… |
| 71 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 71 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with { Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { HeadNo=0,Masked=true }:p).ToArray() } |
| 71 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P1"?p with { HeadNo=0,Masked=true }:p).ToArray() |
| 71 | assignment | 값을 대상에 대입합니다: HeadNo=0 |
| 71 | assignment | 값을 대상에 대입합니다: Masked=true |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with { HeadNo=0,Masked=true }:p).ToArray() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P1"?p with { HeadNo=0,Masked=true }:p) |
| 71 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P1"?p with { HeadNo=0,Masked=true }:p |
| 72 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[0].CanBeReference&&!c.Snapshot.Points[0].CanCopyAsReference) |
| 73 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 73 | assignment | 값을 대상에 대입합니다: Reason="unknown channel" |
| 73 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="unknown channel" })) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="unknown channel" })) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,["P2"],r=>r with { ReferenceKey="P1",Reason="unknown channel" }) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunRepresentativeChecks"]
 N0["L15 if"]
 M -->|포함| N0
 N1["L17 try"]
 M -->|포함| N1
 N2["L18 finally"]
 N1 -->|포함| N2
 N3["L24 switch-expression"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/RepresentativeCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
