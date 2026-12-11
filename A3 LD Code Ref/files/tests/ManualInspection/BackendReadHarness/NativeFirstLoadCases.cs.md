# tests/ManualInspection/BackendReadHarness/NativeFirstLoadCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | c36e558ab85ed55ce600c90230c907cc3303f912b1b2e1e8a6eb7f925e6784bb |
| 파일 분류 | code |
| 원본 크기/행 | 2,905 bytes / 37 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/NativeFirstLoadCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/d83f5552c5a5c53781fc.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 4–37 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunNativeFirstLoadChecks | MethodDeclaration | L6–36 | System.Threading.Tasks.Task Program.RunNativeFirstLoadChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunNativeFirstLoadChecks` · L6–36

[tests/ManualInspection/BackendReadHarness/NativeFirstLoadCases.cs:6–36](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/NativeFirstLoadCases.cs#L6-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunNativeFirstLoadChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/NativeFirstLoadCases.cs:81:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 8 | Check | candidate | OverloadResolutionFailure |
| 10 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | engine.Points.Where(p=>!p.Masked).Take(2).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 11 | engine.Points.Where(p=>!p.Masked).Take | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Take<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(int) |
| 11 | engine.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 11 | True | candidate | OverloadResolutionFailure |
| 12 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 13 | True | candidate | OverloadResolutionFailure |
| 13 | engine.CanCopyReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:870 |
| 14 | engine.PreviewReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:884 |
| 15 | engine.ConfirmReferenceStateCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceStateCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:903 |
| 16 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 17 | True | candidate | OverloadResolutionFailure |
| 18 | True | candidate | OverloadResolutionFailure |
| 18 | engine.PreviewBulkCorrection().Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 18 | engine.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 20 | engine.UndoReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UndoReferenceCopy() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:855 |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 22 | Check | candidate | OverloadResolutionFailure |
| 24 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 24 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 25 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | engine.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 27 | engine.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 27 | engine.CanCopyReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:870 |
| 28 | True | candidate | OverloadResolutionFailure |
| 28 | Math.Abs | resolved | double System.Math.Abs(double) |
| 28 | Math.Abs | resolved | double System.Math.Abs(double) |
| 29 | engine.ConfirmReferenceStateCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceStateCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:903 |
| 29 | engine.PreviewReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:884 |
| 30 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 31 | True | candidate | OverloadResolutionFailure |
| 32 | True | candidate | OverloadResolutionFailure |
| 32 | engine.PreviewBulkCorrection().Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 32 | engine.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 33 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 33 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 34 | engine.UndoReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UndoReferenceCopy() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:855 |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | await | 비동기 완료를 기다립니다: await Check("native_first_load_without_review_file_can_copy_empty_state_without_saving_fake_zero",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var engine=Engine(source); var points=engine.Poin |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_first_load_without_review_file_can_copy_empty_state_without_saving_fake_zero",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var engine=Engine(source); var points=engine.… |
| 10 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 10 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 10 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 10 | local-declaration | 지역 변수를 선언합니다: var engine=Engine(source); |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: engine=Engine(source) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Points.Where(p=>!p.Masked).Take(2).ToArray() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Points.Where(p=>!p.Masked).Take(2) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Points.Where(p=>!p.Masked) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(points.Length==2) |
| 11 | local-declaration | 지역 변수를 선언합니다: var points=engine.Points.Where(p=>!p.Masked).Take(2).ToArray(); |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: points=engine.Points.Where(p=>!p.Masked).Take(2).ToArray() |
| 12 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 12 | local-declaration | 지역 변수를 선언합니다: var reference=points[0]; |
| 12 | local-declaration | 지역 변수를 선언합니다: var target=points[1]; |
| 12 | local-declaration | 지역 변수를 선언합니다: var before=(await f.Offsets.LoadLatest("QA")).FilePath; |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: reference=points[0] |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: target=points[1] |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: before=(await f.Offsets.LoadLatest("QA")).FilePath |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.CanCopyReferenceState(reference.Key)) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.CanCopyReferenceState(reference.Key) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewReferenceStateCopy(reference.Key,[target.Key]) |
| 14 | local-declaration | 지역 변수를 선언합니다: var preview=engine.PreviewReferenceStateCopy(reference.Key,[target.Key]); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: preview=engine.PreviewReferenceStateCopy(reference.Key,[target.Key]) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ConfirmReferenceStateCopy(preview,[target.Key],"native initial empty state") |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(target.Key) |
| 16 | local-declaration | 지역 변수를 선언합니다: var copied=engine.GetPoint(target.Key); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: copied=engine.GetPoint(target.Key) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(copied.IsMeasurementStateCleared&&copied.StateCopySource is not null&&copied.ErrorXUm is null&&copied.ErrorYUm is null&&copied.Judge=="UNMEASURED") |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!engine.PreviewBulkCorrection().Keys.Contains(target.Key)&&engine.CanUndoReferenceCopy) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewBulkCorrection().Keys.Contains(target.Key) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewBulkCorrection() |
| 19 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).FilePath==before) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.UndoReferenceCopy() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!engine.GetPoint(target.Key).IsMeasurementStateCleared) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(target.Key) |
| 22 | await | 비동기 완료를 기다립니다: await Check("native_empty_reference_copies_working_state_while_nonzero_saved_model_offset_remains_exact",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.025,-.014){IsDesignCoordinate=true}]); va |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_empty_reference_copies_working_state_while_nonzero_saved_model_offset_remains_exact",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.025,-.014){IsDesignCoordinate=true}])… |
| 24 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 24 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.025,-.014){IsDesignCoordinate=true}]) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.025,-.014){IsDesignCoordinate=true}]) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.025,-.014){IsDesignCoordinate=true} |
| 24 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 24 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.025,-.014){IsDesignCoordinate=true}]); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.025,-.014){IsDesignCoordinate=true}]) |
| 25 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 25 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(saved.FilePath); |
| 25 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 25 | local-declaration | 지역 변수를 선언합니다: var engine=Engine(source); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(saved.FilePath) |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: engine=Engine(source) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Points.First(p=>!p.Masked&&p.HasAppliedOffsetEvidence) |
| 26 | local-declaration | 지역 변수를 선언합니다: var target=engine.Points.First(p=>!p.Masked&&p.HasAppliedOffsetEvidence); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: target=engine.Points.First(p=>!p.Masked&&p.HasAppliedOffsetEvidence) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Points.First(p=>!p.Masked&&p.OffsetKey!=target.OffsetKey&&engine.CanCopyReferenceState(p.Key)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.CanCopyReferenceState(p.Key) |
| 27 | local-declaration | 지역 변수를 선언합니다: var reference=engine.Points.First(p=>!p.Masked&&p.OffsetKey!=target.OffsetKey&&engine.CanCopyReferenceState(p.Key)); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: reference=engine.Points.First(p=>!p.Masked&&p.OffsetKey!=target.OffsetKey&&engine.CanCopyReferenceState(p.Key)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Math.Abs(active.XUm-25)<1e-8&&Math.Abs(active.YUm+14)<1e-8) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(active.XUm-25) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(active.YUm+14) |
| 28 | local-declaration | 지역 변수를 선언합니다: var active=engine.ActiveOffsets[target.Key]; |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: active=engine.ActiveOffsets[target.Key] |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ConfirmReferenceStateCopy(engine.PreviewReferenceStateCopy(reference.Key,[target.Key]),[target.Key],"preserve native active B") |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewReferenceStateCopy(reference.Key,[target.Key]) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(target.Key) |
| 30 | local-declaration | 지역 변수를 선언합니다: var point=engine.GetPoint(target.Key); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: point=engine.GetPoint(target.Key) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(point.IsMeasurementStateCleared&&!point.IsMeasurementOffsetInitialized&&point.HasAppliedOffsetEvidence) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.ActiveOffsets[target.Key]==active&&!engine.PreviewBulkCorrection().Keys.Contains(target.Key)) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewBulkCorrection().Keys.Contains(target.Key) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewBulkCorrection() |
| 33 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual(bytes)&&(await f.Offsets.LoadLatest("QA")).FilePath==saved.FilePath) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual(bytes) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.UndoReferenceCopy() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!engine.GetPoint(target.Key).IsMeasurementStateCleared&&engine.ActiveOffsets[target.Key]==active) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(target.Key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/NativeFirstLoadCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
