# tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 7655e96355fd798d75480819d8050ce057076fbf24cea4bb411b7fba1e8caf95 |
| 파일 분류 | code |
| 원본 크기/행 | 8,950 bytes / 120 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/587bd8e4f0421c86b0c3.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 8–120 | Program |
| DisplayOffsets | ClassDeclaration | 107–119 | DisplayOffsets: CReviewOffsetFileBase |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunMonitorDisplayChecks | MethodDeclaration | L10–82 | System.Threading.Tasks.Task Program.RunMonitorDisplayChecks() |
| DisplayMonitor | MethodDeclaration | L84–99 | Drilling.UI.Menu.Menus.CMenuMonitor Program.DisplayMonitor(Program.Fixture, Program.DisplayOffsets, System.Func<System.Threading.Tasks.Task>) |
| SetDisplay | MethodDeclaration | L100–101 | void Program.SetDisplay(object, string, object) |
| GetDisplay | MethodDeclaration | L102–103 | object Program.GetDisplay(object, string) |
| DisplayVersion | MethodDeclaration | L104–105 | string Program.DisplayVersion(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| Saved | FieldDeclaration | L109–109 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Program.DisplayOffsets.Saved |
| OnRead | FieldDeclaration | L110–110 | System.Func<System.Threading.Tasks.Task>? Program.DisplayOffsets.OnRead |
| Reads | FieldDeclaration | L111–111 | int Program.DisplayOffsets.Reads |
| RootPath | PropertyDeclaration | L112–112 | string Program.DisplayOffsets.RootPath |
| LoadLatest | MethodDeclaration | L113–114 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.DisplayOffsets.LoadLatest(string, System.Threading.CancellationToken) |
| SaveNew | MethodDeclaration | L115–115 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.DisplayOffsets.SaveNew(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| FindSourceApplication | MethodDeclaration | L116–116 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Program.DisplayOffsets.FindSourceApplication(string, string, System.Threading.CancellationToken) |
| SaveNewFromSource | MethodDeclaration | L117–117 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.DisplayOffsets.SaveNewFromSource(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| RollbackLatest | MethodDeclaration | L118–118 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> Program.DisplayOffsets.RollbackLatest(string, string, System.Threading.CancellationToken) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunMonitorDisplayChecks` · L10–82

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:10–82](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L10-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunMonitorDisplayChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:181:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | Check | candidate | OverloadResolutionFailure |
| 14 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | DisplayMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 16 | True | candidate | OverloadResolutionFailure |
| 17 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | DisplayVersion | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 18 | True | candidate | OverloadResolutionFailure |
| 20 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 20 | True | candidate | OverloadResolutionFailure |
| 21 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | DisplayVersion | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 22 | True | candidate | OverloadResolutionFailure |
| 24 | Check | candidate | OverloadResolutionFailure |
| 26 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | DisplayMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 28 | True | candidate | OverloadResolutionFailure |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | DisplayVersion | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | DisplayVersion | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Check | candidate | OverloadResolutionFailure |
| 33 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | DisplayMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 36 | True | candidate | OverloadResolutionFailure |
| 38 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 39 | True | candidate | OverloadResolutionFailure |
| 41 | Check | candidate | OverloadResolutionFailure |
| 43 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 45 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 46 | entered.SetResult | resolved | void System.Threading.Tasks.TaskCompletionSource.SetResult() |
| 47 | DisplayMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 49 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 49 | True | candidate | OverloadResolutionFailure |
| 50 | release.SetResult | resolved | void System.Threading.Tasks.TaskCompletionSource.SetResult() |
| 50 | True | candidate | OverloadResolutionFailure |
| 52 | Check | candidate | OverloadResolutionFailure |
| 54 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 55 | DisplayMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 59 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 59 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | GetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 61 | True | candidate | OverloadResolutionFailure |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 67 | DisplayMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | cancel.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 69 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 69 | True | candidate | OverloadResolutionFailure |
| 70 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 70 | True | candidate | OverloadResolutionFailure |
| 72 | Check | candidate | OverloadResolutionFailure |
| 74 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 75 | DisplayMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | DisplayVersion | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 78 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 78 | True | candidate | OverloadResolutionFailure |
| 79 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 79 | True | candidate | OverloadResolutionFailure |
| 79 | GetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 80 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 80 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | await | 비동기 완료를 기다립니다: await Check("monitor_saved_review_change_refreshes_once_then_keeps_same_version", async () => { var f = new Fixture(); var store = new DisplayOffsets(); var builds = 0; var monitor = DisplayMonitor(f, store, () => { builds++; retu |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_saved_review_change_refreshes_once_then_keeps_same_version", async () => { var f = new Fixture(); var store = new DisplayOffsets(); var builds = 0; var monitor = DisplayMonitor(f, store, () => { builds++; … |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 14 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 14 | local-declaration | 지역 변수를 선언합니다: var store = new DisplayOffsets(); |
| 14 | local-declaration | 지역 변수를 선언합니다: var builds = 0; |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: store = new DisplayOffsets() |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: builds = 0 |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 15 | local-declaration | 지역 변수를 선언합니다: var monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }); |
| 15 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 16 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds == 1) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_coordinateReviewOffsetVersion", DisplayVersion("QA", store.Saved)) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayVersion("QA", store.Saved) |
| 18 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds == 1) |
| 19 | assignment | 값을 대상에 대입합니다: store.Saved = store.Saved with { ContentSha256 = "changed-same-path-same-time" } |
| 19 | assignment | 값을 대상에 대입합니다: ContentSha256 = "changed-same-path-same-time" |
| 20 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds == 2) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_coordinateReviewOffsetVersion", DisplayVersion("QA", store.Saved)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayVersion("QA", store.Saved) |
| 22 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds == 2) |
| 24 | await | 비동기 완료를 기다립니다: await Check("monitor_empty_selection_fallback_model_refreshes_and_recipe_versions_are_distinct", async () => { var f = new Fixture { Selected = "" }; var store = new DisplayOffsets(); var builds = 0; var monitor = DisplayMonitor(f |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_empty_selection_fallback_model_refreshes_and_recipe_versions_are_distinct", async () => { var f = new Fixture { Selected = "" }; var store = new DisplayOffsets(); var builds = 0; var monitor = DisplayMonit… |
| 26 | assignment | 값을 대상에 대입합니다: Selected = "" |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture { Selected = "" } |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 26 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture { Selected = "" }; |
| 26 | local-declaration | 지역 변수를 선언합니다: var store = new DisplayOffsets(); |
| 26 | local-declaration | 지역 변수를 선언합니다: var builds = 0; |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture { Selected = "" } |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: store = new DisplayOffsets() |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: builds = 0 |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 27 | local-declaration | 지역 변수를 선언합니다: var monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }); |
| 27 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 28 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds == 1) |
| 29 | assignment | 값을 대상에 대입합니다: RecipeId = "OTHER" |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(DisplayVersion("QA", store.Saved) != DisplayVersion("OTHER", store.Saved with { RecipeId = "OTHER" })) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayVersion("QA", store.Saved) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayVersion("OTHER", store.Saved with { RecipeId = "OTHER" }) |
| 31 | await | 비동기 완료를 기다립니다: await Check("monitor_inflight_model_switch_and_tab_switch_do_not_publish_stale_offsets", async () => { var f = new Fixture(); var store = new DisplayOffsets(); var builds = 0; var monitor = DisplayMonitor(f, store, () => { builds+ |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_inflight_model_switch_and_tab_switch_do_not_publish_stale_offsets", async () => { var f = new Fixture(); var store = new DisplayOffsets(); var builds = 0; var monitor = DisplayMonitor(f, store, () => { bui… |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 33 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 33 | local-declaration | 지역 변수를 선언합니다: var store = new DisplayOffsets(); |
| 33 | local-declaration | 지역 변수를 선언합니다: var builds = 0; |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: store = new DisplayOffsets() |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: builds = 0 |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 34 | local-declaration | 지역 변수를 선언합니다: var monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }); |
| 34 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 35 | assignment | 값을 대상에 대입합니다: store.OnRead = () => { f.Selected = "OTHER"; return Task.CompletedTask; } |
| 35 | assignment | 값을 대상에 대입합니다: f.Selected = "OTHER" |
| 35 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 36 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds == 0) |
| 37 | assignment | 값을 대상에 대입합니다: f.Selected = "QA" |
| 38 | assignment | 값을 대상에 대입합니다: store.OnRead = () => { SetDisplay(monitor, "_selectedTabAccessor", (Func<string>)(() => "PRODUCT")); return Task.CompletedTask; } |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_selectedTabAccessor", (Func<string>)(() => "PRODUCT")) |
| 38 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 39 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds == 0) |
| 41 | await | 비동기 완료를 기다립니다: await Check("monitor_concurrent_refresh_is_coalesced_without_device_calls", async () => { var f = new Fixture(); var store = new DisplayOffsets(); var builds = 0; var entered = new TaskCompletionSource(TaskCreationOptions.RunConti |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_concurrent_refresh_is_coalesced_without_device_calls", async () => { var f = new Fixture(); var store = new DisplayOffsets(); var builds = 0; var entered = new TaskCompletionSource(TaskCreationOptions.RunC… |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 43 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 43 | local-declaration | 지역 변수를 선언합니다: var store = new DisplayOffsets(); |
| 43 | local-declaration | 지역 변수를 선언합니다: var builds = 0; |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: store = new DisplayOffsets() |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: builds = 0 |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 44 | local-declaration | 지역 변수를 선언합니다: var entered = new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: entered = new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 45 | local-declaration | 지역 변수를 선언합니다: var release = new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: release = new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 46 | assignment | 값을 대상에 대입합니다: store.OnRead = async () => { entered.SetResult(); await release.Task; } |
| 46 | await | 비동기 완료를 기다립니다: await release.Task |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.SetResult() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 47 | local-declaration | 지역 변수를 선언합니다: var monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }); |
| 47 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 48 | await | 비동기 완료를 기다립니다: await entered.Task |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 48 | local-declaration | 지역 변수를 선언합니다: var first = monitor.RefreshLiveData(); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: first = monitor.RefreshLiveData() |
| 49 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(store.Reads == 1 && builds == 0) |
| 50 | await | 비동기 완료를 기다립니다: await first |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.SetResult() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds == 1) |
| 52 | await | 비동기 완료를 기다립니다: await Check("monitor_read_failure_retains_display_reports_once_and_recovers", async () => { var f = new Fixture(); var store = new DisplayOffsets(); var builds = 0; var messages = new List<string>(); var monitor = DisplayMonitor(f |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_read_failure_retains_display_reports_once_and_recovers", async () => { var f = new Fixture(); var store = new DisplayOffsets(); var builds = 0; var messages = new List<string>(); var monitor = DisplayMonit… |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 54 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 54 | local-declaration | 지역 변수를 선언합니다: var store = new DisplayOffsets(); |
| 54 | local-declaration | 지역 변수를 선언합니다: var builds = 0; |
| 54 | local-declaration | 지역 변수를 선언합니다: var messages = new List<string>(); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: store = new DisplayOffsets() |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: builds = 0 |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: messages = new List<string>() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 55 | local-declaration | 지역 변수를 선언합니다: var monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }); |
| 55 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_setStatusMessage", (Action<string>)messages.Add) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_coordinateReviewOffsetVersion", prior) |
| 57 | local-declaration | 지역 변수를 선언합니다: var prior = "last-good"; |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: prior = "last-good" |
| 58 | assignment | 값을 대상에 대입합니다: store.OnRead = () => throw new IOException("synthetic file read error") |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("synthetic file read error") |
| 58 | throw | 예외를 발생/전달합니다: throw new IOException("synthetic file read error") |
| 59 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 59 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds == 0 && messages.Count == 1 && (string)GetDisplay(monitor, "_coordinateReviewOffsetVersion") == prior) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDisplay(monitor, "_coordinateReviewOffsetVersion") |
| 61 | assignment | 값을 대상에 대입합니다: store.OnRead = null |
| 61 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds == 1) |
| 63 | await | 비동기 완료를 기다립니다: await Check("monitor_cancelled_read_never_rebuilds_and_releases_refresh_guard", async () => { var f = new Fixture(); var store = new DisplayOffsets(); var builds = 0; using var cancel = new CancellationTokenSource(); var monitor = |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_cancelled_read_never_rebuilds_and_releases_refresh_guard", async () => { var f = new Fixture(); var store = new DisplayOffsets(); var builds = 0; using var cancel = new CancellationTokenSource(); var monit… |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 65 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 65 | local-declaration | 지역 변수를 선언합니다: var store = new DisplayOffsets(); |
| 65 | local-declaration | 지역 변수를 선언합니다: var builds = 0; |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: store = new DisplayOffsets() |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: builds = 0 |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 66 | using-declaration | 정리할 자원을 선언합니다: using var cancel = new CancellationTokenSource(); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: cancel = new CancellationTokenSource() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 67 | local-declaration | 지역 변수를 선언합니다: var monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }); |
| 67 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: monitor = DisplayMonitor(f, store, () => { builds++; return Task.CompletedTask; }) |
| 68 | assignment | 값을 대상에 대입합니다: store.OnRead = () => { cancel.Cancel(); return Task.CompletedTask; } |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancel.Cancel() |
| 68 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 69 | assignment | 값을 대상에 대입합니다: cancelled=true |
| 69 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData(cancel.Token) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData(cancel.Token) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(cancelled && builds == 0) |
| 69 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 69 | local-declaration | 지역 변수를 선언합니다: bool cancelled=false; |
| 69 | try | 예외 처리 범위입니다: try |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: cancelled=false |
| 70 | assignment | 값을 대상에 대입합니다: store.OnRead = null |
| 70 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds == 1) |
| 72 | await | 비동기 완료를 기다립니다: await Check("monitor_unchanged_success_clears_error_episode_so_repeated_failure_is_reported", async () => { var f=new Fixture();var store=new DisplayOffsets();var messages=new List<string>();var builds=0; var monitor=DisplayMonito |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_unchanged_success_clears_error_episode_so_repeated_failure_is_reported", async () => { var f=new Fixture();var store=new DisplayOffsets();var messages=new List<string>();var builds=0; var monitor=DisplayMo… |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 74 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 74 | local-declaration | 지역 변수를 선언합니다: var store=new DisplayOffsets(); |
| 74 | local-declaration | 지역 변수를 선언합니다: var messages=new List<string>(); |
| 74 | local-declaration | 지역 변수를 선언합니다: var builds=0; |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: store=new DisplayOffsets() |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: messages=new List<string>() |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: builds=0 |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayMonitor(f,store,()=>{builds++;return Task.CompletedTask;}) |
| 75 | local-declaration | 지역 변수를 선언합니다: var monitor=DisplayMonitor(f,store,()=>{builds++;return Task.CompletedTask;}); |
| 75 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: monitor=DisplayMonitor(f,store,()=>{builds++;return Task.CompletedTask;}) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_setStatusMessage",(Action<string>)messages.Add) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateReviewOffsetVersion",DisplayVersion("QA",store.Saved)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayVersion("QA",store.Saved) |
| 78 | assignment | 값을 대상에 대입합니다: store.OnRead=()=>throw new IOException("temporary read") |
| 78 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("temporary read") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(messages.Count==1) |
| 78 | throw | 예외를 발생/전달합니다: throw new IOException("temporary read") |
| 79 | assignment | 값을 대상에 대입합니다: store.OnRead=null |
| 79 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds==0&&(string)GetDisplay(monitor,"_coordinateReviewOffsetError")=="") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDisplay(monitor,"_coordinateReviewOffsetError") |
| 80 | assignment | 값을 대상에 대입합니다: store.OnRead=()=>throw new IOException("temporary read") |
| 80 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("temporary read") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(messages.Count==2&&builds==0) |
| 80 | throw | 예외를 발생/전달합니다: throw new IOException("temporary read") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunMonitorDisplayChecks"]
 N0["L69 catch"]
 M -->|포함| N0
 N1["L69 try"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayMonitor` · L84–99

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:84–99](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L84-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CMenuMonitor Program.DisplayMonitor(Program.Fixture, Program.DisplayOffsets, System.Func<System.Threading.Tasks.Task>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CMenuMonitor |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:181:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| store | Program.DisplayOffsets | None | False /  |
| rebuild | System.Func<System.Threading.Tasks.Task> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 88 | RuntimeHelpers.GetUninitializedObject | resolved | object System.Runtime.CompilerServices.RuntimeHelpers.GetUninitializedObject(System.Type) |
| 89 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | new CRecipeManager | resolved | Drilling.Common.Managers.CRecipeManager.CRecipeManager(Drilling.Common.Managers.CRecipeFileBase) · Drilling.Common/Managers/CRecipeManager.cs:11 |
| 89 | new RecipesFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RuntimeHelpers.GetUninitializedObject(typeof(CMenuMonitor)) |
| 88 | local-declaration | 지역 변수를 선언합니다: var monitor = (CMenuMonitor)RuntimeHelpers.GetUninitializedObject(typeof(CMenuMonitor)); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: monitor = (CMenuMonitor)RuntimeHelpers.GetUninitializedObject(typeof(CMenuMonitor)) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_recipeManager", new CRecipeManager(new RecipesFile(f))) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRecipeManager(new RecipesFile(f)) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipesFile(f) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_reviewOffsetFile", store) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_selectedRecipeIdProvider", (Func<string>)(() => f.Selected)) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_selectedTabAccessor", (Func<string>)(() => "COORDINATE VIEWER")) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "<SelectedTab>k__BackingField", "COORDINATE VIEWER") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_setStatusMessage", (Action<string>)(_ => { })) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_refreshCurrentScreen", rebuild) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_coordinateReviewOffsetVersion", "") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor, "_coordinateReviewOffsetError", "") |
| 98 | return | 호출자에게 값 또는 제어를 반환합니다: return monitor; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetDisplay` · L100–101

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:100–101](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L100-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.SetDisplay(object, string, object) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:181:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | object | None | False /  |
| name | string | None | False /  |
| value | object | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 101 | owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 101 | owner.GetType().GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 101 | owner.GetType | resolved | System.Type object.GetType() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic)!.SetValue(owner, value) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetDisplay` · L102–103

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:102–103](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L102-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Program.GetDisplay(object, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | object |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:181:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | object | None | False /  |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 103 | owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic)!.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 103 | owner.GetType().GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 103 | owner.GetType | resolved | System.Type object.GetType() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic)!.GetValue(owner) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayVersion` · L104–105

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:104–105](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L104-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.DisplayVersion(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:181:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipe | string | None | False /  |
| file | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 105 | typeof(CMenuMonitor).GetMethod("CoordinateReviewOffsetVersion", BindingFlags.Static &#124; BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 105 | typeof(CMenuMonitor).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuMonitor).GetMethod("CoordinateReviewOffsetVersion", BindingFlags.Static &#124; BindingFlags.NonPublic)!.Invoke(null, [recipe, file]) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuMonitor).GetMethod("CoordinateReviewOffsetVersion", BindingFlags.Static &#124; BindingFlags.NonPublic) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Saved` · L109–109

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Program.DisplayOffsets.Saved |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:7553:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 109 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 109 | assignment | 값을 대상에 대입합니다: ContentSha256 = "v1" |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("QA", "synthetic/offset.csv", "offset.csv", DateTimeOffset.UnixEpoch, []) { ContentSha256 = "v1" } |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: Saved = new("QA", "synthetic/offset.csv", "offset.csv", DateTimeOffset.UnixEpoch, []) { ContentSha256 = "v1" } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `OnRead` · L110–110

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Threading.Tasks.Task>? Program.DisplayOffsets.OnRead |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<System.Threading.Tasks.Task>? |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:7553:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Reads` · L111–111

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.DisplayOffsets.Reads |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:7553:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RootPath` · L112–112

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.DisplayOffsets.RootPath |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:7553:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadLatest` · L113–114

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:113–114](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L113-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.DisplayOffsets.LoadLatest(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:7553:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 114 | OnRead | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 114 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 114 | assignment | 값을 대상에 대입합니다: RecipeId = id |
| 114 | await | 비동기 완료를 기다립니다: await OnRead() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnRead() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 114 | if | 조건에 따라 분기합니다: if (OnRead is not null) |
| 114 | return | 호출자에게 값 또는 제어를 반환합니다: return Saved with { RecipeId = id }; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadLatest"]
 N0["L114 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNew` · L115–115

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.DisplayOffsets.SaveNew(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:7553:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 115 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 115 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindSourceApplication` · L116–116

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Program.DisplayOffsets.FindSourceApplication(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:7553:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 116 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 116 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewFromSource` · L117–117

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.DisplayOffsets.SaveNewFromSource(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:7553:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| path | string | None | False /  |
| duplicate | bool | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 117 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 117 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RollbackLatest` · L118–118

[tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> Program.DisplayOffsets.RollbackLatest(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs:7553:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 118 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 118 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/MonitorDisplayCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
