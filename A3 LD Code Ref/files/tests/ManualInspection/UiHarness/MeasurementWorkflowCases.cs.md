# tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | fc8fdb96013ccad6eb09d458b3c25590d66c206fe1f9a2ec8185de9934e5f7bd |
| 파일 분류 | code |
| 원본 크기/행 | 13,166 bytes / 101 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/3e38924db1cc89df1546.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 9–101 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| MeasurementWorkflow | MethodDeclaration | L11–100 | int Program.MeasurementWorkflow() |
| Find | LocalFunctionStatement | L18–18 | T Find<T>(string) |
| Click | LocalFunctionStatement | L19–19 | void Click(string) |
| Under | LocalFunctionStatement | L20–21 | bool Under(DependencyObject, DependencyObject) |
| Color | LocalFunctionStatement | L24–24 | string Color(Drilling.UI.Views.CManualInspectionUiPoint, string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `MeasurementWorkflow` · L11–100

[tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:11–100](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L11-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.MeasurementWorkflow() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:192:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 16 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 17 | new Window | unresolved | None |
| 17 | window.Show | unresolved | None |
| 17 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Find<CManualInspectionMapControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Find<CManualInspectionScatterControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | view.FindName | unresolved | None |
| 25 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Color | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Color | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Color | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Color | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Color | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 36 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 38 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Find<DataGrid> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Under | candidate | OverloadResolutionFailure |
| 40 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Find<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Under | candidate | OverloadResolutionFailure |
| 40 | Find<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Find<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Under | candidate | OverloadResolutionFailure |
| 40 | Find<WrapPanel> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Find<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Find<TextBlock>("MapLegendText").Text.Contains | unresolved | None |
| 41 | Find<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Find<Expander>("WorkInfoSection").Header.ToString()!.Contains | unresolved | None |
| 41 | Find<Expander>("WorkInfoSection").Header.ToString | unresolved | None |
| 41 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | view.FindName | unresolved | None |
| 43 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 43 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | fake.Calls[^1].Request.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 47 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 47 | state.Points.Select(x=>x.Key==p.Key?zeroPoint:x).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 47 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 47 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Test | candidate | OverloadResolutionFailure |
| 48 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Find<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Find<TextBlock>("LastMeasurementText").Text.Contains | unresolved | None |
| 49 | Find<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | fake.Calls.All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.All<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>(System.Func<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request), bool>) |
| 50 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 50 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Test | candidate | OverloadResolutionFailure |
| 51 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 52 | fake.Snapshot.Points.Select(x=>x.Key==p.Key?x with{WorkingJudge="NG",WorkingXUm=25,WorkingYUm=-8}:x).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 52 | fake.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 52 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Test | candidate | OverloadResolutionFailure |
| 53 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Find<TextBlock>("LastMeasurementText").Text.Contains | unresolved | None |
| 53 | Find<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | new[]{"InitScopeCombo","InitCellCombo","InitHeadCombo"}.All | candidate | OverloadResolutionFailure |
| 57 | view.FindName | unresolved | None |
| 58 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | ((Task)Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.Move,new[]{p.Key},fake.Snapshot.Version,"P2P")!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 59 | ((Task)Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.Move,new[]{p.Key},fake.Snapshot.Version,"P2P")!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 59 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 61 | new CManualInspectionUiCandidateRow | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow.CManualInspectionUiCandidateRow() · Drilling.UI/Views/CManualInspectionUiContract.cs:129 |
| 61 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]})!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 63 | ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]})!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 63 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 64 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | view.FindName | unresolved | None |
| 66 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 66 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 67 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Test | candidate | OverloadResolutionFailure |
| 68 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Test | candidate | OverloadResolutionFailure |
| 69 | view.FindName | unresolved | None |
| 69 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | confirmedText.Contains | resolved | bool string.Contains(string) |
| 74 | confirmedText.Contains | resolved | bool string.Contains(string) |
| 76 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | fake.Calls[^1].Request.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 78 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 78 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Find<StackPanel> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Find<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Render | candidate | OverloadResolutionFailure |
| 85 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 86 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Find<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Find<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | plot.TransformToAncestor(chartViewport).TransformBounds | unresolved | None |
| 87 | plot.TransformToAncestor | unresolved | None |
| 87 | new Rect | unresolved | None |
| 87 | Rect.Intersect | unresolved | None |
| 87 | new Rect | unresolved | None |
| 88 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Find<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Render | candidate | OverloadResolutionFailure |
| 93 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 93 | window.Close | unresolved | None |
| 95 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | e.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 97 | files.ToDictionary | candidate | OverloadResolutionFailure |
| 97 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 97 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 97 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 97 | File.ReadAllBytes | unresolved | None |
| 97 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 99 | File.WriteAllText | unresolved | None |
| 99 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 99 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 99 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 99 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | try | 예외 처리 범위입니다: try |
| 15 | assignment | 값을 대상에 대입합니다: StageXmm=0 |
| 15 | assignment | 값을 대상에 대입합니다: StageYmm=0 |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Light") |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 15 | local-declaration | 지역 변수를 선언합니다: var state=Snapshot(240) with{StageXmm=0,StageYmm=0}; |
| 15 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 15 | local-declaration | 지역 변수를 선언합니다: var confirmations=0; |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: state=Snapshot(240) with{StageXmm=0,StageYmm=0} |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: confirmations=0 |
| 16 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 16 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(_,_,_)=>{confirmations++;return false;} |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirmations++;return false;}} |
| 16 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirmations++;return false;}}; |
| 16 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirmations++;return false;}} |
| 17 | assignment | 값을 대상에 대입합니다: Width=1490 |
| 17 | assignment | 값을 대상에 대입합니다: Height=900 |
| 17 | assignment | 값을 대상에 대입합니다: Content=view |
| 17 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 17 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 17 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 17 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 17 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=1490,Height=900,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 17 | local-declaration | 지역 변수를 선언합니다: var window=new Window{Width=1490,Height=900,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: window=new Window{Width=1490,Height=900,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<CManualInspectionMapControl>("PositionMap") |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<CManualInspectionScatterControl>("ScatterPlot") |
| 22 | local-declaration | 지역 변수를 선언합니다: var map=Find<CManualInspectionMapControl>("PositionMap"); |
| 22 | local-declaration | 지역 변수를 선언합니다: var plot=Find<CManualInspectionScatterControl>("ScatterPlot"); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: map=Find<CManualInspectionMapControl>("PositionMap") |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: plot=Find<CManualInspectionScatterControl>("ScatterPlot") |
| 23 | assignment | 값을 대상에 대입합니다: WorkingJudge="OK" |
| 23 | assignment | 값을 대상에 대입합니다: WorkingXUm=0 |
| 23 | assignment | 값을 대상에 대입합니다: WorkingYUm=0 |
| 23 | assignment | 값을 대상에 대입합니다: BaseXUm=0 |
| 23 | assignment | 값을 대상에 대입합니다: BaseYUm=0 |
| 23 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 23 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 23 | assignment | 값을 대상에 대입합니다: Source="MEASURED" |
| 23 | local-declaration | 지역 변수를 선언합니다: var p=state.Points[1] with{WorkingJudge="OK",WorkingXUm=0,WorkingYUm=0,BaseXUm=0,BaseYUm=0,HasAppliedOffset=true,IsProxy=false,Source="MEASURED"}; |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: p=state.Points[1] with{WorkingJudge="OK",WorkingXUm=0,WorkingYUm=0,BaseXUm=0,BaseYUm=0,HasAppliedOffset=true,IsProxy=false,Source="MEASURED"} |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_color_mode_is_fixed_measurement_level",view.FindName("ColorFilter") is null&&MeasurementMapMode(view)=="level") |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ColorFilter") |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_scatter_defaults_to_current_measurement_and_all_heads",!Field<bool>(view,"_scatterOriginal")&&Field<string>(view,"_scatterScope")=="HEAD"&&Field<int>(view,"_scatterHead")==0&&plot.DataKind=="WORKING") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view,"_scatterOriginal") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view,"_scatterScope") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_scatterHead") |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 28 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Light","Dark"}) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 31 | foreach | 컬렉션 요소를 순회합니다: foreach (var level in new[]{0d,7d,15d,25d}) |
| 32 | assignment | 값을 대상에 대입합니다: WorkingJudge="NG" |
| 32 | assignment | 값을 대상에 대입합니다: WorkingXUm=level |
| 32 | assignment | 값을 대상에 대입합니다: BaseXUm=level |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_ng_always_red_"+theme+"_"+level,Color(p with{WorkingJudge="NG",WorkingXUm=level,BaseXUm=level})=="#FFD16776") |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(p with{WorkingJudge="NG",WorkingXUm=level,BaseXUm=level}) |
| 33 | assignment | 값을 대상에 대입합니다: WorkingJudge="NG" |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_ng_red_in_judge_mode_"+theme,Color(p with{WorkingJudge="NG"},"judge")=="#FFD16776") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(p with{WorkingJudge="NG"},"judge") |
| 34 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 34 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 34 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 34 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_initialized_zero_is_gray_level_and_judge_"+theme,Color(p with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED"})=="#FFDBE4EA"&&Color(p with{IsMeasurementOffsetInitialized=true,WorkingJudge="UN… |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(p with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED"}) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(p with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED"},"judge") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_actual_zero_measurement_retains_normal_level_"+theme,Color(p)=="#FF2E9076"&&CManualInspectionDrawing.Level(p,state)==0&&p.HasMeasurementHistory) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(p) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(p,state) |
| 36 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 36 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_initialized_old_raw_does_not_reenable_history_"+theme,!(p with{IsMeasurementOffsetInitialized=true}).HasMeasurementHistory&&CManualInspectionDrawing.Level(p with{IsMeasurementOffsetInitialized=true},state)… |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(p with{IsMeasurementOffsetInitialized=true},state) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_measurement_table_is_compact",Find<DataGrid>("ResultGrid").MaxHeight<=150) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<DataGrid>("ResultGrid") |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_scatter_plot_is_compact",plot.Height<=190) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_filter_and_legend_are_in_left_inspector",Under(Find<Expander>("WorkInfoSection"),Find<ScrollViewer>("LeftInspectorScroll"))&&Under(Find<TextBlock>("FilterNoticeText"),Find<ScrollViewer>("LeftInspectorScrol… |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Under(Find<Expander>("WorkInfoSection"),Find<ScrollViewer>("LeftInspectorScroll")) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("WorkInfoSection") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<ScrollViewer>("LeftInspectorScroll") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Under(Find<TextBlock>("FilterNoticeText"),Find<ScrollViewer>("LeftInspectorScroll")) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("FilterNoticeText") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<ScrollViewer>("LeftInspectorScroll") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Under(Find<WrapPanel>("MapLegendItems"),Find<ScrollViewer>("LeftInspectorScroll")) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<WrapPanel>("MapLegendItems") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<ScrollViewer>("LeftInspectorScroll") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_source_markers_have_plain_language_explanation",Find<TextBlock>("MapLegendText").Text.Contains("초기화")&#124;&#124;Find<Expander>("WorkInfoSection").Header.ToString()!.Contains("범례")) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("MapLegendText").Text.Contains("초기화") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("MapLegendText") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("WorkInfoSection").Header.ToString()!.Contains("범례") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("WorkInfoSection").Header.ToString() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("WorkInfoSection") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_removed_applied_columns_are_not_visible",view.FindName("ResultOffsetColumn") is null) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultOffsetColumn") |
| 43 | assignment | 값을 대상에 대입합니다: Find<Expander>("InspectorSection").IsExpanded=true |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("InspectorSection") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([p.Key],p.Key)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([p.Key],p.Key) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("MeasureCurrentButton") |
| 44 | local-declaration | 지역 변수를 선언합니다: var before=fake.Calls.Count; |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: before=fake.Calls.Count |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_current_position_measure_button_dispatches_one_point_without_popup",fake.Calls.Count==before+1&&fake.Calls[^1].Action==EN_MANUAL_INSPECTION_UI_ACTION.Measure&&fake.Calls[^1].Request.Keys.SequenceEqual([p.K… |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[^1].Request.Keys.SequenceEqual([p.Key]) |
| 46 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 46 | assignment | 값을 대상에 대입합니다: WorkingXUm=0 |
| 46 | assignment | 값을 대상에 대입합니다: WorkingYUm=0 |
| 46 | local-declaration | 지역 변수를 선언합니다: var zeroPoint=p with{IsMeasurementOffsetInitialized=false,WorkingXUm=0,WorkingYUm=0}; |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: zeroPoint=p with{IsMeasurementOffsetInitialized=false,WorkingXUm=0,WorkingYUm=0} |
| 47 | assignment | 값을 대상에 대입합니다: Version=8 |
| 47 | assignment | 값을 대상에 대입합니다: MeasurementSequence=1 |
| 47 | assignment | 값을 대상에 대입합니다: LastMeasuredPointKey=p.Key |
| 47 | assignment | 값을 대상에 대입합니다: LastMeasurementText="Cell 1 / Head 2 / Shot 2 · OK · X +0.000 / Y +0.000 µm" |
| 47 | assignment | 값을 대상에 대입합니다: Points=state.Points.Select(x=>x.Key==p.Key?zeroPoint:x).ToArray() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=8,MeasurementSequence=1,LastMeasuredPointKey=p.Key,LastMeasurementText="Cell 1 / Head 2 / Shot 2 · OK · X +0.000 / Y +0.000 µm",Points=state.Points.Select(x=>x.Key==p.Key?zeroPoint:x).ToAr… |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(x=>x.Key==p.Key?zeroPoint:x).ToArray() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(x=>x.Key==p.Key?zeroPoint:x) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 47 | conditional-expression | 조건에 따라 결과식을 선택합니다: x.Key==p.Key?zeroPoint:x |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_new_measurement_opens_inspector_and_focuses_measured_point",Find<Expander>("InspectorSection").IsExpanded&&Field<string?>(view,"_focusKey")==p.Key) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("InspectorSection") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view,"_focusKey") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_right_side_shows_fresh_measurement_result_without_correction",Find<TextBlock>("LastMeasurementText").Text==fake.Snapshot.LastMeasurementText&&Find<TextBlock>("LastMeasurementText").Text.Contains("+0.000")&… |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("LastMeasurementText") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("LastMeasurementText").Text.Contains("+0.000") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("LastMeasurementText") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.All(x=>x.Action!=EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 50 | assignment | 값을 대상에 대입합니다: Find<Expander>("InspectorSection").IsExpanded=false |
| 50 | assignment | 값을 대상에 대입합니다: Version=9 |
| 50 | assignment | 값을 대상에 대입합니다: Message="파일 갱신 관찰" |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("InspectorSection") |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with{Version=9,Message="파일 갱신 관찰"}) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_refresh_with_same_measurement_sequence_does_not_reopen_inspector",!Find<Expander>("InspectorSection").IsExpanded) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("InspectorSection") |
| 52 | assignment | 값을 대상에 대입합니다: Version=10 |
| 52 | assignment | 값을 대상에 대입합니다: MeasurementSequence=2 |
| 52 | assignment | 값을 대상에 대입합니다: LastMeasurementText="Cell 1 / Head 2 · NG · X +25 / Y -8 µm" |
| 52 | assignment | 값을 대상에 대입합니다: Points=fake.Snapshot.Points.Select(x=>x.Key==p.Key?x with{WorkingJudge="NG",WorkingXUm=25,WorkingYUm=-8}:x).ToArray() |
| 52 | assignment | 값을 대상에 대입합니다: WorkingJudge="NG" |
| 52 | assignment | 값을 대상에 대입합니다: WorkingXUm=25 |
| 52 | assignment | 값을 대상에 대입합니다: WorkingYUm=-8 |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with{Version=10,MeasurementSequence=2,LastMeasurementText="Cell 1 / Head 2 · NG · X +25 / Y -8 µm",Points=fake.Snapshot.Points.Select(x=>x.Key==p.Key?x with{WorkingJudge="NG",WorkingXUm=25,Work… |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select(x=>x.Key==p.Key?x with{WorkingJudge="NG",WorkingXUm=25,WorkingYUm=-8}:x).ToArray() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select(x=>x.Key==p.Key?x with{WorkingJudge="NG",WorkingXUm=25,WorkingYUm=-8}:x) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 52 | conditional-expression | 조건에 따라 결과식을 선택합니다: x.Key==p.Key?x with{WorkingJudge="NG",WorkingXUm=25,WorkingYUm=-8}:x |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_next_ng_measurement_reopens_inspector_and_updates_right_result",Find<Expander>("InspectorSection").IsExpanded&&Find<TextBlock>("LastMeasurementText").Text.Contains("NG")) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("InspectorSection") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("LastMeasurementText").Text.Contains("NG") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("LastMeasurementText") |
| 54 | assignment | 값을 대상에 대입합니다: Find<Expander>("CorrectionSection").IsExpanded=true |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("CorrectionSection") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 55 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",2) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("OffsetInitButton") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_cell_init_dispatches_current_cell_without_popup",fake.Calls.Count==before+1&&fake.Calls[^1].Request.CurrentCellNo==2&&fake.Calls[^1].Request.OffsetInitScope=="CELL"&&fake.Calls[^1].Request.OffsetInitCellNo… |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_init_has_no_ambiguous_model_or_head_controls",new[]{"InitScopeCombo","InitCellCombo","InitHeadCombo"}.All(name=>view.FindName(name)is null)) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"InitScopeCombo","InitCellCombo","InitHeadCombo"}.All(name=>view.FindName(name)is null) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",1) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.Move,new[]{p.Key},fake.Snapshot.Version,"P2P")!).GetAwaiter().GetResult() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.Move,new[]{p.Key},fake.Snapshot.Version,"P2P")!).GetAwaiter() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.Move,new[]{p.Key},fake.Snapshot.Version,"P2P") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 59 | local-declaration | 지역 변수를 선언합니다: var movingBefore=fake.Calls.Count; |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: movingBefore=fake.Calls.Count |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_motion_still_requires_confirmation_and_cancel_prevents_dispatch",confirmations==1&&fake.Calls.Count==movingBefore) |
| 61 | assignment | 값을 대상에 대입합니다: CandidateRows=[new CManualInspectionUiCandidateRow{Key=p.Key,Source="MEASURED"}] |
| 61 | assignment | 값을 대상에 대입합니다: Key=p.Key |
| 61 | assignment | 값을 대상에 대입합니다: Source="MEASURED" |
| 61 | assignment | 값을 대상에 대입합니다: CandidateStatus="DRAFT" |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with{CandidateRows=[new CManualInspectionUiCandidateRow{Key=p.Key,Source="MEASURED"}],CandidateStatus="DRAFT"}) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiCandidateRow{Key=p.Key,Source="MEASURED"} |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 62 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{cb++;return true;} |
| 62 | local-declaration | 지역 변수를 선언합니다: var cb=0; |
| 62 | local-declaration | 지역 변수를 선언합니다: var beforeValidation=fake.Calls.Count; |
| 62 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: cb=0 |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: beforeValidation=fake.Calls.Count |
| 63 | assignment | 값을 대상에 대입합니다: ExpectedVersion=fake.Snapshot.Version |
| 63 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 63 | assignment | 값을 대상에 대입합니다: Keys=[p.Key] |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]})!).GetAwaiter().GetResult() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]})!).GetAwaiter() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]}) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]} |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_removed_selected_correction_cannot_bypass_cell_save",fake.Calls.Count==beforeValidation&&cb==0&&view.FindName("CalculateButton") is null) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CalculateButton") |
| 65 | local-declaration | 지역 변수를 선언합니다: var savedState=fake.Snapshot; |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: savedState=fake.Snapshot |
| 66 | assignment | 값을 대상에 대입합니다: Version=savedState.Version+1 |
| 66 | assignment | 값을 대상에 대입합니다: HasIncomplete=true |
| 66 | assignment | 값을 대상에 대입합니다: RemainingCount=2 |
| 66 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=false |
| 66 | assignment | 값을 대상에 대입합니다: StageXmm=0 |
| 66 | assignment | 값을 대상에 대입합니다: StageYmm=0 |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(savedState with{Version=savedState.Version+1,HasIncomplete=true,RemainingCount=2,IsOffsetEditPending=false,StageXmm=0,StageYmm=0}) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([p.Key],p.Key)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([p.Key],p.Key) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_failed_queue_keeps_retry_optional_and_allows_new_current_measure",Find<Button>("RetryButton").IsEnabled&&Find<Button>("MeasureCurrentButton").IsEnabled) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RetryButton") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("MeasureCurrentButton") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_failed_queue_keeps_apply_guard_but_allows_init_and_explanation",view.FindName("CalculateButton") is null&&Find<Button>("BulkApplyButton").IsEnabled&&Find<Button>("OffsetInitButton").IsEnabled) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CalculateButton") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("BulkApplyButton") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("OffsetInitButton") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("MeasureCurrentButton") |
| 70 | local-declaration | 지역 변수를 선언합니다: var count=fake.Calls.Count; |
| 70 | local-declaration | 지역 변수를 선언합니다: var popups=cb; |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: count=fake.Calls.Count |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: popups=cb |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_new_current_measure_supersedes_failed_queue_without_motion_popup",fake.Calls.Count==count+1&&fake.Calls[^1].Action==EN_MANUAL_INSPECTION_UI_ACTION.Measure&&cb==popups) |
| 72 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,text,_)=>{confirmedText=text;return false;} |
| 72 | assignment | 값을 대상에 대입합니다: confirmedText=text |
| 72 | assignment | 값을 대상에 대입합니다: count=fake.Calls.Count |
| 72 | local-declaration | 지역 변수를 선언합니다: var confirmedText=""; |
| 72 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: confirmedText="" |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,new[]{p.Key},fake.Snapshot.Version,"P2P") |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_new_measure_confirmation_describes_replacing_failed_queue",confirmedText.Contains("이전 잔여 목록")&&confirmedText.Contains("완료한 측정")&&fake.Calls.Count==count) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmedText.Contains("이전 잔여 목록") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmedText.Contains("완료한 측정") |
| 75 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>true |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,new[]{p.Key},fake.Snapshot.Version,"P2P") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_new_measure_after_failure_dispatches_only_current_selection",fake.Calls.Count==count+1&&fake.Calls[^1].Request.Keys.SequenceEqual([p.Key])) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[^1].Request.Keys.SequenceEqual([p.Key]) |
| 78 | assignment | 값을 대상에 대입합니다: Version=fake.Snapshot.Version+1 |
| 78 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{cb++;return true;} |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(savedState with{Version=fake.Snapshot.Version+1}) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 78 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 79 | assignment | 값을 대상에 대입합니다: Find<Expander>("SettingsSection").IsExpanded=true |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("SettingsSection") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("LevelsButton") |
| 79 | local-declaration | 지역 변수를 선언합니다: var beforeSettingsConfirmation=cb; |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: beforeSettingsConfirmation=cb |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_level_settings_open_inline_without_popup",cb==beforeSettingsConfirmation&&Find<StackPanel>("LevelSettingsPanel").Visibility==Visibility.Visible) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<StackPanel>("LevelSettingsPanel") |
| 81 | foreach | 컬렉션 요소를 순회합니다: foreach (var size in new[]{(1490,900),(1120,560)}) |
| 83 | assignment | 값을 대상에 대입합니다: window.Width=size.Item1 |
| 83 | assignment | 값을 대상에 대입합니다: window.Height=size.Item2 |
| 83 | assignment | 값을 대상에 대입합니다: Find<Expander>("InspectorSection").IsExpanded=false |
| 83 | assignment | 값을 대상에 대입합니다: Find<Expander>("LeftInspectorSection").IsExpanded=false |
| 83 | assignment | 값을 대상에 대입합니다: Find<Expander>("ResultsSection").IsExpanded=false |
| 83 | assignment | 값을 대상에 대입합니다: Find<Expander>("ScatterSection").IsExpanded=false |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("InspectorSection") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("LeftInspectorSection") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("ResultsSection") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("ScatterSection") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_map_keeps_scroll_free_priority_"+size.Item1+"x"+size.Item2,Find<ScrollViewer>("WorkspaceScroll").ScrollableHeight<=1&&map.ActualHeight>=350) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<ScrollViewer>("WorkspaceScroll") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"measurement-workflow-"+size.Item1+"x"+size.Item2+"-"+theme.ToLowerInvariant()+".png") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 85 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Light","Dark"}) |
| 86 | assignment | 값을 대상에 대입합니다: Find<Expander>("ScatterSection").IsExpanded=true |
| 86 | assignment | 값을 대상에 대입합니다: Find<TabControl>("ScatterPaneTabs").SelectedIndex=0 |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("ScatterSection") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TabControl>("ScatterPaneTabs") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<ScrollViewer>("ScatterSectionContent") |
| 86 | local-declaration | 지역 변수를 선언합니다: var chartViewport=Find<ScrollViewer>("ScatterSectionContent"); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: chartViewport=Find<ScrollViewer>("ScatterSectionContent") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plot.TransformToAncestor(chartViewport).TransformBounds(new Rect(plot.RenderSize)) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plot.TransformToAncestor(chartViewport) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(plot.RenderSize) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rect.Intersect(chartBounds,new Rect(0,0,chartViewport.ViewportWidth,chartViewport.ViewportHeight)) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0,0,chartViewport.ViewportWidth,chartViewport.ViewportHeight) |
| 87 | local-declaration | 지역 변수를 선언합니다: var chartBounds=plot.TransformToAncestor(chartViewport).TransformBounds(new Rect(plot.RenderSize)); |
| 87 | local-declaration | 지역 변수를 선언합니다: var visibleChart=Rect.Intersect(chartBounds,new Rect(0,0,chartViewport.ViewportWidth,chartViewport.ViewportHeight)); |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: chartBounds=plot.TransformToAncestor(chartViewport).TransformBounds(new Rect(plot.RenderSize)) |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: visibleChart=Rect.Intersect(chartBounds,new Rect(0,0,chartViewport.ViewportWidth,chartViewport.ViewportHeight)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TabControl>("LeftPaneTabs") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("workflow_left_scatter_graph_page_shows_plot_"+size.Item1+"x"+size.Item2,Find<TabControl>("LeftPaneTabs").SelectedIndex==3&&visibleChart.Height>=150&&plot.ActualHeight<=190, new{chartBounds,visibleHeight=visibleChar… |
| 90 | assignment | 값을 대상에 대입합니다: Find<Expander>("ScatterSection").IsExpanded=false |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("ScatterSection") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 92 | assignment | 값을 대상에 대입합니다: window.Width=1490 |
| 92 | assignment | 값을 대상에 대입합니다: window.Height=900 |
| 92 | assignment | 값을 대상에 대입합니다: Find<Expander>("InspectorSection").IsExpanded=true |
| 92 | assignment | 값을 대상에 대입합니다: Find<Expander>("WorkInfoSection").IsExpanded=true |
| 92 | assignment | 값을 대상에 대입합니다: Find<Expander>("ResultsSection").IsExpanded=true |
| 92 | assignment | 값을 대상에 대입합니다: Find<Expander>("ScatterSection").IsExpanded=true |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("InspectorSection") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("WorkInfoSection") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("ResultsSection") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("ScatterSection") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"measurement-workflow-expanded-"+theme.ToLowerInvariant()+".png") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 93 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Light","Dark"}) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_workflow_unhandled",false,e.ToString()) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.ToString() |
| 95 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 96 | local-declaration | 지역 변수를 선언합니다: var files=new[]{"Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs","Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs"}; |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: files=new[]{"Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs","Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs"} |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.ToDictionary(f=>f,f=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant()) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f))) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource,f)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,f) |
| 97 | local-declaration | 지역 변수를 선언합니다: var hashes=files.ToDictionary(f=>f,f=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant()); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: hashes=files.ToDictionary(f=>f,f=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant()) |
| 98 | local-declaration | 지역 변수를 선언합니다: var report=new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,sourceHashes=hashes,scope="Source-linked native WPF, synthetic immutable snapshots and fake controller only. No equipment App/Root/Manager/SDK, |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: report=new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,sourceHashes=hashes,scope="Source-linked native WPF, synthetic immutable snapshots and fake controller only. No equipment App/Root/Manager/SDK, mot |
| 99 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output,"ui-measurement-workflow-results.json"),JsonSerializer.Serialize(report,new JsonSerializerOptions{WriteIndented=true})) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"ui-measurement-workflow-results.json") |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(report,new JsonSerializerOptions{WriteIndented=true}) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Measurement UI: {Checks.Count-_failures}/{Checks.Count}") |
| 99 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures==0?0:1 |
| 99 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MeasurementWorkflow"]
 N0["L13 try"]
 M -->|포함| N0
 N1["L28 foreach"]
 N0 -->|포함| N1
 N2["L31 foreach"]
 N1 -->|포함| N2
 N3["L81 foreach"]
 N0 -->|포함| N3
 N4["L85 foreach"]
 N3 -->|포함| N4
 N5["L93 foreach"]
 N0 -->|포함| N5
 N6["L95 catch"]
 N0 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Find` · L18–18

[tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | T Find<T>(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | T |
| 소속 타입 | source:tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:192:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | view.FindName | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Click` · L19–19

[tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Click(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:192:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | Find<Button>(name).RaiseEvent | unresolved | None |
| 19 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | new RoutedEventArgs | unresolved | None |
| 19 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>(name).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>(name) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Under` · L20–21

[tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:20–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L20-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Under(DependencyObject, DependencyObject) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:192:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| child | DependencyObject | None | False /  |
| ancestor | DependencyObject | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | VisualTreeHelper.GetParent | unresolved | None |
| 21 | LogicalTreeHelper.GetParent | unresolved | None |
| 21 | ReferenceEquals | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | assignment | 값을 대상에 대입합니다: p=VisualTreeHelper.GetParent(p)??LogicalTreeHelper.GetParent(p) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualTreeHelper.GetParent(p) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LogicalTreeHelper.GetParent(p) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(p,ancestor) |
| 21 | for | 초기화·조건·증감이 있는 반복입니다: for (DependencyObject? p=child; p is not null; p=VisualTreeHelper.GetParent(p)??LogicalTreeHelper.GetParent(p)) |
| 21 | if | 조건에 따라 분기합니다: if (ReferenceEquals(p,ancestor)) |
| 21 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 21 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: p=child |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Under"]
 N0["L21 for"]
 M -->|포함| N0
 N1["L21 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Color` · L24–24

[tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Color(Drilling.UI.Views.CManualInspectionUiPoint, string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:192:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| mode | string | None | True / "level" |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,point,mode,state)).Color.ToString | unresolved | None |
| 24 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,point,mode,state)).Color.ToString() |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(view,point,mode,state) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
