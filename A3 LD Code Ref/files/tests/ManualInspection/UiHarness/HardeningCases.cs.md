# tests/ManualInspection/UiHarness/HardeningCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 9a339a0c2820bad73fdd4188af73578d39be9d12fbe89d8ec726b057bef7a1d9 |
| 파일 분류 | code |
| 원본 크기/행 | 10,568 bytes / 118 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/HardeningCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/009d032545f39bdf2447.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 7–118 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Hardening | MethodDeclaration | L9–117 | int Program.Hardening() |
| ClickScatter | LocalFunctionStatement | L26–27 | void ClickScatter(Drilling.UI.Views.CManualInspectionUiPoint, bool) |
| Visible | LocalFunctionStatement | L28–28 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Visible() |
| Execute | LocalFunctionStatement | L29–30 | void Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest) |
| Refresh | LocalFunctionStatement | L31–31 | void Refresh() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `Hardening` · L9–117

[tests/ManualInspection/UiHarness/HardeningCases.cs:9–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/HardeningCases.cs#L9-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Hardening() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/HardeningCases.cs:126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 16 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 17 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | new Window | unresolved | None |
| 20 | window.Show | unresolved | None |
| 20 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | view.FindName | unresolved | None |
| 22 | view.FindName | unresolved | None |
| 23 | fake.Snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 24 | fake.Snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 25 | fake.Snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 33 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Visible().Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 34 | Visible | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | ClickScatter | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Visible().Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 36 | Visible | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 38 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | ClickScatter | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | ClickScatter | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Visible().Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 44 | Visible | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 44 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Invoke | candidate | OverloadResolutionFailure |
| 47 | new RoutedEventArgs | unresolved | None |
| 48 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 49 | Test | candidate | OverloadResolutionFailure |
| 49 | view.FindName | unresolved | None |
| 50 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 51 | fake.Snapshot.Points.Select(p => p.Key == first.Key ? p with { Source = "IMPORTED" } : p).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 51 | fake.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 51 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | ((TextBlock)view.FindName("ReferenceText")).Text.Contains | unresolved | None |
| 53 | view.FindName | unresolved | None |
| 55 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 55 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | ((TextBlock)view.FindName("MessageText")).Text.Contains | unresolved | None |
| 56 | view.FindName | unresolved | None |
| 57 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 57 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | view.FindName | unresolved | None |
| 60 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 60 | new CManualInspectionUiCandidateRow | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow.CManualInspectionUiCandidateRow() · Drilling.UI/Views/CManualInspectionUiContract.cs:129 |
| 60 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Execute | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 64 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Execute | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 68 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 72 | Execute | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 72 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Execute | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 77 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 78 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Execute | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 85 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Execute | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 94 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 96 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Execute | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 99 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Execute | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 101 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 102 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | view.FindName | unresolved | None |
| 105 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 105 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | view.FindName | unresolved | None |
| 107 | Render | candidate | OverloadResolutionFailure |
| 108 | window.Close | unresolved | None |
| 108 | _application.Shutdown | unresolved | None |
| 110 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | ex.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 114 | File.WriteAllText | unresolved | None |
| 114 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 114 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks>>(<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks>, System.Text.Json.JsonSerializerOptions?) |
| 114 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 115 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 115 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures>>(<anonymous type: bool passed,  tests, int failures>, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | try | 예외 처리 범위입니다: try |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 14 | assignment | 값을 대상에 대입합니다: Message = "이전 자료를 불러왔습니다." |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240) |
| 14 | local-declaration | 지역 변수를 선언합니다: var initial = Snapshot(240) with { Message = "이전 자료를 불러왔습니다." }; |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: initial = Snapshot(240) with { Message = "이전 자료를 불러왔습니다." } |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(initial) |
| 15 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(initial); |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(initial) |
| 16 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 16 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting = (_, _, _) => true |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => true } |
| 16 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => true }; |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => true } |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "CELL") |
| 18 | assignment | 값을 대상에 대입합니다: Width = 1120 |
| 18 | assignment | 값을 대상에 대입합니다: Height = 720 |
| 18 | assignment | 값을 대상에 대입합니다: Content = view |
| 18 | assignment | 값을 대상에 대입합니다: Left = -20000 |
| 18 | assignment | 값을 대상에 대입합니다: Top = -20000 |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window { Width = 1120, Height = 720, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 18 | local-declaration | 지역 변수를 선언합니다: var window = new Window { Width = 1120, Height = 720, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None }; |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: window = new Window { Width = 1120, Height = 720, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 19 | assignment | 값을 대상에 대입합니다: ShowInTaskbar = false |
| 19 | assignment | 값을 대상에 대입합니다: ShowActivated = false |
| 19 | assignment | 값을 대상에 대입합니다: WindowStyle = WindowStyle.None |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 21 | local-declaration | 지역 변수를 선언합니다: var map = (CManualInspectionMapControl)view.FindName("PositionMap"); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: map = (CManualInspectionMapControl)view.FindName("PositionMap") |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 22 | local-declaration | 지역 변수를 선언합니다: var scatter = (CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: scatter = (CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.First(p => p.CellNo == 1 && p.HeadNo == 1 && p.CanCopyAsReference && !p.IsProxy) |
| 23 | local-declaration | 지역 변수를 선언합니다: var first = fake.Snapshot.Points.First(p => p.CellNo == 1 && p.HeadNo == 1 && p.CanCopyAsReference && !p.IsProxy); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: first = fake.Snapshot.Points.First(p => p.CellNo == 1 && p.HeadNo == 1 && p.CanCopyAsReference && !p.IsProxy) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.First(p => p.CellNo == 1 && p.HeadNo == 2 && p.CanCopyAsReference && !p.IsProxy) |
| 24 | local-declaration | 지역 변수를 선언합니다: var target = fake.Snapshot.Points.First(p => p.CellNo == 1 && p.HeadNo == 2 && p.CanCopyAsReference && !p.IsProxy); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: target = fake.Snapshot.Points.First(p => p.CellNo == 1 && p.HeadNo == 2 && p.CanCopyAsReference && !p.IsProxy) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.First(p => p.CellNo == 2 && p.HeadNo == 1 && p.CanCopyAsReference && !p.IsProxy) |
| 25 | local-declaration | 지역 변수를 선언합니다: var another = fake.Snapshot.Points.First(p => p.CellNo == 2 && p.HeadNo == 1 && p.CanCopyAsReference && !p.IsProxy); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: another = fake.Snapshot.Points.First(p => p.CellNo == 2 && p.HeadNo == 1 && p.CanCopyAsReference && !p.IsProxy) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_head", 1) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "NG") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_source", "CORRECTION_BASED") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_query", "not-a-point") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("hidden_scatter_target_is_outside_current_map_filters", !Visible().Any(p => p.Key == target.Key) && scatter.Metrics.Total == 80) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Visible().Any(p => p.Key == target.Key) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Visible() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickScatter(target) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Visible().Any(p => p.Key == target.Key) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Visible() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("same_cell_scatter_click_reveals_hidden_head_judge_source_search_target", Visible().Any(p => p.Key == target.Key) && Field<string>(view, "_query") == "" && Field<string>(view, "_judge") == "ALL" && Field<string>(vie… |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view, "_query") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view, "_judge") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view, "_source") |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_click_selects_target_without_device_request", Field<HashSet<string>>(view, "_selected").SetEquals([target.Key]) && fake.Calls.Count == 0) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals([target.Key]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_head", 2) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickScatter(target) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("already_visible_scatter_click_preserves_useful_filter", Field<int>(view, "_head") == 2) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view, "_head") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "HEAD") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterHead", 1) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickScatter(another, true) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view, "_cell") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cross_cell_scatter_focus_reveals_cell_and_preserves_ctrl_selection", Field<int>(view, "_cell") == 2 && Visible().Any(p => p.Key == another.Key) && Field<HashSet<string>>(view, "_selected").SetEquals([target.Key, an… |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Visible().Any(p => p.Key == another.Key) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Visible() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals([target.Key, another.Key]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 1) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_head", 0) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_focusKey", first.Key) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetReference_Click", view, new RoutedEventArgs()) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([target.Key], target.Key)) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([target.Key], target.Key) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("direct_reference_enables_copy_to_other_selected_point", ((Button)view.FindName("CopyReferenceButton")).IsEnabled) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CopyReferenceButton") |
| 50 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, Points = fake.Snapshot.Points.Select(p => p.Key == first.Key ? p with { Source = "IMPORTED" } : p).ToArray() }) |
| 51 | assignment | 값을 대상에 대입합니다: Points = fake.Snapshot.Points.Select(p => p.Key == first.Key ? p with { Source = "IMPORTED" } : p).ToArray() |
| 51 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select(p => p.Key == first.Key ? p with { Source = "IMPORTED" } : p).ToArray() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select(p => p.Key == first.Key ? p with { Source = "IMPORTED" } : p) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 51 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key == first.Key ? p with { Source = "IMPORTED" } : p |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view, "_representativeKey") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("external_source_change_keeps_selected_representative_with_updated_value_eligibility", Field<string?>(view, "_representativeKey") == first.Key && ((TextBlock)view.FindName("ReferenceText")).Text.Contains(first.Key)) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("ReferenceText")).Text.Contains(first.Key) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ReferenceText") |
| 55 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 55 | assignment | 값을 대상에 대입합니다: IsReadOnly = true |
| 55 | assignment | 값을 대상에 대입합니다: Message = "" |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, IsReadOnly = true, Message = "" }) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("legacy_readonly_flag_does_not_show_readonly_mode", !((TextBlock)view.FindName("MessageText")).Text.Contains("조회 전용")) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("MessageText")).Text.Contains("조회 전용") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MessageText") |
| 57 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 57 | assignment | 값을 대상에 대입합니다: IsReadOnly = false |
| 57 | assignment | 값을 대상에 대입합니다: Message = "" |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, IsReadOnly = false, Message = "" }) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("read_only_recovery_clears_old_notice", ((TextBlock)view.FindName("MessageText")).Visibility == Visibility.Collapsed) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MessageText") |
| 60 | assignment | 값을 대상에 대입합니다: CanApply=true |
| 60 | assignment | 값을 대상에 대입합니다: ValidationPassed=true |
| 60 | assignment | 값을 대상에 대입합니다: CandidateStatus="VALIDATED" |
| 60 | assignment | 값을 대상에 대입합니다: CandidateRows=[new CManualInspectionUiCandidateRow{Key=target.Key,Source="MEASURED",FinalXUm=1}] |
| 60 | assignment | 값을 대상에 대입합니다: Key=target.Key |
| 60 | assignment | 값을 대상에 대입합니다: Source="MEASURED" |
| 60 | assignment | 값을 대상에 대입합니다: FinalXUm=1 |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { CanApply=true,ValidationPassed=true,CandidateStatus="VALIDATED",CandidateRows=[new CManualInspectionUiCandidateRow{Key=target.Key,Source="MEASURED",FinalXUm=1}] }) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiCandidateRow{Key=target.Key,Source="MEASURED",FinalXUm=1} |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 61 | local-declaration | 지역 변수를 선언합니다: var before = fake.Calls.Count; |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: before = fake.Calls.Count |
| 62 | local-declaration | 지역 변수를 선언합니다: var version = fake.Snapshot.Version; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: version = fake.Snapshot.Version |
| 63 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (_, _, _) => false |
| 64 | assignment | 값을 대상에 대입합니다: ExpectedVersion=fake.Snapshot.Version |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.Apply,new(){ExpectedVersion=fake.Snapshot.Version}) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){ExpectedVersion=fake.Snapshot.Version} |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("apply_confirmation_cancel_dispatches_nothing", fake.Calls.Count == before) |
| 66 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 67 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (_, _, _) => true |
| 68 | assignment | 값을 대상에 대입합니다: ExpectedVersion=fake.Snapshot.Version |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.Apply,new(){ExpectedVersion=fake.Snapshot.Version}) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){ExpectedVersion=fake.Snapshot.Version} |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("apply_confirmation_accept_dispatches_one_current_request", fake.Calls.Count == before&&fake.Snapshot.Version==version) |
| 70 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 71 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (_, _, _) => throw new InvalidOperationException("synthetic confirmation failure") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("synthetic confirmation failure") |
| 71 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("synthetic confirmation failure") |
| 72 | assignment | 값을 대상에 대입합니다: ExpectedVersion=fake.Snapshot.Version |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.Apply,new(){ExpectedVersion=fake.Snapshot.Version}) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){ExpectedVersion=fake.Snapshot.Version} |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("apply_confirmation_failure_keeps_model_and_version", fake.Calls.Count==before&&fake.Snapshot.Version == version) |
| 74 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (_, _, _) => true |
| 75 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 76 | assignment | 값을 대상에 대입합니다: ExpectedVersion = fake.Snapshot.Version - 1 |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, new() { ExpectedVersion = fake.Snapshot.Version - 1 }) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ExpectedVersion = fake.Snapshot.Version - 1 } |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("common_request_gate_rejects_stale_copy", fake.Calls.Count == before) |
| 78 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 78 | assignment | 값을 대상에 대입합니다: IsReadOnly = true |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, IsReadOnly = true }) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 79 | foreach | 컬렉션 요소를 순회합니다: foreach (var action in new[] { EN_MANUAL_INSPECTION_UI_ACTION.Move, EN_MANUAL_INSPECTION_UI_ACTION.Measure, EN_MANUAL_INSPECTION_UI_ACTION.Apply, EN_MANUAL_INSPECTION_UI_ACTION.CopyReference, EN_MANUAL_INSPECTION_UI_ACTION.UpdateL |
| 83 | assignment | 값을 대상에 대입합니다: ExpectedVersion = fake.Snapshot.Version |
| 83 | assignment | 값을 대상에 대입합니다: Keys = [target.Key] |
| 83 | assignment | 값을 대상에 대입합니다: FocusKey = target.Key |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(action, new() { ExpectedVersion = fake.Snapshot.Version, Keys = [target.Key], FocusKey = target.Key, ReferenceKey=action==EN_MANUAL_INSPECTION_UI_ACTION.CopyReference?first.Key:null,Reason="현재 대표값 · 기존 조회 전용 플래그의… |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ExpectedVersion = fake.Snapshot.Version, Keys = [target.Key], FocusKey = target.Key, ReferenceKey=action==EN_MANUAL_INSPECTION_UI_ACTION.CopyReference?first.Key:null,Reason="현재 대표값 · 기존 조회 전용 플래그의 편집 허용 확인" } |
| 84 | assignment | 값을 대상에 대입합니다: ReferenceKey=action==EN_MANUAL_INSPECTION_UI_ACTION.CopyReference?first.Key:null |
| 84 | assignment | 값을 대상에 대입합니다: Reason="현재 대표값 · 기존 조회 전용 플래그의 편집 허용 확인" |
| 84 | conditional-expression | 조건에 따라 결과식을 선택합니다: action==EN_MANUAL_INSPECTION_UI_ACTION.CopyReference?first.Key:null |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("legacy_readonly_still_respects_replacement_policy_" + action, action is EN_MANUAL_INSPECTION_UI_ACTION.Apply or EN_MANUAL_INSPECTION_UI_ACTION.CopyReference ? fake.Calls.Count==before : fake.Calls.Count == before +… |
| 85 | conditional-expression | 조건에 따라 결과식을 선택합니다: action is EN_MANUAL_INSPECTION_UI_ACTION.Apply or EN_MANUAL_INSPECTION_UI_ACTION.CopyReference ? fake.Calls.Count==before : fake.Calls.Count == before + 1 |
| 86 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 88 | foreach | 컬렉션 요소를 순회합니다: foreach (var action in new[] { EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint, EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv, EN_MANUAL_INSPECTION_UI_ACTION.ExportSession, EN_MANUAL_INSPECTION_UI_ACTION.Refresh, EN_MANUAL_INSPECTION_UI_ACTIO |
| 92 | assignment | 값을 대상에 대입합니다: before = fake.Calls.Count |
| 93 | assignment | 값을 대상에 대입합니다: ExpectedVersion = fake.Snapshot.Version |
| 93 | assignment | 값을 대상에 대입합니다: Keys = [target.Key] |
| 93 | assignment | 값을 대상에 대입합니다: FocusKey = target.Key |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(action, new() { ExpectedVersion = fake.Snapshot.Version, Keys = [target.Key], FocusKey = target.Key }) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ExpectedVersion = fake.Snapshot.Version, Keys = [target.Key], FocusKey = target.Key } |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("read_only_allows_non_device_action_" + action, fake.Calls.Count == before + 1 && fake.Calls[^1].Action == action) |
| 96 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 96 | assignment | 값을 대상에 대입합니다: IsBusy = true |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, IsBusy = true }) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 97 | assignment | 값을 대상에 대입합니다: before = fake.Calls.Count |
| 98 | assignment | 값을 대상에 대입합니다: ExpectedVersion = fake.Snapshot.Version |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint, new() { ExpectedVersion = fake.Snapshot.Version }) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ExpectedVersion = fake.Snapshot.Version } |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("busy_request_gate_keeps_showpoint_disabled", fake.Calls.Count == before) |
| 100 | assignment | 값을 대상에 대입합니다: ExpectedVersion = -1 |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.Stop, new() { ExpectedVersion = -1 }) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ExpectedVersion = -1 } |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("stop_bypasses_busy_readonly_and_stale_guards", fake.Calls.Count == before + 1 && fake.Calls[^1].Action == EN_MANUAL_INSPECTION_UI_ACTION.Stop) |
| 102 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 102 | assignment | 값을 대상에 대입합니다: IsBusy = false |
| 102 | assignment | 값을 대상에 대입합니다: IsReadOnly = false |
| 102 | assignment | 값을 대상에 대입합니다: Message = "이전 작업 메시지" |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, IsBusy = false, IsReadOnly = false, Message = "이전 작업 메시지" }) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ShowMessage", "현재 입력 확인 오류") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("local_validation_message_survives_same_snapshot_refresh", ((TextBlock)view.FindName("MessageText")).Text == "현재 입력 확인 오류") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MessageText") |
| 105 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 105 | assignment | 값을 대상에 대입합니다: Message = "새 자료를 확인했습니다." |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, Message = "새 자료를 확인했습니다." }) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("new_snapshot_replaces_old_local_notice", ((TextBlock)view.FindName("MessageText")).Text == "새 자료를 확인했습니다.") |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MessageText") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "hardening-dark.png") |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Shutdown() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("unhandled_ui_hardening_failure", false, ex.ToString()) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ex.ToString() |
| 110 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 111 | local-declaration | 지역 변수를 선언합니다: var result = new { schemaVersion = "a3-manual-inspection-ui-hardening/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Actual WPF view and current themes with a request-recording fake controller. N |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: result = new { schemaVersion = "a3-manual-inspection-ui-hardening/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Actual WPF view and current themes with a request-recording fake controller. No eq |
| 114 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output, "ui-hardening-results.json"), JsonSerializer.Serialize(result, new JsonSerializerOptions { WriteIndented = true })) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output, "ui-hardening-results.json") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(result, new JsonSerializerOptions { WriteIndented = true }) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine(JsonSerializer.Serialize(new { result.passed, result.tests, result.failures })) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { result.passed, result.tests, result.failures }) |
| 116 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures == 0 ? 0 : 1 |
| 116 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Hardening"]
 N0["L11 try"]
 M -->|포함| N0
 N1["L79 foreach"]
 N0 -->|포함| N1
 N2["L88 foreach"]
 N0 -->|포함| N2
 N3["L110 catch"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ClickScatter` · L26–27

[tests/ManualInspection/UiHarness/HardeningCases.cs:26–27](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/HardeningCases.cs#L26-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ClickScatter(Drilling.UI.Views.CManualInspectionUiPoint, bool) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/HardeningCases.cs:126:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| additive | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 27 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Scatter_SelectionRequested", scatter, new CManualInspectionSelectionEventArgs([point.Key], point.Key, additive)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([point.Key], point.Key, additive) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Visible` · L28–28

[tests/ManualInspection/UiHarness/HardeningCases.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/HardeningCases.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Visible() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:tests/ManualInspection/UiHarness/HardeningCases.cs:126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 28 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_visible") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Execute` · L29–30

[tests/ManualInspection/UiHarness/HardeningCases.cs:29–30](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/HardeningCases.cs#L29-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/HardeningCases.cs:126:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 30 | ((Task)Invoke(view, "Execute", action, request)!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 30 | ((Task)Invoke(view, "Execute", action, request)!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 30 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view, "Execute", action, request)!).GetAwaiter().GetResult() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view, "Execute", action, request)!).GetAwaiter() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Execute", action, request) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Refresh` · L31–31

[tests/ManualInspection/UiHarness/HardeningCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/HardeningCases.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Refresh() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/HardeningCases.cs:126:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 31 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/HardeningCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
