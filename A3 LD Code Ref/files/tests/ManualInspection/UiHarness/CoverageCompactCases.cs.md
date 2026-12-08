# tests/ManualInspection/UiHarness/CoverageCompactCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | b944b33cac29d8c1891efe07365ddf3d0accb252cb74a2fd8ac67cd0e36022da |
| 파일 분류 | code |
| 원본 크기/행 | 18,292 bytes / 193 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/26e1e8fa07ccb4eb794d.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 9–193 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| CoverageCompact | MethodDeclaration | L11–192 | int Program.CoverageCompact() |
| At | LocalFunctionStatement | L25–29 | Drilling.UI.Views.CManualInspectionUiPoint At(int) |
| Brush | LocalFunctionStatement | L77–77 | string Brush(Drilling.UI.Views.CManualInspectionUiPoint, string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `CoverageCompact` · L11–192

[tests/ManualInspection/UiHarness/CoverageCompactCases.cs:11–192](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L11-L192)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.CoverageCompact() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CoverageCompactCases.cs:182:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 47 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Views.CManualInspectionUiPoint[]>(Drilling.UI.Views.CManualInspectionUiPoint[], System.Text.Json.JsonSerializerOptions?) |
| 48 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 49 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 50 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 51 | confirmations.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 52 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | new Window | unresolved | None |
| 55 | window.Show | unresolved | None |
| 55 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | view.FindName | unresolved | None |
| 57 | view.FindName | unresolved | None |
| 59 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | based.MeasurementStatusText.Contains | resolved | bool string.Contains(string) |
| 61 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 62 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 64 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 66 | CManualInspectionDrawing.AppliedLevel | resolved | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1886 |
| 67 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 70 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 72 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 76 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 78 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | CManualInspectionScatterMetrics.Calculate | resolved | Drilling.UI.Views.CManualInspectionScatterMetrics Drilling.UI.Views.CManualInspectionScatterMetrics.Calculate(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionScatterControl.cs:28 |
| 81 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Math.Abs | resolved | double System.Math.Abs(double) |
| 81 | Math.Abs | resolved | double System.Math.Abs(double) |
| 82 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Views.CManualInspectionUiPoint[]>(Drilling.UI.Views.CManualInspectionUiPoint[], System.Text.Json.JsonSerializerOptions?) |
| 84 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | ((TextBlock)view.FindName("PointErrorText")).Text.Contains | unresolved | None |
| 85 | view.FindName | unresolved | None |
| 86 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | ((TextBlock)view.FindName("PointJudgesText")).Text.Contains | unresolved | None |
| 86 | view.FindName | unresolved | None |
| 87 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 88 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 88 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 90 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 90 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | ((ComboBox)view.FindName("SourceFilter")).Items.Cast<object>().Any | unresolved | None |
| 92 | ((ComboBox)view.FindName("SourceFilter")).Items.Cast<object> | unresolved | None |
| 92 | view.FindName | unresolved | None |
| 92 | choice.GetType().GetProperty("Value")!.GetValue | unresolved | None |
| 92 | choice.GetType().GetProperty | unresolved | None |
| 92 | choice.GetType | unresolved | None |
| 92 | .ToString | unresolved | None |
| 93 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Test | candidate | OverloadResolutionFailure |
| 99 | view.FindName | unresolved | None |
| 100 | view.FindName | unresolved | None |
| 101 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | new[] { "MoveMeasureButton", "SelectedWorkButton", "PointHistoryButton", "MeasureButton" }.All | candidate | OverloadResolutionFailure |
| 101 | view.FindName | unresolved | None |
| 102 | Snapshot(240).Points.Select(point => point.Key == based.Key ? based : point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 102 | Snapshot(240).Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 102 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 104 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | view.UpdateLayout | unresolved | None |
| 111 | view.FindName | unresolved | None |
| 112 | view.FindName | unresolved | None |
| 113 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Test | candidate | OverloadResolutionFailure |
| 117 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | ((IEnumerable)Private(map, "_hits")).Cast<object>() .Select(hit => (Rect)hit.GetType().GetField("Item2")!.GetValue(hit)!).ToArray | unresolved | None |
| 123 | ((IEnumerable)Private(map, "_hits")).Cast<object>() .Select | candidate | OverloadResolutionFailure |
| 123 | ((IEnumerable)Private(map, "_hits")).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 123 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | hit.GetType().GetField("Item2")!.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 124 | hit.GetType().GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string) |
| 124 | hit.GetType | resolved | System.Type object.GetType() |
| 125 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | hitBounds.All | unresolved | None |
| 128 | view.FindName | unresolved | None |
| 131 | legend.TransformToAncestor(workspace).TransformBounds | unresolved | None |
| 131 | legend.TransformToAncestor | unresolved | None |
| 131 | new Rect | unresolved | None |
| 132 | Test | candidate | OverloadResolutionFailure |
| 138 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | view.FindName | unresolved | None |
| 141 | Render | candidate | OverloadResolutionFailure |
| 141 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 144 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 145 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | view.FindName | unresolved | None |
| 147 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 148 | Test | candidate | OverloadResolutionFailure |
| 148 | view.FindName | unresolved | None |
| 149 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count | resolved | int System.Collections.Generic.IEnumerable<object>.Count<object>() |
| 149 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 149 | view.FindName | unresolved | None |
| 150 | ((DataGrid)view.FindName("ResultGrid")).Columns.OfType<DataGridTextColumn>().Select(c => (c.Binding as System.Windows.Data.Binding)?.Path.Path ?? "").ToArray | unresolved | None |
| 150 | ((DataGrid)view.FindName("ResultGrid")).Columns.OfType<DataGridTextColumn>().Select | unresolved | None |
| 150 | ((DataGrid)view.FindName("ResultGrid")).Columns.OfType<DataGridTextColumn> | unresolved | None |
| 150 | view.FindName | unresolved | None |
| 151 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | rowBindings.Any | unresolved | None |
| 151 | p.EndsWith | unresolved | None |
| 152 | rowBindings.Any | unresolved | None |
| 152 | p.EndsWith | unresolved | None |
| 153 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | view.FindName | unresolved | None |
| 156 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 156 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 157 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | menu.Items.OfType<MenuItem>().Count | unresolved | None |
| 159 | menu.Items.OfType<MenuItem> | unresolved | None |
| 160 | menu.Items.OfType<MenuItem>().Any | unresolved | None |
| 160 | menu.Items.OfType<MenuItem> | unresolved | None |
| 160 | i.Header.ToString()!.StartsWith | unresolved | None |
| 160 | i.Header.ToString | unresolved | None |
| 161 | menu.Items.OfType<MenuItem>().Any | unresolved | None |
| 161 | menu.Items.OfType<MenuItem> | unresolved | None |
| 161 | i.Header.ToString()!.StartsWith | unresolved | None |
| 161 | i.Header.ToString | unresolved | None |
| 162 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | menu.Items.OfType<MenuItem>().Count | unresolved | None |
| 162 | menu.Items.OfType<MenuItem> | unresolved | None |
| 162 | i.Header.ToString()!.StartsWith | unresolved | None |
| 162 | i.Header.ToString | unresolved | None |
| 163 | menu.Items.OfType<MenuItem>().Single | unresolved | None |
| 163 | menu.Items.OfType<MenuItem> | unresolved | None |
| 163 | i.Header.ToString()!.Contains | unresolved | None |
| 163 | i.Header.ToString | unresolved | None |
| 165 | measure.RaiseEvent | unresolved | None |
| 165 | new RoutedEventArgs | unresolved | None |
| 165 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 167 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 167 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | map.ContextMenu!.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("현재 위치")).RaiseEvent | unresolved | None |
| 168 | map.ContextMenu!.Items.OfType<MenuItem>().Single | unresolved | None |
| 168 | map.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 168 | i.Header.ToString()!.Contains | unresolved | None |
| 168 | i.Header.ToString | unresolved | None |
| 168 | new RoutedEventArgs | unresolved | None |
| 168 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 169 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 169 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 170 | fake.Calls.Last().Request.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 170 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 171 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 171 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | map.ContextMenu!.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("상세")).RaiseEvent | unresolved | None |
| 172 | map.ContextMenu!.Items.OfType<MenuItem>().Single | unresolved | None |
| 172 | map.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 172 | i.Header.ToString()!.Contains | unresolved | None |
| 172 | i.Header.ToString | unresolved | None |
| 172 | new RoutedEventArgs | unresolved | None |
| 172 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 174 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 174 | fake.Calls.Last().Request.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 174 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 175 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 175 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 175 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 175 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 176 | Test | candidate | OverloadResolutionFailure |
| 176 | map.ContextMenu!.Items.OfType<MenuItem>().Where(i => i.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) &#124;&#124; i.Header.ToString()!.Contains("현재 위치")).All | unresolved | None |
| 176 | map.ContextMenu!.Items.OfType<MenuItem>().Where | unresolved | None |
| 176 | map.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 176 | i.Header.ToString()!.StartsWith | unresolved | None |
| 176 | i.Header.ToString | unresolved | None |
| 177 | i.Header.ToString()!.Contains | unresolved | None |
| 177 | i.Header.ToString | unresolved | None |
| 178 | map.ContextMenu.Items.OfType<MenuItem>().Single | unresolved | None |
| 178 | map.ContextMenu.Items.OfType<MenuItem> | unresolved | None |
| 178 | i.Header.ToString()!.Contains | unresolved | None |
| 178 | i.Header.ToString | unresolved | None |
| 181 | ((Button)view.FindName("StopButton")).RaiseEvent | unresolved | None |
| 181 | view.FindName | unresolved | None |
| 181 | new RoutedEventArgs | unresolved | None |
| 181 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 182 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 184 | window.Close | unresolved | None |
| 184 | _application.Shutdown | unresolved | None |
| 186 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 186 | e.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 189 | File.WriteAllText | unresolved | None |
| 189 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 189 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks>>(<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks>, System.Text.Json.JsonSerializerOptions?) |
| 189 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 190 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 190 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures>>(<anonymous type: bool passed,  tests, int failures>, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | try | 예외 처리 범위입니다: try |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(80) |
| 16 | local-declaration | 지역 변수를 선언합니다: var original = Snapshot(80); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: original = Snapshot(80) |
| 17 | local-declaration | 지역 변수를 선언합니다: var empty = original.Points[0] with { WorkingJudge = "UNMEASURED", WorkingXUm = null, WorkingYUm = null, OriginalJudge = "UNMEASURED", OriginalXUm = null, OriginalYUm = null, Source = "KEPT", IsProxy = false, ReferenceKey = "", Ha |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: empty = original.Points[0] with { WorkingJudge = "UNMEASURED", WorkingXUm = null, WorkingYUm = null, OriginalJudge = "UNMEASURED", OriginalXUm = null, OriginalYUm = null, Source = "KEPT", IsProxy = false, ReferenceKey = "", HasApp |
| 19 | assignment | 값을 대상에 대입합니다: WorkingJudge = "UNMEASURED" |
| 19 | assignment | 값을 대상에 대입합니다: WorkingXUm = null |
| 19 | assignment | 값을 대상에 대입합니다: WorkingYUm = null |
| 20 | assignment | 값을 대상에 대입합니다: OriginalJudge = "UNMEASURED" |
| 20 | assignment | 값을 대상에 대입합니다: OriginalXUm = null |
| 20 | assignment | 값을 대상에 대입합니다: OriginalYUm = null |
| 21 | assignment | 값을 대상에 대입합니다: Source = "KEPT" |
| 21 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 21 | assignment | 값을 대상에 대입합니다: ReferenceKey = "" |
| 21 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = false |
| 22 | assignment | 값을 대상에 대입합니다: BaseXUm = 0 |
| 22 | assignment | 값을 대상에 대입합니다: BaseYUm = 0 |
| 22 | assignment | 값을 대상에 대입합니다: CandidateXUm = null |
| 22 | assignment | 값을 대상에 대입합니다: CandidateYUm = null |
| 23 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin = "" |
| 23 | assignment | 값을 대상에 대입합니다: MeasurementSourcePath = "" |
| 23 | assignment | 값을 대상에 대입합니다: MeasurementToken = "" |
| 30 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = true |
| 30 | assignment | 값을 대상에 대입합니다: BaseXUm = 40 |
| 30 | assignment | 값을 대상에 대입합니다: BaseYUm = 10 |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(0) |
| 30 | local-declaration | 지역 변수를 선언합니다: var raw = At(0) with { HasAppliedOffset = true, BaseXUm = 40, BaseYUm = 10, WorkingJudge = "OK", WorkingXUm = 3, WorkingYUm = -4, OriginalJudge = "OK", OriginalXUm = 3, OriginalYUm = -4, Source = "MEASURED", MeasurementToken = "RA |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: raw = At(0) with { HasAppliedOffset = true, BaseXUm = 40, BaseYUm = 10, WorkingJudge = "OK", WorkingXUm = 3, WorkingYUm = -4, OriginalJudge = "OK", OriginalXUm = 3, OriginalYUm = -4, Source = "MEASURED", MeasurementToken = "RAW-1" |
| 31 | assignment | 값을 대상에 대입합니다: WorkingJudge = "OK" |
| 31 | assignment | 값을 대상에 대입합니다: WorkingXUm = 3 |
| 31 | assignment | 값을 대상에 대입합니다: WorkingYUm = -4 |
| 31 | assignment | 값을 대상에 대입합니다: OriginalJudge = "OK" |
| 32 | assignment | 값을 대상에 대입합니다: OriginalXUm = 3 |
| 32 | assignment | 값을 대상에 대입합니다: OriginalYUm = -4 |
| 32 | assignment | 값을 대상에 대입합니다: Source = "MEASURED" |
| 32 | assignment | 값을 대상에 대입합니다: MeasurementToken = "RAW-1" |
| 33 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = true |
| 33 | assignment | 값을 대상에 대입합니다: BaseXUm = 7 |
| 33 | assignment | 값을 대상에 대입합니다: BaseYUm = -2 |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(1) |
| 33 | local-declaration | 지역 변수를 선언합니다: var based = At(1) with { HasAppliedOffset = true, BaseXUm = 7, BaseYUm = -2 }; |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: based = At(1) with { HasAppliedOffset = true, BaseXUm = 7, BaseYUm = -2 } |
| 34 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = true |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(2) |
| 34 | local-declaration | 지역 변수를 선언합니다: var zero = At(2) with { HasAppliedOffset = true }; |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: zero = At(2) with { HasAppliedOffset = true } |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(3) |
| 35 | local-declaration | 지역 변수를 선언합니다: var missing = At(3); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: missing = At(3) |
| 36 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = true |
| 36 | assignment | 값을 대상에 대입합니다: BaseXUm = 12 |
| 36 | assignment | 값을 대상에 대입합니다: BaseYUm = 0 |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(4) |
| 36 | local-declaration | 지역 변수를 선언합니다: var error = At(4) with { HasAppliedOffset = true, BaseXUm = 12, BaseYUm = 0, WorkingJudge = "ERROR", OriginalJudge = "ERROR", Source = "IMPORTED" }; |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: error = At(4) with { HasAppliedOffset = true, BaseXUm = 12, BaseYUm = 0, WorkingJudge = "ERROR", OriginalJudge = "ERROR", Source = "IMPORTED" } |
| 37 | assignment | 값을 대상에 대입합니다: WorkingJudge = "ERROR" |
| 37 | assignment | 값을 대상에 대입합니다: OriginalJudge = "ERROR" |
| 37 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 38 | assignment | 값을 대상에 대입합니다: IsMasked = true |
| 38 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = true |
| 38 | assignment | 값을 대상에 대입합니다: BaseXUm = 7 |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(5) |
| 38 | local-declaration | 지역 변수를 선언합니다: var masked = At(5) with { IsMasked = true, HasAppliedOffset = true, BaseXUm = 7 }; |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: masked = At(5) with { IsMasked = true, HasAppliedOffset = true, BaseXUm = 7 } |
| 39 | assignment | 값을 대상에 대입합니다: CandidateXUm = 99 |
| 39 | assignment | 값을 대상에 대입합니다: CandidateYUm = 99 |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(6) |
| 39 | local-declaration | 지역 변수를 선언합니다: var candidate = At(6) with { CandidateXUm = 99, CandidateYUm = 99 }; |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: candidate = At(6) with { CandidateXUm = 99, CandidateYUm = 99 } |
| 40 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = true |
| 40 | assignment | 값을 대상에 대입합니다: BaseXUm = double.NaN |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(7) |
| 40 | local-declaration | 지역 변수를 선언합니다: var invalid = At(7) with { HasAppliedOffset = true, BaseXUm = double.NaN }; |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: invalid = At(7) with { HasAppliedOffset = true, BaseXUm = double.NaN } |
| 41 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = true |
| 41 | assignment | 값을 대상에 대입합니다: BaseXUm = 9 |
| 41 | assignment | 값을 대상에 대입합니다: BaseYUm = 9 |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(8) |
| 41 | local-declaration | 지역 변수를 선언합니다: var proxy = At(8) with { HasAppliedOffset = true, BaseXUm = 9, BaseYUm = 9, WorkingJudge = "OK", WorkingXUm = 6, WorkingYUm = 1, OriginalJudge = "OK", OriginalXUm = 9, OriginalYUm = 9, Source = "MANUAL", IsProxy = true, ReferenceK |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: proxy = At(8) with { HasAppliedOffset = true, BaseXUm = 9, BaseYUm = 9, WorkingJudge = "OK", WorkingXUm = 6, WorkingYUm = 1, OriginalJudge = "OK", OriginalXUm = 9, OriginalYUm = 9, Source = "MANUAL", IsProxy = true, ReferenceKey = |
| 42 | assignment | 값을 대상에 대입합니다: WorkingJudge = "OK" |
| 42 | assignment | 값을 대상에 대입합니다: WorkingXUm = 6 |
| 42 | assignment | 값을 대상에 대입합니다: WorkingYUm = 1 |
| 42 | assignment | 값을 대상에 대입합니다: OriginalJudge = "OK" |
| 43 | assignment | 값을 대상에 대입합니다: OriginalXUm = 9 |
| 43 | assignment | 값을 대상에 대입합니다: OriginalYUm = 9 |
| 43 | assignment | 값을 대상에 대입합니다: Source = "MANUAL" |
| 43 | assignment | 값을 대상에 대입합니다: IsProxy = true |
| 43 | assignment | 값을 대상에 대입합니다: ReferenceKey = raw.Key |
| 44 | local-declaration | 지역 변수를 선언합니다: var points = new[] { raw, based, zero, missing, error, masked, candidate, invalid, proxy }; |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: points = new[] { raw, based, zero, missing, error, masked, candidate, invalid, proxy } |
| 45 | assignment | 값을 대상에 대입합니다: Version = 201 |
| 45 | assignment | 값을 대상에 대입합니다: Points = points |
| 45 | assignment | 값을 대상에 대입합니다: RunId = "coverage-qa" |
| 45 | assignment | 값을 대상에 대입합니다: IsSimulation = false |
| 45 | local-declaration | 지역 변수를 선언합니다: var state = original with { Version = 201, Points = points, RunId = "coverage-qa", IsSimulation = false }; |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: state = original with { Version = 201, Points = points, RunId = "coverage-qa", IsSimulation = false } |
| 46 | assignment | 값을 대상에 대입합니다: NumberHandling = System.Text.Json.Serialization.JsonNumberHandling.AllowNamedFloatingPointLiterals |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { NumberHandling = System.Text.Json.Serialization.JsonNumberHandling.AllowNamedFloatingPointLiterals } |
| 46 | local-declaration | 지역 변수를 선언합니다: var jsonOptions = new JsonSerializerOptions { NumberHandling = System.Text.Json.Serialization.JsonNumberHandling.AllowNamedFloatingPointLiterals }; |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: jsonOptions = new JsonSerializerOptions { NumberHandling = System.Text.Json.Serialization.JsonNumberHandling.AllowNamedFloatingPointLiterals } |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(points, jsonOptions) |
| 47 | local-declaration | 지역 변수를 선언합니다: var before = JsonSerializer.Serialize(points, jsonOptions); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: before = JsonSerializer.Serialize(points, jsonOptions) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 48 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(state); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(state) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 49 | local-declaration | 지역 변수를 선언합니다: var confirmations = new List<string>(); |
| 49 | local-declaration | 지역 변수를 선언합니다: var accept = true; |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: confirmations = new List<string>() |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: accept = true |
| 50 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, description, _) => { confirmations.Add(description); return accept; } } |
| 50 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, description, _) => { confirmations.Add(description); return accept; } }; |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, description, _) => { confirmations.Add(description); return accept; } } |
| 51 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting = (_, description, _) => { confirmations.Add(description); return accept; } |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations.Add(description) |
| 51 | return | 호출자에게 값 또는 제어를 반환합니다: return accept; |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "CELL") |
| 53 | assignment | 값을 대상에 대입합니다: Width = 1480 |
| 53 | assignment | 값을 대상에 대입합니다: Height = 900 |
| 53 | assignment | 값을 대상에 대입합니다: Content = view |
| 53 | assignment | 값을 대상에 대입합니다: Left = -20000 |
| 53 | assignment | 값을 대상에 대입합니다: Top = -20000 |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window { Width = 1480, Height = 900, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 53 | local-declaration | 지역 변수를 선언합니다: var window = new Window { Width = 1480, Height = 900, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None }; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: window = new Window { Width = 1480, Height = 900, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 54 | assignment | 값을 대상에 대입합니다: ShowInTaskbar = false |
| 54 | assignment | 값을 대상에 대입합니다: ShowActivated = false |
| 54 | assignment | 값을 대상에 대입합니다: WindowStyle = WindowStyle.None |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 56 | local-declaration | 지역 변수를 선언합니다: var map = (CManualInspectionMapControl)view.FindName("PositionMap"); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: map = (CManualInspectionMapControl)view.FindName("PositionMap") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 57 | local-declaration | 지역 변수를 선언합니다: var scatter = (CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: scatter = (CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("active_row_is_not_measurement_history_without_raw",!based.HasMeasurementHistory&&!based.UsesAppliedMeasurement&&based.MeasurementXUm is null) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("correction_based_status_and_basis_are_explicit",based.MeasurementStatusText.Contains("미측정")&&based.MeasurementSourceCode!="CORRECTION_BASED") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: based.MeasurementStatusText.Contains("미측정") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("stored_zero_without_measurement_is_unmeasured",!zero.HasMeasurementHistory&&zero.MeasurementXUm is null&&CManualInspectionDrawing.Level(zero,state)==-1) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(zero,state) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("missing_zero_row_remains_unmeasured", !missing.HasMeasurementHistory && !missing.UsesAppliedMeasurement && missing.MeasurementXUm is null && CManualInspectionDrawing.Level(missing, state) == -1) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(missing, state) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("native_measurement_takes_precedence_over_accumulated_B", raw.HasWorkingMeasurement && !raw.UsesAppliedMeasurement && raw.MeasurementXUm == 3 && raw.MeasurementYUm == -4 && CManualInspectionDrawing.Level(raw, state)… |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(raw, state) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.AppliedLevel(raw, state) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_correction_is_not_hidden_by_latest_error",!error.HasMeasurementHistory&&!error.UsesAppliedMeasurement&&error.MeasurementXUm is null&&error.WorkingJudge=="ERROR") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("masked_history_never_becomes_measurement_target", !masked.HasMeasurementHistory && !masked.UsesAppliedMeasurement && CManualInspectionDrawing.Level(masked, state) == -1) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(masked, state) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("unsaved_candidate_does_not_create_measured_coverage", !candidate.HasMeasurementHistory && candidate.MeasurementXUm is null) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("invalid_stored_numeric_does_not_create_a_level",!invalid.HasMeasurementHistory&&CManualInspectionDrawing.Level(invalid,state)==-1) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(invalid,state) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("correction_based_and_error_points_can_be_marked_without_native_relabel", based.CanBeReference && zero.CanBeReference && error.CanBeReference && based.Source != "MEASURED") |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copied_working_measurement_preserves_original_distinction", proxy.HasMeasurementHistory && !proxy.UsesAppliedMeasurement && proxy.MeasurementXUm == 6 && proxy.OriginalXUm == 9 && proxy.CanBeReference) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(based, state) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_level_covers_same_B_across_cells_heads", CManualInspectionDrawing.Level(based, state) == CManualInspectionDrawing.Level(based with { CellNo = 9, HeadNo = 8 }, state)) |
| 76 | assignment | 값을 대상에 대입합니다: CellNo = 9 |
| 76 | assignment | 값을 대상에 대입합니다: HeadNo = 8 |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(based with { CellNo = 9, HeadNo = 8 }, state) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_and_applied_level_agree_without_direct_raw",Brush(based,"level")=="#FFDBE4EA"&&Brush(based,"applied")!="#FFDBE4EA") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(based,"level") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(based,"applied") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionScatterMetrics.Calculate(points) |
| 80 | local-declaration | 지역 변수를 선언합니다: var metrics = CManualInspectionScatterMetrics.Calculate(points); |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: metrics = CManualInspectionScatterMetrics.Calculate(points) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_excludes_saved_B_only_history",metrics.Count==2&&metrics.CorrectionBasedCount==0&&Math.Abs(metrics.MeanX!.Value-4.5)<1e-8&&Math.Abs(metrics.MeanY!.Value+1.5)<1e-8) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(metrics.MeanX!.Value-4.5) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(metrics.MeanY!.Value+1.5) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_counts_missing_masked_and_invalid_separately",metrics.Unmeasured==5&&metrics.Masked==1&&metrics.Errors==1&&metrics.Invalid==0) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("projection_does_not_mutate_measurement_or_offset_records", before == JsonSerializer.Serialize(points, jsonOptions)) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(points, jsonOptions) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_focusKey", based.Key) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("selected_summary_shows_effective_deviation",((TextBlock)view.FindName("PointErrorText")).Text.Contains("없음")) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("PointErrorText")).Text.Contains("없음") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointErrorText") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("selected_summary_calls_it_measurement_history",((TextBlock)view.FindName("PointJudgesText")).Text.Contains("미측정")) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("PointJudgesText")).Text.Contains("미측정") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointJudgesText") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "MEASURED") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measured_filter_excludes_saved_B_only",!Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Any(point=>point.Key==based.Key)&&Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").All(point=… |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Any(point=>point.Key==based.Key) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").All(point=>point.HasMeasurementHistory) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "UNMEASURED") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("unmeasured_filter_includes_saved_B_only",Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Any(point=>point.Key==based.Key)&&!Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Any(poin… |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Any(point=>point.Key==based.Key) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Any(point=>point.Key==raw.Key) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "ALL") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_source", "CORRECTION_BASED") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("correction_based_source_filter_uses_display_provenance",!((ComboBox)view.FindName("SourceFilter")).Items.Cast<object>().Any(choice=>choice.GetType().GetProperty("Value")!.GetValue(choice)?.ToString()=="CORRECTION_B… |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((ComboBox)view.FindName("SourceFilter")).Items.Cast<object>().Any(choice=>choice.GetType().GetProperty("Value")!.GetValue(choice)?.ToString()=="CORRECTION_BASED") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((ComboBox)view.FindName("SourceFilter")).Items.Cast<object>() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("SourceFilter") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choice.GetType().GetProperty("Value")!.GetValue(choice) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choice.GetType().GetProperty("Value") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choice.GetType() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_source", "ALL") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterOriginal", false) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("working_scatter_uses_history_projection",scatter.Metrics.Count==2&&scatter.Metrics.CorrectionBasedCount==0) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterOriginal", true) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("original_scatter_does_not_invent_correction_raw", scatter.Metrics.Count == 2 && scatter.Metrics.CorrectionBasedCount == 0) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterOriginal", false) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultsSection") |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("results_and_scatter_initially_collapsed", !((Expander)view.FindName("ResultsSection")).IsExpanded && !((Expander)view.FindName("ScatterSection")).IsExpanded) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("right_action_buttons_are_removed", new[] { "MoveMeasureButton", "SelectedWorkButton", "PointHistoryButton", "MeasureButton" }.All(n => view.FindName(n) is null)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { "MoveMeasureButton", "SelectedWorkButton", "PointHistoryButton", "MeasureButton" }.All(n => view.FindName(n) is null) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(n) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240).Points.Select(point => point.Key == based.Key ? based : point).ToArray() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240).Points.Select(point => point.Key == based.Key ? based : point) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240) |
| 102 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Key == based.Key ? based : point |
| 102 | local-declaration | 지역 변수를 선언합니다: var layoutPoints = Snapshot(240).Points.Select(point => point.Key == based.Key ? based : point).ToArray(); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: layoutPoints = Snapshot(240).Points.Select(point => point.Key == based.Key ? based : point).ToArray() |
| 103 | assignment | 값을 대상에 대입합니다: Version = 202 |
| 103 | assignment | 값을 대상에 대입합니다: Points = layoutPoints |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with { Version = 202, Points = layoutPoints }) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 0) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 105 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[] { "Light", "Dark" }) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 108 | foreach | 컬렉션 요소를 순회합니다: foreach (var size in new[] { (1480, 900), (1120, 720), (1120, 560) }) |
| 110 | assignment | 값을 대상에 대입합니다: window.Width = size.Item1 |
| 110 | assignment | 값을 대상에 대입합니다: window.Height = size.Item2 |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.UpdateLayout() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 111 | local-declaration | 지역 변수를 선언합니다: var workspace = (ScrollViewer)view.FindName("WorkspaceScroll"); |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: workspace = (ScrollViewer)view.FindName("WorkspaceScroll") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorScroll") |
| 112 | local-declaration | 지역 변수를 선언합니다: var inspector = (ScrollViewer)view.FindName("InspectorScroll"); |
| 112 | variable-initializer | 변수의 초기값을 지정합니다: inspector = (ScrollViewer)view.FindName("InspectorScroll") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"default_no_workspace_scroll_{theme}_{size.Item1}_{size.Item2}", workspace.ScrollableHeight <= 1 && workspace.ScrollableWidth <= 1, new { workspace.ScrollableHeight, workspace.ViewportHeight, workspace.ExtentHeight… |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"default_no_inspector_scroll_{theme}_{size.Item1}_{size.Item2}", !inspector.IsVisible &#124;&#124; inspector.ScrollableHeight <= 1 && inspector.ScrollableWidth <= 1, new { inspector.ScrollableHeight, inspector.ViewportHeight… |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"default_map_is_visible_{theme}_{size.Item1}_{size.Item2}", map.ActualHeight > 70 && map.ActualWidth > 250) |
| 118 | local-declaration | 지역 변수를 선언합니다: var mapFrame = (Border)map.Parent; |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: mapFrame = (Border)map.Parent |
| 119 | local-declaration | 지역 변수를 선언합니다: var frameHeight = mapFrame.ActualHeight - mapFrame.BorderThickness.Top - mapFrame.BorderThickness.Bottom - mapFrame.Padding.Top - mapFrame.Padding.Bottom; |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: frameHeight = mapFrame.ActualHeight - mapFrame.BorderThickness.Top - mapFrame.BorderThickness.Bottom - mapFrame.Padding.Top - mapFrame.Padding.Bottom |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"default_map_not_clipped_by_parent_{theme}_{size.Item1}_{size.Item2}", frameHeight + 1 >= map.ActualHeight, new { frameHeight, mapHeight = map.ActualHeight, mapFrame.ActualHeight }) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)Private(map, "_hits")).Cast<object>() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map, "_hits") |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)Private(map, "_hits")).Cast<object>() .Select(hit => (Rect)hit.GetType().GetField("Item2")!.GetValue(hit)!).ToArray() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)Private(map, "_hits")).Cast<object>() .Select(hit => (Rect)hit.GetType().GetField("Item2")!.GetValue(hit)!) |
| 123 | local-declaration | 지역 변수를 선언합니다: var hitBounds = ((IEnumerable)Private(map, "_hits")).Cast<object>() .Select(hit => (Rect)hit.GetType().GetField("Item2")!.GetValue(hit)!).ToArray(); |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: hitBounds = ((IEnumerable)Private(map, "_hits")).Cast<object>() .Select(hit => (Rect)hit.GetType().GetField("Item2")!.GetValue(hit)!).ToArray() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hit.GetType().GetField("Item2")!.GetValue(hit) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hit.GetType().GetField("Item2") |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hit.GetType() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"default_all_slots_fit_map_{theme}_{size.Item1}_{size.Item2}", hitBounds.Length == layoutPoints.Length && hitBounds.All(rect => rect.Left >= -1 && rect.Top >= -1 && rect.Right <= map.ActualWidth + 1 && rect.Bottom … |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hitBounds.All(rect => rect.Left >= -1 && rect.Top >= -1 && rect.Right <= map.ActualWidth + 1 && rect.Bottom <= map.ActualHeight + 1) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MapLegendText") |
| 128 | local-declaration | 지역 변수를 선언합니다: var legend = (FrameworkElement)view.FindName("MapLegendText"); |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: legend = (FrameworkElement)view.FindName("MapLegendText") |
| 129 | if | 조건에 따라 분기합니다: if (legend.IsVisible) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legend.TransformToAncestor(workspace).TransformBounds(new Rect(0, 0, legend.ActualWidth, legend.ActualHeight)) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legend.TransformToAncestor(workspace) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, legend.ActualWidth, legend.ActualHeight) |
| 131 | local-declaration | 지역 변수를 선언합니다: var bounds = legend.TransformToAncestor(workspace).TransformBounds(new Rect(0, 0, legend.ActualWidth, legend.ActualHeight)); |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: bounds = legend.TransformToAncestor(workspace).TransformBounds(new Rect(0, 0, legend.ActualWidth, legend.ActualHeight)) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"default_map_legend_not_clipped_{theme}_{size.Item1}_{size.Item2}", bounds.Bottom <= workspace.ActualHeight + 1, bounds) |
| 134 | else | 앞 조건이 거짓인 경로입니다: else |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftInspectorSection") |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"default_map_legend_not_clipped_{theme}_{size.Item1}_{size.Item2}", view.FindName("LeftInspectorSection") is Expander { IsExpanded: false } && legend is TextBlock { Text.Length: > 0 }, "Legend retained in folded wo… |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, $"coverage-{theme.ToLowerInvariant()}-{size.Item1}x{size.Item2}.png") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 144 | assignment | 값을 대상에 대입합니다: window.Width = 1480 |
| 144 | assignment | 값을 대상에 대입합니다: window.Height = 900 |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 145 | assignment | 값을 대상에 대입합니다: Version = 203 |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with { Version = 203 }) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 1) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultsSection") |
| 146 | local-declaration | 지역 변수를 선언합니다: var results = (Expander)view.FindName("ResultsSection"); |
| 146 | variable-initializer | 변수의 초기값을 지정합니다: results = (Expander)view.FindName("ResultsSection") |
| 147 | assignment | 값을 대상에 대입합니다: results.IsExpanded = true |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("result_table_expands_on_demand", ((DataGrid)view.FindName("ResultGrid")).IsVisible && ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count() == points.Length) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count() |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>() |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((DataGrid)view.FindName("ResultGrid")).Columns.OfType<DataGridTextColumn>().Select(c => (c.Binding as System.Windows.Data.Binding)?.Path.Path ?? "").ToArray() |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((DataGrid)view.FindName("ResultGrid")).Columns.OfType<DataGridTextColumn>().Select(c => (c.Binding as System.Windows.Data.Binding)?.Path.Path ?? "") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((DataGrid)view.FindName("ResultGrid")).Columns.OfType<DataGridTextColumn>() |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 150 | local-declaration | 지역 변수를 선언합니다: var rowBindings = ((DataGrid)view.FindName("ResultGrid")).Columns.OfType<DataGridTextColumn>().Select(c => (c.Binding as System.Windows.Data.Binding)?.Path.Path ?? "").ToArray(); |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: rowBindings = ((DataGrid)view.FindName("ResultGrid")).Columns.OfType<DataGridTextColumn>().Select(c => (c.Binding as System.Windows.Data.Binding)?.Path.Path ?? "").ToArray() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowBindings.Any(p => p.EndsWith("MeasurementStatusText", StringComparison.Ordinal)) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.EndsWith("MeasurementStatusText", StringComparison.Ordinal) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("table_uses_effective_measurement_fields", rowBindings.Any(p => p.EndsWith("MeasurementStatusText", StringComparison.Ordinal)) && rowBindings.Any(p => p.EndsWith("MeasurementErrorText", StringComparison.Ordinal))) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowBindings.Any(p => p.EndsWith("MeasurementErrorText", StringComparison.Ordinal)) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.EndsWith("MeasurementErrorText", StringComparison.Ordinal) |
| 153 | assignment | 값을 대상에 대입합니다: results.IsExpanded = false |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("collapsing_table_restores_no_scroll", ((ScrollViewer)view.FindName("WorkspaceScroll")).ScrollableHeight <= 1) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_focusKey", based.Key) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([raw.Key, based.Key], based.Key)) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([raw.Key, based.Key], based.Key) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 158 | local-declaration | 지역 변수를 선언합니다: var menu = map.ContextMenu!; |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: menu = map.ContextMenu! |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Count(i => i.IsEnabled) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("point_context_has_six_actions_including_manual_ok_and_keypad", menu.Items.OfType<MenuItem>().Count(i => i.IsEnabled) == 6 &&menu.Items.OfType<MenuItem>().Any(i=>i.Header.ToString()!.StartsWith("측정 완료",StringCompari… |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Any(i=>i.Header.ToString()!.StartsWith("측정 완료",StringComparison.Ordinal)) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.StartsWith("측정 완료",StringComparison.Ordinal) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Any(i=>i.Header.ToString()!.StartsWith("편차 직접 입력",StringComparison.Ordinal)) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.StartsWith("편차 직접 입력",StringComparison.Ordinal) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("point_context_keeps_two_move_actions_without_auto_correction", menu.Items.OfType<MenuItem>().Count(i => i.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal)) == 2) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Count(i => i.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal)) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("현재 위치")) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("현재 위치") |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 163 | local-declaration | 지역 변수를 선언합니다: var measure = menu.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("현재 위치")); |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: measure = menu.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("현재 위치")) |
| 164 | local-declaration | 지역 변수를 선언합니다: var beforeCalls = fake.Calls.Count; |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: beforeCalls = fake.Calls.Count |
| 165 | assignment | 값을 대상에 대입합니다: accept = false |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measure.RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("context_measure_is_immediate_without_popup", fake.Calls.Count == beforeCalls+1&&fake.Calls[^1].Action==EN_MANUAL_INSPECTION_UI_ACTION.Measure) |
| 167 | assignment | 값을 대상에 대입합니다: accept = true |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("현재 위치")).RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("현재 위치")) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>() |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("현재 위치") |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("context_current_measure_uses_only_focused_point", fake.Calls.Last().Action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && fake.Calls.Last().Request.Keys.SequenceEqual([based.Key])) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last().Request.Keys.SequenceEqual([based.Key]) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("상세")).RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("상세")) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>() |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("상세") |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("context_history_uses_focused_point", fake.Calls.Last().Action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint && (fake.Calls.Last().Request.FocusKey == based.Key &#124;&#124; fake.Calls.Last().Request.Keys.SequenceEqual([based.K… |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last().Request.Keys.SequenceEqual([based.Key]) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 175 | assignment | 값을 대상에 대입합니다: Version = 204 |
| 175 | assignment | 값을 대상에 대입합니다: IsReadOnly = true |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with { Version = 204, IsReadOnly = true }) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Where(i => i.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) &#124;&#124; i.Header.ToString()!.Contains("현재 위치")).All(i => i.IsEnabled) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Where(i => i.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) &#124;&#124; i.Header.ToString()!.Contains("현재 위치")) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("legacy_readonly_flag_keeps_motion_and_history_available", map.ContextMenu!.Items.OfType<MenuItem>().Where(i => i.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) &#124;&#124; i.Header.ToString()!.Contains("현재 위치… |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("현재 위치") |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("상세")) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu.Items.OfType<MenuItem>() |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("상세") |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 179 | assignment | 값을 대상에 대입합니다: map.ContextMenu.IsOpen = false |
| 180 | assignment | 값을 대상에 대입합니다: beforeCalls = fake.Calls.Count |
| 180 | local-declaration | 지역 변수를 선언합니다: var confirmationCount = confirmations.Count; |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: confirmationCount = confirmations.Count |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("StopButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StopButton") |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("stop_remains_immediate_with_no_confirmation", confirmations.Count == confirmationCount && fake.Calls.Count == beforeCalls + 1 && fake.Calls.Last().Action == EN_MANUAL_INSPECTION_UI_ACTION.Stop) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Shutdown() |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("coverage_compact_unhandled", false, e.ToString()) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.ToString() |
| 186 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 187 | local-declaration | 지역 변수를 선언합니다: var report = new { schemaVersion = "a3-manual-coverage-compact-ui/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Real WPF View/Map/Scatter and app themes with synthetic immutable points/fake cont |
| 187 | variable-initializer | 변수의 초기값을 지정합니다: report = new { schemaVersion = "a3-manual-coverage-compact-ui/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Real WPF View/Map/Scatter and app themes with synthetic immutable points/fake controll |
| 189 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output, "ui-coverage-compact-results.json"), JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true })) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output, "ui-coverage-compact-results.json") |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine(JsonSerializer.Serialize(new { report.passed, report.tests, report.failures })) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { report.passed, report.tests, report.failures }) |
| 191 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures == 0 ? 0 : 1 |
| 191 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CoverageCompact"]
 N0["L13 try"]
 M -->|포함| N0
 N1["L105 foreach"]
 N0 -->|포함| N1
 N2["L108 foreach"]
 N1 -->|포함| N2
 N3["L129 if"]
 N2 -->|포함| N3
 N4["L134 else"]
 N3 -->|포함| N4
 N5["L186 catch"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `At` · L25–29

[tests/ManualInspection/UiHarness/CoverageCompactCases.cs:25–29](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L25-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint At(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CoverageCompactCases.cs:182:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| index | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | assignment | 값을 대상에 대입합니다: Key = original.Points[index].Key |
| 27 | assignment | 값을 대상에 대입합니다: CellNo = 1 |
| 27 | assignment | 값을 대상에 대입합니다: HeadNo = original.Points[index].HeadNo |
| 28 | assignment | 값을 대상에 대입합니다: ShotNo = index + 1 |
| 28 | assignment | 값을 대상에 대입합니다: Row = 0 |
| 28 | assignment | 값을 대상에 대입합니다: Column = index |
| 28 | assignment | 값을 대상에 대입합니다: BeamNo = 11 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Brush` · L77–77

[tests/ManualInspection/UiHarness/CoverageCompactCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Brush(Drilling.UI.Views.CManualInspectionUiPoint, string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CoverageCompactCases.cs:182:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| mode | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 77 | ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view, point, mode, state)).Color.ToString | unresolved | None |
| 77 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view, point, mode, state)).Color.ToString() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(view, point, mode, state) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/CoverageCompactCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
