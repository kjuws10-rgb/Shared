# tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 389ae77eec1f4de8b1752dc36c4b1b0292106bd018ebb8629443264440d5b279 |
| 파일 분류 | code |
| 원본 크기/행 | 6,299 bytes / 63 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/e5459158951f24679fff.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–63 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunBulkFinalVerificationChecks | MethodDeclaration | L8–62 | System.Threading.Tasks.Task Program.RunBulkFinalVerificationChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunBulkFinalVerificationChecks` · L8–62

[tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:8–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs#L8-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunBulkFinalVerificationChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | Check | candidate | OverloadResolutionFailure |
| 12 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | new FinalBackend | candidate | OverloadResolutionFailure |
| 12 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 12 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 12 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | True | candidate | OverloadResolutionFailure |
| 13 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 14 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | True | candidate | OverloadResolutionFailure |
| 16 | Check | candidate | OverloadResolutionFailure |
| 18 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | new FinalBackend | candidate | OverloadResolutionFailure |
| 18 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 18 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 18 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 19 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 20 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | True | candidate | OverloadResolutionFailure |
| 21 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 21 | True | candidate | OverloadResolutionFailure |
| 23 | Check | candidate | OverloadResolutionFailure |
| 25 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | new FinalBackend | candidate | OverloadResolutionFailure |
| 25 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 25 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 25 | Saved | candidate | OverloadResolutionFailure |
| 26 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | True | candidate | OverloadResolutionFailure |
| 27 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 27 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 29 | Check | candidate | OverloadResolutionFailure |
| 31 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | new FinalBackend | candidate | OverloadResolutionFailure |
| 31 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 31 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 31 | Saved | candidate | OverloadResolutionFailure |
| 32 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | True | candidate | OverloadResolutionFailure |
| 32 | c.Snapshot.StatusText.Contains | resolved | bool string.Contains(string) |
| 33 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 35 | Check | candidate | OverloadResolutionFailure |
| 37 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | new FinalBackend | candidate | OverloadResolutionFailure |
| 37 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 37 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 38 | Saved | candidate | OverloadResolutionFailure |
| 38 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | True | candidate | OverloadResolutionFailure |
| 39 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 41 | Check | candidate | OverloadResolutionFailure |
| 43 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | new FinalBackend | candidate | OverloadResolutionFailure |
| 43 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 43 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 43 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | True | candidate | OverloadResolutionFailure |
| 45 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | True | candidate | OverloadResolutionFailure |
| 47 | Check | candidate | OverloadResolutionFailure |
| 49 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | True | candidate | OverloadResolutionFailure |
| 50 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | True | candidate | OverloadResolutionFailure |
| 51 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | True | candidate | OverloadResolutionFailure |
| 54 | Check | candidate | OverloadResolutionFailure |
| 56 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | new FinalBackend | candidate | OverloadResolutionFailure |
| 56 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 56 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 57 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | f.Source.Values.ToDictionary | unresolved | None |
| 58 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 59 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | await | 비동기 완료를 기다립니다: await Check("bulk_final_verification_confirms_new_revision_values_and_status_after_actual_apply",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.EnsureLoad |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_final_verification_confirms_new_revision_values_and_status_after_actual_apply",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.Ensure… |
| 12 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 12 | assignment | 값을 대상에 대입합니다: UseCurrent=true |
| 12 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 12 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f){UseCurrent=true} |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 12 | local-declaration | 지역 변수를 선언합니다: var b=new FinalBackend(f){UseCurrent=true}; |
| 12 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: b=new FinalBackend(f){UseCurrent=true} |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.LastSaveVerificationCode=="VERIFIED"&&c.Snapshot.LastSavedRevisionId=="REV-1"&&c.Snapshot.FinalOffsetRevisionId=="REV-1"&&c.Snapshot.StatusText.Contains("확인 완료")) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("확인 완료") |
| 14 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.LastSavedRevisionId=="REV-1") |
| 16 | await | 비동기 완료를 기다립니다: await Check("bulk_final_readback_error_does_not_abort_committed_values_or_reconsume_raw_and_can_recover",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.En |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_final_readback_error_does_not_abort_committed_values_or_reconsume_raw_and_can_recover",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await … |
| 18 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 18 | assignment | 값을 대상에 대입합니다: UseCurrent=true |
| 18 | assignment | 값을 대상에 대입합니다: b.FailRead=true |
| 18 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 18 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f){UseCurrent=true} |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 18 | local-declaration | 지역 변수를 선언합니다: var b=new FinalBackend(f){UseCurrent=true}; |
| 18 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: b=new FinalBackend(f){UseCurrent=true} |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.LastSaveVerificationCode=="READ_FAILED"&&c.Snapshot.StatusText.Contains("재확인 실패")&&!c.Snapshot.HasFinalOffsetSnapshot&&c.Snapshot.UndoOffsetCount==1&&c.Snapshot.Points.Single(p=>p.Key=="P1").B… |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("재확인 실패") |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 20 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 21 | assignment | 값을 대상에 대입합니다: b.FailRead=false |
| 21 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.LastSaveVerificationCode=="VERIFIED"&&c.Snapshot.FinalOffsetPoints["P1"].XUm==3&&f.Saves==1) |
| 23 | await | 비동기 완료를 기다립니다: await Check("bulk_final_followup_revision_is_reported_as_superseded_without_rolling_back_our_commit",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.Ensure |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_final_followup_revision_is_reported_as_superseded_without_rolling_back_our_commit",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.En… |
| 25 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 25 | assignment | 값을 대상에 대입합니다: UseCurrent=true |
| 25 | assignment | 값을 대상에 대입합니다: b.UseCurrent=false |
| 25 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"OTHER-LATEST",44) |
| 25 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f){UseCurrent=true} |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"OTHER-LATEST",44) |
| 25 | local-declaration | 지역 변수를 선언합니다: var b=new FinalBackend(f){UseCurrent=true}; |
| 25 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: b=new FinalBackend(f){UseCurrent=true} |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 26 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.LastSaveVerificationCode=="SUPERSEDED"&&c.Snapshot.LastSavedRevisionId=="REV-1" &&c.Snapshot.FinalOffsetRevisionId=="OTHER-LATEST"&&c.Snapshot.FinalOffsetPoints["P1"].XUm==44&&c.Snapshot.Point… |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("최신값 변경") |
| 29 | await | 비동기 완료를 기다립니다: await Check("bulk_final_same_revision_wrong_values_is_not_claimed_verified",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.EnsureLoaded();b.UseCurrent=fal |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_final_same_revision_wrong_values_is_not_claimed_verified",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.EnsureLoaded();b.UseCurrent… |
| 31 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 31 | assignment | 값을 대상에 대입합니다: UseCurrent=true |
| 31 | assignment | 값을 대상에 대입합니다: b.UseCurrent=false |
| 31 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"REV-1",44) |
| 31 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f){UseCurrent=true} |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"REV-1",44) |
| 31 | local-declaration | 지역 변수를 선언합니다: var b=new FinalBackend(f){UseCurrent=true}; |
| 31 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: b=new FinalBackend(f){UseCurrent=true} |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 32 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.LastSaveVerificationCode=="MISMATCH"&&c.Snapshot.StatusText.Contains("내용 불일치")&&c.Snapshot.UndoOffsetCount==1) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("내용 불일치") |
| 33 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 35 | await | 비동기 완료를 기다립니다: await Check("offset_init_final_verification_checks_initialized_state_not_only_numeric_zero",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.EnsureLoaded(); |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_final_verification_checks_initialized_state_not_only_numeric_zero",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.EnsureLoade… |
| 37 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 37 | assignment | 값을 대상에 대입합니다: UseCurrent=true |
| 37 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f){UseCurrent=true} |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 37 | local-declaration | 지역 변수를 선언합니다: var b=new FinalBackend(f){UseCurrent=true}; |
| 37 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: b=new FinalBackend(f){UseCurrent=true} |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 38 | assignment | 값을 대상에 대입합니다: b.UseCurrent=false |
| 38 | assignment | 값을 대상에 대입합니다: b.Saved=Saved(f.Source,"REV-1",0) |
| 38 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 38 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source,"REV-1",0) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.All(p=>p.IsMeasurementOffsetInitialized)&&c.Snapshot.LastSaveVerificationCode=="MISMATCH"&&c.Snapshot.LastSavedRevisionId=="REV-1") |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.IsMeasurementOffsetInitialized) |
| 41 | await | 비동기 완료를 기다립니다: await Check("offset_undo_redo_refresh_their_own_verified_revision_without_extra_measurement",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.EnsureLoaded() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_undo_redo_refresh_their_own_verified_revision_without_extra_measurement",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.EnsureLoad… |
| 43 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 43 | assignment | 값을 대상에 대입합니다: UseCurrent=true |
| 43 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 43 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f){UseCurrent=true} |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 43 | local-declaration | 지역 변수를 선언합니다: var b=new FinalBackend(f){UseCurrent=true}; |
| 43 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: b=new FinalBackend(f){UseCurrent=true} |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 44 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.LastSaveVerificationCode=="VERIFIED"&&c.Snapshot.LastSavedRevisionId=="REV-2") |
| 45 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.LastSaveVerificationCode=="VERIFIED"&&c.Snapshot.LastSavedRevisionId=="REV-3"&&f.Saves==3&&f.Executed.Count==0) |
| 47 | await | 비동기 완료를 기다립니다: await Check("generic_saved_read_unsupported_and_force_only_never_pretend_a_new_verified_csv",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply);True(c.Snapshot.LastSaveVerificationCode=="UNSUP |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("generic_saved_read_unsupported_and_force_only_never_pretend_a_new_verified_csv",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply);True(c.Snapshot.LastSaveVerificationCode=="U… |
| 49 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 49 | await | 비동기 완료를 기다립니다: await Loaded() |
| 49 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.LastSaveVerificationCode=="UNSUPPORTED"&&f.Saves==1) |
| 49 | local-declaration | 지역 변수를 선언합니다: var revision=c.Snapshot.LastSavedRevisionId; |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: revision=c.Snapshot.LastSavedRevisionId |
| 50 | assignment | 값을 대상에 대입합니다: Reason="same consumed observation cannot create another application" |
| 50 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="same consumed observation cannot create another application"})) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="same consumed observation cannot create another application"})) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{Reason="same consumed observation cannot create another application"}) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.LastSavedRevisionId==revision&&c.Snapshot.LastSaveVerificationCode=="UNSUPPORTED"&&f.Saves==1) |
| 51 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 51 | assignment | 값을 대상에 대입합니다: ForcedXUm=1 |
| 51 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 51 | assignment | 값을 대상에 대입합니다: Reason="new unsaved operator value" |
| 51 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=1,ForcedYUm=0,Reason="new unsaved operator value"}) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=1,ForcedYUm=0,Reason="new unsaved operator value"}) |
| 52 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"])) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P1"]) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.LastSavedRevisionId==revision&&f.Saves==1) |
| 54 | await | 비동기 완료를 기다립니다: await Check("stale_current_reconnect_refreshes_latest_final_even_when_the_old_request_is_rejected",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.EnsureLo |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("stale_current_reconnect_refreshes_latest_final_even_when_the_old_request_is_rejected",async()=> { var(f,_)=Fixture();var b=new FinalBackend(f){UseCurrent=true};var c=new CManualInspectionController(b);await c.Ensu… |
| 56 | assignment | 값을 대상에 대입합니다: var(f,_)=Fixture() |
| 56 | assignment | 값을 대상에 대입합니다: UseCurrent=true |
| 56 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f){UseCurrent=true} |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 56 | local-declaration | 지역 변수를 선언합니다: var b=new FinalBackend(f){UseCurrent=true}; |
| 56 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(b); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: b=new FinalBackend(f){UseCurrent=true} |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(b) |
| 57 | assignment | 값을 대상에 대입합니다: ForcedXUm=2 |
| 57 | assignment | 값을 대상에 대입합니다: ForcedYUm=0 |
| 57 | assignment | 값을 대상에 대입합니다: Reason="old source" |
| 57 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="old source"}) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement,["P1"],r=>r with{ForcedXUm=2,ForcedYUm=0,Reason="old source"}) |
| 58 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Context=f.Source.Context with{RevisionId="EXTERNAL-1"},Values=f.Source.Values.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(22,0))} |
| 58 | assignment | 값을 대상에 대입합니다: Context=f.Source.Context with{RevisionId="EXTERNAL-1"} |
| 58 | assignment | 값을 대상에 대입합니다: RevisionId="EXTERNAL-1" |
| 58 | assignment | 값을 대상에 대입합니다: Values=f.Source.Values.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(22,0)) |
| 58 | assignment | 값을 대상에 대입합니다: f.Stale=true |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(22,0)) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(22,0) |
| 59 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.ActiveRevisionId=="EXTERNAL-1"&&c.Snapshot.FinalOffsetRevisionId=="EXTERNAL-1" &&c.Snapshot.FinalOffsetPoints["P1"].XUm==22&&c.Snapshot.LastSaveVerificationCode=="NONE") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/BulkFinalVerificationCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
