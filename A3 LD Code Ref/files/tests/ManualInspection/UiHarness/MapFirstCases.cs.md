# tests/ManualInspection/UiHarness/MapFirstCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 0b37b1a1cfde8052373ec077ba17b570fe3d8e6d93317eae1d003c2188b714b2 |
| 파일 분류 | code |
| 원본 크기/행 | 16,269 bytes / 177 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MapFirstCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/2da8776d91ac60501d7e.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 11–177 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| MapFirst | MethodDeclaration | L13–176 | int Program.MapFirst() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `MapFirst` · L13–176

[tests/ManualInspection/UiHarness/MapFirstCases.cs:13–176](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MapFirstCases.cs#L13-L176)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.MapFirst() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/MapFirstCases.cs:246:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 18 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 22 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 23 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | new Window | unresolved | None |
| 26 | window.Show | unresolved | None |
| 26 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | view.FindName | unresolved | None |
| 28 | view.FindName | unresolved | None |
| 29 | view.FindName | unresolved | None |
| 30 | view.FindName | unresolved | None |
| 31 | snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 32 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 32 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | view.FindName | unresolved | None |
| 44 | view.FindName | unresolved | None |
| 45 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:327 |
| 46 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | map.TransformToAncestor(view).TransformBounds | unresolved | None |
| 49 | map.TransformToAncestor | unresolved | None |
| 49 | new Rect | unresolved | None |
| 50 | Test | candidate | OverloadResolutionFailure |
| 51 | view.FindName | unresolved | None |
| 51 | view.FindName | unresolved | None |
| 52 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | snapshot.Points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 63 | slots.Values.All | candidate | OverloadResolutionFailure |
| 64 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | view.FindName | unresolved | None |
| 65 | view.FindName | unresolved | None |
| 65 | view.FindName | unresolved | None |
| 66 | RenderAtScale | candidate | OverloadResolutionFailure |
| 66 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 67 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 71 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Test | candidate | OverloadResolutionFailure |
| 73 | view.FindName | unresolved | None |
| 74 | view.FindName | unresolved | None |
| 74 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Render | candidate | OverloadResolutionFailure |
| 76 | view.FindName | unresolved | None |
| 77 | Field<HashSet<string>>(view, "_selected").ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 77 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Test | candidate | OverloadResolutionFailure |
| 79 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 79 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Render | candidate | OverloadResolutionFailure |
| 81 | view.FindName | unresolved | None |
| 81 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Test | candidate | OverloadResolutionFailure |
| 82 | view.FindName | unresolved | None |
| 82 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Any | resolved | bool System.Collections.Generic.IEnumerable<object>.Any<object>() |
| 82 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 82 | view.FindName | unresolved | None |
| 83 | view.FindName | unresolved | None |
| 84 | view.FindName | unresolved | None |
| 84 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Test | candidate | OverloadResolutionFailure |
| 85 | view.FindName | unresolved | None |
| 85 | view.FindName | unresolved | None |
| 86 | view.FindName | unresolved | None |
| 86 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | view.FindName | unresolved | None |
| 87 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Field<HashSet<string>>(view, "_selected").ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 90 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | map.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:357 |
| 91 | new Point | unresolved | None |
| 91 | map.PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 91 | new Vector | unresolved | None |
| 91 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Math.Abs | resolved | double System.Math.Abs(double) |
| 93 | PrimeGesture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Test | candidate | OverloadResolutionFailure |
| 94 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 97 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Slots(map).All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Rect>>.All<System.Collections.Generic.KeyValuePair<string, Rect>>(System.Func<System.Collections.Generic.KeyValuePair<string, Rect>, bool>) |
| 98 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 100 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | map.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:357 |
| 101 | new Point | unresolved | None |
| 101 | map.PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 101 | new Vector | unresolved | None |
| 102 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 104 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | snapshot.Points.Take(2).Select(point => point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 105 | snapshot.Points.Take(2).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 105 | snapshot.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 106 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 106 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 109 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 111 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Field<HashSet<string>>(view, "_selected").Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 113 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 116 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 120 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 123 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 124 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 125 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 126 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 129 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 131 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Snapshot(4).Points.Select((point, index) => point with { CellNo = 1, HeadNo = 1, Row = 0, Column = index, HasAppliedOffset = true, BaseXUm = new[] { 1d, 7d, 14d, 25d }[index], BaseYUm = 0, IsMasked = false, IsProxy = false, Source = "MEASURED" }).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 133 | Snapshot(4).Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 133 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | new CManualInspectionMapControl | resolved | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() · Drilling.UI/Views/CManualInspectionMapControl.cs:188 |
| 137 | new Window | unresolved | None |
| 139 | tileMap.Configure | resolved | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) · Drilling.UI/Views/CManualInspectionMapControl.cs:224 |
| 139 | tileWindow.Show | unresolved | None |
| 139 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | Field<List<(Rect Bounds, Rect Grid, string Title, string Extents)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | frameData.All | resolved | bool System.Collections.Generic.IEnumerable<(Rect Bounds, Rect Grid, string Title, string Extents)>.All<(Rect Bounds, Rect Grid, string Title, string Extents)>(System.Func<(Rect Bounds, Rect Grid, string Title, string Extents), bool>) |
| 142 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | Math.Abs | candidate | OverloadResolutionFailure |
| 143 | tileSlots.Values.Sum | resolved | int System.Collections.Generic.IEnumerable<Rect>.Sum<Rect>(System.Func<Rect, int>) |
| 143 | frameData.Sum | resolved | int System.Collections.Generic.IEnumerable<(Rect Bounds, Rect Grid, string Title, string Extents)>.Sum<(Rect Bounds, Rect Grid, string Title, string Extents)>(System.Func<(Rect Bounds, Rect Grid, string Title, string Extents), int>) |
| 144 | new RenderTargetBitmap | unresolved | None |
| 144 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 144 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 144 | bitmap.Render | unresolved | None |
| 145 | bitmap.CopyPixels | unresolved | None |
| 148 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 150 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 150 | Math.Floor | candidate | OverloadResolutionFailure |
| 151 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 151 | Math.Floor | candidate | OverloadResolutionFailure |
| 154 | Math.Abs | candidate | OverloadResolutionFailure |
| 154 | Math.Abs | candidate | OverloadResolutionFailure |
| 154 | Math.Abs | candidate | OverloadResolutionFailure |
| 157 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 160 | Render | candidate | OverloadResolutionFailure |
| 160 | tileWindow.Close | unresolved | None |
| 162 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |
| 163 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 163 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:327 |
| 163 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | watch.Stop | resolved | void System.Diagnostics.Stopwatch.Stop() |
| 164 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | largeSlots.Values.All | candidate | OverloadResolutionFailure |
| 167 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 169 | Render | candidate | OverloadResolutionFailure |
| 169 | window.Close | unresolved | None |
| 169 | _application.Shutdown | unresolved | None |
| 171 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 174 | File.WriteAllText | unresolved | None |
| 174 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 174 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks, System.Collections.Generic.List<object> observations>>(<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks, System.Collections.Generic.List<object> observations>, System.Text.Json.JsonSerializerOptions?) |
| 174 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 175 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 175 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures>>(<anonymous type: bool passed,  tests, int failures>, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 15 | local-declaration | 지역 변수를 선언합니다: var observations = new List<object>(); |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: observations = new List<object>() |
| 16 | try | 예외 처리 범위입니다: try |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 19 | assignment | 값을 대상에 대입합니다: Version = 701 |
| 19 | assignment | 값을 대상에 대입합니다: IsSimulation = true |
| 19 | assignment | 값을 대상에 대입합니다: RecipeId = "A3 6GH · 2D 측정 결과 중심" |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240) |
| 19 | local-declaration | 지역 변수를 선언합니다: var snapshot = Snapshot(240) with { Version = 701, IsSimulation = true, RecipeId = "A3 6GH · 2D 측정 결과 중심", RunId = "QA-G001 · 설비 연결 없는 화면 검사", Message = "", StatusText = "좌표 선택 · 우클릭 동작 · 좌측 더블클릭 맞춤" }; |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = Snapshot(240) with { Version = 701, IsSimulation = true, RecipeId = "A3 6GH · 2D 측정 결과 중심", RunId = "QA-G001 · 설비 연결 없는 화면 검사", Message = "", StatusText = "좌표 선택 · 우클릭 동작 · 좌측 더블클릭 맞춤" } |
| 20 | assignment | 값을 대상에 대입합니다: RunId = "QA-G001 · 설비 연결 없는 화면 검사" |
| 20 | assignment | 값을 대상에 대입합니다: Message = "" |
| 20 | assignment | 값을 대상에 대입합니다: StatusText = "좌표 선택 · 우클릭 동작 · 좌측 더블클릭 맞춤" |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(snapshot) |
| 21 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(snapshot); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(snapshot) |
| 22 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 22 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting = (_, _, _) => false |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => false } |
| 22 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => false }; |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => false } |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "CELL") |
| 24 | assignment | 값을 대상에 대입합니다: Width = 1120 |
| 24 | assignment | 값을 대상에 대입합니다: Height = 560 |
| 24 | assignment | 값을 대상에 대입합니다: Content = view |
| 24 | assignment | 값을 대상에 대입합니다: Left = -20000 |
| 24 | assignment | 값을 대상에 대입합니다: Top = -20000 |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window { Width = 1120, Height = 560, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 24 | local-declaration | 지역 변수를 선언합니다: var window = new Window { Width = 1120, Height = 560, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None }; |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: window = new Window { Width = 1120, Height = 560, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 25 | assignment | 값을 대상에 대입합니다: ShowInTaskbar = false |
| 25 | assignment | 값을 대상에 대입합니다: ShowActivated = false |
| 25 | assignment | 값을 대상에 대입합니다: WindowStyle = WindowStyle.None |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 27 | local-declaration | 지역 변수를 선언합니다: var map = (CManualInspectionMapControl)view.FindName("PositionMap"); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: map = (CManualInspectionMapControl)view.FindName("PositionMap") |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 28 | local-declaration | 지역 변수를 선언합니다: var inspector = (Expander)view.FindName("InspectorSection"); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: inspector = (Expander)view.FindName("InspectorSection") |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkInfoSection") |
| 29 | local-declaration | 지역 변수를 선언합니다: var workInfo = (Expander)view.FindName("WorkInfoSection"); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: workInfo = (Expander)view.FindName("WorkInfoSection") |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 30 | local-declaration | 지역 변수를 선언합니다: var workspace = (ScrollViewer)view.FindName("WorkspaceScroll"); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: workspace = (ScrollViewer)view.FindName("WorkspaceScroll") |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Points.First(p => !p.IsMasked) |
| 31 | local-declaration | 지역 변수를 선언합니다: var first = snapshot.Points.First(p => !p.IsMasked); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: first = snapshot.Points.First(p => !p.IsMasked) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([first.Key], first.Key)) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([first.Key], first.Key) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 34 | local-declaration | 지역 변수를 선언합니다: (double Width, double Height, double Scale, string Name)[] layouts = [(1120, 560, 1, "compact"), (1480, 900, 1, "wide"), (1400d / 1.25, 900d / 1.25, 1.25, "dpi125"), (1400d / 1.5, 900d / 1.5, 1.5, "dpi150")]; |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: layouts = [(1120, 560, 1, "compact"), (1480, 900, 1, "wide"), (1400d / 1.25, 900d / 1.25, 1.25, "dpi125"), (1400d / 1.5, 900d / 1.5, 1.5, "dpi150")] |
| 36 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[] { "Light", "Dark" }) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 39 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in layouts) |
| 41 | assignment | 값을 대상에 대입합니다: window.Width = layout.Width |
| 41 | assignment | 값을 대상에 대입합니다: window.Height = layout.Height |
| 42 | assignment | 값을 대상에 대입합니다: inspector.IsExpanded = workInfo.IsExpanded = false |
| 42 | assignment | 값을 대상에 대입합니다: workInfo.IsExpanded = false |
| 43 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ResultsSection")).IsExpanded = false |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultsSection") |
| 44 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ScatterSection")).IsExpanded = false |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 1) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_head", 0) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_query", "") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "ALL") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 47 | local-declaration | 지역 변수를 선언합니다: var suffix = theme + "_" + layout.Name; |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: suffix = theme + "_" + layout.Name |
| 48 | local-declaration | 지역 변수를 선언합니다: var mapFrame = (Border)map.Parent; |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: mapFrame = (Border)map.Parent |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.TransformToAncestor(view).TransformBounds(new Rect(map.RenderSize)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.TransformToAncestor(view) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(map.RenderSize) |
| 49 | local-declaration | 지역 변수를 선언합니다: var mapBounds = map.TransformToAncestor(view).TransformBounds(new Rect(map.RenderSize)); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: mapBounds = map.TransformToAncestor(view).TransformBounds(new Rect(map.RenderSize)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_inspector_and_secondary_sections_closed_" + suffix, !inspector.IsExpanded && !workInfo.IsExpanded && !((Expander)view.FindName("ResultsSection")).IsExpanded && !((Expander)view.FindName("ScatterSection")).… |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultsSection") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_map_uses_almost_full_width_" + suffix, map.ActualWidth >= view.ActualWidth * .89, new { map.ActualWidth, viewWidth = view.ActualWidth }) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_map_uses_main_vertical_area_" + suffix, map.ActualHeight >= view.ActualHeight * .64, new { map.ActualHeight, viewHeight = view.ActualHeight }) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_compact_at_least_1000x360_" + theme, map.ActualWidth >= 1000 && map.ActualHeight >= 360, new { map.ActualWidth, map.ActualHeight }) |
| 56 | if | 조건에 따라 분기합니다: if (layout.Name == "compact") |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_default_no_scroll_or_parent_clip_" + suffix, workspace.ScrollableHeight <= 1 && workspace.ScrollableWidth <= 1 && mapFrame.ActualHeight - mapFrame.BorderThickness.Top - mapFrame.BorderThickness.Bottom - ma… |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 61 | local-declaration | 지역 변수를 선언합니다: var slots = Slots(map); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: slots = Slots(map) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Points.Count(p => p.CellNo == 1) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_every_current_cell_slot_fits_" + suffix, slots.Count == snapshot.Points.Count(p => p.CellNo == 1) && slots.Values.All(rect => rect.Left >= -.1 && rect.Top >= -.1 && rect.Right <= map.ActualWidth + .1 && re… |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: slots.Values.All(rect => rect.Left >= -.1 && rect.Top >= -.1 && rect.Right <= map.ActualWidth + .1 && rect.Bottom <= map.ActualHeight + .1) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointDetailsText") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_information_remains_reachable_without_overlay_" + suffix, view.FindName("PointDetailsText") is TextBlock && view.FindName("ResultGrid") is DataGrid && view.FindName("ScatterPlot") is CManualInspectionScatt… |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RenderAtScale(view, "map-first-" + theme.ToLowerInvariant() + "-" + layout.Name + ".png", layout.Scale) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { theme, layout.Name, layout.Scale, viewWidth = view.ActualWidth, viewHeight = view.ActualHeight, mapWidth = map.ActualWidth, mapHeight = map.ActualHeight, workspace.ScrollableHeight, workspace.Scrol… |
| 71 | assignment | 값을 대상에 대입합니다: window.Width = 1480 |
| 71 | assignment | 값을 대상에 대입합니다: window.Height = 900 |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 72 | assignment | 값을 대상에 대입합니다: inspector.IsExpanded = true |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_inspector_opens_only_on_demand", ((ScrollViewer)view.FindName("InspectorScroll")).IsVisible && map.ActualWidth > 800 && fake.Calls.Count == 0) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorScroll") |
| 74 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("CorrectionSection")).IsExpanded = true |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CorrectionSection") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "map-first-dark-inspector.png") |
| 76 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("CorrectionSection")).IsExpanded = false |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CorrectionSection") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").ToHashSet() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 77 | local-declaration | 지역 변수를 선언합니다: var selected = Field<HashSet<string>>(view, "_selected").ToHashSet(); |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: selected = Field<HashSet<string>>(view, "_selected").ToHashSet() |
| 78 | assignment | 값을 대상에 대입합니다: inspector.IsExpanded = false |
| 78 | assignment | 값을 대상에 대입합니다: workInfo.IsExpanded = true |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_work_info_expands_without_changing_selection_or_source", workInfo.IsExpanded && Field<HashSet<string>>(view, "_selected").SetEquals(selected) && fake.Calls.Count == 0) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals(selected) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "map-first-dark-work-info.png") |
| 81 | assignment | 값을 대상에 대입합니다: workInfo.IsExpanded = false |
| 81 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ResultsSection")).IsExpanded = true |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultsSection") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_result_table_still_available", ((DataGrid)view.FindName("ResultGrid")).IsVisible && ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Any()) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Any() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 83 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ResultsSection")).IsExpanded = false |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultsSection") |
| 84 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ScatterSection")).IsExpanded = true |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_scatter_still_available", ((CManualInspectionScatterControl)view.FindName("ScatterPlot")).IsVisible && ((CManualInspectionScatterControl)view.FindName("ScatterPlot")).Metrics.Count > 0) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 86 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ScatterSection")).IsExpanded = false |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 87 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("LeftInspectorSection")).IsExpanded = false |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftInspectorSection") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_closing_secondary_panels_restores_large_map", map.ActualWidth >= view.ActualWidth * .89 && map.ActualHeight >= view.ActualHeight * .64 && workspace.ScrollableHeight <= 1) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").ToHashSet() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 90 | local-declaration | 지역 변수를 선언합니다: var geometryBefore = Slots(map); |
| 90 | local-declaration | 지역 변수를 선언합니다: var selectionBefore = Field<HashSet<string>>(view, "_selected").ToHashSet(); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: geometryBefore = Slots(map) |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: selectionBefore = Field<HashSet<string>>(view, "_selected").ToHashSet() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ZoomAt(2.2, new Point(120, 90)) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(120, 90) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.PanBy(new Vector(81, -23)) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(81, -23) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_single_click_does_not_reset_zoom", !(bool)Invoke(map, "TryResetOnDoubleClick", 1)! && Math.Abs(map.Zoom - 2.2) < 1e-10) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "TryResetOnDoubleClick", 1) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(map.Zoom - 2.2) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrimeGesture(map) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "TryResetOnDoubleClick", 2) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_doubleclick_resets_zoom_pan_and_cleans_gesture", (bool)Invoke(map, "TryResetOnDoubleClick", 2)! && map.Zoom == 1 && Field<Vector>(map, "_pan") == default && !Field<bool>(map, "_gesture") && !map.IsMouseCap… |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map, "_gesture") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals(selectionBefore) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_doubleclick_preserves_selection_and_geometry", Field<HashSet<string>>(view, "_selected").SetEquals(selectionBefore) && Slots(map).All(entry => geometryBefore[entry.Key] == entry.Value)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map).All(entry => geometryBefore[entry.Key] == entry.Value) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_doubleclick_never_dispatches_motion_measurement_or_correction", fake.Calls.Count == 0) |
| 100 | assignment | 값을 대상에 대입합니다: Version = 702 |
| 100 | assignment | 값을 대상에 대입합니다: IsBusy = true |
| 100 | assignment | 값을 대상에 대입합니다: IsReadOnly = true |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 702, IsBusy = true, IsReadOnly = true }) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ZoomAt(1.8, new Point(100, 100)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(100, 100) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.PanBy(new Vector(-40, 30)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-40, 30) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "TryResetOnDoubleClick", 2) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_doubleclick_remains_visual_in_busy_readonly_state", map.Zoom == 1 && Field<Vector>(map, "_pan") == default && fake.Calls.Count == 0) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 104 | assignment | 값을 대상에 대입합니다: Version = 703 |
| 104 | assignment | 값을 대상에 대입합니다: IsBusy = false |
| 104 | assignment | 값을 대상에 대입합니다: IsReadOnly = false |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 703, IsBusy = false, IsReadOnly = false }) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Points.Take(2).Select(point => point.Key).ToArray() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Points.Take(2).Select(point => point.Key) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Points.Take(2) |
| 105 | local-declaration | 지역 변수를 선언합니다: var pair = snapshot.Points.Take(2).Select(point => point.Key).ToArray(); |
| 105 | local-declaration | 지역 변수를 선언합니다: var clicked = snapshot.Points[2].Key; |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: pair = snapshot.Points.Take(2).Select(point => point.Key).ToArray() |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: clicked = snapshot.Points[2].Key |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs(pair, pair[1])) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs(pair, pair[1]) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "RememberSelectionBeforeClick") |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([clicked], clicked)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([clicked], clicked) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "CompleteClickSelectionTracking", false, false) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "TryResetOnDoubleClick", 2) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals(pair) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_two_click_sequence_restores_preclick_multiselection_and_focus", Field<HashSet<string>>(view, "_selected").SetEquals(pair) && Field<string?>(view, "_focusKey") == pair[1] && map.Zoom == 1 && fake.Calls.Coun… |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view, "_focusKey") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").Clear() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_focusKey", null!) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "RememberSelectionBeforeClick") |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([clicked], clicked)) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([clicked], clicked) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "CompleteClickSelectionTracking", false, false) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "TryResetOnDoubleClick", 2) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_two_click_sequence_restores_empty_selection_and_null_focus", Field<HashSet<string>>(view, "_selected").Count == 0 && Field<string?>(view, "_focusKey") is null && fake.Calls.Count == 0) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view, "_focusKey") |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs(pair, pair[1])) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs(pair, pair[1]) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "RememberSelectionBeforeClick") |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([clicked], clicked)) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([clicked], clicked) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "CompleteClickSelectionTracking", false, false) |
| 124 | assignment | 값을 대상에 대입합니다: Version = 704 |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 704 }) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "TryResetOnDoubleClick", 2) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_snapshot_change_prevents_old_click_selection_restore", Field<HashSet<string>>(view, "_selected").SetEquals([clicked]) && fake.Calls.Count == 0) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals([clicked]) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs(pair, pair[1])) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs(pair, pair[1]) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "RememberSelectionBeforeClick") |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([clicked], clicked)) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([clicked], clicked) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "CompleteClickSelectionTracking", false, true) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map, "TryResetOnDoubleClick", 2) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_drag_result_is_not_replaced_by_prior_click_selection", Field<HashSet<string>>(view, "_selected").SetEquals([clicked]) && fake.Calls.Count == 0) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals([clicked]) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 133 | assignment | 값을 대상에 대입합니다: Version = 710 |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(4) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(4) |
| 133 | assignment | 값을 대상에 대입합니다: Points = Snapshot(4).Points.Select((point, index) => point with { CellNo = 1, HeadNo = 1, Row = 0, Column = index, HasAppliedOffset = true, BaseXUm = new[] { 1d, 7d, 14d, 25d }[index], BaseYUm = 0, IsMasked = false, IsProxy = fals |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(4).Points.Select((point, index) => point with { CellNo = 1, HeadNo = 1, Row = 0, Column = index, HasAppliedOffset = true, BaseXUm = new[] { 1d, 7d, 14d, 25d }[index], BaseYUm = 0, IsMasked = false, IsProxy = fal… |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(4).Points.Select((point, index) => point with { CellNo = 1, HeadNo = 1, Row = 0, Column = index, HasAppliedOffset = true, BaseXUm = new[] { 1d, 7d, 14d, 25d }[index], BaseYUm = 0, IsMasked = false, IsProxy = fal… |
| 133 | local-declaration | 지역 변수를 선언합니다: var tileSnapshot = Snapshot(4) with { Version = 710, Points = Snapshot(4).Points.Select((point, index) => point with { CellNo = 1, HeadNo = 1, Row = 0, Column = index, HasAppliedOffset = true, BaseXUm = new[] { 1d, 7d, 14d, 25d }[ |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: tileSnapshot = Snapshot(4) with { Version = 710, Points = Snapshot(4).Points.Select((point, index) => point with { CellNo = 1, HeadNo = 1, Row = 0, Column = index, HasAppliedOffset = true, BaseXUm = new[] { 1d, 7d, 14d, 25d }[inde |
| 134 | assignment | 값을 대상에 대입합니다: CellNo = 1 |
| 134 | assignment | 값을 대상에 대입합니다: HeadNo = 1 |
| 134 | assignment | 값을 대상에 대입합니다: Row = 0 |
| 134 | assignment | 값을 대상에 대입합니다: Column = index |
| 134 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = true |
| 134 | assignment | 값을 대상에 대입합니다: BaseXUm = new[] { 1d, 7d, 14d, 25d }[index] |
| 134 | assignment | 값을 대상에 대입합니다: BaseYUm = 0 |
| 135 | assignment | 값을 대상에 대입합니다: IsMasked = false |
| 135 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 135 | assignment | 값을 대상에 대입합니다: Source = "MEASURED" |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionMapControl() |
| 136 | local-declaration | 지역 변수를 선언합니다: var tileMap = new CManualInspectionMapControl(); |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: tileMap = new CManualInspectionMapControl() |
| 137 | assignment | 값을 대상에 대입합니다: Width = 1100 |
| 137 | assignment | 값을 대상에 대입합니다: Height = 420 |
| 137 | assignment | 값을 대상에 대입합니다: Content = tileMap |
| 137 | assignment | 값을 대상에 대입합니다: Left = -20000 |
| 137 | assignment | 값을 대상에 대입합니다: Top = -20000 |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window { Width = 1100, Height = 420, Content = tileMap, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 137 | local-declaration | 지역 변수를 선언합니다: var tileWindow = new Window { Width = 1100, Height = 420, Content = tileMap, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None }; |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: tileWindow = new Window { Width = 1100, Height = 420, Content = tileMap, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 138 | assignment | 값을 대상에 대입합니다: ShowInTaskbar = false |
| 138 | assignment | 값을 대상에 대입합니다: ShowActivated = false |
| 138 | assignment | 값을 대상에 대입합니다: WindowStyle = WindowStyle.None |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tileMap.Configure(tileSnapshot, tileSnapshot.Points, tileSnapshot.Points, [], null, null, "applied", "tile-qa") |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tileWindow.Show() |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(Rect Bounds, Rect Grid, string Title, string Extents)>>(tileMap, "_frames") |
| 140 | local-declaration | 지역 변수를 선언합니다: var frameData = Field<List<(Rect Bounds, Rect Grid, string Title, string Extents)>>(tileMap, "_frames"); |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: frameData = Field<List<(Rect Bounds, Rect Grid, string Title, string Extents)>>(tileMap, "_frames") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_dense_group_grid_uses_full_group_width", frameData.Count == 1 && frameData.All(frame => frame.Grid.Width >= frame.Bounds.Width * .95)) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frameData.All(frame => frame.Grid.Width >= frame.Bounds.Width * .95) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(tileMap) |
| 142 | local-declaration | 지역 변수를 선언합니다: var tileSlots = Slots(tileMap); |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: tileSlots = Slots(tileMap) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_dense_group_slots_cover_grid_area", Math.Abs(tileSlots.Values.Sum(rect => rect.Width * rect.Height) / frameData.Sum(frame => frame.Grid.Width * frame.Grid.Height) - 1) < 1e-8) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(tileSlots.Values.Sum(rect => rect.Width * rect.Height) / frameData.Sum(frame => frame.Grid.Width * frame.Grid.Height) - 1) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tileSlots.Values.Sum(rect => rect.Width * rect.Height) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frameData.Sum(frame => frame.Grid.Width * frame.Grid.Height) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RenderTargetBitmap((int)Math.Ceiling(tileMap.ActualWidth), (int)Math.Ceiling(tileMap.ActualHeight), 96, 96, PixelFormats.Pbgra32) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(tileMap.ActualWidth) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(tileMap.ActualHeight) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bitmap.Render(tileMap) |
| 144 | local-declaration | 지역 변수를 선언합니다: var bitmap = new RenderTargetBitmap((int)Math.Ceiling(tileMap.ActualWidth), (int)Math.Ceiling(tileMap.ActualHeight), 96, 96, PixelFormats.Pbgra32); |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: bitmap = new RenderTargetBitmap((int)Math.Ceiling(tileMap.ActualWidth), (int)Math.Ceiling(tileMap.ActualHeight), 96, 96, PixelFormats.Pbgra32) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bitmap.CopyPixels(pixels, bitmap.PixelWidth * 4, 0) |
| 145 | local-declaration | 지역 변수를 선언합니다: var pixels = new byte[bitmap.PixelWidth * bitmap.PixelHeight * 4]; |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: pixels = new byte[bitmap.PixelWidth * bitmap.PixelHeight * 4] |
| 146 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in tileSnapshot.Points) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(tileMap, point, "applied", tileSnapshot) |
| 148 | local-declaration | 지역 변수를 선언합니다: var expected = ((SolidColorBrush)CManualInspectionDrawing.PointBrush(tileMap, point, "applied", tileSnapshot)).Color; |
| 148 | variable-initializer | 변수의 초기값을 지정합니다: expected = ((SolidColorBrush)CManualInspectionDrawing.PointBrush(tileMap, point, "applied", tileSnapshot)).Color |
| 149 | local-declaration | 지역 변수를 선언합니다: var bounds = tileSlots[point.Key]; |
| 149 | local-declaration | 지역 변수를 선언합니다: var same = 0; |
| 149 | local-declaration | 지역 변수를 선언합니다: var samples = 0; |
| 149 | variable-initializer | 변수의 초기값을 지정합니다: bounds = tileSlots[point.Key] |
| 149 | variable-initializer | 변수의 초기값을 지정합니다: same = 0 |
| 149 | variable-initializer | 변수의 초기값을 지정합니다: samples = 0 |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(bounds.Top) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Floor(bounds.Bottom) |
| 150 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += 2 |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: y = (int)Math.Ceiling(bounds.Top) |
| 150 | for | 초기화·조건·증감이 있는 반복입니다: for (var y = (int)Math.Ceiling(bounds.Top); y < (int)Math.Floor(bounds.Bottom); y += 2) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(bounds.Left) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Floor(bounds.Right) |
| 151 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += 2 |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: x = (int)Math.Ceiling(bounds.Left) |
| 151 | for | 초기화·조건·증감이 있는 반복입니다: for (var x = (int)Math.Ceiling(bounds.Left); x < (int)Math.Floor(bounds.Right); x += 2) |
| 153 | local-declaration | 지역 변수를 선언합니다: var pixel = (y * bitmap.PixelWidth + x) * 4; |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: pixel = (y * bitmap.PixelWidth + x) * 4 |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(pixels[pixel] - expected.B) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(pixels[pixel + 1] - expected.G) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(pixels[pixel + 2] - expected.R) |
| 154 | if | 조건에 따라 분기합니다: if (Math.Abs(pixels[pixel] - expected.B) <= 2 && Math.Abs(pixels[pixel + 1] - expected.G) <= 2 && Math.Abs(pixels[pixel + 2] - expected.R) <= 2) |
| 156 | local-declaration | 지역 변수를 선언합니다: var ratio = (double)same / samples; |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: ratio = (double)same / samples |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_actual_level_fill_covers_ninety_percent_" + point.Key, ratio >= .9, new { ratio, samples }) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { kind = "measured-color-fill", point.Key, ratio, samples }) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(tileMap, "map-first-four-level-tiles.png") |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tileWindow.Close() |
| 162 | assignment | 값을 대상에 대입합니다: Version = 720 |
| 162 | assignment | 값을 대상에 대입합니다: RunId = "mapfirst-32000" |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(32000) |
| 162 | local-declaration | 지역 변수를 선언합니다: var large = Snapshot(32000) with { Version = 720, RunId = "mapfirst-32000" }; |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: large = Snapshot(32000) with { Version = 720, RunId = "mapfirst-32000" } |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.StartNew() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(large) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 0) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_head", 0) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: watch.Stop() |
| 163 | local-declaration | 지역 변수를 선언합니다: var watch = Stopwatch.StartNew(); |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: watch = Stopwatch.StartNew() |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 164 | local-declaration | 지역 변수를 선언합니다: var largeSlots = Slots(map); |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: largeSlots = Slots(map) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_32000_points_are_not_dropped", largeSlots.Count == large.Points.Count) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_32000_fit_keeps_all_slots_inside_map", largeSlots.Values.All(rect => rect.Left >= -.1 && rect.Top >= -.1 && rect.Right <= map.ActualWidth + .1 && rect.Bottom <= map.ActualHeight + .1)) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: largeSlots.Values.All(rect => rect.Left >= -.1 && rect.Top >= -.1 && rect.Right <= map.ActualWidth + .1 && rect.Bottom <= map.ActualHeight + .1) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_32000_render_does_not_dispatch_equipment_work", fake.Calls.Count == 0) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { kind = "synthetic-large-layout", points = large.Points.Count, milliseconds = watch.Elapsed.TotalMilliseconds }) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "map-first-dark-32000.png") |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Shutdown() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("mapfirst_unhandled", false, error.ToString()) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 171 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 172 | local-declaration | 지역 변수를 선언합니다: var report = new { schemaVersion = "a3-manual-inspection-map-first-ui/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Source-linked WPF and current app themes, immutable synthetic points/fake cont |
| 172 | variable-initializer | 변수의 초기값을 지정합니다: report = new { schemaVersion = "a3-manual-inspection-map-first-ui/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Source-linked WPF and current app themes, immutable synthetic points/fake controll |
| 174 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output, "ui-map-first-results.json"), JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true })) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output, "ui-map-first-results.json") |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine(JsonSerializer.Serialize(new { report.passed, report.tests, report.failures })) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { report.passed, report.tests, report.failures }) |
| 175 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures == 0 ? 0 : 1 |
| 175 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MapFirst"]
 N0["L16 try"]
 M -->|포함| N0
 N1["L36 foreach"]
 N0 -->|포함| N1
 N2["L39 foreach"]
 N1 -->|포함| N2
 N3["L56 if"]
 N2 -->|포함| N3
 N4["L146 foreach"]
 N0 -->|포함| N4
 N5["L150 for"]
 N4 -->|포함| N5
 N6["L151 for"]
 N5 -->|포함| N6
 N7["L154 if"]
 N6 -->|포함| N7
 N8["L171 catch"]
 N0 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/MapFirstCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
