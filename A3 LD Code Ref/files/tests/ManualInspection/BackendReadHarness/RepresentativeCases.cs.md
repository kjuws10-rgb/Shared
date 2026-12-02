# tests/ManualInspection/BackendReadHarness/RepresentativeCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 8516f5169e7429c7413eff6dc50c2b8276bde154ecd4feb7fc43afe4e70a954c |
| 파일 분류 | code |
| 원본 크기/행 | 5,318 bytes / 60 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/RepresentativeCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/8e1cea4bfa0802d77ebb.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 5–60 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunRepresentativeChecks | MethodDeclaration | L7–59 | System.Threading.Tasks.Task Program.RunRepresentativeChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunRepresentativeChecks` · L7–59

[tests/ManualInspection/BackendReadHarness/RepresentativeCases.cs:7–59](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/RepresentativeCases.cs#L7-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunRepresentativeChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RepresentativeCases.cs:112:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | Check | candidate | OverloadResolutionFailure |
| 11 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | missing.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 12 | True | candidate | OverloadResolutionFailure |
| 12 | missing.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 12 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 12 | Engine(missing).ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 12 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | plan.Points.Single | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Single<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 14 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 15 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 15 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | stored.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 17 | True | candidate | OverloadResolutionFailure |
| 18 | Engine(stored).ResolveReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:693 |
| 18 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | True | candidate | OverloadResolutionFailure |
| 19 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 19 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | initialized.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 21 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 21 | Engine(initialized).ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 21 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Check | candidate | OverloadResolutionFailure |
| 25 | ExplicitFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | source.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 26 | True | candidate | OverloadResolutionFailure |
| 27 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 27 | engine.ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 28 | new ST_MANUAL_MEASUREMENT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 29 | engine.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | engine.ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 31 | Check | candidate | OverloadResolutionFailure |
| 33 | ExplicitFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | source.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 34 | True | candidate | OverloadResolutionFailure |
| 35 | Engine(source).ResolveReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:693 |
| 35 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | True | candidate | OverloadResolutionFailure |
| 36 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | f.Backend.ExecutePointAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Check | candidate | OverloadResolutionFailure |
| 42 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 42 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | plan.Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 43 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 44 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 44 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 46 | True | candidate | OverloadResolutionFailure |
| 47 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 47 | Engine(source).ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 47 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Check | candidate | OverloadResolutionFailure |
| 51 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 52 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | plan.Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 53 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 54 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 54 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 56 | Engine(source).ResolveReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:693 |
| 56 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | Math.Abs | resolved | double System.Math.Abs(double) |
| 57 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | await | 비동기 완료를 기다립니다: await Check("native_reference_base_evidence_distinguishes_missing_zero_stored_zero_and_init",async()=> { var f=new Fixture();var missing=await f.Backend.LoadAsync(null,default);var first=missing.Points.First(p=>!p.Masked); True(mi |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_reference_base_evidence_distinguishes_missing_zero_stored_zero_and_init",async()=> { var f=new Fixture();var missing=await f.Backend.LoadAsync(null,default);var first=missing.Points.First(p=>!p.Masked); Tru… |
| 11 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: missing.Points.First(p=>!p.Masked) |
| 11 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 11 | local-declaration | 지역 변수를 선언합니다: var missing=await f.Backend.LoadAsync(null,default); |
| 11 | local-declaration | 지역 변수를 선언합니다: var first=missing.Points.First(p=>!p.Masked); |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: missing=await f.Backend.LoadAsync(null,default) |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: first=missing.Points.First(p=>!p.Masked) |
| 12 | await | 비동기 완료를 기다립니다: await Reject(()=>Task.Run(()=>Engine(missing).ResolveReferenceFinal(first.Key))) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(missing.Points.All(p=>!p.HasAppliedOffsetEvidence)) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: missing.Points.All(p=>!p.HasAppliedOffsetEvidence) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Task.Run(()=>Engine(missing).ResolveReferenceFinal(first.Key))) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>Engine(missing).ResolveReferenceFinal(first.Key)) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(missing).ResolveReferenceFinal(first.Key) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(missing) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Single(p=>p.CellNo==first.CellNo&&p.ShotNo==first.ShotNo) |
| 13 | local-declaration | 지역 변수를 선언합니다: var plan=f.Review.CreateAllPlan(f.Recipe,11); |
| 13 | local-declaration | 지역 변수를 선언합니다: var target=plan.Points.Single(p=>p.CellNo==first.CellNo&&p.ShotNo==first.ShotNo); |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: plan=f.Review.CreateAllPlan(f.Recipe,11) |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: target=plan.Points.Single(p=>p.CellNo==first.CellNo&&p.ShotNo==first.ShotNo) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 14 | local-declaration | 지역 변수를 선언합니다: var name=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: name=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 15 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 15 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(first.CellNo,name,0,0){IsDesignCoordinate=true}]) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(first.CellNo,name,0,0){IsDesignCoordinate=true}]) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(first.CellNo,name,0,0){IsDesignCoordinate=true} |
| 16 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stored.Points.Single(p=>p.Key==first.Key) |
| 16 | local-declaration | 지역 변수를 선언합니다: var stored=await f.Backend.LoadAsync(null,default); |
| 16 | local-declaration | 지역 변수를 선언합니다: var known=stored.Points.Single(p=>p.Key==first.Key); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: stored=await f.Backend.LoadAsync(null,default) |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: known=stored.Points.Single(p=>p.Key==first.Key) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(known.HasAppliedOffsetEvidence&&!known.IsMeasurementOffsetInitialized&&known.Judge=="UNMEASURED") |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(stored).ResolveReferenceValue(known.Key) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(stored) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(value.Final==ST_MANUAL_OFFSET.Zero&&value.Judge=="OK"&&value.Kind=="APPLIED_OFFSET"&&value.ErrorXUm is null&&known.OriginalMeasurement is null&&known.Judge=="UNMEASURED") |
| 18 | local-declaration | 지역 변수를 선언합니다: var value=Engine(stored).ResolveReferenceValue(known.Key); |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: value=Engine(stored).ResolveReferenceValue(known.Key) |
| 19 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 19 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 19 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(first.CellNo,name,0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(first.CellNo,name,0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(first.CellNo,name,0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true} |
| 20 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(initialized.Points.All(p=>!p.HasAppliedOffsetEvidence)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Points.All(p=>!p.HasAppliedOffsetEvidence) |
| 20 | local-declaration | 지역 변수를 선언합니다: var initialized=await f.Backend.LoadAsync(null,default); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: initialized=await f.Backend.LoadAsync(null,default) |
| 21 | await | 비동기 완료를 기다립니다: await Reject(()=>Task.Run(()=>Engine(initialized).ResolveReferenceFinal(first.Key))) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Task.Run(()=>Engine(initialized).ResolveReferenceFinal(first.Key))) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>Engine(initialized).ResolveReferenceFinal(first.Key)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(initialized).ResolveReferenceFinal(first.Key) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(initialized) |
| 23 | await | 비동기 완료를 기다립니다: await Check("native_unadopted_sim_file_cannot_be_laundered_through_representative_copy",async()=> { var(f,path)=await ExplicitFile("MEASURED",simulation:true);var source=await f.Backend.LoadAsync(path,default); var imported=source |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_unadopted_sim_file_cannot_be_laundered_through_representative_copy",async()=> { var(f,path)=await ExplicitFile("MEASURED",simulation:true);var source=await f.Backend.LoadAsync(path,default); var imported=so… |
| 25 | assignment | 값을 대상에 대입합니다: var(f,path)=await ExplicitFile("MEASURED",simulation:true) |
| 25 | await | 비동기 완료를 기다립니다: await ExplicitFile("MEASURED",simulation:true) |
| 25 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(path,default) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExplicitFile("MEASURED",simulation:true) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path,default) |
| 25 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(path,default); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(path,default) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.First(p=>p.Source=="IMPORTED") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(imported.HasFiniteError&&imported.AdoptedFileMeasurement is null&&!imported.HasAppliedOffsetEvidence) |
| 26 | local-declaration | 지역 변수를 선언합니다: var imported=source.Points.First(p=>p.Source=="IMPORTED"); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: imported=source.Points.First(p=>p.Source=="IMPORTED") |
| 27 | await | 비동기 완료를 기다립니다: await Reject(()=>Task.Run(()=>engine.ResolveReferenceFinal(imported.Key))) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Task.Run(()=>engine.ResolveReferenceFinal(imported.Key))) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>engine.ResolveReferenceFinal(imported.Key)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ResolveReferenceFinal(imported.Key) |
| 27 | local-declaration | 지역 변수를 선언합니다: var engine=Engine(source); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: engine=Engine(source) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_MEASUREMENT("OK",0,0,"SYNTHETIC-CURRENT-RAW",source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature) |
| 28 | local-declaration | 지역 변수를 선언합니다: var fresh=new ST_MANUAL_MEASUREMENT("OK",0,0,"SYNTHETIC-CURRENT-RAW",source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new ST_MANUAL_MEASUREMENT("OK",0,0,"SYNTHETIC-CURRENT-RAW",source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.RecordMeasurement(imported.Key,fresh) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.ResolveReferenceFinal(imported.Key)==ST_MANUAL_OFFSET.Zero) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ResolveReferenceFinal(imported.Key) |
| 31 | await | 비동기 완료를 기다립니다: await Check("native_adopted_file_can_supply_value_without_prior_candidate_validation",async()=> { var(f,path)=await ExplicitFile("MEASURED",simulation:false);var source=await f.Backend.LoadAsync(path,default); var imported=source. |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_adopted_file_can_supply_value_without_prior_candidate_validation",async()=> { var(f,path)=await ExplicitFile("MEASURED",simulation:false);var source=await f.Backend.LoadAsync(path,default); var imported=sou… |
| 33 | assignment | 값을 대상에 대입합니다: var(f,path)=await ExplicitFile("MEASURED",simulation:false) |
| 33 | await | 비동기 완료를 기다립니다: await ExplicitFile("MEASURED",simulation:false) |
| 33 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(path,default) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExplicitFile("MEASURED",simulation:false) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path,default) |
| 33 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(path,default); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(path,default) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.First(p=>p.Source=="IMPORTED") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(imported.AdoptedFileMeasurement is not null) |
| 34 | local-declaration | 지역 변수를 선언합니다: var imported=source.Points.First(p=>p.Source=="IMPORTED"); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: imported=source.Points.First(p=>p.Source=="IMPORTED") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source).ResolveReferenceValue(imported.Key) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(value.Kind=="MEASURED"&&value.Final.IsFinite) |
| 35 | local-declaration | 지역 변수를 선언합니다: var value=Engine(source).ResolveReferenceValue(imported.Key); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: value=Engine(source).ResolveReferenceValue(imported.Key) |
| 36 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ExecutePointAsync(source,imported.Key,EN_MANUAL_OPERATION_KIND.MoveMeasure,_=>{},default)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ExecutePointAsync(source,imported.Key,EN_MANUAL_OPERATION_KIND.MoveMeasure,_=>{},default)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExecutePointAsync(source,imported.Key,EN_MANUAL_OPERATION_KIND.MoveMeasure,_=>{},default) |
| 38 | await | 비동기 완료를 기다립니다: await Check("native_unassigned_head_legacy_scanner_row_does_not_claim_authoritative_design_evidence",async()=> { // Keep the real planner's minimum enabled-Head prerequisite. This enabled Head is // deliberately outside the synthe |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_unassigned_head_legacy_scanner_row_does_not_claim_authoritative_design_evidence",async()=> { // Keep the real planner's minimum enabled-Head prerequisite. This enabled Head is // deliberately outside the sy… |
| 42 | assignment | 값을 대상에 대입합니다: ["H01_AK_POSITION_X"]="1000" |
| 42 | assignment | 값을 대상에 대입합니다: ["H01_SCAN_FIELD_WIDTH_X"]="1" |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["H01_AK_POSITION_X"]="1000",["H01_SCAN_FIELD_WIDTH_X"]="1"}) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["H01_AK_POSITION_X"]="1000",["H01_SCAN_FIELD_WIDTH_X"]="1"} |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 42 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["H01_AK_POSITION_X"]="1000",["H01_SCAN_FIELD_WIDTH_X"]="1"}); |
| 42 | local-declaration | 지역 변수를 선언합니다: var plan=f.Review.CreateAllPlan(f.Recipe,11); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["H01_AK_POSITION_X"]="1000",["H01_SCAN_FIELD_WIDTH_X"]="1"}) |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: plan=f.Review.CreateAllPlan(f.Recipe,11) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.First(p=>p.HeadNo==0) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 43 | local-declaration | 지역 변수를 선언합니다: var target=plan.Points.First(p=>p.HeadNo==0); |
| 43 | local-declaration | 지역 변수를 선언합니다: var name=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: target=plan.Points.First(p=>p.HeadNo==0) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: name=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 44 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=false |
| 44 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=false}]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=false}]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(target.CellNo,name,.004,.002){IsDesignCoordinate=false} |
| 45 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(p=>p.CellNo==target.CellNo&&p.ShotNo==target.ShotNo) |
| 45 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 45 | local-declaration | 지역 변수를 선언합니다: var point=source.Points.Single(p=>p.CellNo==target.CellNo&&p.ShotNo==target.ShotNo); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: point=source.Points.Single(p=>p.CellNo==target.CellNo&&p.ShotNo==target.ShotNo) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(point.HeadNo==0&&point.Masked&&!point.HasAppliedOffsetEvidence) |
| 47 | await | 비동기 완료를 기다립니다: await Reject(()=>Task.Run(()=>Engine(source).ResolveReferenceFinal(point.Key))) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Task.Run(()=>Engine(source).ResolveReferenceFinal(point.Key))) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>Engine(source).ResolveReferenceFinal(point.Key)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source).ResolveReferenceFinal(point.Key) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 49 | await | 비동기 완료를 기다립니다: await Check("native_assigned_head4_legacy_scanner_row_keeps_its_actual_axis_conversion",async()=> { var f=new Fixture(settingOverrides:new(){["H01_USE"]="OFF",["H04_USE"]="ON",["H01_AK_POSITION_X"]="-330",["H04_SCANNER_X_FLIP"]="O |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_assigned_head4_legacy_scanner_row_keeps_its_actual_axis_conversion",async()=> { var f=new Fixture(settingOverrides:new(){["H01_USE"]="OFF",["H04_USE"]="ON",["H01_AK_POSITION_X"]="-330",["H04_SCANNER_X_FLIP"… |
| 51 | assignment | 값을 대상에 대입합니다: ["H01_USE"]="OFF" |
| 51 | assignment | 값을 대상에 대입합니다: ["H04_USE"]="ON" |
| 51 | assignment | 값을 대상에 대입합니다: ["H01_AK_POSITION_X"]="-330" |
| 51 | assignment | 값을 대상에 대입합니다: ["H04_SCANNER_X_FLIP"]="ON" |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["H01_USE"]="OFF",["H04_USE"]="ON",["H01_AK_POSITION_X"]="-330",["H04_SCANNER_X_FLIP"]="ON"}) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["H01_USE"]="OFF",["H04_USE"]="ON",["H01_AK_POSITION_X"]="-330",["H04_SCANNER_X_FLIP"]="ON"} |
| 51 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["H01_USE"]="OFF",["H04_USE"]="ON",["H01_AK_POSITION_X"]="-330",["H04_SCANNER_X_FLIP"]="ON"}); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["H01_USE"]="OFF",["H04_USE"]="ON",["H01_AK_POSITION_X"]="-330",["H04_SCANNER_X_FLIP"]="ON"}) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.First(p=>p.HeadNo==4) |
| 52 | local-declaration | 지역 변수를 선언합니다: var plan=f.Review.CreateAllPlan(f.Recipe,11); |
| 52 | local-declaration | 지역 변수를 선언합니다: var target=plan.Points.First(p=>p.HeadNo==4); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: plan=f.Review.CreateAllPlan(f.Recipe,11) |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: target=plan.Points.First(p=>p.HeadNo==4) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 53 | local-declaration | 지역 변수를 선언합니다: var name=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: name=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 54 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=false |
| 54 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=false}]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=false}]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(target.CellNo,name,.004,.002){IsDesignCoordinate=false} |
| 55 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(p=>p.CellNo==target.CellNo&&p.ShotNo==target.ShotNo) |
| 55 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 55 | local-declaration | 지역 변수를 선언합니다: var point=source.Points.Single(p=>p.CellNo==target.CellNo&&p.ShotNo==target.ShotNo); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: point=source.Points.Single(p=>p.CellNo==target.CellNo&&p.ShotNo==target.ShotNo) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source).ResolveReferenceValue(point.Key) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 56 | local-declaration | 지역 변수를 선언합니다: var value=Engine(source).ResolveReferenceValue(point.Key); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: value=Engine(source).ResolveReferenceValue(point.Key) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(point.HeadNo==4&&point.HasAppliedOffsetEvidence&&Math.Abs(value.Final.XUm+4)<1e-9&&Math.Abs(value.Final.YUm+2)<1e-9) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value.Final.XUm+4) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value.Final.YUm+2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/RepresentativeCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
