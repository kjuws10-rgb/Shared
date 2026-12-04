# tests/ManualInspection/UiHarness/VisualUsabilityCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 03e285e85020a4ab161390c7c5c64a8e49408b2bc7828a1db3c068152a41e3fa |
| 파일 분류 | code |
| 원본 크기/행 | 33,434 bytes / 352 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/50e75beb0387914a2ed0.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 14–352 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| VisualUsability | MethodDeclaration | L16–316 | int Program.VisualUsability() |
| Refresh | LocalFunctionStatement | L37–37 | void Refresh() |
| CloseMenu | LocalFunctionStatement | L38–38 | void CloseMenu() |
| ChoiceValues | LocalFunctionStatement | L191–191 | string[] ChoiceValues(ComboBox) |
| PrimeGesture | MethodDeclaration | L318–322 | void Program.PrimeGesture(Drilling.UI.Views.CManualInspectionMapControl) |
| SendKey | MethodDeclaration | L323–327 | KeyEventArgs Program.SendKey(UIElement, Key) |
| Descendants | MethodDeclaration | L328–335 | System.Collections.Generic.IEnumerable<DependencyObject> Program.Descendants(DependencyObject) |
| AncestorsAndSelf | MethodDeclaration | L336–339 | System.Collections.Generic.IEnumerable<DependencyObject> Program.AncestorsAndSelf(DependencyObject) |
| Contrast | MethodDeclaration | L340–345 | double Program.Contrast(Color, Color) |
| Linear | LocalFunctionStatement | L342–342 | double Linear(byte) |
| L | LocalFunctionStatement | L343–343 | double L(Color) |
| RenderAtScale | MethodDeclaration | L346–351 | void Program.RenderAtScale(FrameworkElement, string, double) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `VisualUsability` · L16–316

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:16–316](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L16-L316)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.VisualUsability() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 21 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | new string | resolved | string.String(char, int) |
| 23 | new string | resolved | string.String(char, int) |
| 25 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 26 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 27 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 28 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | new Window | unresolved | None |
| 31 | window.Show | unresolved | None |
| 31 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | view.FindName | unresolved | None |
| 33 | view.FindName | unresolved | None |
| 34 | view.FindName | unresolved | None |
| 35 | baseline.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 36 | baseline.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 40 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 41 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 42 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | request.Keys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 44 | request.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 45 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | ((TextBlock)view.FindName("SelectionCountText")).Text.Contains | unresolved | None |
| 45 | view.FindName | unresolved | None |
| 46 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 46 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | map.ContextMenu!.Items.OfType<MenuItem>().Any | unresolved | None |
| 47 | map.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 47 | .ToString | unresolved | None |
| 47 | .Contains | unresolved | None |
| 48 | .ToString | unresolved | None |
| 48 | .Contains | unresolved | None |
| 49 | CloseMenu | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | new List<CManualInspectionOperationEventArgs> | resolved | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionOperationEventArgs>.List() |
| 51 | operationEvents.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Add(Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 53 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 53 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | keyboardMenu.Items.OfType<MenuItem>().Where(item => item.IsEnabled).ToArray | unresolved | None |
| 54 | keyboardMenu.Items.OfType<MenuItem>().Where | unresolved | None |
| 54 | keyboardMenu.Items.OfType<MenuItem> | unresolved | None |
| 55 | keyboardItems[0].Focus | unresolved | None |
| 55 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | SendKey | candidate | OverloadResolutionFailure |
| 56 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | SendKey | candidate | OverloadResolutionFailure |
| 58 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | SendKey | candidate | OverloadResolutionFailure |
| 60 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 63 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | SendKey | candidate | OverloadResolutionFailure |
| 63 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | new ContextMenu | unresolved | None |
| 67 | systemMenu.Items.Add | unresolved | None |
| 67 | new MenuItem | unresolved | None |
| 68 | new MenuItem | unresolved | None |
| 68 | new MenuItem | unresolved | None |
| 69 | systemMenu.Items.Add | unresolved | None |
| 69 | systemMenu.Items.Add | unresolved | None |
| 69 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | systemFirst.Focus | unresolved | None |
| 70 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | SendKey | candidate | OverloadResolutionFailure |
| 71 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | SendKey | candidate | OverloadResolutionFailure |
| 73 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 79 | Test | candidate | OverloadResolutionFailure |
| 80 | Test | candidate | OverloadResolutionFailure |
| 84 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 84 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 85 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | _application.FindResource | unresolved | None |
| 87 | readonlyMenu.Items.OfType<MenuItem>().All | unresolved | None |
| 87 | readonlyMenu.Items.OfType<MenuItem> | unresolved | None |
| 88 | Test | candidate | OverloadResolutionFailure |
| 88 | readonlyMenu.Items.OfType<MenuItem>().Where(item=>item.Header.ToString()!.StartsWith("이동",StringComparison.Ordinal)&#124;&#124;item.Header.ToString()!.Contains("상세")).All | unresolved | None |
| 88 | readonlyMenu.Items.OfType<MenuItem>().Where | unresolved | None |
| 88 | readonlyMenu.Items.OfType<MenuItem> | unresolved | None |
| 88 | item.Header.ToString()!.StartsWith | unresolved | None |
| 88 | item.Header.ToString | unresolved | None |
| 88 | item.Header.ToString()!.Contains | unresolved | None |
| 88 | item.Header.ToString | unresolved | None |
| 89 | readonlyMenu.Items.OfType<MenuItem>().Single | unresolved | None |
| 89 | readonlyMenu.Items.OfType<MenuItem> | unresolved | None |
| 89 | item.Header.ToString()!.Contains | unresolved | None |
| 89 | item.Header.ToString | unresolved | None |
| 90 | Render | candidate | OverloadResolutionFailure |
| 90 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 90 | CloseMenu | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 92 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | view.FindName | unresolved | None |
| 93 | Invoke | candidate | OverloadResolutionFailure |
| 93 | new RoutedEventArgs | unresolved | None |
| 93 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | files.ContextMenu!.Items.OfType<MenuItem>().All | unresolved | None |
| 94 | files.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 95 | Descendants(view).OfType<Button>().Single | resolved | Button System.Collections.Generic.IEnumerable<Button>.Single<Button>(System.Func<Button, bool>) |
| 95 | Descendants(view).OfType<Button> | resolved | System.Collections.Generic.IEnumerable<Button> System.Collections.IEnumerable.OfType<Button>() |
| 95 | Descendants | candidate | OverloadResolutionFailure |
| 95 | .ToString | unresolved | None |
| 95 | .StartsWith | unresolved | None |
| 96 | .ToString | unresolved | None |
| 96 | .Contains | unresolved | None |
| 97 | Invoke | candidate | OverloadResolutionFailure |
| 97 | new RoutedEventArgs | unresolved | None |
| 97 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | selectionTools.ContextMenu!.Items.OfType<MenuItem>().All | unresolved | None |
| 98 | selectionTools.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 100 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | map.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:365 |
| 101 | new Point | unresolved | None |
| 101 | map.PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:352 |
| 101 | new Vector | unresolved | None |
| 101 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | new Point | unresolved | None |
| 109 | Invoke | candidate | OverloadResolutionFailure |
| 111 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 113 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:335 |
| 113 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Slots(map).All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Rect>>.All<System.Collections.Generic.KeyValuePair<string, Rect>>(System.Func<System.Collections.Generic.KeyValuePair<string, Rect>, bool>) |
| 115 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | map.SelectRectangle | resolved | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1556 |
| 117 | new Rect | unresolved | None |
| 117 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | Field<HashSet<string>>(view, "_selected").Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 118 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Field<HashSet<string>>(view, "_selected").ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 120 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | PrimeGesture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | map.TryCancelGesture | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() · Drilling.UI/Views/CManualInspectionMapControl.cs:358 |
| 122 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | new Vector | unresolved | None |
| 123 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 123 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | PrimeGesture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Invoke | candidate | OverloadResolutionFailure |
| 124 | new MouseEventArgs | unresolved | None |
| 124 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | new Vector | unresolved | None |
| 126 | PrimeGesture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | map.RaiseEvent | unresolved | None |
| 126 | new RoutedEventArgs | unresolved | None |
| 126 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | new Vector | unresolved | None |
| 128 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 128 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | PrimeGesture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 129 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | PrimeGesture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | PrimeGesture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | new Vector | unresolved | None |
| 135 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | PrimeGesture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | new Vector | unresolved | None |
| 137 | map.TryCancelGesture | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() · Drilling.UI/Views/CManualInspectionMapControl.cs:358 |
| 138 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:335 |
| 138 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | map.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:365 |
| 140 | new Point | unresolved | None |
| 141 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | double.IsFinite | candidate | OverloadResolutionFailure |
| 141 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | map.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:365 |
| 142 | new Point | unresolved | None |
| 143 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | double.IsFinite | candidate | OverloadResolutionFailure |
| 143 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | double.IsFinite | candidate | OverloadResolutionFailure |
| 143 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 144 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:335 |
| 144 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 148 | Descendants(view).OfType<Expander>().ToArray | resolved | Expander[] System.Collections.Generic.IEnumerable<Expander>.ToArray<Expander>() |
| 148 | Descendants(view).OfType<Expander> | resolved | System.Collections.Generic.IEnumerable<Expander> System.Collections.IEnumerable.OfType<Expander>() |
| 148 | Descendants | candidate | OverloadResolutionFailure |
| 149 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | search.ApplyTemplate | unresolved | None |
| 151 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 152 | Descendants(search).OfType<UIElement>().FirstOrDefault | resolved | UIElement? System.Collections.Generic.IEnumerable<UIElement>.FirstOrDefault<UIElement>(System.Func<UIElement, bool>) |
| 152 | Descendants(search).OfType<UIElement> | resolved | System.Collections.Generic.IEnumerable<UIElement> System.Collections.IEnumerable.OfType<UIElement>() |
| 152 | Descendants | candidate | OverloadResolutionFailure |
| 152 | element.GetType().Name.Contains | unresolved | None |
| 152 | element.GetType | unresolved | None |
| 153 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | CloseMenu | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | new KeyEventArgs | unresolved | None |
| 159 | PresentationSource.FromVisual | unresolved | None |
| 160 | searchInner.RaiseEvent | unresolved | None |
| 160 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | Test | candidate | OverloadResolutionFailure |
| 161 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 164 | Descendants(view).OfType<Expander> | resolved | System.Collections.Generic.IEnumerable<Expander> System.Collections.IEnumerable.OfType<Expander>() |
| 164 | Descendants | candidate | OverloadResolutionFailure |
| 165 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | view.FindName | unresolved | None |
| 168 | UIElementAutomationPeer.CreatePeerForElement | unresolved | None |
| 169 | Test | candidate | OverloadResolutionFailure |
| 169 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 169 | peer.GetName | unresolved | None |
| 171 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 171 | AutomationProperties.GetHelpText | unresolved | None |
| 171 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 171 | AutomationProperties.GetHelpText | unresolved | None |
| 176 | Descendants(view).OfType<Button>().Single | candidate | OverloadResolutionFailure |
| 176 | Descendants(view).OfType<Button> | resolved | System.Collections.Generic.IEnumerable<Button> System.Collections.IEnumerable.OfType<Button>() |
| 176 | Descendants | candidate | OverloadResolutionFailure |
| 176 | AutomationProperties.GetName | unresolved | None |
| 177 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | AutomationProperties.GetName | unresolved | None |
| 180 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 180 | Field<HashSet<string>>(view, "_selected").ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 180 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 181 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 181 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 182 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 182 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 182 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 184 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 184 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 184 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 186 | fake.Snapshot.Points.Select(p => p.Key == first.Key ? p with { WorkingXUm = 19 } : p).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 186 | fake.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 186 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 187 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 187 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 187 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 187 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 188 | fake.Snapshot.Points.Select((point, index) => index is 10 or 14 ? point with { Key = index == 10 ? "UNASSIGNED-H00" : "INVALID-H09", HeadNo = index == 10 ? 0 : 9, IsMasked = true } : point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 188 | fake.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 190 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 190 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 192 | ChoiceValues | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 192 | view.FindName | unresolved | None |
| 193 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 193 | headChoices.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 193 | headChoices.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 193 | int.Parse | resolved | int int.Parse(string) |
| 194 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 194 | Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all").Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 194 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 196 | Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<ComboBox>().Single | resolved | ComboBox System.Collections.Generic.IEnumerable<ComboBox>.Single<ComboBox>() |
| 196 | Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<ComboBox> | resolved | System.Collections.Generic.IEnumerable<ComboBox> System.Collections.IEnumerable.OfType<ComboBox>() |
| 196 | Descendants | candidate | OverloadResolutionFailure |
| 196 | view.FindName | unresolved | None |
| 197 | ChoiceValues | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | scatterHeads.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 198 | scatterHeads.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 198 | int.Parse | resolved | int int.Parse(string) |
| 200 | baseline.Points.Take(3).Select((p, index) => p with { WorkingJudge = "OK", WorkingXUm = index == 2 ? .08 : 0, WorkingYUm = 0, Source = "MEASURED", IsProxy = false, ReferenceKey = "" }).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 200 | baseline.Points.Take(3).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 200 | baseline.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 202 | new CManualInspectionScatterControl | resolved | Drilling.UI.Views.CManualInspectionScatterControl.CManualInspectionScatterControl() · Drilling.UI/Views/CManualInspectionScatterControl.cs:134 |
| 203 | new Window | unresolved | None |
| 205 | new List<CManualInspectionSelectionEventArgs> | resolved | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.List() |
| 205 | selections.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Add(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 206 | standaloneScatter.Configure | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:150 |
| 206 | scatterWindow.Show | unresolved | None |
| 206 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 207 | Field<List<(string Key, Point Point)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 208 | scatterHits.Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 209 | Invoke | candidate | OverloadResolutionFailure |
| 210 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 210 | overlap.Cast<object>().Count | resolved | int System.Collections.Generic.IEnumerable<object>.Count<object>() |
| 210 | overlap.Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 211 | Invoke | candidate | OverloadResolutionFailure |
| 212 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 214 | Invoke | candidate | OverloadResolutionFailure |
| 215 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | selections[^1].Keys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 215 | selections[^1].Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 215 | duplicate.Take(2).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 215 | duplicate.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 216 | standaloneScatter.Configure | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:150 |
| 216 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 217 | Invoke | candidate | OverloadResolutionFailure |
| 218 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | standaloneScatter.Configure | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:150 |
| 219 | duplicate.Take(2).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 219 | duplicate.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 219 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | Invoke | candidate | OverloadResolutionFailure |
| 221 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Invoke | candidate | OverloadResolutionFailure |
| 223 | new Point | unresolved | None |
| 224 | duplicate.Select((p, index) => p with { WorkingXUm = index == 1 ? 1 : 0, WorkingYUm = index == 2 ? 1 : 0 }).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 224 | duplicate.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 225 | standaloneScatter.Configure | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:150 |
| 225 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 226 | Field<List<(string Key, Point Point)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 227 | scatterHits.Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 228 | scatterHits.Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 229 | scatterHits.Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 230 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 230 | Math.Abs | candidate | OverloadResolutionFailure |
| 231 | Render | candidate | OverloadResolutionFailure |
| 231 | scatterWindow.Close | unresolved | None |
| 237 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 238 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 238 | Contrast | candidate | OverloadResolutionFailure |
| 238 | _application.FindResource | unresolved | None |
| 239 | _application.FindResource | unresolved | None |
| 243 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 243 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 243 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 243 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 244 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 244 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 245 | Descendants(view).OfType<Expander> | resolved | System.Collections.Generic.IEnumerable<Expander> System.Collections.IEnumerable.OfType<Expander>() |
| 245 | Descendants | candidate | OverloadResolutionFailure |
| 246 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 247 | view.FindName | unresolved | None |
| 247 | view.FindName | unresolved | None |
| 249 | Test | candidate | OverloadResolutionFailure |
| 249 | view.FindName | unresolved | None |
| 249 | view.FindName | unresolved | None |
| 251 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 253 | Test | candidate | OverloadResolutionFailure |
| 254 | Test | candidate | OverloadResolutionFailure |
| 256 | view.FindName | unresolved | None |
| 256 | stop.TransformToAncestor(view).TransformBounds | unresolved | None |
| 256 | stop.TransformToAncestor | unresolved | None |
| 256 | new Rect | unresolved | None |
| 257 | Test | candidate | OverloadResolutionFailure |
| 258 | view.FindName | unresolved | None |
| 259 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 259 | context.Text.Contains | unresolved | None |
| 259 | .ToString | unresolved | None |
| 259 | .Contains | unresolved | None |
| 260 | RenderAtScale | candidate | OverloadResolutionFailure |
| 260 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 261 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 265 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 266 | baseline.Points.Select((point, index) => point with { WorkingXUm = new[] { 1.8, 6.5, 13.2, 24.1 }[index % 80 / 20], WorkingYUm = (index % 5 - 2) * .6, WorkingJudge = index % 80 / 20 == 0 ? "OK" : "NG", OriginalJudge = index % 80 / 20 == 0 ? "OK" : "NG", OriginalXUm = new[] { 1.8, 6.5, 13.2, 24.1 }[index % 80 / 20], OriginalYUm = (index % 5 - 2) * .… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 266 | baseline.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 276 | heroPoints.Skip(1).Take(3).Select(point => new CManualInspectionUiCandidateRow { Key = point.Key, Source = "MEASURED", BaseXUm = point.BaseXUm, BaseYUm = point.BaseYUm, DeltaXUm = point.WorkingXUm!.Value, DeltaYUm = point.WorkingYUm!.Value, FinalXUm = point.BaseXUm + point.WorkingXUm.Value, FinalYUm = point.BaseYUm + point.WorkingYUm.Value }).ToArr… | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 276 | heroPoints.Skip(1).Take(3).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 276 | heroPoints.Skip(1).Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 276 | heroPoints.Skip | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Skip<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 276 | new CManualInspectionUiCandidateRow | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow.CManualInspectionUiCandidateRow() · Drilling.UI/Views/CManualInspectionUiContract.cs:129 |
| 279 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 279 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 279 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 279 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 280 | heroPoints.Skip(1).Take(3).Select(point => point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 280 | heroPoints.Skip(1).Take(3).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 280 | heroPoints.Skip(1).Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 280 | heroPoints.Skip | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Skip<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 281 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 281 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 282 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 282 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 283 | view.FindName | unresolved | None |
| 284 | view.FindName | unresolved | None |
| 285 | view.FindName | unresolved | None |
| 285 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 286 | Render | candidate | OverloadResolutionFailure |
| 287 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 287 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 288 | Render | candidate | OverloadResolutionFailure |
| 288 | CloseMenu | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 289 | view.FindName | unresolved | None |
| 290 | view.FindName | unresolved | None |
| 291 | view.FindName | unresolved | None |
| 292 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 293 | view.FindName | unresolved | None |
| 294 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 294 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 294 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 295 | ((FrameworkElement)view.FindName("ScatterPlot")).BringIntoView | unresolved | None |
| 295 | view.FindName | unresolved | None |
| 295 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 296 | Render | candidate | OverloadResolutionFailure |
| 297 | view.FindName | unresolved | None |
| 298 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 299 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 299 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 300 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 301 | Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |
| 301 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 301 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 301 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 301 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 301 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:335 |
| 301 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 301 | watch.Stop | resolved | void System.Diagnostics.Stopwatch.Stop() |
| 302 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 303 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 303 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 304 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 304 | largeSlots.Values.All | candidate | OverloadResolutionFailure |
| 305 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 306 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 307 | Render | candidate | OverloadResolutionFailure |
| 308 | window.Close | unresolved | None |
| 308 | _application.Shutdown | unresolved | None |
| 310 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 310 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 313 | File.WriteAllText | unresolved | None |
| 313 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 313 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks, System.Collections.Generic.List<object> observations>>(<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks, System.Collections.Generic.List<object> observations>, System.Text.Json.JsonSerializerOptions?) |
| 313 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 314 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 314 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures>>(<anonymous type: bool passed,  tests, int failures>, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 18 | local-declaration | 지역 변수를 선언합니다: var observations = new List<object>(); |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: observations = new List<object>() |
| 19 | try | 예외 처리 범위입니다: try |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 22 | assignment | 값을 대상에 대입합니다: Version = 301 |
| 22 | assignment | 값을 대상에 대입합니다: RecipeId = "A3_6GH_긴_레시피_설비별_설정_이름_자동화_PPID_검증용_1234567890" |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240) |
| 22 | local-declaration | 지역 변수를 선언합니다: var baseline = Snapshot(240) with { Version = 301, RecipeId = "A3_6GH_긴_레시피_설비별_설정_이름_자동화_PPID_검증용_1234567890", RunId = "NATIVE:" + new string('A', 64), ActiveRevisionId = "D:/Production/ReviewOffset/A3_6GH_긴_레시피_설비별_설정_이름/2026112 |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: baseline = Snapshot(240) with { Version = 301, RecipeId = "A3_6GH_긴_레시피_설비별_설정_이름_자동화_PPID_검증용_1234567890", RunId = "NATIVE:" + new string('A', 64), ActiveRevisionId = "D:/Production/ReviewOffset/A3_6GH_긴_레시피_설비별_설정_이름/20261120_10 |
| 23 | assignment | 값을 대상에 대입합니다: RunId = "NATIVE:" + new string('A', 64) |
| 23 | assignment | 값을 대상에 대입합니다: ActiveRevisionId = "D:/Production/ReviewOffset/A3_6GH_긴_레시피_설비별_설정_이름/20261120_104550_123.csv&#124;SHA256:" + new string('F', 64) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string('A', 64) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string('F', 64) |
| 24 | assignment | 값을 대상에 대입합니다: StatusText = "현재 기판의 측정 결과와 적용 보정값을 확인했습니다." |
| 24 | assignment | 값을 대상에 대입합니다: Message = "" |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(baseline.Points) |
| 25 | local-declaration | 지역 변수를 선언합니다: var dataBefore = JsonSerializer.Serialize(baseline.Points); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: dataBefore = JsonSerializer.Serialize(baseline.Points) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(baseline) |
| 26 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(baseline); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(baseline) |
| 27 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 27 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting = (_, _, _) => false |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => false } |
| 27 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => false }; |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => false } |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "CELL") |
| 29 | assignment | 값을 대상에 대입합니다: Width = 1120 |
| 29 | assignment | 값을 대상에 대입합니다: Height = 560 |
| 29 | assignment | 값을 대상에 대입합니다: Content = view |
| 29 | assignment | 값을 대상에 대입합니다: Left = -20000 |
| 29 | assignment | 값을 대상에 대입합니다: Top = -20000 |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window { Width = 1120, Height = 560, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 29 | local-declaration | 지역 변수를 선언합니다: var window = new Window { Width = 1120, Height = 560, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None }; |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: window = new Window { Width = 1120, Height = 560, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 30 | assignment | 값을 대상에 대입합니다: ShowInTaskbar = false |
| 30 | assignment | 값을 대상에 대입합니다: ShowActivated = false |
| 30 | assignment | 값을 대상에 대입합니다: WindowStyle = WindowStyle.None |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 32 | local-declaration | 지역 변수를 선언합니다: var map = (CManualInspectionMapControl)view.FindName("PositionMap"); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: map = (CManualInspectionMapControl)view.FindName("PositionMap") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 33 | local-declaration | 지역 변수를 선언합니다: var scatter = (CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: scatter = (CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("SearchBox") |
| 34 | local-declaration | 지역 변수를 선언합니다: var search = (TextBox)view.FindName("SearchBox"); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: search = (TextBox)view.FindName("SearchBox") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: baseline.Points.First(p => p.CellNo == 1 && p.HeadNo == 1 && !p.IsMasked) |
| 35 | local-declaration | 지역 변수를 선언합니다: var first = baseline.Points.First(p => p.CellNo == 1 && p.HeadNo == 1 && !p.IsMasked); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: first = baseline.Points.First(p => p.CellNo == 1 && p.HeadNo == 1 && !p.IsMasked) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: baseline.Points.First(p => p.CellNo == 2 && p.HeadNo == 2 && !p.IsMasked) |
| 36 | local-declaration | 지역 변수를 선언합니다: var hidden = baseline.Points.First(p => p.CellNo == 2 && p.HeadNo == 2 && !p.IsMasked); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: hidden = baseline.Points.First(p => p.CellNo == 2 && p.HeadNo == 2 && !p.IsMasked) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([first.Key, hidden.Key], first.Key)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([first.Key, hidden.Key], first.Key) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 1) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_head", 1) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_hidden_selection_is_preserved_across_cell_head_filter", Field<HashSet<string>>(view, "_selected").SetEquals([first.Key, hidden.Key])) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals([first.Key, hidden.Key]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Request", null!, null!) |
| 43 | local-declaration | 지역 변수를 선언합니다: var request = (CManualInspectionUiRequest)Invoke(view, "Request", null!, null!)!; |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: request = (CManualInspectionUiRequest)Invoke(view, "Request", null!, null!)! |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_hidden_selection_remains_explicit_operation_scope", request.Keys.ToHashSet().SetEquals([first.Key, hidden.Key]) && fake.Calls.Count == 0) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.ToHashSet().SetEquals([first.Key, hidden.Key]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.ToHashSet() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_hidden_selection_is_explained_in_selection_summary", ((TextBlock)view.FindName("SelectionCountText")).Text.Contains("숨김", StringComparison.Ordinal)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("SelectionCountText")).Text.Contains("숨김", StringComparison.Ordinal) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("SelectionCountText") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Any(item => item.Header?.ToString()?.Contains("숨김", StringComparison.Ordinal) == true) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Contains("숨김", StringComparison.Ordinal) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_context_menu_explains_hidden_selection_scope", map.ContextMenu!.Items.OfType<MenuItem>().Any(item => item.Header?.ToString()?.Contains("숨김", StringComparison.Ordinal) == true) &#124;&#124; map.ContextMenu.ToolTip?.ToS… |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Contains("숨김", StringComparison.Ordinal) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseMenu() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CManualInspectionOperationEventArgs>() |
| 50 | local-declaration | 지역 변수를 선언합니다: var operationEvents = new List<CManualInspectionOperationEventArgs>(); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: operationEvents = new List<CManualInspectionOperationEventArgs>() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: operationEvents.Add(value) |
| 51 | local-declaration | 지역 변수를 선언합니다: EventHandler<CManualInspectionOperationEventArgs> recordOperation = (_, value) => operationEvents.Add(value); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: recordOperation = (_, value) => operationEvents.Add(value) |
| 52 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.OperationRequested += recordOperation |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 53 | local-declaration | 지역 변수를 선언합니다: var keyboardMenu = map.ContextMenu!; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: keyboardMenu = map.ContextMenu! |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keyboardMenu.Items.OfType<MenuItem>().Where(item => item.IsEnabled).ToArray() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keyboardMenu.Items.OfType<MenuItem>().Where(item => item.IsEnabled) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keyboardMenu.Items.OfType<MenuItem>() |
| 54 | local-declaration | 지역 변수를 선언합니다: var keyboardItems = keyboardMenu.Items.OfType<MenuItem>().Where(item => item.IsEnabled).ToArray(); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: keyboardItems = keyboardMenu.Items.OfType<MenuItem>().Where(item => item.IsEnabled).ToArray() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keyboardItems[0].Focus() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 55 | local-declaration | 지역 변수를 선언합니다: var flatFocusAccepted = keyboardItems[0].Focus(); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: flatFocusAccepted = keyboardItems[0].Focus() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendKey(keyboardItems[0], Key.Down) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 56 | local-declaration | 지역 변수를 선언합니다: var flatDownEvent = SendKey(keyboardItems[0], Key.Down); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: flatDownEvent = SendKey(keyboardItems[0], Key.Down) |
| 57 | local-declaration | 지역 변수를 선언합니다: var flatDown = keyboardItems[1].IsKeyboardFocusWithin &#124;&#124; keyboardItems[1].IsHighlighted; |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: flatDown = keyboardItems[1].IsKeyboardFocusWithin &#124;&#124; keyboardItems[1].IsHighlighted |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendKey(keyboardItems[1], Key.Up) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 58 | local-declaration | 지역 변수를 선언합니다: var flatUpEvent = SendKey(keyboardItems[1], Key.Up); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: flatUpEvent = SendKey(keyboardItems[1], Key.Up) |
| 59 | local-declaration | 지역 변수를 선언합니다: var flatUp = keyboardItems[0].IsKeyboardFocusWithin &#124;&#124; keyboardItems[0].IsHighlighted; |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: flatUp = keyboardItems[0].IsKeyboardFocusWithin &#124;&#124; keyboardItems[0].IsHighlighted |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendKey(keyboardItems[0], Key.Enter) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_context_routed_enter_activates_only_source_action_and_cancel_keeps_host_unchanged", operationEvents.Count == 1 && operationEvents[0].Action == EN_MANUAL_INSPECTION_UI_ACTION.Move && fake.Calls.Count == 0) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendKey(map.ContextMenu!, Key.Escape) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_context_escape_closes_without_an_operation", map.ContextMenu?.IsOpen != true && operationEvents.Count == 1 && fake.Calls.Count == 0) |
| 65 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.OperationRequested -= recordOperation |
| 66 | assignment | 값을 대상에 대입합니다: PlacementTarget = map |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ContextMenu { PlacementTarget = map } |
| 66 | local-declaration | 지역 변수를 선언합니다: var systemMenu = new ContextMenu { PlacementTarget = map }; |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: systemMenu = new ContextMenu { PlacementTarget = map } |
| 67 | assignment | 값을 대상에 대입합니다: Header = "Native disabled heading" |
| 67 | assignment | 값을 대상에 대입합니다: IsEnabled = false |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: systemMenu.Items.Add(new MenuItem { Header = "Native disabled heading", IsEnabled = false }) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = "Native disabled heading", IsEnabled = false } |
| 68 | assignment | 값을 대상에 대입합니다: Header = "Native first" |
| 68 | assignment | 값을 대상에 대입합니다: Header = "Native next" |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = "Native first" } |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = "Native next" } |
| 68 | local-declaration | 지역 변수를 선언합니다: var systemFirst = new MenuItem { Header = "Native first" }; |
| 68 | local-declaration | 지역 변수를 선언합니다: var systemNext = new MenuItem { Header = "Native next" }; |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: systemFirst = new MenuItem { Header = "Native first" } |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: systemNext = new MenuItem { Header = "Native next" } |
| 69 | assignment | 값을 대상에 대입합니다: systemMenu.IsOpen = true |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: systemMenu.Items.Add(systemFirst) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: systemMenu.Items.Add(systemNext) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: systemFirst.Focus() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 70 | local-declaration | 지역 변수를 선언합니다: var systemFocusAccepted = systemFirst.Focus(); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: systemFocusAccepted = systemFirst.Focus() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendKey(systemFirst, Key.Down) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 71 | local-declaration | 지역 변수를 선언합니다: var systemDownEvent = SendKey(systemFirst, Key.Down); |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: systemDownEvent = SendKey(systemFirst, Key.Down) |
| 72 | local-declaration | 지역 변수를 선언합니다: var systemDown = systemNext.IsKeyboardFocusWithin &#124;&#124; systemNext.IsHighlighted; |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: systemDown = systemNext.IsKeyboardFocusWithin &#124;&#124; systemNext.IsHighlighted |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendKey(systemNext, Key.Up) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 73 | local-declaration | 지역 변수를 선언합니다: var systemUpEvent = SendKey(systemNext, Key.Up); |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: systemUpEvent = SendKey(systemNext, Key.Up) |
| 74 | local-declaration | 지역 변수를 선언합니다: var systemUp = systemFirst.IsKeyboardFocusWithin &#124;&#124; systemFirst.IsHighlighted; |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: systemUp = systemFirst.IsKeyboardFocusWithin &#124;&#124; systemFirst.IsHighlighted |
| 75 | assignment | 값을 대상에 대입합니다: systemMenu.IsOpen = false |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { kind = "directional-menu-keyboard-control-experiment", flatFocusAccepted, systemFocusAccepted, flatDown, flatUp, systemDown, systemUp, flatDownHandled = flatDownEvent.Handled, flatUpHandled = flatU… |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_context_down_key_matches_real_system_control", flatDown) |
| 79 | if | 조건에 따라 분기합니다: if (systemDown &#124;&#124; flatDown) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_context_up_key_matches_real_system_control", flatUp) |
| 80 | if | 조건에 따라 분기합니다: if (systemUp &#124;&#124; flatUp) |
| 82 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[] { "Dark", "Light" }) |
| 84 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 84 | assignment | 값을 대상에 대입합니다: IsReadOnly = true |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, IsReadOnly = true }) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 85 | local-declaration | 지역 변수를 선언합니다: var readonlyMenu = map.ContextMenu!; |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: readonlyMenu = map.ContextMenu! |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.FindResource("PanelBackgroundBrush") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_context_flat_theme_resource_" + theme, ((SolidColorBrush)readonlyMenu.Background).Color == ((SolidColorBrush)_application.FindResource("PanelBackgroundBrush")).Color && readonlyMenu.Items.OfType<MenuItem>().… |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readonlyMenu.Items.OfType<MenuItem>().All(item => item.OverridesDefaultStyle) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readonlyMenu.Items.OfType<MenuItem>() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readonlyMenu.Items.OfType<MenuItem>().Where(item=>item.Header.ToString()!.StartsWith("이동",StringComparison.Ordinal)&#124;&#124;item.Header.ToString()!.Contains("상세")).All(item => item.IsEnabled) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readonlyMenu.Items.OfType<MenuItem>().Where(item=>item.Header.ToString()!.StartsWith("이동",StringComparison.Ordinal)&#124;&#124;item.Header.ToString()!.Contains("상세")) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readonlyMenu.Items.OfType<MenuItem>() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.StartsWith("이동",StringComparison.Ordinal) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("상세") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_context_legacy_flag_keeps_multi_point_commands_available_" + theme, readonlyMenu.Items.OfType<MenuItem>().Where(item=>item.Header.ToString()!.StartsWith("이동",StringComparison.Ordinal)&#124;&#124;item.Header.ToString()… |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readonlyMenu.Items.OfType<MenuItem>().Single(item=>item.Header.ToString()!.Contains("현재 위치")) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readonlyMenu.Items.OfType<MenuItem>() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("현재 위치") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(readonlyMenu, "visual-" + theme.ToLowerInvariant() + "-context-readonly.png") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseMenu() |
| 92 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 92 | assignment | 값을 대상에 대입합니다: IsReadOnly = false |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, IsReadOnly = false }) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Files_Click", files, new RoutedEventArgs()) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 93 | local-declaration | 지역 변수를 선언합니다: var files = (Button)view.FindName("FilesButton"); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: files = (Button)view.FindName("FilesButton") |
| 94 | assignment | 값을 대상에 대입합니다: files.ContextMenu.IsOpen = false |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_file_menu_uses_same_flat_theme", files.ContextMenu!.Items.OfType<MenuItem>().All(item => item.OverridesDefaultStyle)) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.ContextMenu!.Items.OfType<MenuItem>().All(item => item.OverridesDefaultStyle) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.ContextMenu!.Items.OfType<MenuItem>() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view).OfType<Button>() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .StartsWith("선택", StringComparison.Ordinal) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view).OfType<Button>().Single(button => button.Content?.ToString()?.StartsWith("선택", StringComparison.Ordinal) == true && button.ToolTip?.ToString()?.Contains("NG만", StringComparison.Ordinal) == true) |
| 95 | local-declaration | 지역 변수를 선언합니다: var selectionTools = Descendants(view).OfType<Button>().Single(button => button.Content?.ToString()?.StartsWith("선택", StringComparison.Ordinal) == true && button.ToolTip?.ToString()?.Contains("NG만", StringComparison.Ordinal) == tr |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: selectionTools = Descendants(view).OfType<Button>().Single(button => button.Content?.ToString()?.StartsWith("선택", StringComparison.Ordinal) == true && button.ToolTip?.ToString()?.Contains("NG만", StringComparison.Ordinal) == true) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Contains("NG만", StringComparison.Ordinal) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SelectionTools_Click", selectionTools, new RoutedEventArgs()) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 98 | assignment | 값을 대상에 대입합니다: selectionTools.ContextMenu.IsOpen = false |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_selection_menu_uses_same_flat_theme", selectionTools.ContextMenu!.Items.OfType<MenuItem>().All(item => item.OverridesDefaultStyle)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectionTools.ContextMenu!.Items.OfType<MenuItem>().All(item => item.OverridesDefaultStyle) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectionTools.ContextMenu!.Items.OfType<MenuItem>() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 100 | local-declaration | 지역 변수를 선언합니다: var originalSlots = Slots(map); |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: originalSlots = Slots(map) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ZoomAt(1.8, new Point(125, 45)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(125, 45) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.PanBy(new Vector(23, -12)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(23, -12) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 102 | local-declaration | 지역 변수를 선언합니다: var pan = Field<Vector>(map, "_pan"); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: pan = Field<Vector>(map, "_pan") |
| 103 | local-declaration | 지역 변수를 선언합니다: var examined = 0; |
| 103 | local-declaration | 지역 변수를 선언합니다: var matched = true; |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: examined = 0 |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: matched = true |
| 104 | foreach | 컬렉션 요소를 순회합니다: foreach (var entry in originalSlots) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point((entry.Value.Left + entry.Value.Width / 2) * map.Zoom + pan.X, (entry.Value.Top + entry.Value.Height / 2) * map.Zoom + pan.Y) |
| 106 | local-declaration | 지역 변수를 선언합니다: var screen = new Point((entry.Value.Left + entry.Value.Width / 2) * map.Zoom + pan.X, (entry.Value.Top + entry.Value.Height / 2) * map.Zoom + pan.Y); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: screen = new Point((entry.Value.Left + entry.Value.Width / 2) * map.Zoom + pan.X, (entry.Value.Top + entry.Value.Height / 2) * map.Zoom + pan.Y) |
| 108 | continue | 다음 반복으로 진행합니다: continue; |
| 108 | if | 조건에 따라 분기합니다: if (screen.X < 0 &#124;&#124; screen.Y < 0 &#124;&#124; screen.X > map.ActualWidth &#124;&#124; screen.Y > map.ActualHeight) |
| 109 | assignment | 값을 대상에 대입합니다: matched &= ((CManualInspectionUiPoint?)Invoke(map, "Hit", screen))?.Key == entry.Key |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "Hit", screen) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_zoom_pan_hit_matches_exact_transformed_point", examined > 0 && matched, new { examined }) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_zoom_pan_does_not_change_source_or_dispatch_work", fake.Calls.Count == 0 && JsonSerializer.Serialize(fake.Snapshot.Points) == dataBefore) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(fake.Snapshot.Points) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "NG") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_filter_does_not_repack_matrix_coordinates", Slots(map).All(entry => originalSlots[entry.Key] == entry.Value)) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map).All(entry => originalSlots[entry.Key] == entry.Value) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "ALL") |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.SelectRectangle(new Rect(0, 0, map.ActualWidth, map.ActualHeight), true) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, map.ActualWidth, map.ActualHeight) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").Contains(hidden.Key) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_additive_drag_keeps_selected_hidden_points", Field<HashSet<string>>(view, "_selected").Contains(hidden.Key) && Field<HashSet<string>>(view, "_selected").Count == Field<IReadOnlyList<CManualInspectionUiPoint>… |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_visible") |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").ToHashSet() |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 120 | local-declaration | 지역 변수를 선언합니다: var selectedBeforeCancel = Field<HashSet<string>>(view, "_selected").ToHashSet(); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: selectedBeforeCancel = Field<HashSet<string>>(view, "_selected").ToHashSet() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrimeGesture(map) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_escape_cancels_pan_and_restores_previous_visual_position", map.TryCancelGesture() && !Field<bool>(map, "_gesture") && Field<Vector>(map, "_pan") == new Vector(7, 11)) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.TryCancelGesture() |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map, "_gesture") |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(7, 11) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_cancelled_gesture_never_changes_selection_or_work", Field<HashSet<string>>(view, "_selected").SetEquals(selectedBeforeCancel) && fake.Calls.Count == 0) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals(selectedBeforeCancel) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrimeGesture(map) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "OnLostMouseCapture", new MouseEventArgs(Mouse.PrimaryDevice, 1)) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MouseEventArgs(Mouse.PrimaryDevice, 1) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_capture_loss_cancels_gesture_and_restores_pan", !Field<bool>(map, "_gesture") && Field<Vector>(map, "_pan") == new Vector(7, 11)) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map, "_gesture") |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(7, 11) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrimeGesture(map) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RaiseEvent(new RoutedEventArgs(FrameworkElement.UnloadedEvent)) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(FrameworkElement.UnloadedEvent) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map, "_gesture") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(7, 11) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_unload_cancels_gesture_without_selection_or_work", !Field<bool>(map, "_gesture") && Field<Vector>(map, "_pan") == new Vector(7, 11) && Field<HashSet<string>>(view, "_selected").SetEquals(selectedBeforeCancel… |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals(selectedBeforeCancel) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 129 | assignment | 값을 대상에 대입합니다: Version = 302 |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrimeGesture(map) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 302 }) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_external_snapshot_cancels_stale_drag", !Field<bool>(map, "_gesture") && fake.Calls.Count == 0) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map, "_gesture") |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrimeGesture(map) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_head", 2) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_scope_change_cancels_stale_drag", !Field<bool>(map, "_gesture") && fake.Calls.Count == 0) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map, "_gesture") |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrimeGesture(map) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "NG") |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_same_version_filter_change_cancels_drag_and_restores_pan", !Field<bool>(map, "_gesture") && Field<Vector>(map, "_pan") == new Vector(7, 11) && fake.Calls.Count == 0) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map, "_gesture") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(7, 11) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "ALL") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrimeGesture(map) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_same_scope_selection_refresh_preserves_active_gesture", Field<bool>(map, "_gesture") && Field<Vector>(map, "_pan") == new Vector(37, 51)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map, "_gesture") |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(37, 51) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.TryCancelGesture() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 139 | local-declaration | 지역 변수를 선언합니다: var zoomBefore = map.Zoom; |
| 139 | variable-initializer | 변수의 초기값을 지정합니다: zoomBefore = map.Zoom |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ZoomAt(invalid, new Point(20, 20)) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(20, 20) |
| 140 | foreach | 컬렉션 요소를 순회합니다: foreach (var invalid in new[] { double.NaN, double.PositiveInfinity, double.NegativeInfinity, 0d, -1d }) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_invalid_zoom_factor_cannot_poison_view_state", map.Zoom == zoomBefore && double.IsFinite(Field<Vector>(map, "_pan").X)) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(Field<Vector>(map, "_pan").X) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ZoomAt(1.1, new Point(double.NaN, 10)) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(double.NaN, 10) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_invalid_zoom_origin_cannot_poison_pan", double.IsFinite(Field<Vector>(map, "_pan").X) && double.IsFinite(Field<Vector>(map, "_pan").Y)) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(Field<Vector>(map, "_pan").X) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(Field<Vector>(map, "_pan").Y) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 146 | variable-initializer | 변수의 초기값을 지정합니다: pass = 0 |
| 146 | for | 초기화·조건·증감이 있는 반복입니다: for (var pass = 0; pass < 3; pass++) |
| 148 | assignment | 값을 대상에 대입합니다: expander.IsExpanded = true |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view).OfType<Expander>().ToArray() |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view).OfType<Expander>() |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view) |
| 148 | foreach | 컬렉션 요소를 순회합니다: foreach (var expander in Descendants(view).OfType<Expander>().ToArray()) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: search.ApplyTemplate() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(search).OfType<UIElement>().FirstOrDefault(element => element.GetType().Name.Contains("TextBoxView", StringComparison.Ordinal)) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(search).OfType<UIElement>() |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(search) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: element.GetType().Name.Contains("TextBoxView", StringComparison.Ordinal) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: element.GetType() |
| 152 | local-declaration | 지역 변수를 선언합니다: var searchInner = Descendants(search).OfType<UIElement>().FirstOrDefault(element => element.GetType().Name.Contains("TextBoxView", StringComparison.Ordinal)); |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: searchInner = Descendants(search).OfType<UIElement>().FirstOrDefault(element => element.GetType().Name.Contains("TextBoxView", StringComparison.Ordinal)) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_text_input_uses_real_inner_editor_event_source", searchInner is not null) |
| 154 | if | 조건에 따라 분기합니다: if (searchInner is not null) |
| 156 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in new[] { Key.Apps, Key.Enter, Key.Space, Key.Left, Key.Right }) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseMenu() |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 158 | local-declaration | 지역 변수를 선언합니다: var calls = fake.Calls.Count; |
| 158 | local-declaration | 지역 변수를 선언합니다: var beforePan = Field<Vector>(map, "_pan"); |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: calls = fake.Calls.Count |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: beforePan = Field<Vector>(map, "_pan") |
| 159 | assignment | 값을 대상에 대입합니다: RoutedEvent = Keyboard.PreviewKeyDownEvent |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new KeyEventArgs(Keyboard.PrimaryDevice, PresentationSource.FromVisual(view), 1, key) { RoutedEvent = Keyboard.PreviewKeyDownEvent } |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PresentationSource.FromVisual(view) |
| 159 | local-declaration | 지역 변수를 선언합니다: var args = new KeyEventArgs(Keyboard.PrimaryDevice, PresentationSource.FromVisual(view), 1, key) { RoutedEvent = Keyboard.PreviewKeyDownEvent }; |
| 159 | variable-initializer | 변수의 초기값을 지정합니다: args = new KeyEventArgs(Keyboard.PrimaryDevice, PresentationSource.FromVisual(view), 1, key) { RoutedEvent = Keyboard.PreviewKeyDownEvent } |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: searchInner.RaiseEvent(args) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_inner_textbox_key_" + key + "_does_not_open_map_or_execute_work", map.ContextMenu?.IsOpen != true && fake.Calls.Count == calls && Field<Vector>(map, "_pan") == beforePan) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 164 | assignment | 값을 대상에 대입합니다: expander.IsExpanded = false |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view).OfType<Expander>() |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view) |
| 164 | foreach | 컬렉션 요소를 순회합니다: foreach (var expander in Descendants(view).OfType<Expander>()) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StopButton") |
| 166 | foreach | 컬렉션 요소를 순회합니다: foreach (var control in new FrameworkElement[] { map, scatter, search, (Button)view.FindName("StopButton") }) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UIElementAutomationPeer.CreatePeerForElement((UIElement)control) |
| 168 | local-declaration | 지역 변수를 선언합니다: var peer = UIElementAutomationPeer.CreatePeerForElement((UIElement)control); |
| 168 | variable-initializer | 변수의 초기값을 지정합니다: peer = UIElementAutomationPeer.CreatePeerForElement((UIElement)control) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_accessibility_peer_name_" + control.Name, peer is not null && !string.IsNullOrWhiteSpace(peer.GetName())) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(peer.GetName()) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: peer.GetName() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_map_scatter_accessibility_explains_visual_only_navigation", !string.IsNullOrWhiteSpace(AutomationProperties.GetHelpText(map)) && !string.IsNullOrWhiteSpace(AutomationProperties.GetHelpText(scatter))) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(AutomationProperties.GetHelpText(map)) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.GetHelpText(map) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(AutomationProperties.GetHelpText(scatter)) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.GetHelpText(scatter) |
| 172 | foreach | 컬렉션 요소를 순회합니다: foreach (var symbol in new[] { "+", "−" }) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view).OfType<Button>().Single(button => AutomationProperties.GetName(button) == (symbol == "+" ? "지도 확대" : "지도 축소")) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view).OfType<Button>() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.GetName(button) |
| 176 | conditional-expression | 조건에 따라 결과식을 선택합니다: symbol == "+" ? "지도 확대" : "지도 축소" |
| 176 | local-declaration | 지역 변수를 선언합니다: var iconButton = Descendants(view).OfType<Button>().Single(button => AutomationProperties.GetName(button) == (symbol == "+" ? "지도 확대" : "지도 축소")); |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: iconButton = Descendants(view).OfType<Button>().Single(button => AutomationProperties.GetName(button) == (symbol == "+" ? "지도 확대" : "지도 축소")) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_icon_button_has_descriptive_accessibility_name_" + symbol, AutomationProperties.GetName(iconButton).Length >= 4 && iconButton.ToolTip is not null) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.GetName(iconButton) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(view, "_points") |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").ToHashSet() |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 180 | local-declaration | 지역 변수를 선언합니다: var dictBefore = Private(view, "_points"); |
| 180 | local-declaration | 지역 변수를 선언합니다: var metricsBefore = scatter.Metrics; |
| 180 | local-declaration | 지역 변수를 선언합니다: var cachedSelection = Field<HashSet<string>>(view, "_selected").ToHashSet(); |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: dictBefore = Private(view, "_points") |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: metricsBefore = scatter.Metrics |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: cachedSelection = Field<HashSet<string>>(view, "_selected").ToHashSet() |
| 181 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 181 | assignment | 값을 대상에 대입합니다: StatusText = "같은 원시값의 진행 상태만 갱신" |
| 181 | assignment | 값을 대상에 대입합니다: IsBusy = true |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, StatusText = "같은 원시값의 진행 상태만 갱신", IsBusy = true }) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_progress_only_snapshot_reuses_point_dictionary", ReferenceEquals(dictBefore, Private(view, "_points"))) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(dictBefore, Private(view, "_points")) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(view, "_points") |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_progress_only_snapshot_reuses_scatter_statistics", ReferenceEquals(metricsBefore, scatter.Metrics)) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(metricsBefore, scatter.Metrics) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_progress_only_snapshot_preserves_selection_without_work", Field<HashSet<string>>(view, "_selected").SetEquals(cachedSelection) && fake.Calls.Count == 0) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals(cachedSelection) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 185 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 185 | assignment | 값을 대상에 대입합니다: IsBusy = false |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, IsBusy = false, Points = fake.Snapshot.Points.Select(p => p.Key == first.Key ? p with { WorkingXUm = 19 } : p).ToArray() }) |
| 186 | assignment | 값을 대상에 대입합니다: Points = fake.Snapshot.Points.Select(p => p.Key == first.Key ? p with { WorkingXUm = 19 } : p).ToArray() |
| 186 | assignment | 값을 대상에 대입합니다: WorkingXUm = 19 |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select(p => p.Key == first.Key ? p with { WorkingXUm = 19 } : p).ToArray() |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select(p => p.Key == first.Key ? p with { WorkingXUm = 19 } : p) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 186 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key == first.Key ? p with { WorkingXUm = 19 } : p |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_new_measurement_array_invalidates_dictionary_and_scatter_cache", !ReferenceEquals(dictBefore, Private(view, "_points")) && !ReferenceEquals(metricsBefore, scatter.Metrics)) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(dictBefore, Private(view, "_points")) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(view, "_points") |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(metricsBefore, scatter.Metrics) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select((point, index) => index is 10 or 14 ? point with { Key = index == 10 ? "UNASSIGNED-H00" : "INVALID-H09", HeadNo = index == 10 ? 0 : 9, IsMasked = true } : point).ToArray() |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select((point, index) => index is 10 or 14 ? point with { Key = index == 10 ? "UNASSIGNED-H00" : "INVALID-H09", HeadNo = index == 10 ? 0 : 9, IsMasked = true } : point) |
| 188 | conditional-expression | 조건에 따라 결과식을 선택합니다: index is 10 or 14 ? point with { Key = index == 10 ? "UNASSIGNED-H00" : "INVALID-H09", HeadNo = index == 10 ? 0 : 9, IsMasked = true } : point |
| 188 | local-declaration | 지역 변수를 선언합니다: var unassigned = fake.Snapshot.Points.Select((point, index) => index is 10 or 14 ? point with { Key = index == 10 ? "UNASSIGNED-H00" : "INVALID-H09", HeadNo = index == 10 ? 0 : 9, IsMasked = true } : point).ToArray(); |
| 188 | variable-initializer | 변수의 초기값을 지정합니다: unassigned = fake.Snapshot.Points.Select((point, index) => index is 10 or 14 ? point with { Key = index == 10 ? "UNASSIGNED-H00" : "INVALID-H09", HeadNo = index == 10 ? 0 : 9, IsMasked = true } : point).ToArray() |
| 189 | assignment | 값을 대상에 대입합니다: Key = index == 10 ? "UNASSIGNED-H00" : "INVALID-H09" |
| 189 | assignment | 값을 대상에 대입합니다: HeadNo = index == 10 ? 0 : 9 |
| 189 | assignment | 값을 대상에 대입합니다: IsMasked = true |
| 189 | conditional-expression | 조건에 따라 결과식을 선택합니다: index == 10 ? "UNASSIGNED-H00" : "INVALID-H09" |
| 189 | conditional-expression | 조건에 따라 결과식을 선택합니다: index == 10 ? 0 : 9 |
| 190 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 190 | assignment | 값을 대상에 대입합니다: Points = unassigned |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = fake.Snapshot.Version + 1, Points = unassigned }) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 1) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_head", 0) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChoiceValues((ComboBox)view.FindName("HeadFilter")) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("HeadFilter") |
| 192 | local-declaration | 지역 변수를 선언합니다: var headChoices = ChoiceValues((ComboBox)view.FindName("HeadFilter")); |
| 192 | variable-initializer | 변수의 초기값을 지정합니다: headChoices = ChoiceValues((ComboBox)view.FindName("HeadFilter")) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_head_filter_has_single_all_and_only_real_scanners", headChoices.Count(value => value == "0") == 1 && headChoices.All(value => int.Parse(value) is >= 0 and <= 8)) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headChoices.Count(value => value == "0") |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headChoices.All(value => int.Parse(value) is >= 0 and <= 8) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(value) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_unassigned_masked_head_remains_in_matrix_geometry", Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all").Any(point => point.HeadNo == 0 && point.IsMasked)) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all").Any(point => point.HeadNo == 0 && point.IsMasked) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all") |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "HEAD") |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<ComboBox>().Single() |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<ComboBox>() |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants((FrameworkElement)view.FindName("ScatterScopeControls")) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterScopeControls") |
| 196 | local-declaration | 지역 변수를 선언합니다: var headCombo = Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<ComboBox>().Single(); |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: headCombo = Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<ComboBox>().Single() |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChoiceValues(headCombo) |
| 197 | local-declaration | 지역 변수를 선언합니다: var scatterHeads = ChoiceValues(headCombo); |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: scatterHeads = ChoiceValues(headCombo) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_scatter_head_options_do_not_duplicate_unassigned_head_as_all", scatterHeads.Count(value => value == "0") == 1 && scatterHeads.All(value => int.Parse(value) is >= 0 and <= 8)) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatterHeads.Count(value => value == "0") |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatterHeads.All(value => int.Parse(value) is >= 0 and <= 8) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(value) |
| 200 | assignment | 값을 대상에 대입합니다: WorkingJudge = "OK" |
| 200 | assignment | 값을 대상에 대입합니다: WorkingXUm = index == 2 ? .08 : 0 |
| 200 | assignment | 값을 대상에 대입합니다: WorkingYUm = 0 |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: baseline.Points.Take(3) |
| 200 | conditional-expression | 조건에 따라 결과식을 선택합니다: index == 2 ? .08 : 0 |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: baseline.Points.Take(3).Select((p, index) => p with { WorkingJudge = "OK", WorkingXUm = index == 2 ? .08 : 0, WorkingYUm = 0, Source = "MEASURED", IsProxy = false, ReferenceKey = "" }).ToArray() |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: baseline.Points.Take(3).Select((p, index) => p with { WorkingJudge = "OK", WorkingXUm = index == 2 ? .08 : 0, WorkingYUm = 0, Source = "MEASURED", IsProxy = false, ReferenceKey = "" }) |
| 200 | local-declaration | 지역 변수를 선언합니다: var duplicate = baseline.Points.Take(3).Select((p, index) => p with { WorkingJudge = "OK", WorkingXUm = index == 2 ? .08 : 0, WorkingYUm = 0, Source = "MEASURED", IsProxy = false, ReferenceKey = "" }).ToArray(); |
| 200 | variable-initializer | 변수의 초기값을 지정합니다: duplicate = baseline.Points.Take(3).Select((p, index) => p with { WorkingJudge = "OK", WorkingXUm = index == 2 ? .08 : 0, WorkingYUm = 0, Source = "MEASURED", IsProxy = false, ReferenceKey = "" }).ToArray() |
| 201 | assignment | 값을 대상에 대입합니다: Source = "MEASURED" |
| 201 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 201 | assignment | 값을 대상에 대입합니다: ReferenceKey = "" |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionScatterControl() |
| 202 | local-declaration | 지역 변수를 선언합니다: var standaloneScatter = new CManualInspectionScatterControl(); |
| 202 | variable-initializer | 변수의 초기값을 지정합니다: standaloneScatter = new CManualInspectionScatterControl() |
| 203 | assignment | 값을 대상에 대입합니다: Width = 600 |
| 203 | assignment | 값을 대상에 대입합니다: Height = 450 |
| 203 | assignment | 값을 대상에 대입합니다: Content = standaloneScatter |
| 203 | assignment | 값을 대상에 대입합니다: Left = -20000 |
| 203 | assignment | 값을 대상에 대입합니다: Top = -20000 |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window { Width = 600, Height = 450, Content = standaloneScatter, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 203 | local-declaration | 지역 변수를 선언합니다: var scatterWindow = new Window { Width = 600, Height = 450, Content = standaloneScatter, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None }; |
| 203 | variable-initializer | 변수의 초기값을 지정합니다: scatterWindow = new Window { Width = 600, Height = 450, Content = standaloneScatter, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 204 | assignment | 값을 대상에 대입합니다: ShowInTaskbar = false |
| 204 | assignment | 값을 대상에 대입합니다: ShowActivated = false |
| 204 | assignment | 값을 대상에 대입합니다: WindowStyle = WindowStyle.None |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CManualInspectionSelectionEventArgs>() |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selections.Add(value) |
| 205 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: standaloneScatter.SelectionRequested += (_, value) => selections.Add(value) |
| 205 | local-declaration | 지역 변수를 선언합니다: var selections = new List<CManualInspectionSelectionEventArgs>(); |
| 205 | variable-initializer | 변수의 초기값을 지정합니다: selections = new List<CManualInspectionSelectionEventArgs>() |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: standaloneScatter.Configure(duplicate, [], false, 5, 5, "") |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatterWindow.Show() |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key, Point Point)>>(standaloneScatter, "_hits") |
| 207 | local-declaration | 지역 변수를 선언합니다: var scatterHits = Field<List<(string Key, Point Point)>>(standaloneScatter, "_hits"); |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: scatterHits = Field<List<(string Key, Point Point)>>(standaloneScatter, "_hits") |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatterHits.Single(hit => hit.Key == duplicate[0].Key) |
| 208 | local-declaration | 지역 변수를 선언합니다: var coincident = scatterHits.Single(hit => hit.Key == duplicate[0].Key).Point; |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: coincident = scatterHits.Single(hit => hit.Key == duplicate[0].Key).Point |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(standaloneScatter, "HitGroup", coincident) |
| 209 | local-declaration | 지역 변수를 선언합니다: var overlap = (IEnumerable)Invoke(standaloneScatter, "HitGroup", coincident)!; |
| 209 | variable-initializer | 변수의 초기값을 지정합니다: overlap = (IEnumerable)Invoke(standaloneScatter, "HitGroup", coincident)! |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_scatter_hit_group_excludes_nearby_distinct_measurement", overlap.Cast<object>().Count() == 2 && scatterHits.Count == 3) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: overlap.Cast<object>().Count() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: overlap.Cast<object>() |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(standaloneScatter, "SelectHit", coincident, false) |
| 211 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < 3; i++) |
| 211 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_coincident_scatter_clicks_cycle_individual_points", selections.Count == 3 && selections[0].Keys.Count == 1 && selections[1].Keys.Count == 1 && selections[0].Keys[0] != selections[1].Keys[0] && selections[2].… |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(standaloneScatter, "SelectHit", coincident, true) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_ctrl_scatter_click_adds_only_coincident_group", selections[^1].Additive && !selections[^1].Toggle && selections[^1].Keys.ToHashSet().SetEquals(duplicate.Take(2).Select(p => p.Key))) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selections[^1].Keys.ToHashSet().SetEquals(duplicate.Take(2).Select(p => p.Key)) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selections[^1].Keys.ToHashSet() |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: duplicate.Take(2).Select(p => p.Key) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: duplicate.Take(2) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: standaloneScatter.Configure(duplicate, [duplicate[0].Key], false, 5, 5, "") |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(standaloneScatter, "SelectHit", coincident, true) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_partial_coincident_selection_ctrl_adds_missing_points_without_inverting", selections[^1].Additive && !selections[^1].Toggle && selections[^1].Keys.Count == 2) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: standaloneScatter.Configure(duplicate, duplicate.Take(2).Select(p => p.Key), false, 5, 5, "") |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: duplicate.Take(2).Select(p => p.Key) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: duplicate.Take(2) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(standaloneScatter, "SelectHit", coincident, true) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_fully_selected_coincident_group_ctrl_toggles_group_off", selections[^1].Additive && selections[^1].Toggle && selections[^1].Keys.Count == 2) |
| 222 | local-declaration | 지역 변수를 선언합니다: var selectedCount = selections.Count; |
| 222 | variable-initializer | 변수의 초기값을 지정합니다: selectedCount = selections.Count |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_blank_scatter_click_does_not_select_remote_point", !(bool)Invoke(standaloneScatter, "SelectHit", new Point(-100, -100), false)! && selections.Count == selectedCount) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(standaloneScatter, "SelectHit", new Point(-100, -100), false) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(-100, -100) |
| 224 | assignment | 값을 대상에 대입합니다: WorkingXUm = index == 1 ? 1 : 0 |
| 224 | assignment | 값을 대상에 대입합니다: WorkingYUm = index == 2 ? 1 : 0 |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: duplicate.Select((p, index) => p with { WorkingXUm = index == 1 ? 1 : 0, WorkingYUm = index == 2 ? 1 : 0 }).ToArray() |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: duplicate.Select((p, index) => p with { WorkingXUm = index == 1 ? 1 : 0, WorkingYUm = index == 2 ? 1 : 0 }) |
| 224 | conditional-expression | 조건에 따라 결과식을 선택합니다: index == 1 ? 1 : 0 |
| 224 | conditional-expression | 조건에 따라 결과식을 선택합니다: index == 2 ? 1 : 0 |
| 224 | local-declaration | 지역 변수를 선언합니다: var axisPoints = duplicate.Select((p, index) => p with { WorkingXUm = index == 1 ? 1 : 0, WorkingYUm = index == 2 ? 1 : 0 }).ToArray(); |
| 224 | variable-initializer | 변수의 초기값을 지정합니다: axisPoints = duplicate.Select((p, index) => p with { WorkingXUm = index == 1 ? 1 : 0, WorkingYUm = index == 2 ? 1 : 0 }).ToArray() |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: standaloneScatter.Configure(axisPoints, [], false, 5, 5, "") |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 226 | assignment | 값을 대상에 대입합니다: scatterHits = Field<List<(string Key, Point Point)>>(standaloneScatter, "_hits") |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key, Point Point)>>(standaloneScatter, "_hits") |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatterHits.Single(hit => hit.Key == axisPoints[0].Key) |
| 227 | local-declaration | 지역 변수를 선언합니다: var originPixel = scatterHits.Single(hit => hit.Key == axisPoints[0].Key).Point; |
| 227 | variable-initializer | 변수의 초기값을 지정합니다: originPixel = scatterHits.Single(hit => hit.Key == axisPoints[0].Key).Point |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatterHits.Single(hit => hit.Key == axisPoints[1].Key) |
| 228 | local-declaration | 지역 변수를 선언합니다: var xPixel = scatterHits.Single(hit => hit.Key == axisPoints[1].Key).Point; |
| 228 | variable-initializer | 변수의 초기값을 지정합니다: xPixel = scatterHits.Single(hit => hit.Key == axisPoints[1].Key).Point |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatterHits.Single(hit => hit.Key == axisPoints[2].Key) |
| 229 | local-declaration | 지역 변수를 선언합니다: var yPixel = scatterHits.Single(hit => hit.Key == axisPoints[2].Key).Point; |
| 229 | variable-initializer | 변수의 초기값을 지정합니다: yPixel = scatterHits.Single(hit => hit.Key == axisPoints[2].Key).Point |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_scatter_uses_equal_xy_scale_and_positive_y_up", Math.Abs((xPixel - originPixel).Length - (yPixel - originPixel).Length) < 1e-8 && xPixel.X > originPixel.X && yPixel.Y < originPixel.Y) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs((xPixel - originPixel).Length - (yPixel - originPixel).Length) |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(standaloneScatter, "visual-scatter-overlap-and-scale.png") |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatterWindow.Close() |
| 233 | local-declaration | 지역 변수를 선언합니다: (double Width, double Height, double Scale, string Label)[] layouts = [(1480, 900, 1, "wide"), (1120, 560, 1, "compact"), (1400d / 1.25, 900d / 1.25, 1.25, "dpi125"), (1400d / 1.5, 900d / 1.5, 1.5, "dpi150")]; |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: layouts = [(1480, 900, 1, "wide"), (1120, 560, 1, "compact"), (1400d / 1.25, 900d / 1.25, 1.25, "dpi125"), (1400d / 1.5, 900d / 1.5, 1.5, "dpi150")] |
| 235 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[] { "Light", "Dark" }) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.FindResource("TextPrimaryBrush") |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_primary_text_contrast_" + theme, Contrast(((SolidColorBrush)_application.FindResource("TextPrimaryBrush")).Color, ((SolidColorBrush)_application.FindResource("PanelBackgroundBrush")).Color) >= 4.5) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Contrast(((SolidColorBrush)_application.FindResource("TextPrimaryBrush")).Color, ((SolidColorBrush)_application.FindResource("PanelBackgroundBrush")).Color) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.FindResource("PanelBackgroundBrush") |
| 240 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in layouts) |
| 242 | assignment | 값을 대상에 대입합니다: window.Width = layout.Width |
| 242 | assignment | 값을 대상에 대입합니다: window.Height = layout.Height |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 1) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_head", 0) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_query", "") |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "ALL") |
| 244 | assignment | 값을 대상에 대입합니다: Version = fake.Snapshot.Version + 1 |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(baseline with { Version = fake.Snapshot.Version + 1 }) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 245 | assignment | 값을 대상에 대입합니다: expander.IsExpanded = false |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view).OfType<Expander>() |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(view) |
| 245 | foreach | 컬렉션 요소를 순회합니다: foreach (var expander in Descendants(view).OfType<Expander>()) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorScroll") |
| 247 | local-declaration | 지역 변수를 선언합니다: var workspace = (ScrollViewer)view.FindName("WorkspaceScroll"); |
| 247 | local-declaration | 지역 변수를 선언합니다: var inspector = (ScrollViewer)view.FindName("InspectorScroll"); |
| 247 | variable-initializer | 변수의 초기값을 지정합니다: workspace = (ScrollViewer)view.FindName("WorkspaceScroll") |
| 247 | variable-initializer | 변수의 초기값을 지정합니다: inspector = (ScrollViewer)view.FindName("InspectorScroll") |
| 248 | local-declaration | 지역 변수를 선언합니다: var suffix = theme + "_" + layout.Label; |
| 248 | variable-initializer | 변수의 초기값을 지정합니다: suffix = theme + "_" + layout.Label |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_default_sections_collapsed_" + suffix, !((Expander)view.FindName("ResultsSection")).IsExpanded && !((Expander)view.FindName("ScatterSection")).IsExpanded) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultsSection") |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 250 | local-declaration | 지역 변수를 선언합니다: var actualMapFrame = (Border)map.Parent; |
| 250 | variable-initializer | 변수의 초기값을 지정합니다: actualMapFrame = (Border)map.Parent |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_map_not_clipped_" + suffix, actualMapFrame.ActualHeight - actualMapFrame.BorderThickness.Top - actualMapFrame.BorderThickness.Bottom - actualMapFrame.Padding.Top - actualMapFrame.Padding.Bottom + 1 >= map.Ac… |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_no_horizontal_overflow_" + suffix, workspace.ScrollableWidth <= 1 && (!inspector.IsVisible &#124;&#124; inspector.ScrollableWidth <= 1) && view.ActualWidth <= layout.Width + 1) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_no_default_vertical_scroll_" + suffix, workspace.ScrollableHeight <= 1 && (!inspector.IsVisible &#124;&#124; inspector.ScrollableHeight <= 1), new { workspace.ScrollableHeight, inspectorScroll = inspector.ScrollableHe… |
| 254 | if | 조건에 따라 분기합니다: if (layout.Label != "dpi150") |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StopButton") |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stop.TransformToAncestor(view).TransformBounds(new Rect(stop.RenderSize)) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stop.TransformToAncestor(view) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(stop.RenderSize) |
| 256 | local-declaration | 지역 변수를 선언합니다: var stop = (Button)view.FindName("StopButton"); |
| 256 | local-declaration | 지역 변수를 선언합니다: var stopBounds = stop.TransformToAncestor(view).TransformBounds(new Rect(stop.RenderSize)); |
| 256 | variable-initializer | 변수의 초기값을 지정합니다: stop = (Button)view.FindName("StopButton") |
| 256 | variable-initializer | 변수의 초기값을 지정합니다: stopBounds = stop.TransformToAncestor(view).TransformBounds(new Rect(stop.RenderSize)) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_stop_button_visible_" + suffix, stop.IsVisible && stop.ActualHeight >= 30 && stopBounds.Left >= 0 && stopBounds.Right <= view.ActualWidth + 1 && stopBounds.Bottom <= view.ActualHeight + 1) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ContextText") |
| 258 | local-declaration | 지역 변수를 선언합니다: var context = (TextBlock)view.FindName("ContextText"); |
| 258 | variable-initializer | 변수의 초기값을 지정합니다: context = (TextBlock)view.FindName("ContextText") |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_long_context_is_available_without_expanding_layout_" + suffix, context.Text.Contains("Recipe", StringComparison.Ordinal) && context.ToolTip?.ToString()?.Contains(baseline.RunId, StringComparison.Ordinal) == … |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Text.Contains("Recipe", StringComparison.Ordinal) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Contains(baseline.RunId, StringComparison.Ordinal) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RenderAtScale(view, "visual-" + theme.ToLowerInvariant() + "-" + layout.Label + ".png", layout.Scale) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { theme, layout.Label, layout.Scale, view.ActualWidth, view.ActualHeight, mapWidth = map.ActualWidth, mapHeight = map.ActualHeight, workspaceScroll = workspace.ScrollableHeight, inspectorScroll = ins… |
| 265 | assignment | 값을 대상에 대입합니다: window.Width = 1480 |
| 265 | assignment | 값을 대상에 대입합니다: window.Height = 900 |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: baseline.Points.Select((point, index) => point with { WorkingXUm = new[] { 1.8, 6.5, 13.2, 24.1 }[index % 80 / 20], WorkingYUm = (index % 5 - 2) * .6, WorkingJudge = index % 80 / 20 == 0 ? "OK" : "NG", OriginalJudge = in… |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: baseline.Points.Select((point, index) => point with { WorkingXUm = new[] { 1.8, 6.5, 13.2, 24.1 }[index % 80 / 20], WorkingYUm = (index % 5 - 2) * .6, WorkingJudge = index % 80 / 20 == 0 ? "OK" : "NG", OriginalJudge = in… |
| 266 | local-declaration | 지역 변수를 선언합니다: var heroPoints = baseline.Points.Select((point, index) => point with { WorkingXUm = new[] { 1.8, 6.5, 13.2, 24.1 }[index % 80 / 20], WorkingYUm = (index % 5 - 2) * .6, WorkingJudge = index % 80 / 20 == 0 ? "OK" : "NG", OriginalJud |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: heroPoints = baseline.Points.Select((point, index) => point with { WorkingXUm = new[] { 1.8, 6.5, 13.2, 24.1 }[index % 80 / 20], WorkingYUm = (index % 5 - 2) * .6, WorkingJudge = index % 80 / 20 == 0 ? "OK" : "NG", OriginalJudge = |
| 268 | assignment | 값을 대상에 대입합니다: WorkingXUm = new[] { 1.8, 6.5, 13.2, 24.1 }[index % 80 / 20] |
| 268 | assignment | 값을 대상에 대입합니다: WorkingYUm = (index % 5 - 2) * .6 |
| 269 | assignment | 값을 대상에 대입합니다: WorkingJudge = index % 80 / 20 == 0 ? "OK" : "NG" |
| 269 | assignment | 값을 대상에 대입합니다: OriginalJudge = index % 80 / 20 == 0 ? "OK" : "NG" |
| 269 | conditional-expression | 조건에 따라 결과식을 선택합니다: index % 80 / 20 == 0 ? "OK" : "NG" |
| 269 | conditional-expression | 조건에 따라 결과식을 선택합니다: index % 80 / 20 == 0 ? "OK" : "NG" |
| 270 | assignment | 값을 대상에 대입합니다: OriginalXUm = new[] { 1.8, 6.5, 13.2, 24.1 }[index % 80 / 20] |
| 270 | assignment | 값을 대상에 대입합니다: OriginalYUm = (index % 5 - 2) * .6 |
| 271 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin = point.IsProxy ? "대표값 복사 · 합성 예시" : index % 2 == 0 ? "Rough 측정 · 합성 예시" : "Fine 측정 · 합성 예시" |
| 271 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsProxy ? "대표값 복사 · 합성 예시" : index % 2 == 0 ? "Rough 측정 · 합성 예시" : "Fine 측정 · 합성 예시" |
| 271 | conditional-expression | 조건에 따라 결과식을 선택합니다: index % 2 == 0 ? "Rough 측정 · 합성 예시" : "Fine 측정 · 합성 예시" |
| 273 | assignment | 값을 대상에 대입합니다: Version = 450 |
| 273 | assignment | 값을 대상에 대입합니다: IsSimulation = true |
| 273 | assignment | 값을 대상에 대입합니다: RecipeId = "A3 6GH · 리뷰 작업공간" |
| 273 | assignment | 값을 대상에 대입합니다: RunId = "QA-G001 · 설비 연결 없는 화면 검증" |
| 273 | local-declaration | 지역 변수를 선언합니다: var hero = baseline with { Version = 450, IsSimulation = true, RecipeId = "A3 6GH · 리뷰 작업공간", RunId = "QA-G001 · 설비 연결 없는 화면 검증", ActiveRevisionId = "ReviewOffset_20261120_104550.csv · QA", Points = heroPoints, StatusText = "측정 결과 |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: hero = baseline with { Version = 450, IsSimulation = true, RecipeId = "A3 6GH · 리뷰 작업공간", RunId = "QA-G001 · 설비 연결 없는 화면 검증", ActiveRevisionId = "ReviewOffset_20261120_104550.csv · QA", Points = heroPoints, StatusText = "측정 결과를 확인 |
| 274 | assignment | 값을 대상에 대입합니다: ActiveRevisionId = "ReviewOffset_20261120_104550.csv · QA" |
| 274 | assignment | 값을 대상에 대입합니다: Points = heroPoints |
| 275 | assignment | 값을 대상에 대입합니다: StatusText = "측정 결과를 확인하고 선택한 위치의 작업을 우클릭으로 시작하세요." |
| 276 | assignment | 값을 대상에 대입합니다: Key = point.Key |
| 276 | assignment | 값을 대상에 대입합니다: Source = "MEASURED" |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heroPoints.Skip(1).Take(3) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heroPoints.Skip(1) |
| 276 | assignment | 값을 대상에 대입합니다: CandidateRows = heroPoints.Skip(1).Take(3).Select(point => new CManualInspectionUiCandidateRow { Key = point.Key, Source = "MEASURED", BaseXUm = point.BaseXUm, BaseYUm = point.BaseYUm, DeltaXUm = point.WorkingXUm!.Value, DeltaYUm  |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heroPoints.Skip(1).Take(3).Select(point => new CManualInspectionUiCandidateRow { Key = point.Key, Source = "MEASURED", BaseXUm = point.BaseXUm, BaseYUm = point.BaseYUm, DeltaXUm = point.WorkingXUm!.Value, DeltaYUm = poin… |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heroPoints.Skip(1).Take(3).Select(point => new CManualInspectionUiCandidateRow { Key = point.Key, Source = "MEASURED", BaseXUm = point.BaseXUm, BaseYUm = point.BaseYUm, DeltaXUm = point.WorkingXUm!.Value, DeltaYUm = poin… |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiCandidateRow { Key = point.Key, Source = "MEASURED", BaseXUm = point.BaseXUm, BaseYUm = point.BaseYUm, DeltaXUm = point.WorkingXUm!.Value, DeltaYUm = point.WorkingYUm!.Value, FinalXUm = point.BaseX… |
| 277 | assignment | 값을 대상에 대입합니다: BaseXUm = point.BaseXUm |
| 277 | assignment | 값을 대상에 대입합니다: BaseYUm = point.BaseYUm |
| 277 | assignment | 값을 대상에 대입합니다: DeltaXUm = point.WorkingXUm!.Value |
| 277 | assignment | 값을 대상에 대입합니다: DeltaYUm = point.WorkingYUm!.Value |
| 278 | assignment | 값을 대상에 대입합니다: FinalXUm = point.BaseXUm + point.WorkingXUm.Value |
| 278 | assignment | 값을 대상에 대입합니다: FinalYUm = point.BaseYUm + point.WorkingYUm.Value |
| 278 | assignment | 값을 대상에 대입합니다: CandidateStatus = "DRAFT" |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(hero) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 1) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_head", 0) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heroPoints.Skip(1).Take(3).Select(point => point.Key).ToArray() |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heroPoints.Skip(1).Take(3).Select(point => point.Key) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heroPoints.Skip(1).Take(3) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heroPoints.Skip(1) |
| 280 | local-declaration | 지역 변수를 선언합니다: var heroSelection = heroPoints.Skip(1).Take(3).Select(point => point.Key).ToArray(); |
| 280 | variable-initializer | 변수의 초기값을 지정합니다: heroSelection = heroPoints.Skip(1).Take(3).Select(point => point.Key).ToArray() |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs(heroSelection, heroSelection[0])) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs(heroSelection, heroSelection[0]) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_representativeKey", heroPoints[5].Key) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 283 | assignment | 값을 대상에 대입합니다: inspectorSection.IsExpanded = true |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 283 | if | 조건에 따라 분기합니다: if (view.FindName("InspectorSection") is Expander inspectorSection) |
| 284 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ReferenceSection")).IsExpanded = true |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ReferenceSection") |
| 285 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("CorrectionSection")).IsExpanded = true |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CorrectionSection") |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "visual-dark-review-hero.png") |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(map.ContextMenu!, "visual-dark-context-menu.png") |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseMenu() |
| 289 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ReferenceSection")).IsExpanded = false |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ReferenceSection") |
| 290 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("CorrectionSection")).IsExpanded = false |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CorrectionSection") |
| 291 | assignment | 값을 대상에 대입합니다: inspectorForScatter.IsExpanded = false |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 291 | if | 조건에 따라 분기합니다: if (view.FindName("InspectorSection") is Expander inspectorForScatter) |
| 292 | assignment | 값을 대상에 대입합니다: window.Height = 1050 |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Light") |
| 293 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ScatterSection")).IsExpanded = true |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "HEAD") |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterHead", 1) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((FrameworkElement)view.FindName("ScatterPlot")).BringIntoView() |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "visual-light-head-scatter-hero.png") |
| 297 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ScatterSection")).IsExpanded = false |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_preview_scenes_never_dispatch_controller_work", fake.Calls.Count == 0) |
| 299 | assignment | 값을 대상에 대입합니다: window.Width = 1480 |
| 299 | assignment | 값을 대상에 대입합니다: window.Height = 900 |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 300 | assignment | 값을 대상에 대입합니다: Version = 501 |
| 300 | assignment | 값을 대상에 대입합니다: Message = "" |
| 300 | assignment | 값을 대상에 대입합니다: RunId = "large-visual-only" |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(32000) |
| 300 | local-declaration | 지역 변수를 선언합니다: var large = Snapshot(32000) with { Version = 501, Message = "", RunId = "large-visual-only" }; |
| 300 | variable-initializer | 변수의 초기값을 지정합니다: large = Snapshot(32000) with { Version = 501, Message = "", RunId = "large-visual-only" } |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.StartNew() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(large) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 0) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_head", 0) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: watch.Stop() |
| 301 | local-declaration | 지역 변수를 선언합니다: var watch = Stopwatch.StartNew(); |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: watch = Stopwatch.StartNew() |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 302 | local-declaration | 지역 변수를 선언합니다: var largeSlots = Slots(map); |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: largeSlots = Slots(map) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_large_dataset_has_no_missing_matrix_slots", largeSlots.Count == large.Points.Count && Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all").Count == large.Points.Count) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all") |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_large_fit_keeps_all_slot_bounds_in_view", largeSlots.Values.All(rect => rect.Left >= -1 && rect.Top >= -1 && rect.Right <= map.ActualWidth + 1 && rect.Bottom <= map.ActualHeight + 1)) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: largeSlots.Values.All(rect => rect.Left >= -1 && rect.Top >= -1 && rect.Right <= map.ActualWidth + 1 && rect.Bottom <= map.ActualHeight + 1) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_large_data_presentation_has_no_equipment_request", fake.Calls.Count == 0) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { kind = "synthetic-large-layout", points = large.Points.Count, milliseconds = watch.Elapsed.TotalMilliseconds }) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "visual-dark-32000-fit.png") |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Shutdown() |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visual_usability_unhandled", false, error.ToString()) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 310 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 311 | local-declaration | 지역 변수를 선언합니다: var report = new { schemaVersion = "a3-manual-inspection-ui-visual-usability/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Actual WPF sources/themes and synthetic points with request-recording f |
| 311 | variable-initializer | 변수의 초기값을 지정합니다: report = new { schemaVersion = "a3-manual-inspection-ui-visual-usability/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Actual WPF sources/themes and synthetic points with request-recording fake  |
| 313 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output, "ui-visual-usability-results.json"), JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true })) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output, "ui-visual-usability-results.json") |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine(JsonSerializer.Serialize(new { report.passed, report.tests, report.failures })) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { report.passed, report.tests, report.failures }) |
| 315 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures == 0 ? 0 : 1 |
| 315 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["VisualUsability"]
 N0["L19 try"]
 M -->|포함| N0
 N1["L79 if"]
 N0 -->|포함| N1
 N2["L80 if"]
 N0 -->|포함| N2
 N3["L82 foreach"]
 N0 -->|포함| N3
 N4["L104 foreach"]
 N0 -->|포함| N4
 N5["L108 if"]
 N4 -->|포함| N5
 N6["L140 foreach"]
 N0 -->|포함| N6
 N7["L146 for"]
 N0 -->|포함| N7
 N8["L148 foreach"]
 N7 -->|포함| N8
 N9["L154 if"]
 N0 -->|포함| N9
 N10["L156 foreach"]
 N9 -->|포함| N10
 N11["L164 foreach"]
 N0 -->|포함| N11
 N12["L166 foreach"]
 N0 -->|포함| N12
 N13["L172 foreach"]
 N0 -->|포함| N13
 N14["L211 for"]
 N0 -->|포함| N14
 N15["L235 foreach"]
 N0 -->|포함| N15
 N16["L240 foreach"]
 N15 -->|포함| N16
 N17["L245 foreach"]
 N16 -->|포함| N17
 N18["L254 if"]
 N16 -->|포함| N18
 N19["L283 if"]
 N0 -->|포함| N19
 N20["L291 if"]
 N0 -->|포함| N20
 N21["L310 catch"]
 N0 -->|포함| N21
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Refresh` · L37–37

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Refresh() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 37 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CloseMenu` · L38–38

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void CloseMenu() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 38 | assignment | 값을 대상에 대입합니다: map.ContextMenu.IsOpen = false |
| 38 | if | 조건에 따라 분기합니다: if (map.ContextMenu is not null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CloseMenu"]
 N0["L38 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ChoiceValues` · L191–191

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L191-L191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] ChoiceValues(ComboBox) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string[] |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| combo | ComboBox | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 191 | ((IEnumerable)combo.ItemsSource).Cast<object>().Select(choice => choice.GetType().GetProperty("Value")!.GetValue(choice)!.ToString()!).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 191 | ((IEnumerable)combo.ItemsSource).Cast<object>().Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<object>.Select<object, string>(System.Func<object, string>) |
| 191 | ((IEnumerable)combo.ItemsSource).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 191 | choice.GetType().GetProperty("Value")!.GetValue(choice)!.ToString | resolved · 동적 구현 선택 가능 | string? object.ToString() |
| 191 | choice.GetType().GetProperty("Value")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 191 | choice.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 191 | choice.GetType | resolved | System.Type object.GetType() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)combo.ItemsSource).Cast<object>().Select(choice => choice.GetType().GetProperty("Value")!.GetValue(choice)!.ToString()!).ToArray() |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)combo.ItemsSource).Cast<object>().Select(choice => choice.GetType().GetProperty("Value")!.GetValue(choice)!.ToString()!) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)combo.ItemsSource).Cast<object>() |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choice.GetType().GetProperty("Value")!.GetValue(choice)!.ToString() |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choice.GetType().GetProperty("Value")!.GetValue(choice) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choice.GetType().GetProperty("Value") |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choice.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PrimeGesture` · L318–322

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:318–322](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L318-L322)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.PrimeGesture(Drilling.UI.Views.CManualInspectionMapControl) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| map | Drilling.UI.Views.CManualInspectionMapControl | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 320 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 320 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 320 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 321 | Set | candidate | OverloadResolutionFailure |
| 321 | new Vector | unresolved | None |
| 321 | Set | candidate | OverloadResolutionFailure |
| 321 | new Vector | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(map, "_gesture", true) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(map, "_panning", true) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(map, "_moved", true) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(map, "_startPan", new Vector(7, 11)) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(7, 11) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(map, "_pan", new Vector(37, 51)) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(37, 51) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SendKey` · L323–327

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:323–327](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L323-L327)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | KeyEventArgs Program.SendKey(UIElement, Key) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | KeyEventArgs |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| element | UIElement | None | False /  |
| key | Key | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 325 | new KeyEventArgs | unresolved | None |
| 325 | PresentationSource.FromVisual | unresolved | None |
| 326 | element.RaiseEvent | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 325 | assignment | 값을 대상에 대입합니다: RoutedEvent = Keyboard.KeyDownEvent |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new KeyEventArgs(Keyboard.PrimaryDevice, PresentationSource.FromVisual(element), 1, key) { RoutedEvent = Keyboard.KeyDownEvent } |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PresentationSource.FromVisual(element) |
| 325 | local-declaration | 지역 변수를 선언합니다: var args = new KeyEventArgs(Keyboard.PrimaryDevice, PresentationSource.FromVisual(element), 1, key) { RoutedEvent = Keyboard.KeyDownEvent }; |
| 325 | variable-initializer | 변수의 초기값을 지정합니다: args = new KeyEventArgs(Keyboard.PrimaryDevice, PresentationSource.FromVisual(element), 1, key) { RoutedEvent = Keyboard.KeyDownEvent } |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: element.RaiseEvent(args) |
| 326 | return | 호출자에게 값 또는 제어를 반환합니다: return args; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Descendants` · L328–335

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:328–335](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L328-L335)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<DependencyObject> Program.Descendants(DependencyObject) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<DependencyObject> |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| root | DependencyObject | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 330 | VisualTreeHelper.GetChildrenCount | unresolved | None |
| 332 | VisualTreeHelper.GetChild | unresolved | None |
| 333 | Descendants | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualTreeHelper.GetChildrenCount(root) |
| 330 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 330 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < VisualTreeHelper.GetChildrenCount(root); i++) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualTreeHelper.GetChild(root, i) |
| 332 | local-declaration | 지역 변수를 선언합니다: var child = VisualTreeHelper.GetChild(root, i); |
| 332 | variable-initializer | 변수의 초기값을 지정합니다: child = VisualTreeHelper.GetChild(root, i) |
| 332 | yield | 열거값/종료를 전달합니다: yield return child; |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(child) |
| 333 | foreach | 컬렉션 요소를 순회합니다: foreach (var nested in Descendants(child)) |
| 333 | yield | 열거값/종료를 전달합니다: yield return nested; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Descendants"]
 N0["L330 for"]
 M -->|포함| N0
 N1["L333 foreach"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AncestorsAndSelf` · L336–339

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:336–339](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L336-L339)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<DependencyObject> Program.AncestorsAndSelf(DependencyObject) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<DependencyObject> |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| node | DependencyObject | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 338 | VisualTreeHelper.GetParent | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 338 | assignment | 값을 대상에 대입합니다: cursor = VisualTreeHelper.GetParent(cursor) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualTreeHelper.GetParent(cursor) |
| 338 | for | 초기화·조건·증감이 있는 반복입니다: for (var cursor = node; cursor is not null; cursor = VisualTreeHelper.GetParent(cursor)) |
| 338 | variable-initializer | 변수의 초기값을 지정합니다: cursor = node |
| 338 | yield | 열거값/종료를 전달합니다: yield return cursor; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AncestorsAndSelf"]
 N0["L338 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Contrast` · L340–345

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:340–345](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L340-L345)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Program.Contrast(Color, Color) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| a | Color | None | False /  |
| b | Color | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 344 | L | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 344 | L | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 344 | Math.Max | resolved | double System.Math.Max(double, double) |
| 344 | Math.Min | resolved | double System.Math.Min(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: L(a) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: L(b) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(first, second) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(first, second) |
| 344 | local-declaration | 지역 변수를 선언합니다: var first = L(a); |
| 344 | local-declaration | 지역 변수를 선언합니다: var second = L(b); |
| 344 | return | 호출자에게 값 또는 제어를 반환합니다: return (Math.Max(first, second) + .05) / (Math.Min(first, second) + .05); |
| 344 | variable-initializer | 변수의 초기값을 지정합니다: first = L(a) |
| 344 | variable-initializer | 변수의 초기값을 지정합니다: second = L(b) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Linear` · L342–342

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L342-L342)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Linear(byte) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | byte | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 342 | Math.Pow | resolved | double System.Math.Pow(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Pow((s + .055) / 1.055, 2.4) |
| 342 | conditional-expression | 조건에 따라 결과식을 선택합니다: s <= .04045 ? s / 12.92 : Math.Pow((s + .055) / 1.055, 2.4) |
| 342 | local-declaration | 지역 변수를 선언합니다: var s = value / 255d; |
| 342 | return | 호출자에게 값 또는 제어를 반환합니다: return s <= .04045 ? s / 12.92 : Math.Pow((s + .055) / 1.055, 2.4); |
| 342 | variable-initializer | 변수의 초기값을 지정합니다: s = value / 255d |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `L` · L343–343

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L343-L343)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double L(Color) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Color | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 343 | Linear | candidate | OverloadResolutionFailure |
| 343 | Linear | candidate | OverloadResolutionFailure |
| 343 | Linear | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(c.R) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(c.G) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(c.B) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RenderAtScale` · L346–351

[tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:346–351](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L346-L351)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RenderAtScale(FrameworkElement, string, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:349:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| element | FrameworkElement | None | False /  |
| filename | string | None | False /  |
| scale | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 348 | element.UpdateLayout | unresolved | None |
| 348 | new RenderTargetBitmap | unresolved | None |
| 348 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 348 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 349 | bitmap.Render | unresolved | None |
| 349 | new PngBitmapEncoder | unresolved | None |
| 349 | encoder.Frames.Add | unresolved | None |
| 349 | BitmapFrame.Create | unresolved | None |
| 350 | File.Create | unresolved | None |
| 350 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 350 | encoder.Save | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: element.UpdateLayout() |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RenderTargetBitmap((int)Math.Ceiling(element.ActualWidth * scale), (int)Math.Ceiling(element.ActualHeight * scale), 96 * scale, 96 * scale, PixelFormats.Pbgra32) |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(element.ActualWidth * scale) |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(element.ActualHeight * scale) |
| 348 | local-declaration | 지역 변수를 선언합니다: var bitmap = new RenderTargetBitmap((int)Math.Ceiling(element.ActualWidth * scale), (int)Math.Ceiling(element.ActualHeight * scale), 96 * scale, 96 * scale, PixelFormats.Pbgra32); |
| 348 | variable-initializer | 변수의 초기값을 지정합니다: bitmap = new RenderTargetBitmap((int)Math.Ceiling(element.ActualWidth * scale), (int)Math.Ceiling(element.ActualHeight * scale), 96 * scale, 96 * scale, PixelFormats.Pbgra32) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bitmap.Render(element) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new PngBitmapEncoder() |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: encoder.Frames.Add(BitmapFrame.Create(bitmap)) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BitmapFrame.Create(bitmap) |
| 349 | local-declaration | 지역 변수를 선언합니다: var encoder = new PngBitmapEncoder(); |
| 349 | variable-initializer | 변수의 초기값을 지정합니다: encoder = new PngBitmapEncoder() |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Create(Path.Combine(_output, filename)) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output, filename) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: encoder.Save(output) |
| 350 | using-declaration | 정리할 자원을 선언합니다: using var output = File.Create(Path.Combine(_output, filename)); |
| 350 | variable-initializer | 변수의 초기값을 지정합니다: output = File.Create(Path.Combine(_output, filename)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
