# tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 3bf1488e98b49bff6176aa21051cabb5f3749ea1426b4f8613781f0969df802f |
| 파일 분류 | code |
| 원본 크기/행 | 3,795 bytes / 71 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/f5a5352eed29022942aa.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 5–71 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunStartupFinalOffsetsCases | MethodDeclaration | L7–70 | System.Threading.Tasks.Task Program.RunStartupFinalOffsetsCases() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunStartupFinalOffsetsCases` · L7–70

[tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:7–70](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs#L7-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunStartupFinalOffsetsCases() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs:107:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | Check | candidate | OverloadResolutionFailure |
| 11 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | f.Source.Points.Select(p => p with { OriginalMeasurement = p.OriginalMeasurement is { } m ? m with { RecipeId = "RESOLVED-RECIPE", RunId = "PREPARED-RUN" } : null }).ToArray | unresolved | None |
| 16 | f.Source.Points.Select | unresolved | None |
| 22 | new FinalBackend | candidate | OverloadResolutionFailure |
| 22 | Saved | candidate | OverloadResolutionFailure |
| 23 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 24 | True | candidate | OverloadResolutionFailure |
| 25 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 26 | True | candidate | OverloadResolutionFailure |
| 28 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | True | candidate | OverloadResolutionFailure |
| 31 | Check | candidate | OverloadResolutionFailure |
| 33 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | new FinalBackend | candidate | OverloadResolutionFailure |
| 34 | Saved | candidate | OverloadResolutionFailure |
| 35 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 36 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 37 | True | candidate | OverloadResolutionFailure |
| 37 | c.Snapshot.FinalOffsetStatusText.Contains | resolved | bool string.Contains(string) |
| 39 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 40 | True | candidate | OverloadResolutionFailure |
| 43 | Check | candidate | OverloadResolutionFailure |
| 45 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | new FinalBackend | candidate | OverloadResolutionFailure |
| 46 | Saved | candidate | OverloadResolutionFailure |
| 47 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 48 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 49 | cancel.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 50 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 51 | True | candidate | OverloadResolutionFailure |
| 52 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 53 | True | candidate | OverloadResolutionFailure |
| 55 | Check | candidate | OverloadResolutionFailure |
| 57 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | new FinalBackend | candidate | OverloadResolutionFailure |
| 59 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 60 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 61 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | True | candidate | OverloadResolutionFailure |
| 65 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:147 |
| 67 | True | candidate | OverloadResolutionFailure |
| 68 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | await | 비동기 완료를 기다립니다: await Check("startup_preload_reads_resolved_recipe_final_without_guard_motion_or_save", async () => { var (f, _) = Fixture(); // The shell has resolved the configured fallback before calling EnsureLoaded. f.Source = f.Source with  |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("startup_preload_reads_resolved_recipe_final_without_guard_motion_or_save", async () => { var (f, _) = Fixture(); // The shell has resolved the configured fallback before calling EnsureLoaded. f.Source = f.Source w… |
| 11 | assignment | 값을 대상에 대입합니다: var (f, _) = Fixture() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 13 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Context = f.Source.Context with { RecipeId = "RESOLVED-RECIPE", RunId = "PREPARED-RUN" }, Points = f.Source.Points.Select(p => p with { OriginalMeasurement = p.OriginalMeasurement is { } m ? m with { Rec |
| 15 | assignment | 값을 대상에 대입합니다: Context = f.Source.Context with { RecipeId = "RESOLVED-RECIPE", RunId = "PREPARED-RUN" } |
| 15 | assignment | 값을 대상에 대입합니다: RecipeId = "RESOLVED-RECIPE" |
| 15 | assignment | 값을 대상에 대입합니다: RunId = "PREPARED-RUN" |
| 16 | assignment | 값을 대상에 대입합니다: Points = f.Source.Points.Select(p => p with { OriginalMeasurement = p.OriginalMeasurement is { } m ? m with { RecipeId = "RESOLVED-RECIPE", RunId = "PREPARED-RUN" } : null }).ToArray() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p => p with { OriginalMeasurement = p.OriginalMeasurement is { } m ? m with { RecipeId = "RESOLVED-RECIPE", RunId = "PREPARED-RUN" } : null }).ToArray() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p => p with { OriginalMeasurement = p.OriginalMeasurement is { } m ? m with { RecipeId = "RESOLVED-RECIPE", RunId = "PREPARED-RUN" } : null }) |
| 18 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = p.OriginalMeasurement is { } m ? m with { RecipeId = "RESOLVED-RECIPE", RunId = "PREPARED-RUN" } : null |
| 18 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.OriginalMeasurement is { } m ? m with { RecipeId = "RESOLVED-RECIPE", RunId = "PREPARED-RUN" } : null |
| 19 | assignment | 값을 대상에 대입합니다: RecipeId = "RESOLVED-RECIPE" |
| 19 | assignment | 값을 대상에 대입합니다: RunId = "PREPARED-RUN" |
| 22 | assignment | 값을 대상에 대입합니다: Saved = Saved(f.Source, "LATEST-SAVED", 47) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f) { Saved = Saved(f.Source, "LATEST-SAVED", 47) } |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source, "LATEST-SAVED", 47) |
| 22 | local-declaration | 지역 변수를 선언합니다: var b = new FinalBackend(f) { Saved = Saved(f.Source, "LATEST-SAVED", 47) }; |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: b = new FinalBackend(f) { Saved = Saved(f.Source, "LATEST-SAVED", 47) } |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 23 | local-declaration | 지역 변수를 선언합니다: var c = new CManualInspectionController(b); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: c = new CManualInspectionController(b) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads == 0 && !c.Snapshot.HasFinalOffsetSnapshot) |
| 25 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasFinalOffsetSnapshot && c.Snapshot.FinalOffsetFileName == "LATEST-SAVED.csv" && c.Snapshot.FinalOffsetRevisionId == "LATEST-SAVED") |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm, 47) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads == 1 && f.Guards == 0 && f.Saves == 0 && f.Executed.Count == 0 && !c.IsBusy) |
| 31 | await | 비동기 완료를 기다립니다: await Check("startup_saved_read_failure_is_visible_and_retry_recovers_without_device_action", async () => { var (f, _) = Fixture(); var b = new FinalBackend(f) { Saved = Saved(f.Source, "RECOVERED", 12), FailRead = true }; var c = |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("startup_saved_read_failure_is_visible_and_retry_recovers_without_device_action", async () => { var (f, _) = Fixture(); var b = new FinalBackend(f) { Saved = Saved(f.Source, "RECOVERED", 12), FailRead = true }; var… |
| 33 | assignment | 값을 대상에 대입합니다: var (f, _) = Fixture() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 34 | assignment | 값을 대상에 대입합니다: Saved = Saved(f.Source, "RECOVERED", 12) |
| 34 | assignment | 값을 대상에 대입합니다: FailRead = true |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f) { Saved = Saved(f.Source, "RECOVERED", 12), FailRead = true } |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source, "RECOVERED", 12) |
| 34 | local-declaration | 지역 변수를 선언합니다: var b = new FinalBackend(f) { Saved = Saved(f.Source, "RECOVERED", 12), FailRead = true }; |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: b = new FinalBackend(f) { Saved = Saved(f.Source, "RECOVERED", 12), FailRead = true } |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 35 | local-declaration | 지역 변수를 선언합니다: var c = new CManualInspectionController(b); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: c = new CManualInspectionController(b) |
| 36 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy && !c.Snapshot.HasFinalOffsetSnapshot && c.Snapshot.FinalOffsetStatusText.Contains("실패")) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.FinalOffsetStatusText.Contains("실패") |
| 38 | assignment | 값을 대상에 대입합니다: b.FailRead = false |
| 39 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasFinalOffsetSnapshot && c.Snapshot.FinalOffsetFileName == "RECOVERED.csv" && f.Executed.Count == 0 && f.Saves == 0 && f.Guards == 0) |
| 43 | await | 비동기 완료를 기다립니다: await Check("cancelled_startup_preload_releases_command_and_can_retry", async () => { var (f, _) = Fixture(); var b = new FinalBackend(f) { Saved = Saved(f.Source, "AFTER-CANCEL", 8) }; var c = new CManualInspectionController(b);  |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("cancelled_startup_preload_releases_command_and_can_retry", async () => { var (f, _) = Fixture(); var b = new FinalBackend(f) { Saved = Saved(f.Source, "AFTER-CANCEL", 8) }; var c = new CManualInspectionController(… |
| 45 | assignment | 값을 대상에 대입합니다: var (f, _) = Fixture() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 46 | assignment | 값을 대상에 대입합니다: Saved = Saved(f.Source, "AFTER-CANCEL", 8) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f) { Saved = Saved(f.Source, "AFTER-CANCEL", 8) } |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved(f.Source, "AFTER-CANCEL", 8) |
| 46 | local-declaration | 지역 변수를 선언합니다: var b = new FinalBackend(f) { Saved = Saved(f.Source, "AFTER-CANCEL", 8) }; |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: b = new FinalBackend(f) { Saved = Saved(f.Source, "AFTER-CANCEL", 8) } |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 47 | local-declaration | 지역 변수를 선언합니다: var c = new CManualInspectionController(b); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: c = new CManualInspectionController(b) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 48 | using-declaration | 정리할 자원을 선언합니다: using var cancel = new CancellationTokenSource(); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: cancel = new CancellationTokenSource() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancel.Cancel() |
| 50 | await | 비동기 완료를 기다립니다: await Throws(() => c.EnsureLoaded(cancel.Token)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => c.EnsureLoaded(cancel.Token)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded(cancel.Token) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy && f.Executed.Count == 0 && f.Saves == 0) |
| 52 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasFinalOffsetSnapshot && f.Guards == 0 && f.Saves == 0) |
| 55 | await | 비동기 완료를 기다립니다: await Check("startup_loaded_manual_apply_reloads_new_saved_revision_without_double_application", async () => { var (f, _) = Fixture(); var b = new FinalBackend(f) { UseCurrent = true }; var c = new CManualInspectionController(b);  |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("startup_loaded_manual_apply_reloads_new_saved_revision_without_double_application", async () => { var (f, _) = Fixture(); var b = new FinalBackend(f) { UseCurrent = true }; var c = new CManualInspectionController(… |
| 57 | assignment | 값을 대상에 대입합니다: var (f, _) = Fixture() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 58 | assignment | 값을 대상에 대입합니다: UseCurrent = true |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FinalBackend(f) { UseCurrent = true } |
| 58 | local-declaration | 지역 변수를 선언합니다: var b = new FinalBackend(f) { UseCurrent = true }; |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: b = new FinalBackend(f) { UseCurrent = true } |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(b) |
| 59 | local-declaration | 지역 변수를 선언합니다: var c = new CManualInspectionController(b); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: c = new CManualInspectionController(b) |
| 60 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 61 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 62 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves == 1 && c.Snapshot.FinalOffsetRevisionId == "REV-1" && c.Snapshot.FinalOffsetFileName == "REV-1.csv") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm, 3) |
| 66 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves == 1 && f.Executed.Count == 0 && c.Snapshot.FinalOffsetRevisionId == "REV-1") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.FinalOffsetPoints["P1"].XUm, 3) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/StartupFinalOffsetsCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
