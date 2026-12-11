# tests/ManualInspection/UiHarness/PerformanceProgressCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 68f2950e8aefd60be2b112ba842f147414018e0d8fd7203aa405fad02ac73bb4 |
| 파일 분류 | code |
| 원본 크기/행 | 18,746 bytes / 178 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/3a992c2595a5b2d45fb5.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 11–178 | Program |
| DelayedPresentationController | ClassDeclaration | 99–117 | DelayedPresentationController: IManualInspectionController |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| PerformanceProgress | MethodDeclaration | L13–24 | int Program.PerformanceProgress() |
| RunProgressProjectionChecks | MethodDeclaration | L26–97 | void Program.RunProgressProjectionChecks(System.Collections.Generic.List<object>) |
| FirstHitBounds | LocalFunctionStatement | L81–81 | Rect FirstHitBounds() |
| Snapshot | PropertyDeclaration | L101–101 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.DelayedPresentationController.Snapshot |
| get_Snapshot | GetAccessorDeclaration | L101–101 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.DelayedPresentationController.Snapshot.get |
| set_Snapshot | SetAccessorDeclaration | L101–101 | void Program.DelayedPresentationController.Snapshot.set |
| Changed | EventFieldDeclaration | L102–102 | System.EventHandler? Program.DelayedPresentationController.Changed |
| MeasurementFinish | FieldDeclaration | L103–103 | System.Threading.Tasks.TaskCompletionSource Program.DelayedPresentationController.MeasurementFinish |
| CleanupFinish | FieldDeclaration | L104–104 | System.Threading.Tasks.TaskCompletionSource Program.DelayedPresentationController.CleanupFinish |
| Calls | FieldDeclaration | L105–105 | System.Collections.Generic.List<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION> Program.DelayedPresentationController.Calls |
| _stopping | FieldDeclaration | L106–106 | bool Program.DelayedPresentationController._stopping |
| State | MethodDeclaration | L107–107 | void Program.DelayedPresentationController.State(bool, string, string) |
| ExecuteAsync | MethodDeclaration | L108–116 | System.Threading.Tasks.Task Program.DelayedPresentationController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| RunDelayedCurrentPointChecks | MethodDeclaration | L118–141 | void Program.RunDelayedCurrentPointChecks(System.Collections.Generic.List<object>) |
| RunProgressLayouts | MethodDeclaration | L143–167 | void Program.RunProgressLayouts(System.Collections.Generic.List<object>) |
| RunExistingMapLayoutChecks | MethodDeclaration | L169–177 | void Program.RunExistingMapLayoutChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `PerformanceProgress` · L13–24

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:13–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L13-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.PerformanceProgress() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:252:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 16 | RunProgressProjectionChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | RunDelayedCurrentPointChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | RunProgressLayouts | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | RunExistingMapLayoutChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 18 | new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .ToDictionary | candidate | OverloadResolutionFailure |
| 19 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 19 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 19 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 19 | File.ReadAllBytes | unresolved | None |
| 19 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 22 | File.WriteAllText | unresolved | None |
| 22 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 22 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 22 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 23 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 15 | local-declaration | 지역 변수를 선언합니다: var observations = new List<object>(); |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: observations = new List<object>() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunProgressProjectionChecks(observations) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunDelayedCurrentPointChecks(observations) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunProgressLayouts(observations) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunExistingMapLayoutChecks() |
| 16 | try | 예외 처리 범위입니다: try |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_progress_unexpected_exception", false, error.ToString()) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 17 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .ToDictionar… |
| 18 | local-declaration | 지역 변수를 선언합니다: var sourceHashes = new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .To |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: sourceHashes = new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .ToDict |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path)))).ToLowerInvariant() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path)))) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path))) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource, path)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource, path) |
| 20 | local-declaration | 지역 변수를 선언합니다: var result = new { passed = _failures == 0, tests = Checks.Count, failures = _failures, checks = Checks, observations, sourceHashes, scope = "Actual source-linked standalone WPF controls/current themes; immutable synthetic 8k-poin |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: result = new { passed = _failures == 0, tests = Checks.Count, failures = _failures, checks = Checks, observations, sourceHashes, scope = "Actual source-linked standalone WPF controls/current themes; immutable synthetic 8k-point re |
| 22 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output, "ui-performance-progress-results.json"), JsonSerializer.Serialize(result, new JsonSerializerOptions { WriteIndented = true })) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output, "ui-performance-progress-results.json") |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(result, new JsonSerializerOptions { WriteIndented = true }) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Performance progress UI: {Checks.Count - _failures}/{Checks.Count}") |
| 23 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures == 0 ? 0 : 1 |
| 23 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PerformanceProgress"]
 N0["L16 try"]
 M -->|포함| N0
 N1["L17 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunProgressProjectionChecks` · L26–97

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:26–97](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L26-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunProgressProjectionChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:252:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 28 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 30 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 30 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | view.FindName | unresolved | None |
| 35 | view.FindName | unresolved | None |
| 36 | view.FindName | unresolved | None |
| 37 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | view.FindName | unresolved | None |
| 43 | state.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 44 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 45 | new List<double> | resolved | System.Collections.Generic.List<double>.List() |
| 48 | Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |
| 49 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 50 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | samples.Add | resolved | void System.Collections.Generic.List<double>.Add(double) |
| 52 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 52 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 53 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 55 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 56 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 56 | view.FindName | unresolved | None |
| 57 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 58 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1889 |
| 59 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 60 | ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view, ng, "level", fake.Snapshot)).Color.ToString | unresolved | None |
| 60 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 61 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 61 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | view.FindName | unresolved | None |
| 63 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 63 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 65 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 65 | view.FindName | unresolved | None |
| 66 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Field<HashSet<string>>(map, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 66 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 67 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 68 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 70 | state.Points.Select((point, i) => i == 0 ? point with { WorkingXUm = 42, WorkingYUm = -7, WorkingJudge = "NG", IsProxy = false, Source = "MEASURED" } : point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 70 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 71 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 71 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 72 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 73 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Field<Dictionary<string,CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 75 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 75 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 77 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 79 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 79 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | FirstHitBounds | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | _application.FindResource | unresolved | None |
| 84 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 85 | map.InputHitTest | unresolved | None |
| 85 | new Point | unresolved | None |
| 86 | Test | candidate | OverloadResolutionFailure |
| 86 | map.InputHitTest | unresolved | None |
| 86 | new Point | unresolved | None |
| 87 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 88 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | map.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:366 |
| 89 | new Point | unresolved | None |
| 89 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | FirstHitBounds | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 91 | _application.FindResource | unresolved | None |
| 92 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | map.InvalidateVisual | unresolved | None |
| 92 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | ((SolidColorBrush)map.Background).Color.ToString | unresolved | None |
| 93 | ResourceColor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | samples.Sort | resolved | void System.Collections.Generic.List<double>.Sort() |
| 94 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 96 | window.Close | unresolved | None |
| 96 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 29 | assignment | 값을 대상에 대입합니다: StageXmm = 0 |
| 29 | assignment | 값을 대상에 대입합니다: StageYmm = 0 |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(8000) |
| 29 | local-declaration | 지역 변수를 선언합니다: var state = Snapshot(8000) with { StageXmm = 0, StageYmm = 0 }; |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: state = Snapshot(8000) with { StageXmm = 0, StageYmm = 0 } |
| 30 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake } |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 30 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(state); |
| 30 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake }; |
| 30 | local-declaration | 지역 변수를 선언합니다: var window = HostRepresentativeView(view); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(state) |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake } |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: window = HostRepresentativeView(view) |
| 31 | try | 예외 처리 범위입니다: try |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetMapCellScope", 0) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 34 | local-declaration | 지역 변수를 선언합니다: var map = (CManualInspectionMapControl)view.FindName("PositionMap"); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: map = (CManualInspectionMapControl)view.FindName("PositionMap") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 35 | local-declaration | 지역 변수를 선언합니다: var scatter = (CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: scatter = (CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 36 | local-declaration | 지역 변수를 선언합니다: var grid = (DataGrid)view.FindName("ResultGrid"); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: grid = (DataGrid)view.FindName("ResultGrid") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered") |
| 37 | local-declaration | 지역 변수를 선언합니다: var beforeFiltered = Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered"); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: beforeFiltered = Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered") |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all") |
| 38 | local-declaration | 지역 변수를 선언합니다: var beforeScoped = Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all"); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: beforeScoped = Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all") |
| 39 | local-declaration | 지역 변수를 선언합니다: var rows = grid.ItemsSource; |
| 39 | local-declaration | 지역 변수를 선언합니다: var metrics = scatter.Metrics; |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: rows = grid.ItemsSource |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: metrics = scatter.Metrics |
| 40 | local-declaration | 지역 변수를 선언합니다: var idleMapSize = map.RenderSize; |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: idleMapSize = map.RenderSize |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map,"_slots") |
| 41 | local-declaration | 지역 변수를 선언합니다: var idleMapSlot = ((System.Collections.IList)Private(map,"_slots"))[0]; |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: idleMapSlot = ((System.Collections.IList)Private(map,"_slots"))[0] |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MapLegendItems") |
| 42 | local-declaration | 지역 변수를 선언합니다: var legend = ((WrapPanel)view.FindName("MapLegendItems")).Children[0]; |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: legend = ((WrapPanel)view.FindName("MapLegendItems")).Children[0] |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.First(point => point.WorkingJudge == "NG") |
| 43 | local-declaration | 지역 변수를 선언합니다: var ng = state.Points.First(point => point.WorkingJudge == "NG"); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: ng = state.Points.First(point => point.WorkingJudge == "NG") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points) |
| 44 | local-declaration | 지역 변수를 선언합니다: var raw = JsonSerializer.Serialize(state.Points); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: raw = JsonSerializer.Serialize(state.Points) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<double>() |
| 45 | local-declaration | 지역 변수를 선언합니다: var samples = new List<double>(); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: samples = new List<double>() |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 46 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < 80; i++) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.StartNew() |
| 48 | local-declaration | 지역 변수를 선언합니다: var timer = Stopwatch.StartNew(); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: timer = Stopwatch.StartNew() |
| 49 | assignment | 값을 대상에 대입합니다: Version = 100 + i |
| 49 | assignment | 값을 대상에 대입합니다: IsBusy = true |
| 49 | assignment | 값을 대상에 대입합니다: ProgressStage = "MEASURING" |
| 49 | assignment | 값을 대상에 대입합니다: ProgressText = "측정 응답 대기" |
| 49 | assignment | 값을 대상에 대입합니다: IsProgressIndeterminate = true |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with { Version = 100 + i, IsBusy = true, ProgressStage = "MEASURING", ProgressText = "측정 응답 대기", IsProgressIndeterminate = true }) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Add(timer.Elapsed.TotalMilliseconds) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_status_reuses_filtered_projection", ReferenceEquals(beforeFiltered, Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered"))) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(beforeFiltered, Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered")) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_status_reuses_map_scope", ReferenceEquals(beforeScoped, Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all"))) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(beforeScoped, Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all")) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_status_does_not_replace_result_rows", ReferenceEquals(rows, grid.ItemsSource)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows, grid.ItemsSource) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_status_retains_scatter_statistics", ReferenceEquals(metrics, scatter.Metrics)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(metrics, scatter.Metrics) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_status_retains_legend_children", ReferenceEquals(legend, ((WrapPanel)view.FindName("MapLegendItems")).Children[0])) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(legend, ((WrapPanel)view.FindName("MapLegendItems")).Children[0]) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MapLegendItems") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_first_busy_transition_keeps_map_size", map.RenderSize == idleMapSize) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_first_busy_transition_does_not_rebuild_layout_slots",ReferenceEquals(idleMapSlot,((System.Collections.IList)Private(map,"_slots"))[0])) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(idleMapSlot,((System.Collections.IList)Private(map,"_slots"))[0]) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map,"_slots") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(ng, fake.Snapshot) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(fake.Snapshot.Points) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_status_keeps_ng_fill_and_raw", CManualInspectionDrawing.Level(ng, fake.Snapshot) >= 0 && JsonSerializer.Serialize(fake.Snapshot.Points) == raw && ((SolidColorBrush)CManualInspectionDrawing.PointBrush(vi… |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view, ng, "level", fake.Snapshot)).Color.ToString() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(view, ng, "level", fake.Snapshot) |
| 61 | assignment | 값을 대상에 대입합니다: Version = 200 |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with { Version = 200 }) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterGroupsGrid") |
| 62 | local-declaration | 지역 변수를 선언합니다: var selectionMetrics = scatter.Metrics; |
| 62 | local-declaration | 지역 변수를 선언합니다: var groups = ((DataGrid)view.FindName("ScatterGroupsGrid")).ItemsSource; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: selectionMetrics = scatter.Metrics |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: groups = ((DataGrid)view.FindName("ScatterGroupsGrid")).ItemsSource |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([state.Points[1].Key], state.Points[1].Key)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[1].Key], state.Points[1].Key) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_selection_reuses_same_scatter_population_metrics", ReferenceEquals(selectionMetrics, scatter.Metrics)) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(selectionMetrics, scatter.Metrics) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_selection_retains_scatter_group_rows", ReferenceEquals(groups, ((DataGrid)view.FindName("ScatterGroupsGrid")).ItemsSource)) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(groups, ((DataGrid)view.FindName("ScatterGroupsGrid")).ItemsSource) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterGroupsGrid") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_selection_still_updates_map_and_table", Field<HashSet<string>>(map, "_selected").SetEquals([state.Points[1].Key]) && !ReferenceEquals(rows, grid.ItemsSource)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(map, "_selected").SetEquals([state.Points[1].Key]) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(map, "_selected") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows, grid.ItemsSource) |
| 67 | assignment | 값을 대상에 대입합니다: metrics = scatter.Metrics |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view, "ScatterDataCombo", "ORIGINAL") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([state.Points[2].Key], state.Points[2].Key)) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[2].Key], state.Points[2].Key) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_original_scatter_selection_does_not_reclone_population", ReferenceEquals(metrics, scatter.Metrics) && scatter.DataKind == "ORIGINAL") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(metrics, scatter.Metrics) |
| 70 | assignment | 값을 대상에 대입합니다: WorkingXUm = 42 |
| 70 | assignment | 값을 대상에 대입합니다: WorkingYUm = -7 |
| 70 | assignment | 값을 대상에 대입합니다: WorkingJudge = "NG" |
| 70 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 70 | assignment | 값을 대상에 대입합니다: Source = "MEASURED" |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select((point, i) => i == 0 ? point with { WorkingXUm = 42, WorkingYUm = -7, WorkingJudge = "NG", IsProxy = false, Source = "MEASURED" } : point).ToArray() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select((point, i) => i == 0 ? point with { WorkingXUm = 42, WorkingYUm = -7, WorkingJudge = "NG", IsProxy = false, Source = "MEASURED" } : point) |
| 70 | conditional-expression | 조건에 따라 결과식을 선택합니다: i == 0 ? point with { WorkingXUm = 42, WorkingYUm = -7, WorkingJudge = "NG", IsProxy = false, Source = "MEASURED" } : point |
| 70 | local-declaration | 지역 변수를 선언합니다: var changed = state.Points.Select((point, i) => i == 0 ? point with { WorkingXUm = 42, WorkingYUm = -7, WorkingJudge = "NG", IsProxy = false, Source = "MEASURED" } : point).ToArray(); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: changed = state.Points.Select((point, i) => i == 0 ? point with { WorkingXUm = 42, WorkingYUm = -7, WorkingJudge = "NG", IsProxy = false, Source = "MEASURED" } : point).ToArray() |
| 71 | assignment | 값을 대상에 대입합니다: Version = 201 |
| 71 | assignment | 값을 대상에 대입합니다: Points = changed |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with { Version = 201, Points = changed }) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_real_data_change_invalidates_filter_and_rows", !ReferenceEquals(beforeFiltered, Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered")) && !ReferenceEquals(rows, grid.ItemsSource)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(beforeFiltered, Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered")) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows, grid.ItemsSource) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_real_data_change_reaches_latest_map_point", Field<Dictionary<string,CManualInspectionUiPoint>>(map,"_pointByKey")[changed[0].Key].WorkingXUm == 42) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Dictionary<string,CManualInspectionUiPoint>>(map,"_pointByKey") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","NG") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 74 | local-declaration | 지역 변수를 선언합니다: var all = Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered"); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: all = Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_filter_invalidates_only_visible_population", !ReferenceEquals(all, Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered")) && Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").A… |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(all, Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered")) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").All(point=>point.WorkingJudge=="NG") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all") |
| 76 | local-declaration | 지역 변수를 선언합니다: var beforeLevelRows = grid.ItemsSource; |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: beforeLevelRows = grid.ItemsSource |
| 77 | assignment | 값을 대상에 대입합니다: Version=202 |
| 77 | assignment | 값을 대상에 대입합니다: LevelBoundsUm = [1,2,3] |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version=202, LevelBoundsUm = [1,2,3] }) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_level_configuration_refreshes_cached_rows", !ReferenceEquals(beforeLevelRows,grid.ItemsSource)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(beforeLevelRows,grid.ItemsSource) |
| 79 | assignment | 값을 대상에 대입합니다: Version=203 |
| 79 | assignment | 값을 대상에 대입합니다: IsBusy=true |
| 79 | assignment | 값을 대상에 대입합니다: IsMeasurementInProgress=true |
| 79 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKeys=[state.Points[1].Key] |
| 79 | assignment | 값을 대상에 대입합니다: ProgressStage="MEASURING" |
| 79 | assignment | 값을 대상에 대입합니다: IsProgressIndeterminate=true |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","ALL") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with {Version=203,IsBusy=true,IsMeasurementInProgress=true,ActiveMeasurementPointKeys=[state.Points[1].Key],ProgressStage="MEASURING",IsProgressIndeterminate=true}) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map,"_slots") |
| 80 | local-declaration | 지역 변수를 선언합니다: var slot=((System.Collections.IList)Private(map,"_slots"))[0]; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: slot=((System.Collections.IList)Private(map,"_slots"))[0] |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FirstHitBounds() |
| 82 | local-declaration | 지역 변수를 선언합니다: var beforeHit=FirstHitBounds(); |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: beforeHit=FirstHitBounds() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.FindResource("AccentBrush") |
| 83 | local-declaration | 지역 변수를 선언합니다: var themeBrush=(Freezable)_application.FindResource("AccentBrush"); |
| 83 | local-declaration | 지역 변수를 선언합니다: var themeWasFrozen=themeBrush.IsFrozen; |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: themeBrush=(Freezable)_application.FindResource("AccentBrush") |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: themeWasFrozen=themeBrush.IsFrozen |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_progress_keeps_all_visible_hit_targets",((System.Collections.IList)Private(map,"_hits")).Count==8000) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map,"_hits") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_original_surface_hit_routes_to_map_control",ReferenceEquals(map.InputHitTest(new Point(map.ActualWidth/2,map.ActualHeight/2)),map)) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(map.InputHitTest(new Point(map.ActualWidth/2,map.ActualHeight/2)),map) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.InputHitTest(new Point(map.ActualWidth/2,map.ActualHeight/2)) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(map.ActualWidth/2,map.ActualHeight/2) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_original_surface_keeps_viewport_clipping",map.ClipToBounds&&map.InputHitTest(new Point(-5,-5)) is null) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.InputHitTest(new Point(-5,-5)) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(-5,-5) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"AdvanceMeasurementBlink") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_blink_preserves_original_layout_slots",ReferenceEquals(slot,((System.Collections.IList)Private(map,"_slots"))[0])) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(slot,((System.Collections.IList)Private(map,"_slots"))[0]) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map,"_slots") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ZoomAt(1.2,new Point(120,120)) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(120,120) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_zoom_updates_hit_bounds",beforeHit!=FirstHitBounds()) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FirstHitBounds() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_rendering_does_not_freeze_shared_theme_brush",ReferenceEquals(themeBrush,_application.FindResource("AccentBrush"))&&themeBrush.IsFrozen==themeWasFrozen) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(themeBrush,_application.FindResource("AccentBrush")) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.FindResource("AccentBrush") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Light") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.InvalidateVisual() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_theme_updates_existing_map_surface",((SolidColorBrush)map.Background).Color.ToString()==ResourceColor("GridBackgroundBrush")) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((SolidColorBrush)map.Background).Color.ToString() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResourceColor("GridBackgroundBrush") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Sort() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { type="status-only-presentation-8000",samples=samples.Count,firstTransitionMs,p50Ms=samples[samples.Count/2],p95Ms=samples[(int)(samples.Count*.95)],maximumMs=samples[^1],hardwareLatencyMeasured=fal… |
| 94 | local-declaration | 지역 변수를 선언합니다: var firstTransitionMs=samples[0]; |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: firstTransitionMs=samples[0] |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 96 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunProgressProjectionChecks"]
 N0["L31 try"]
 M -->|포함| N0
 N1["L46 for"]
 N0 -->|포함| N1
 N2["L96 finally"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `FirstHitBounds` · L81–81

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect FirstHitBounds() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Rect |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:252:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 81 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | hit.GetType().GetField("Item2")!.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 81 | hit.GetType().GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string) |
| 81 | hit.GetType | resolved | System.Type object.GetType() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map,"_hits") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hit.GetType().GetField("Item2")!.GetValue(hit) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hit.GetType().GetField("Item2") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hit.GetType() |
| 81 | local-declaration | 지역 변수를 선언합니다: var hit=((System.Collections.IList)Private(map,"_hits"))[0]!; |
| 81 | return | 호출자에게 값 또는 제어를 반환합니다: return (Rect)hit.GetType().GetField("Item2")!.GetValue(hit)!; |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: hit=((System.Collections.IList)Private(map,"_hits"))[0]! |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Snapshot` · L101–101

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.DelayedPresentationController.Snapshot |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:9811:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Snapshot` · L101–101

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.DelayedPresentationController.Snapshot.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:9811:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Snapshot` · L101–101

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.DelayedPresentationController.Snapshot.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:9811:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `Changed` · L102–102

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Program.DelayedPresentationController.Changed |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:9811:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MeasurementFinish` · L103–103

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Program.DelayedPresentationController.MeasurementFinish |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:9811:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 103 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: MeasurementFinish=new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CleanupFinish` · L104–104

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Program.DelayedPresentationController.CleanupFinish |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:9811:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 104 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: CleanupFinish=new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Calls` · L105–105

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION> Program.DelayedPresentationController.Calls |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.List<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION> |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:9811:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: Calls=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stopping` · L106–106

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L106-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.DelayedPresentationController._stopping |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:9811:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `State` · L107–107

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.DelayedPresentationController.State(bool, string, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:9811:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| busy | bool | None | False /  |
| stage | string | None | False /  |
| text | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 107 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 107 | assignment | 값을 대상에 대입합니다: Snapshot=Snapshot with{Version=Snapshot.Version+1,IsBusy=busy,ProgressStage=stage,ProgressText=text,IsProgressIndeterminate=busy,IsMeasurementInProgress=busy&&!_stopping} |
| 107 | assignment | 값을 대상에 대입합니다: Version=Snapshot.Version+1 |
| 107 | assignment | 값을 대상에 대입합니다: IsBusy=busy |
| 107 | assignment | 값을 대상에 대입합니다: ProgressStage=stage |
| 107 | assignment | 값을 대상에 대입합니다: ProgressText=text |
| 107 | assignment | 값을 대상에 대입합니다: IsProgressIndeterminate=busy |
| 107 | assignment | 값을 대상에 대입합니다: IsMeasurementInProgress=busy&&!_stopping |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this,EventArgs.Empty) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAsync` · L108–116

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:108–116](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L108-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.DelayedPresentationController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:9811:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 110 | Calls.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>.Add(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION) |
| 112 | State | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | MeasurementFinish.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 112 | State | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | State | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | State | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Calls.Add(action) |
| 111 | if | 조건에 따라 분기합니다: if (action==EN_MANUAL_INSPECTION_UI_ACTION.Stop) |
| 112 | assignment | 값을 대상에 대입합니다: _stopping=true |
| 112 | await | 비동기 완료를 기다립니다: await CleanupFinish.Task |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State(true,"STOPPING","중지 정리 중") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementFinish.TrySetResult() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State(false,"IDLE","") |
| 112 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 113 | await | 비동기 완료를 기다립니다: await MeasurementFinish.Task |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State(true,"MEASURING","측정 응답 대기") |
| 114 | await | 비동기 완료를 기다립니다: await CleanupFinish.Task |
| 114 | if | 조건에 따라 분기합니다: if (_stopping) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State(false,"IDLE","") |
| 115 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAsync"]
 N0["L111 if"]
 M -->|포함| N0
 N1["L114 if"]
 M -->|포함| N1
 N2["L115 else"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunDelayedCurrentPointChecks` · L118–141

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:118–141](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L118-L141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunDelayedCurrentPointChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:252:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 120 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | new DelayedPresentationController | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 120 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 124 | ((Button)view.FindName("MeasureCurrentButton")).RaiseEvent | unresolved | None |
| 124 | view.FindName | unresolved | None |
| 124 | new RoutedEventArgs | unresolved | None |
| 124 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | view.FindName | unresolved | None |
| 125 | view.FindName | unresolved | None |
| 125 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | view.FindName | unresolved | None |
| 126 | view.FindName | unresolved | None |
| 127 | Test | candidate | OverloadResolutionFailure |
| 127 | ((TextBlock)view.FindName("JobProgressText")).Text.Contains | unresolved | None |
| 127 | view.FindName | unresolved | None |
| 128 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | fake.Calls.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>.SequenceEqual<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>) |
| 129 | Test | candidate | OverloadResolutionFailure |
| 129 | view.FindName | unresolved | None |
| 129 | view.FindName | unresolved | None |
| 130 | new DispatcherTimer | unresolved | None |
| 130 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 130 | heartbeat.Start | unresolved | None |
| 130 | Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |
| 131 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |
| 131 | heartbeat.Stop | unresolved | None |
| 132 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | ((Button)view.FindName("StopButton")).RaiseEvent | unresolved | None |
| 133 | view.FindName | unresolved | None |
| 133 | new RoutedEventArgs | unresolved | None |
| 133 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | Test | candidate | OverloadResolutionFailure |
| 134 | ((TextBlock)view.FindName("JobProgressText")).Text.Contains | unresolved | None |
| 134 | view.FindName | unresolved | None |
| 134 | view.FindName | unresolved | None |
| 135 | fake.CleanupFinish.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 135 | Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |
| 135 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |
| 135 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | Test | candidate | OverloadResolutionFailure |
| 136 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 137 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 137 | fake.Calls.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>.Count<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>(System.Func<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, bool>) |
| 138 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 140 | fake.CleanupFinish.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 140 | fake.MeasurementFinish.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 140 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | window.Close | unresolved | None |
| 140 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 120 | assignment | 값을 대상에 대입합니다: StageXmm=0 |
| 120 | assignment | 값을 대상에 대입합니다: StageYmm=0 |
| 120 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(80) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DelayedPresentationController(state) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view,1120,560) |
| 120 | local-declaration | 지역 변수를 선언합니다: var state=Snapshot(80) with{StageXmm=0,StageYmm=0}; |
| 120 | local-declaration | 지역 변수를 선언합니다: var fake=new DelayedPresentationController(state); |
| 120 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 120 | local-declaration | 지역 변수를 선언합니다: var window=HostRepresentativeView(view,1120,560); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: state=Snapshot(80) with{StageXmm=0,StageYmm=0} |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: fake=new DelayedPresentationController(state) |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: window=HostRepresentativeView(view,1120,560) |
| 121 | try | 예외 처리 범위입니다: try |
| 123 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{confirms++;return true;} |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([state.Points[1].Key],state.Points[1].Key)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[1].Key],state.Points[1].Key) |
| 123 | local-declaration | 지역 변수를 선언합니다: var confirms=0; |
| 123 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: confirms=0 |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("MeasureCurrentButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MeasureCurrentButton") |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 125 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("InspectorSection")).IsExpanded=false |
| 125 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("LeftInspectorSection")).IsExpanded=false |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftInspectorSection") |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("JobProgressBar") |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("JobProgressPanel") |
| 126 | local-declaration | 지역 변수를 선언합니다: var progress=(ProgressBar)view.FindName("JobProgressBar"); |
| 126 | local-declaration | 지역 변수를 선언합니다: var panel=(FrameworkElement)view.FindName("JobProgressPanel"); |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: progress=(ProgressBar)view.FindName("JobProgressBar") |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: panel=(FrameworkElement)view.FindName("JobProgressPanel") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_current_point_wait_is_visible_with_panels_closed",panel.IsVisible&&progress.IsVisible&&progress.IsIndeterminate&&((TextBlock)view.FindName("JobProgressText")).Text.Contains("측정 응답 대기")) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("JobProgressText")).Text.Contains("측정 응답 대기") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("JobProgressText") |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_current_point_has_no_motion_confirmation_or_extra_command",confirms==0&&fake.Calls.SequenceEqual([EN_MANUAL_INSPECTION_UI_ACTION.Measure])) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.SequenceEqual([EN_MANUAL_INSPECTION_UI_ACTION.Measure]) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_wait_disables_reentry_and_keeps_stop_accessible",!((Button)view.FindName("MeasureCurrentButton")).IsEnabled&&((Button)view.FindName("StopButton")).IsEnabled) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MeasureCurrentButton") |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StopButton") |
| 130 | assignment | 값을 대상에 대입합니다: Interval=TimeSpan.FromMilliseconds(10) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer(DispatcherPriority.Input){Interval=TimeSpan.FromMilliseconds(10)} |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(10) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heartbeat.Start() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.StartNew() |
| 130 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: heartbeat.Tick+=(_,_)=>pulses++ |
| 130 | local-declaration | 지역 변수를 선언합니다: var pulses=0; |
| 130 | local-declaration | 지역 변수를 선언합니다: var heartbeat=new DispatcherTimer(DispatcherPriority.Input){Interval=TimeSpan.FromMilliseconds(10)}; |
| 130 | local-declaration | 지역 변수를 선언합니다: var timer=Stopwatch.StartNew(); |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: pulses=0 |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: heartbeat=new DispatcherTimer(DispatcherPriority.Input){Interval=TimeSpan.FromMilliseconds(10)} |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: timer=Stopwatch.StartNew() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(2) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heartbeat.Stop() |
| 131 | while | 조건을 먼저 확인하며 반복합니다: while (timer.ElapsedMilliseconds<140) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_ui_dispatcher_heartbeat_runs_during_fake_async_wait",pulses>=3,pulses) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("StopButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StopButton") |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_stop_cleanup_remains_busy_and_indeterminate",panel.IsVisible&&progress.IsIndeterminate&&((TextBlock)view.FindName("JobProgressText")).Text.Contains("정리")&&!((Button)view.FindName("MeasureCurrentButton")… |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("JobProgressText")).Text.Contains("정리") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("JobProgressText") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MeasureCurrentButton") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.CleanupFinish.TrySetResult() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.StartNew() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_requests") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(2) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 135 | local-declaration | 지역 변수를 선언합니다: var cleanup=Stopwatch.StartNew(); |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: cleanup=Stopwatch.StartNew() |
| 135 | while | 조건을 먼저 확인하며 반복합니다: while ((fake.Snapshot.IsBusy&#124;&#124;Field<int>(view,"_requests")>0)&&cleanup.ElapsedMilliseconds<1500) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_progress_clears_only_after_cleanup",!panel.IsVisible&&!progress.IsIndeterminate&&!fake.Snapshot.IsBusy&&Field<int>(view,"_requests")==0) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_requests") |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_stop_uses_existing_single_stop_action",fake.Calls.Count(action=>action==EN_MANUAL_INSPECTION_UI_ACTION.Stop)==1) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Count(action=>action==EN_MANUAL_INSPECTION_UI_ACTION.Stop) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{type="fake-asynchronous-current-measure",heartbeatPulses=pulses,confirmedDialogs=confirms,sourceCount=80,noDeviceLatencyClaim=true}) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.CleanupFinish.TrySetResult() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.MeasurementFinish.TrySetResult() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 140 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunDelayedCurrentPointChecks"]
 N0["L121 try"]
 M -->|포함| N0
 N1["L131 while"]
 N0 -->|포함| N1
 N2["L135 while"]
 N0 -->|포함| N2
 N3["L140 finally"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunProgressLayouts` · L143–167

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:143–167](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L143-L167)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunProgressLayouts(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:252:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 147 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 147 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 147 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 147 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 147 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | view.FindName | unresolved | None |
| 150 | view.FindName | unresolved | None |
| 150 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | view.FindName | unresolved | None |
| 151 | view.FindName | unresolved | None |
| 151 | view.FindName | unresolved | None |
| 151 | view.FindName | unresolved | None |
| 152 | panel.TransformToAncestor(toolbar).TransformBounds | unresolved | None |
| 152 | panel.TransformToAncestor | unresolved | None |
| 152 | new Rect | unresolved | None |
| 153 | Test | candidate | OverloadResolutionFailure |
| 154 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | ResourceColor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | view.FindName | unresolved | None |
| 155 | Render | candidate | OverloadResolutionFailure |
| 155 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 156 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 156 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | Test | candidate | OverloadResolutionFailure |
| 157 | ((TextBlock)view.FindName("JobProgressText")).Text.Contains | unresolved | None |
| 157 | view.FindName | unresolved | None |
| 158 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 158 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | Test | candidate | OverloadResolutionFailure |
| 159 | ((TextBlock)view.FindName("JobProgressText")).Text.Contains | unresolved | None |
| 159 | view.FindName | unresolved | None |
| 159 | ((TextBlock)view.FindName("JobProgressText")).Text.Contains | unresolved | None |
| 159 | view.FindName | unresolved | None |
| 160 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 160 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | Test | candidate | OverloadResolutionFailure |
| 161 | view.FindName | unresolved | None |
| 162 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 162 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | Test | candidate | OverloadResolutionFailure |
| 163 | ((TextBlock)view.FindName("JobProgressText")).Text.Contains | unresolved | None |
| 163 | view.FindName | unresolved | None |
| 164 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 165 | window.Close | unresolved | None |
| 165 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 145 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Dark","Light"}) |
| 147 | assignment | 값을 대상에 대입합니다: IsSimulation=true |
| 147 | assignment | 값을 대상에 대입합니다: IsBusy=true |
| 147 | assignment | 값을 대상에 대입합니다: ProgressStage="MEASURING" |
| 147 | assignment | 값을 대상에 대입합니다: ProgressText="측정 응답 대기" |
| 147 | assignment | 값을 대상에 대입합니다: IsProgressIndeterminate=true |
| 147 | assignment | 값을 대상에 대입합니다: CompletedCount=0 |
| 147 | assignment | 값을 대상에 대입합니다: TotalCount=1 |
| 147 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(80) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view,theme=="Dark"?1120:1490,theme=="Dark"?560:900) |
| 147 | conditional-expression | 조건에 따라 결과식을 선택합니다: theme=="Dark"?1120:1490 |
| 147 | conditional-expression | 조건에 따라 결과식을 선택합니다: theme=="Dark"?560:900 |
| 147 | local-declaration | 지역 변수를 선언합니다: var state=Snapshot(80) with{IsSimulation=true,IsBusy=true,ProgressStage="MEASURING",ProgressText="측정 응답 대기",IsProgressIndeterminate=true,CompletedCount=0,TotalCount=1}; |
| 147 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 147 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 147 | local-declaration | 지역 변수를 선언합니다: var window=HostRepresentativeView(view,theme=="Dark"?1120:1490,theme=="Dark"?560:900); |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: state=Snapshot(80) with{IsSimulation=true,IsBusy=true,ProgressStage="MEASURING",ProgressText="측정 응답 대기",IsProgressIndeterminate=true,CompletedCount=0,TotalCount=1} |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: window=HostRepresentativeView(view,theme=="Dark"?1120:1490,theme=="Dark"?560:900) |
| 148 | try | 예외 처리 범위입니다: try |
| 150 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("InspectorSection")).IsExpanded=false |
| 150 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("LeftInspectorSection")).IsExpanded=false |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftInspectorSection") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("JobProgressBar") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("JobProgressPanel") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ToolbarPanel") |
| 151 | local-declaration | 지역 변수를 선언합니다: var bar=(ProgressBar)view.FindName("JobProgressBar"); |
| 151 | local-declaration | 지역 변수를 선언합니다: var panel=(FrameworkElement)view.FindName("JobProgressPanel"); |
| 151 | local-declaration | 지역 변수를 선언합니다: var map=(CManualInspectionMapControl)view.FindName("PositionMap"); |
| 151 | local-declaration | 지역 변수를 선언합니다: var toolbar=(FrameworkElement)view.FindName("ToolbarPanel"); |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: bar=(ProgressBar)view.FindName("JobProgressBar") |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: panel=(FrameworkElement)view.FindName("JobProgressPanel") |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: map=(CManualInspectionMapControl)view.FindName("PositionMap") |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: toolbar=(FrameworkElement)view.FindName("ToolbarPanel") |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.TransformToAncestor(toolbar).TransformBounds(new Rect(panel.RenderSize)) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.TransformToAncestor(toolbar) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(panel.RenderSize) |
| 152 | local-declaration | 지역 변수를 선언합니다: var bounds=panel.TransformToAncestor(toolbar).TransformBounds(new Rect(panel.RenderSize)); |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: bounds=panel.TransformToAncestor(toolbar).TransformBounds(new Rect(panel.RenderSize)) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_toolbar_progress_fits_without_overlay_"+theme,panel.IsVisible&&bounds.Top>=-1&&bounds.Bottom<=toolbar.ActualHeight+1&&bounds.Left>=-1&&bounds.Right<=toolbar.ActualWidth+1&&map.ActualWidth>=350&&map.Actu… |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_theme_and_no_external_scroll_preserved_"+theme,ResourceColor("PanelBackgroundBrush")== (theme=="Dark"?"#FF20262D":"#FFFFFFFF")&&((ScrollViewer)view.FindName("WorkspaceScroll")).ComputedVerticalScrollBar… |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResourceColor("PanelBackgroundBrush") |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 154 | conditional-expression | 조건에 따라 결과식을 선택합니다: theme=="Dark"?"#FF20262D":"#FFFFFFFF" |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"progress-wait-"+theme.ToLowerInvariant()+".png") |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 156 | assignment | 값을 대상에 대입합니다: Version=8 |
| 156 | assignment | 값을 대상에 대입합니다: TotalCount=10 |
| 156 | assignment | 값을 대상에 대입합니다: CompletedCount=4 |
| 156 | assignment | 값을 대상에 대입합니다: IsProgressIndeterminate=false |
| 156 | assignment | 값을 대상에 대입합니다: ProgressText="측정 중" |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=8,TotalCount=10,CompletedCount=4,IsProgressIndeterminate=false,ProgressText="측정 중"}) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_batch_uses_real_completed_count_"+theme,!bar.IsIndeterminate&&bar.Value==40&&((TextBlock)view.FindName("JobProgressText")).Text.Contains("4/10")) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("JobProgressText")).Text.Contains("4/10") |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("JobProgressText") |
| 158 | assignment | 값을 대상에 대입합니다: Version=9 |
| 158 | assignment | 값을 대상에 대입합니다: ProgressStage="SAVING" |
| 158 | assignment | 값을 대상에 대입합니다: ProgressText="CSV 저장 중" |
| 158 | assignment | 값을 대상에 대입합니다: IsProgressIndeterminate=true |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=9,ProgressStage="SAVING",ProgressText="CSV 저장 중",IsProgressIndeterminate=true}) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_file_wait_does_not_reuse_old_operation_counts_"+theme,bar.IsIndeterminate&&((TextBlock)view.FindName("JobProgressText")).Text.Contains("CSV 저장 중")&&!((TextBlock)view.FindName("JobProgressText")).Text.Co… |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("JobProgressText")).Text.Contains("CSV 저장 중") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("JobProgressText") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("JobProgressText")).Text.Contains("/") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("JobProgressText") |
| 160 | assignment | 값을 대상에 대입합니다: Version=10 |
| 160 | assignment | 값을 대상에 대입합니다: IsBusy=false |
| 160 | assignment | 값을 대상에 대입합니다: ProgressStage="IDLE" |
| 160 | assignment | 값을 대상에 대입합니다: ProgressText="" |
| 160 | assignment | 값을 대상에 대입합니다: IsProgressIndeterminate=false |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=10,IsBusy=false,ProgressStage="IDLE",ProgressText="",IsProgressIndeterminate=false}) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_idle_hides_busy_indicator_and_restores_status_"+theme,!panel.IsVisible&&((TextBlock)view.FindName("StatusText")).IsVisible&&!bar.IsIndeterminate) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StatusText") |
| 162 | assignment | 값을 대상에 대입합니다: Version=11 |
| 162 | assignment | 값을 대상에 대입합니다: ProgressStage="IDLE" |
| 162 | assignment | 값을 대상에 대입합니다: ProgressText="" |
| 162 | assignment | 값을 대상에 대입합니다: TotalCount=0 |
| 162 | assignment | 값을 대상에 대입합니다: IsProgressIndeterminate=false |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=11,ProgressStage="IDLE",ProgressText="",TotalCount=0,IsProgressIndeterminate=false}) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_legacy_busy_snapshot_uses_indeterminate_fallback_"+theme,bar.IsIndeterminate&&((TextBlock)view.FindName("JobProgressText")).Text.Contains("처리 중")) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("JobProgressText")).Text.Contains("처리 중") |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("JobProgressText") |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{theme,map.ActualWidth,map.ActualHeight,toolbarHeight=toolbar.ActualHeight}) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 165 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunProgressLayouts"]
 N0["L145 foreach"]
 M -->|포함| N0
 N1["L148 try"]
 N0 -->|포함| N1
 N2["L165 finally"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunExistingMapLayoutChecks` · L169–177

[tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:169–177](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L169-L177)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunExistingMapLayoutChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:252:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 171 | new CManualInspectionMapControl | resolved | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() · Drilling.UI/Views/CManualInspectionMapControl.cs:192 |
| 172 | map.Measure | unresolved | None |
| 172 | new Size | unresolved | None |
| 172 | map.Arrange | unresolved | None |
| 172 | new Rect | unresolved | None |
| 173 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | new Size | unresolved | None |
| 174 | new FrameworkElementFactory | unresolved | None |
| 174 | border.SetValue | unresolved | None |
| 174 | border.SetValue | unresolved | None |
| 175 | new ControlTemplate | unresolved | None |
| 175 | map.ApplyTemplate | unresolved | None |
| 175 | map.Measure | unresolved | None |
| 175 | new Size | unresolved | None |
| 175 | map.Arrange | unresolved | None |
| 175 | new Rect | unresolved | None |
| 176 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 176 | VisualTreeHelper.GetChildrenCount | unresolved | None |
| 176 | VisualTreeHelper.GetChild | unresolved | None |
| 176 | new Size | unresolved | None |
| 176 | new Size | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionMapControl() |
| 171 | local-declaration | 지역 변수를 선언합니다: var map=new CManualInspectionMapControl(); |
| 171 | variable-initializer | 변수의 초기값을 지정합니다: map=new CManualInspectionMapControl() |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Measure(new Size(300,200)) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(300,200) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Arrange(new Rect(0,0,300,200)) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0,0,300,200) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_original_map_preserves_minheight_and_stretch",map.DesiredSize.Height>=map.MinHeight&&map.RenderSize==new Size(300,200)) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(300,200) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FrameworkElementFactory(typeof(Border)) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: border.SetValue(FrameworkElement.WidthProperty,73d) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: border.SetValue(FrameworkElement.HeightProperty,42d) |
| 174 | local-declaration | 지역 변수를 선언합니다: var border=new FrameworkElementFactory(typeof(Border)); |
| 174 | variable-initializer | 변수의 초기값을 지정합니다: border=new FrameworkElementFactory(typeof(Border)) |
| 175 | assignment | 값을 대상에 대입합니다: map.Template=new ControlTemplate(typeof(CManualInspectionMapControl)){VisualTree=border} |
| 175 | assignment | 값을 대상에 대입합니다: VisualTree=border |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ControlTemplate(typeof(CManualInspectionMapControl)){VisualTree=border} |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ApplyTemplate() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Measure(new Size(300,200)) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(300,200) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Arrange(new Rect(0,0,300,200)) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0,0,300,200) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("performance_original_map_preserves_optional_template_measure_and_child",VisualTreeHelper.GetChildrenCount(map)==1&&VisualTreeHelper.GetChild(map,0) is Border template&&template.DesiredSize==new Size(73,42)&&map.Des… |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualTreeHelper.GetChildrenCount(map) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualTreeHelper.GetChild(map,0) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(73,42) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(300,200) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
