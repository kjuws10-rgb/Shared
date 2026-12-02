# tests/ManualInspection/UiHarness/BulkHistoryCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 2272ee078eb66b1c7795d96d8cee246b22ddc41fa848e4b4e783b646d16a2c1d |
| 파일 분류 | code |
| 원본 크기/행 | 13,482 bytes / 113 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkHistoryCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/db0d985038e341b3ebf3.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 8–113 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| BulkHistory | MethodDeclaration | L10–112 | int Program.BulkHistory() |
| Find | LocalFunctionStatement | L17–17 | T Find<T>(string) |
| Click | LocalFunctionStatement | L18–18 | void Click(string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `BulkHistory` · L10–112

[tests/ManualInspection/UiHarness/BulkHistoryCases.cs:10–112](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L10-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.BulkHistory() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/BulkHistoryCases.cs:163:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 14 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 15 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 15 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 16 | new Window | unresolved | None |
| 16 | window.Show | unresolved | None |
| 16 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Find<CManualInspectionMapControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Find<Button>("BulkApplyButton").Content.ToString()!.Contains | unresolved | None |
| 21 | Find<Button>("BulkApplyButton").Content.ToString | unresolved | None |
| 21 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Find<Button>("RollbackButton").Content.ToString()!.Contains | unresolved | None |
| 21 | Find<Button>("RollbackButton").Content.ToString | unresolved | None |
| 21 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Find<Button>("RedoOffsetsButton").Content.ToString()!.Contains | unresolved | None |
| 21 | Find<Button>("RedoOffsetsButton").Content.ToString | unresolved | None |
| 21 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Test | candidate | OverloadResolutionFailure |
| 22 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Find<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | state.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 24 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 24 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1553 |
| 24 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | map.ContextMenu!.Items.OfType<MenuItem>().Where(i=>i.IsEnabled).ToArray | unresolved | None |
| 25 | map.ContextMenu!.Items.OfType<MenuItem>().Where | unresolved | None |
| 25 | map.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 26 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | items.Count | unresolved | None |
| 26 | i.Header.ToString()!.StartsWith | unresolved | None |
| 26 | i.Header.ToString | unresolved | None |
| 26 | items.All | unresolved | None |
| 26 | i.Header.ToString()!.Contains | unresolved | None |
| 26 | i.Header.ToString | unresolved | None |
| 26 | i.Header.ToString()!.Contains | unresolved | None |
| 26 | i.Header.ToString | unresolved | None |
| 27 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | items.Any | unresolved | None |
| 27 | i.Header.ToString()!.Contains | unresolved | None |
| 27 | i.Header.ToString | unresolved | None |
| 27 | items.Any | unresolved | None |
| 27 | i.Header.ToString()!.Contains | unresolved | None |
| 27 | i.Header.ToString | unresolved | None |
| 28 | items.Any | unresolved | None |
| 28 | i.Header.ToString()!.StartsWith | unresolved | None |
| 28 | i.Header.ToString | unresolved | None |
| 28 | items.Any | unresolved | None |
| 28 | i.Header.ToString()!.StartsWith | unresolved | None |
| 28 | i.Header.ToString | unresolved | None |
| 29 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Test | candidate | OverloadResolutionFailure |
| 31 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | confirmationText.Contains | resolved | bool string.Contains(string) |
| 36 | confirmationText.Contains | resolved | bool string.Contains(string) |
| 36 | confirmationText.Contains | resolved | bool string.Contains(string) |
| 41 | Test | candidate | OverloadResolutionFailure |
| 41 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 49 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 52 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 53 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 53 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 53 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 56 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Test | candidate | OverloadResolutionFailure |
| 61 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 66 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 66 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 66 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 68 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | new[]{"CalculateButton","ValidateButton","ApplyButton","CandidateGrid"}.All | candidate | OverloadResolutionFailure |
| 69 | view.FindName | unresolved | None |
| 72 | ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]})!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 72 | ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]})!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 72 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 73 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 75 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 76 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Test | candidate | OverloadResolutionFailure |
| 77 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Find<Button>("RollbackButton").Content.ToString()!.Contains | unresolved | None |
| 77 | Find<Button>("RollbackButton").Content.ToString | unresolved | None |
| 77 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Find<Button>("RedoOffsetsButton").Content.ToString()!.Contains | unresolved | None |
| 77 | Find<Button>("RedoOffsetsButton").Content.ToString | unresolved | None |
| 77 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Find<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 81 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Test | candidate | OverloadResolutionFailure |
| 82 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 83 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Test | candidate | OverloadResolutionFailure |
| 84 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 85 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 85 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 85 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Test | candidate | OverloadResolutionFailure |
| 85 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Find<TextBlock>("MessageText").Text.Contains | unresolved | None |
| 87 | Find<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 90 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Render | candidate | OverloadResolutionFailure |
| 91 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 92 | state.Points.Select(x=>x with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=0,BaseYUm=0,Source="OFFSET_INIT"}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 92 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 93 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 93 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 93 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 93 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | empty.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 94 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1827 |
| 95 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Find<TextBlock>("PointErrorText").Text.Contains | unresolved | None |
| 95 | Find<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Find<TextBlock>("PointErrorText").Text.Contains | unresolved | None |
| 95 | Find<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Render | candidate | OverloadResolutionFailure |
| 96 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 98 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | state.Points.Select(x=>x with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=0,BaseYUm=0,Source="OFFSET_INIT"}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 98 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 99 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 99 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 99 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 99 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Test | candidate | OverloadResolutionFailure |
| 100 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Find<Button>("RedoOffsetsButton").Content.ToString()!.Contains | unresolved | None |
| 100 | Find<Button>("RedoOffsetsButton").Content.ToString | unresolved | None |
| 100 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Render | candidate | OverloadResolutionFailure |
| 102 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 102 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Find<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | window.Close | unresolved | None |
| 107 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 109 | files.ToDictionary | candidate | OverloadResolutionFailure |
| 109 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 109 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 109 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 109 | File.ReadAllBytes | unresolved | None |
| 109 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 111 | File.WriteAllText | unresolved | None |
| 111 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 111 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 111 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 111 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | try | 예외 처리 범위입니다: try |
| 14 | assignment | 값을 대상에 대입합니다: CanBulkApply=true |
| 14 | assignment | 값을 대상에 대입합니다: BulkEligibleCount=180 |
| 14 | assignment | 값을 대상에 대입합니다: BulkSummaryText="모델 전체 · 보정 대상 180 · NG 20 · 미측정 40" |
| 14 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=new Dictionary<int,int>{{1,60},{2,60},{3,60}} |
| 14 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts=new Dictionary<int,string>{{1,"Cell 1 · 보정 대상 60 · NG/미측정 제외"},{2,"Cell 2 · 보정 대상 60"},{3,"Cell 3 · 보정 대상 60"}} |
| 14 | assignment | 값을 대상에 대입합니다: CanUndoOffsets=false |
| 14 | assignment | 값을 대상에 대입합니다: CanRedoOffsets=false |
| 14 | assignment | 값을 대상에 대입합니다: OffsetHistoryText="되돌리기 0 / 다시 적용 0" |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Light") |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>{{1,60},{2,60},{3,60}} |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>{{1,"Cell 1 · 보정 대상 60 · NG/미측정 제외"},{2,"Cell 2 · 보정 대상 60"},{3,"Cell 3 · 보정 대상 60"}} |
| 14 | local-declaration | 지역 변수를 선언합니다: var state=Snapshot(240) with{CanBulkApply=true,BulkEligibleCount=180,BulkSummaryText="모델 전체 · 보정 대상 180 · NG 20 · 미측정 40",CellBulkEligibleCounts=new Dictionary<int,int>{{1,60},{2,60},{3,60}},CellBulkSummaryTexts=new Dictionary<int |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: state=Snapshot(240) with{CanBulkApply=true,BulkEligibleCount=180,BulkSummaryText="모델 전체 · 보정 대상 180 · NG 20 · 미측정 40",CellBulkEligibleCounts=new Dictionary<int,int>{{1,60},{2,60},{3,60}},CellBulkSummaryTexts=new Dictionary<int,str |
| 15 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 15 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(_,_,_)=>{confirms++;return false;} |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirms++;return false;}} |
| 15 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 15 | local-declaration | 지역 변수를 선언합니다: var confirms=0; |
| 15 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirms++;return false;}}; |
| 15 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: confirms=0 |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirms++;return false;}} |
| 16 | assignment | 값을 대상에 대입합니다: Width=1490 |
| 16 | assignment | 값을 대상에 대입합니다: Height=900 |
| 16 | assignment | 값을 대상에 대입합니다: Content=view |
| 16 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 16 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 16 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 16 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 16 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=1490,Height=900,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 16 | local-declaration | 지역 변수를 선언합니다: var window=new Window{Width=1490,Height=900,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: window=new Window{Width=1490,Height=900,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<CManualInspectionMapControl>("PositionMap") |
| 19 | local-declaration | 지역 변수를 선언합니다: var map=Find<CManualInspectionMapControl>("PositionMap"); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: map=Find<CManualInspectionMapControl>("PositionMap") |
| 20 | assignment | 값을 대상에 대입합니다: Find<Expander>("InspectorSection").IsExpanded=true |
| 20 | assignment | 값을 대상에 대입합니다: Find<Expander>("CorrectionSection").IsExpanded=true |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("InspectorSection") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("CorrectionSection") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_exposes_separate_bulk_apply_undo_redo_controls",Find<Button>("BulkApplyButton").Content.ToString()!.Contains("일괄")&&Find<Button>("RollbackButton").Content.ToString()!.Contains("되돌리기")&&Find<Button>("RedoOff… |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("BulkApplyButton").Content.ToString()!.Contains("일괄") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("BulkApplyButton").Content.ToString() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("BulkApplyButton") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RollbackButton").Content.ToString()!.Contains("되돌리기") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RollbackButton").Content.ToString() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RollbackButton") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton").Content.ToString()!.Contains("다시") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton").Content.ToString() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton") |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_initial_history_buttons_disabled",!Find<Button>("RollbackButton").IsEnabled&&!Find<Button>("RedoOffsetsButton").IsEnabled) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RollbackButton") |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton") |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_summary_discloses_current_cell_eligible_and_excluded_counts",Find<TextBlock>("BulkSummaryText").Text==state.CellBulkSummaryTexts[1]) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("BulkSummaryText") |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.First(x=>!x.IsMasked&&x.WorkingJudge=="OK"&&!x.IsProxy) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([p.Key],p.Key)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([p.Key],p.Key) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 24 | local-declaration | 지역 변수를 선언합니다: var p=state.Points.First(x=>!x.IsMasked&&x.WorkingJudge=="OK"&&!x.IsProxy); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: p=state.Points.First(x=>!x.IsMasked&&x.WorkingJudge=="OK"&&!x.IsProxy) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Where(i=>i.IsEnabled).ToArray() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Where(i=>i.IsEnabled) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>() |
| 25 | local-declaration | 지역 변수를 선언합니다: var items=map.ContextMenu!.Items.OfType<MenuItem>().Where(i=>i.IsEnabled).ToArray(); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: items=map.ContextMenu!.Items.OfType<MenuItem>().Where(i=>i.IsEnabled).ToArray() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_point_context_has_move_and_move_measure_without_automatic_correction",items.Count(i=>i.Header.ToString()!.StartsWith("이동",StringComparison.Ordinal))==2&&items.All(i=>!i.Header.ToString()!.Contains("&")&&!i.… |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Count(i=>i.Header.ToString()!.StartsWith("이동",StringComparison.Ordinal)) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.StartsWith("이동",StringComparison.Ordinal) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.All(i=>!i.Header.ToString()!.Contains("&")&&!i.Header.ToString()!.Contains("보정")) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("&") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("보정") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Any(i=>i.Header.ToString()!.Contains("현재 위치")) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("현재 위치") |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Any(i=>i.Header.ToString()!.Contains("상세")) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("상세") |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_point_context_retains_single_measure_details_and_manual_input",items.Length==6&&items.Any(i=>i.Header.ToString()!.Contains("현재 위치"))&&items.Any(i=>i.Header.ToString()!.Contains("상세")) &&items.Any(i=>i.Heade… |
| 28 | assignment | 값을 대상에 대입합니다: map.ContextMenu.IsOpen=false |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Any(i=>i.Header.ToString()!.StartsWith("측정 완료",StringComparison.Ordinal)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.StartsWith("측정 완료",StringComparison.Ordinal) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Any(i=>i.Header.ToString()!.StartsWith("편차 직접 입력",StringComparison.Ordinal)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.StartsWith("편차 직접 입력",StringComparison.Ordinal) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 29 | local-declaration | 지역 변수를 선언합니다: var before=fake.Calls.Count; |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: before=fake.Calls.Count |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_confirmation_cancel_writes_nothing",fake.Calls.Count==before&&confirms==1) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_confirmation_cancel_unlocks_apply",Find<Button>("BulkApplyButton").IsEnabled) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("BulkApplyButton") |
| 32 | local-declaration | 지역 변수를 선언합니다: string confirmationText=""; |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: confirmationText="" |
| 33 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(title,text,accept)=>{confirms++;confirmationText=title+text+accept;return true;} |
| 33 | assignment | 값을 대상에 대입합니다: confirmationText=title+text+accept |
| 33 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_confirmed_apply_dispatches_once_with_frozen_version",fake.Calls.Count==before+1&&fake.Calls[^1].Action==EN_MANUAL_INSPECTION_UI_ACTION.BulkApply&&confirms==2&&fake.Calls[^1].Request.ExpectedVersion==state.V… |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_confirmation_describes_current_cell_scope_and_exclusions",confirmationText.Contains("60")&&confirmationText.Contains("Cell 1")&&confirmationText.Contains("NG")&&fake.Calls[^1].Request.CurrentCellNo==1) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmationText.Contains("60") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmationText.Contains("Cell 1") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmationText.Contains("NG") |
| 37 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 37 | local-declaration | 지역 변수를 선언합니다: var confirmsBefore=confirms; |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: confirmsBefore=confirms |
| 38 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=> { confirms++; Test("bulk_ui_modal_disables_repeat_apply",!Find<Button>("BulkApplyButton").IsEnabled); Click("BulkApplyButton"); Test("bulk_ui_reentrant_modal_cannot_dispatch_early",fake.Calls. |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_modal_disables_repeat_apply",!Find<Button>("BulkApplyButton").IsEnabled) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("BulkApplyButton") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_reentrant_modal_cannot_dispatch_early",fake.Calls.Count==before) |
| 44 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_reentrant_modal_produces_one_confirmation_and_request",confirms==confirmsBefore+1&&fake.Calls.Count==before+1) |
| 48 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 49 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{confirms++;fake.Replace(state with{Version=state.Version+1});Pump();return true;} |
| 49 | assignment | 값을 대상에 대입합니다: Version=state.Version+1 |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=state.Version+1}) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 49 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_changed_version_during_confirmation_cannot_apply",fake.Calls.Count==before) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 53 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{confirms++;fake.Replace(state with{CanBulkApply=false,BulkEligibleCount=0,CellBulkEligibleCounts=new Dictionary<int,int>(),CellBulkSummaryTexts=new Dictionary<int,string>()});Pump();return tru |
| 53 | assignment | 값을 대상에 대입합니다: CanBulkApply=false |
| 53 | assignment | 값을 대상에 대입합니다: BulkEligibleCount=0 |
| 53 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=new Dictionary<int,int>() |
| 53 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts=new Dictionary<int,string>() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{CanBulkApply=false,BulkEligibleCount=0,CellBulkEligibleCounts=new Dictionary<int,int>(),CellBulkSummaryTexts=new Dictionary<int,string>()}) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 53 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_lost_eligibility_during_confirmation_cannot_apply",fake.Calls.Count==before) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 57 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{confirms++;return true;} |
| 57 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 58 | assignment | 값을 대상에 대입합니다: fake.OnExecute=(action,_)=> { if(action!=EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)return; Test("bulk_ui_inflight_disables_repeat_apply",!Find<Button>("BulkApplyButton").IsEnabled); Click("BulkApplyButton"); } |
| 60 | if | 조건에 따라 분기합니다: if (action!=EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 60 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_inflight_disables_repeat_apply",!Find<Button>("BulkApplyButton").IsEnabled) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("BulkApplyButton") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 64 | assignment | 값을 대상에 대입합니다: fake.OnExecute=null |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_inflight_repeat_cannot_dispatch_twice",fake.Calls.Count==before+1) |
| 66 | assignment | 값을 대상에 대입합니다: CanBulkApply=false |
| 66 | assignment | 값을 대상에 대입합니다: BulkEligibleCount=0 |
| 66 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=new Dictionary<int,int>() |
| 66 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts=new Dictionary<int,string>() |
| 66 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 66 | assignment | 값을 대상에 대입합니다: confirmsBefore=confirms |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{CanBulkApply=false,BulkEligibleCount=0,CellBulkEligibleCounts=new Dictionary<int,int>(),CellBulkSummaryTexts=new Dictionary<int,string>()}) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_consumed_snapshot_rejects_second_click_without_confirmation",fake.Calls.Count==before&&confirms==confirmsBefore) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("correction_surface_removes_selected_apply_and_candidate_steps",new[]{"CalculateButton","ValidateButton","ApplyButton","CandidateGrid"}.All(name=>view.FindName(name)is null)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"CalculateButton","ValidateButton","ApplyButton","CandidateGrid"}.All(name=>view.FindName(name)is null) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |
| 70 | foreach | 컬렉션 요소를 순회합니다: foreach (var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,EN_MANUAL_INSPECTION_UI_ACTION.Validate,EN_MANUAL_INSPECTION_UI_ACTION.Apply}) |
| 72 | assignment | 값을 대상에 대입합니다: ExpectedVersion=fake.Snapshot.Version |
| 72 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 72 | assignment | 값을 대상에 대입합니다: Keys=[p.Key] |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]})!).GetAwaiter().GetResult() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]})!).GetAwaiter() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]}) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version,CurrentCellNo=1,Keys=[p.Key]} |
| 72 | local-declaration | 지역 변수를 선언합니다: var countBefore=fake.Calls.Count; |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: countBefore=fake.Calls.Count |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("removed_correction_step_cannot_bypass_cell_bulk_"+action,fake.Calls.Count==countBefore) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 75 | local-declaration | 지역 변수를 선언합니다: var confirmationsAfterBulk=confirms; |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: confirmationsAfterBulk=confirms |
| 76 | assignment | 값을 대상에 대입합니다: Version=8 |
| 76 | assignment | 값을 대상에 대입합니다: CanUndoOffsets=true |
| 76 | assignment | 값을 대상에 대입합니다: CanRedoOffsets=true |
| 76 | assignment | 값을 대상에 대입합니다: UndoOffsetCount=8 |
| 76 | assignment | 값을 대상에 대입합니다: RedoOffsetCount=2 |
| 76 | assignment | 값을 대상에 대입합니다: OffsetHistoryText="되돌리기 8 / 다시 적용 2" |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=8,CanUndoOffsets=true,CanRedoOffsets=true,UndoOffsetCount=8,RedoOffsetCount=2,OffsetHistoryText="되돌리기 8 / 다시 적용 2"}) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_history_buttons_show_available_depths",Find<Button>("RollbackButton").IsEnabled&&Find<Button>("RedoOffsetsButton").IsEnabled&&Find<Button>("RollbackButton").Content.ToString()!.Contains("8")&&Find<Button>("… |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RollbackButton") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RollbackButton").Content.ToString()!.Contains("8") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RollbackButton").Content.ToString() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RollbackButton") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton").Content.ToString()!.Contains("2") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton").Content.ToString() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton") |
| 78 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("RollbackButton") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("RedoOffsetsButton") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_undo_and_redo_dispatch_immediately_without_motion_confirmation",fake.Calls.Count==before+2&&fake.Calls[^2].Action==EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets&&fake.Calls[^1].Action==EN_MANUAL_INSPECTION_UI_… |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_history_text_matches_current_cursor_summary",Find<TextBlock>("OffsetHistoryText").Text==fake.Snapshot.OffsetHistoryText) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("OffsetHistoryText") |
| 81 | assignment | 값을 대상에 대입합니다: Version=9 |
| 81 | assignment | 값을 대상에 대입합니다: IsBusy=true |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with{Version=9,IsBusy=true}) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_busy_disables_bulk_and_history_edits",!Find<Button>("BulkApplyButton").IsEnabled&&!Find<Button>("RollbackButton").IsEnabled&&!Find<Button>("RedoOffsetsButton").IsEnabled) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("BulkApplyButton") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RollbackButton") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton") |
| 83 | assignment | 값을 대상에 대입합니다: Version=10 |
| 83 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=true |
| 83 | assignment | 값을 대상에 대입합니다: OffsetInitPending=true |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=10,IsOffsetEditPending=true,OffsetInitPending=true}) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_pending_init_disables_bulk_and_history_edits",!Find<Button>("BulkApplyButton").IsEnabled&&!Find<Button>("RollbackButton").IsEnabled&&!Find<Button>("RedoOffsetsButton").IsEnabled) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("BulkApplyButton") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RollbackButton") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton") |
| 85 | assignment | 값을 대상에 대입합니다: Version=11 |
| 85 | assignment | 값을 대상에 대입합니다: CanBulkApply=false |
| 85 | assignment | 값을 대상에 대입합니다: BulkEligibleCount=0 |
| 85 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=new Dictionary<int,int>() |
| 85 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts=new Dictionary<int,string>() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=11,CanBulkApply=false,BulkEligibleCount=0,CellBulkEligibleCounts=new Dictionary<int,int>(),CellBulkSummaryTexts=new Dictionary<int,string>()}) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_no_eligible_results_keeps_explanation_available",Find<Button>("BulkApplyButton").IsEnabled) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("BulkApplyButton") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 86 | local-declaration | 지역 변수를 선언합니다: var noEligibleCalls=fake.Calls.Count; |
| 86 | local-declaration | 지역 변수를 선언합니다: var noEligibleConfirms=confirms; |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: noEligibleCalls=fake.Calls.Count |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: noEligibleConfirms=confirms |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_no_eligible_results_never_dispatch_or_open_apply_confirmation",fake.Calls.Count==noEligibleCalls&&confirms==noEligibleConfirms&&Find<TextBlock>("MessageText").Text.Contains("새 OK")) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("MessageText").Text.Contains("새 OK") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("MessageText") |
| 88 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Light","Dark"}) |
| 90 | assignment | 값을 대상에 대입합니다: Version=12 |
| 90 | assignment | 값을 대상에 대입합니다: CanUndoOffsets=true |
| 90 | assignment | 값을 대상에 대입합니다: CanRedoOffsets=true |
| 90 | assignment | 값을 대상에 대입합니다: UndoOffsetCount=7 |
| 90 | assignment | 값을 대상에 대입합니다: RedoOffsetCount=3 |
| 90 | assignment | 값을 대상에 대입합니다: OffsetHistoryText="되돌리기 7 / 다시 적용 3" |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=12,CanUndoOffsets=true,CanRedoOffsets=true,UndoOffsetCount=7,RedoOffsetCount=3,OffsetHistoryText="되돌리기 7 / 다시 적용 3"}) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"bulk-history-"+theme.ToLowerInvariant()+".png") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 92 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 92 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 92 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 92 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 92 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 92 | assignment | 값을 대상에 대입합니다: BaseXUm=0 |
| 92 | assignment | 값을 대상에 대입합니다: BaseYUm=0 |
| 92 | assignment | 값을 대상에 대입합니다: Source="OFFSET_INIT" |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(x=>x with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=0,BaseYUm=0,Source="OFFSET_INIT"}).ToArray() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(x=>x with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=0,BaseYUm=0,Source="OFFSET_INIT"}) |
| 92 | local-declaration | 지역 변수를 선언합니다: var empty=state.Points.Select(x=>x with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=0,BaseYUm=0,Source="OFFSET_INIT"}).ToArray(); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: empty=state.Points.Select(x=>x with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=0,BaseYUm=0,Source="OFFSET_INIT"}).ToArray() |
| 93 | assignment | 값을 대상에 대입합니다: Version=13 |
| 93 | assignment | 값을 대상에 대입합니다: Points=empty |
| 93 | assignment | 값을 대상에 대입합니다: CanBulkApply=false |
| 93 | assignment | 값을 대상에 대입합니다: BulkEligibleCount=0 |
| 93 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=new Dictionary<int,int>() |
| 93 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts=new Dictionary<int,string>() |
| 93 | assignment | 값을 대상에 대입합니다: BulkSummaryText="측정된 보정 대상 없음" |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=13,Points=empty,CanBulkApply=false,BulkEligibleCount=0,CellBulkEligibleCounts=new Dictionary<int,int>(),CellBulkSummaryTexts=new Dictionary<int,string>(),BulkSummaryText="측정된 보정 대상 없음"}) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_init_has_no_numeric_deviation_or_precision_level_"+theme,empty.All(x=>!x.HasMeasurementHistory&&x.MeasurementXUm is null&&CManualInspectionDrawing.Level(x,fake.Snapshot)==-1)) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: empty.All(x=>!x.HasMeasurementHistory&&x.MeasurementXUm is null&&CManualInspectionDrawing.Level(x,fake.Snapshot)==-1) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(x,fake.Snapshot) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_init_right_result_is_absent_instead_of_zero_"+theme,Find<TextBlock>("PointErrorText").Text.Contains("없음")&&!Find<TextBlock>("PointErrorText").Text.Contains("0.000")) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("PointErrorText").Text.Contains("없음") |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("PointErrorText") |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("PointErrorText").Text.Contains("0.000") |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("PointErrorText") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"bulk-history-empty-"+theme.ToLowerInvariant()+".png") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 98 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 98 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 98 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 98 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 98 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 98 | assignment | 값을 대상에 대입합니다: BaseXUm=0 |
| 98 | assignment | 값을 대상에 대입합니다: BaseYUm=0 |
| 98 | assignment | 값을 대상에 대입합니다: Source="OFFSET_INIT" |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(x=>x with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=0,BaseYUm=0,Source="OFFSET_INIT"}).ToArray() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(x=>x with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=0,BaseYUm=0,Source="OFFSET_INIT"}) |
| 98 | local-declaration | 지역 변수를 선언합니다: var endPoints=state.Points.Select(x=>x with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=0,BaseYUm=0,Source="OFFSET_INIT"}).ToArray(); |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: endPoints=state.Points.Select(x=>x with{IsMeasurementOffsetInitialized=true,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=0,BaseYUm=0,Source="OFFSET_INIT"}).ToArray() |
| 99 | assignment | 값을 대상에 대입합니다: Version=14 |
| 99 | assignment | 값을 대상에 대입합니다: Points=endPoints |
| 99 | assignment | 값을 대상에 대입합니다: CanBulkApply=false |
| 99 | assignment | 값을 대상에 대입합니다: BulkEligibleCount=0 |
| 99 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=new Dictionary<int,int>() |
| 99 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts=new Dictionary<int,string>() |
| 99 | assignment | 값을 대상에 대입합니다: BulkSummaryText="측정된 보정 대상 없음" |
| 99 | assignment | 값을 대상에 대입합니다: CanUndoOffsets=false |
| 99 | assignment | 값을 대상에 대입합니다: CanRedoOffsets=true |
| 99 | assignment | 값을 대상에 대입합니다: UndoOffsetCount=0 |
| 99 | assignment | 값을 대상에 대입합니다: RedoOffsetCount=10 |
| 99 | assignment | 값을 대상에 대입합니다: OffsetHistoryText="되돌리기 0 / 다시 적용 10 · 가장 이전 보정 상태" |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=14,Points=endPoints,CanBulkApply=false,BulkEligibleCount=0,CellBulkEligibleCounts=new Dictionary<int,int>(),CellBulkSummaryTexts=new Dictionary<int,string>(),BulkSummaryText="측정된 보정 대상 없음"… |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_oldest_retained_state_disables_undo_and_allows_ten_redos",!Find<Button>("RollbackButton").IsEnabled&&Find<Button>("RedoOffsetsButton").IsEnabled&&Find<Button>("RedoOffsetsButton").Content.ToString()!.Contai… |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RollbackButton") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton").Content.ToString()!.Contains("10") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton").Content.ToString() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("RedoOffsetsButton") |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"bulk-history-history-dark.png") |
| 102 | assignment | 값을 대상에 대입합니다: Version=14 |
| 102 | assignment | 값을 대상에 대입합니다: Find<Expander>("InspectorSection").IsExpanded=false |
| 102 | assignment | 값을 대상에 대입합니다: Find<Expander>("ResultsSection").IsExpanded=false |
| 102 | assignment | 값을 대상에 대입합니다: Find<Expander>("ScatterSection").IsExpanded=false |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=14}) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("InspectorSection") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("ResultsSection") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("ScatterSection") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 103 | foreach | 컬렉션 요소를 순회합니다: foreach (var size in new[]{(1490,900),(1120,560)}) |
| 104 | assignment | 값을 대상에 대입합니다: window.Width=size.Item1 |
| 104 | assignment | 값을 대상에 대입합니다: window.Height=size.Item2 |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_ui_preserves_default_scroll_free_map_"+size.Item1,Find<ScrollViewer>("WorkspaceScroll").ScrollableHeight<=1&&map.ActualHeight>=350) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<ScrollViewer>("WorkspaceScroll") |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_history_unhandled",false,error.ToString()) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 107 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 108 | local-declaration | 지역 변수를 선언합니다: var files=new[]{"Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs","Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs"}; |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: files=new[]{"Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs","Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs"} |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.ToDictionary(f=>f,f=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant()) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f))) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource,f)) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,f) |
| 109 | local-declaration | 지역 변수를 선언합니다: var hashes=files.ToDictionary(f=>f,f=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant()); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: hashes=files.ToDictionary(f=>f,f=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant()) |
| 110 | local-declaration | 지역 변수를 선언합니다: var report=new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,sourceHashes=hashes,scope="Source-linked native WPF and synthetic snapshots/fake controller. No equipment App/Root/Manager/SDK, motion, Vision, |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: report=new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,sourceHashes=hashes,scope="Source-linked native WPF and synthetic snapshots/fake controller. No equipment App/Root/Manager/SDK, motion, Vision, PLC |
| 111 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output,"ui-bulk-history-results.json"),JsonSerializer.Serialize(report,new JsonSerializerOptions{WriteIndented=true})) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"ui-bulk-history-results.json") |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(report,new JsonSerializerOptions{WriteIndented=true}) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Bulk history UI: {Checks.Count-_failures}/{Checks.Count}") |
| 111 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures==0?0:1 |
| 111 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BulkHistory"]
 N0["L12 try"]
 M -->|포함| N0
 N1["L60 if"]
 N0 -->|포함| N1
 N2["L70 foreach"]
 N0 -->|포함| N2
 N3["L88 foreach"]
 N0 -->|포함| N3
 N4["L103 foreach"]
 N0 -->|포함| N4
 N5["L107 catch"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Find` · L17–17

[tests/ManualInspection/UiHarness/BulkHistoryCases.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | T Find<T>(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | T |
| 소속 타입 | source:tests/ManualInspection/UiHarness/BulkHistoryCases.cs:163:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | view.FindName | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Click` · L18–18

[tests/ManualInspection/UiHarness/BulkHistoryCases.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Click(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/BulkHistoryCases.cs:163:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | Find<Button>(name).RaiseEvent | unresolved | None |
| 18 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | new RoutedEventArgs | unresolved | None |
| 18 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>(name).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>(name) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/BulkHistoryCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
