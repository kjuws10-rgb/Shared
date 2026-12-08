# Drilling.UI/Views/CManualInspectionMapControl.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 8a5cea4e92bd6cc71938ea4c58adecc4af3fb29eac7e9421a3c27e96200025bf |
| 파일 분류 | code |
| 원본 크기/행 | 115,533 bytes / 1,957 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/717db3c6a3d9813f8e17.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSelectionEventArgs | ClassDeclaration | 12–20 | CManualInspectionSelectionEventArgs: EventArgs |
| CManualInspectionOperationEventArgs | ClassDeclaration | 22–28 | CManualInspectionOperationEventArgs: EventArgs |
| CManualInspectionMapControl | ClassDeclaration | 35–1798 | CManualInspectionMapControl: Control |
| Slot | RecordDeclaration | 41–41 | Slot |
| CellLabel | RecordDeclaration | 53–53 | CellLabel |
| ClickSelection | RecordDeclaration | 89–89 | ClickSelection |
| CManualInspectionDrawing | ClassDeclaration | 1800–1950 | CManualInspectionDrawing |
| CManualInspectionSurfacePeer | ClassDeclaration | 1953–1957 | CManualInspectionSurfacePeer: FrameworkElementAutomationPeer(owner) |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Keys | PropertyDeclaration | L15–15 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionSelectionEventArgs.Keys |
| get_Keys | GetAccessorDeclaration | L15–15 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionSelectionEventArgs.Keys.get |
| FocusKey | PropertyDeclaration | L16–16 | string? Drilling.UI.Views.CManualInspectionSelectionEventArgs.FocusKey |
| get_FocusKey | GetAccessorDeclaration | L16–16 | string? Drilling.UI.Views.CManualInspectionSelectionEventArgs.FocusKey.get |
| Additive | PropertyDeclaration | L17–17 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Additive |
| get_Additive | GetAccessorDeclaration | L17–17 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Additive.get |
| Toggle | PropertyDeclaration | L18–18 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Toggle |
| get_Toggle | GetAccessorDeclaration | L18–18 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Toggle.get |
| ClearFocus | PropertyDeclaration | L19–19 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.ClearFocus |
| get_ClearFocus | GetAccessorDeclaration | L19–19 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.ClearFocus.get |
| Action | PropertyDeclaration | L25–25 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Drilling.UI.Views.CManualInspectionOperationEventArgs.Action |
| get_Action | GetAccessorDeclaration | L25–25 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Drilling.UI.Views.CManualInspectionOperationEventArgs.Action.get |
| Keys | PropertyDeclaration | L26–26 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionOperationEventArgs.Keys |
| get_Keys | GetAccessorDeclaration | L26–26 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionOperationEventArgs.Keys.get |
| ExpectedVersion | PropertyDeclaration | L27–27 | long Drilling.UI.Views.CManualInspectionOperationEventArgs.ExpectedVersion |
| get_ExpectedVersion | GetAccessorDeclaration | L27–27 | long Drilling.UI.Views.CManualInspectionOperationEventArgs.ExpectedVersion.get |
| InspectionCardMinWidth | FieldDeclaration | L37–37 | double Drilling.UI.Views.CManualInspectionMapControl.InspectionCardMinWidth |
| InspectionTileWidth | FieldDeclaration | L38–38 | double Drilling.UI.Views.CManualInspectionMapControl.InspectionTileWidth |
| InspectionTileHeight | FieldDeclaration | L39–39 | double Drilling.UI.Views.CManualInspectionMapControl.InspectionTileHeight |
| InspectionCardTitleHeight | FieldDeclaration | L40–40 | double Drilling.UI.Views.CManualInspectionMapControl.InspectionCardTitleHeight |
| _all | FieldDeclaration | L42–42 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionMapControl._all |
| _visible | FieldDeclaration | L43–43 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionMapControl._visible |
| _selected | FieldDeclaration | L44–44 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionMapControl._selected |
| _inspectionTargets | FieldDeclaration | L45–45 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionMapControl._inspectionTargets |
| _slots | FieldDeclaration | L46–46 | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot> Drilling.UI.Views.CManualInspectionMapControl._slots |
| _hits | FieldDeclaration | L47–47 | System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)> Drilling.UI.Views.CManualInspectionMapControl._hits |
| _hitByKey | FieldDeclaration | L48–48 | System.Collections.Generic.Dictionary<string, int> Drilling.UI.Views.CManualInspectionMapControl._hitByKey |
| _pointerOverlay | FieldDeclaration | L49–49 | DrawingGroup Drilling.UI.Views.CManualInspectionMapControl._pointerOverlay |
| _selectionOverlay | FieldDeclaration | L50–50 | DrawingGroup Drilling.UI.Views.CManualInspectionMapControl._selectionOverlay |
| _frames | FieldDeclaration | L51–51 | System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)> Drilling.UI.Views.CManualInspectionMapControl._frames |
| _cellHeaders | FieldDeclaration | L52–52 | System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)> Drilling.UI.Views.CManualInspectionMapControl._cellHeaders |
| _cellLabels | FieldDeclaration | L54–54 | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel> Drilling.UI.Views.CManualInspectionMapControl._cellLabels |
| _cellLabelLayoutKey | FieldDeclaration | L55–55 | string Drilling.UI.Views.CManualInspectionMapControl._cellLabelLayoutKey |
| _overviewPolygons | FieldDeclaration | L56–56 | System.Collections.Generic.Dictionary<string, Point[]> Drilling.UI.Views.CManualInspectionMapControl._overviewPolygons |
| _overviewFrames | FieldDeclaration | L57–57 | System.Collections.Generic.List<Point[]> Drilling.UI.Views.CManualInspectionMapControl._overviewFrames |
| _hitPolygons | FieldDeclaration | L58–58 | System.Collections.Generic.List<Point[]?> Drilling.UI.Views.CManualInspectionMapControl._hitPolygons |
| _showCellOverview | FieldDeclaration | L59–59 | bool Drilling.UI.Views.CManualInspectionMapControl._showCellOverview |
| _preserveCellPlacement | FieldDeclaration | L60–60 | bool Drilling.UI.Views.CManualInspectionMapControl._preserveCellPlacement |
| _arrangeHeadGroupsHorizontally | FieldDeclaration | L61–61 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeHeadGroupsHorizontally |
| _arrangeCellGroupsByRecipeLayout | FieldDeclaration | L62–62 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeCellGroupsByRecipeLayout |
| _fitCellGroupsToViewport | FieldDeclaration | L63–63 | bool Drilling.UI.Views.CManualInspectionMapControl._fitCellGroupsToViewport |
| _hasRecipeLayout | FieldDeclaration | L64–64 | bool Drilling.UI.Views.CManualInspectionMapControl._hasRecipeLayout |
| _hasCompactCellLayout | FieldDeclaration | L65–65 | bool Drilling.UI.Views.CManualInspectionMapControl._hasCompactCellLayout |
| _cellLayoutFingerprint | FieldDeclaration | L66–66 | string Drilling.UI.Views.CManualInspectionMapControl._cellLayoutFingerprint |
| _fingerprintedLayouts | FieldDeclaration | L67–67 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? Drilling.UI.Views.CManualInspectionMapControl._fingerprintedLayouts |
| _fingerprintGlassWidth | FieldDeclaration | L68–68 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassWidth |
| _fingerprintGlassHeight | FieldDeclaration | L68–68 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassHeight |
| _fingerprintYDown | FieldDeclaration | L69–70 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintYDown |
| _fingerprintOverview | FieldDeclaration | L69–70 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintOverview |
| _fingerprintPlacement | FieldDeclaration | L69–70 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintPlacement |
| _fingerprintHeadRow | FieldDeclaration | L69–70 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintHeadRow |
| _fingerprintCellGroupLayout | FieldDeclaration | L69–70 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintCellGroupLayout |
| _fingerprintFitCellGroups | FieldDeclaration | L69–70 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintFitCellGroups |
| _glassBounds | FieldDeclaration | L71–71 | Rect Drilling.UI.Views.CManualInspectionMapControl._glassBounds |
| _allCellsButton | FieldDeclaration | L72–72 | Rect Drilling.UI.Views.CManualInspectionMapControl._allCellsButton |
| _hitBuckets | FieldDeclaration | L73–73 | System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>> Drilling.UI.Views.CManualInspectionMapControl._hitBuckets |
| _pointByKey | FieldDeclaration | L74–74 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionMapControl._pointByKey |
| _visibleKeys | FieldDeclaration | L75–75 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionMapControl._visibleKeys |
| _snapshot | FieldDeclaration | L76–76 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.CManualInspectionMapControl._snapshot |
| _representative | FieldDeclaration | L77–77 | string? Drilling.UI.Views.CManualInspectionMapControl._representative |
| _focusKey | FieldDeclaration | L78–78 | string? Drilling.UI.Views.CManualInspectionMapControl._focusKey |
| _keyboardAnchorKey | FieldDeclaration | L79–79 | string? Drilling.UI.Views.CManualInspectionMapControl._keyboardAnchorKey |
| _publishingKeyboardSelection | FieldDeclaration | L80–80 | bool Drilling.UI.Views.CManualInspectionMapControl._publishingKeyboardSelection |
| _colorMode | FieldDeclaration | L81–81 | string Drilling.UI.Views.CManualInspectionMapControl._colorMode |
| _layoutSignature | FieldDeclaration | L82–82 | string Drilling.UI.Views.CManualInspectionMapControl._layoutSignature |
| _layoutDirty | FieldDeclaration | L83–83 | bool Drilling.UI.Views.CManualInspectionMapControl._layoutDirty |
| _gesture | FieldDeclaration | L84–84 | bool Drilling.UI.Views.CManualInspectionMapControl._gesture |
| _panning | FieldDeclaration | L85–85 | bool Drilling.UI.Views.CManualInspectionMapControl._panning |
| _additive | FieldDeclaration | L86–86 | bool Drilling.UI.Views.CManualInspectionMapControl._additive |
| _moved | FieldDeclaration | L87–87 | bool Drilling.UI.Views.CManualInspectionMapControl._moved |
| _overviewClickCell | FieldDeclaration | L88–88 | int? Drilling.UI.Views.CManualInspectionMapControl._overviewClickCell |
| _selectionBeforeClick | FieldDeclaration | L90–90 | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection? Drilling.UI.Views.CManualInspectionMapControl._selectionBeforeClick |
| _canRestoreClickSelection | FieldDeclaration | L91–91 | bool Drilling.UI.Views.CManualInspectionMapControl._canRestoreClickSelection |
| _previousPressWasOverview | FieldDeclaration | L92–92 | bool Drilling.UI.Views.CManualInspectionMapControl._previousPressWasOverview |
| _start | FieldDeclaration | L93–93 | Point Drilling.UI.Views.CManualInspectionMapControl._start |
| _last | FieldDeclaration | L94–94 | Point Drilling.UI.Views.CManualInspectionMapControl._last |
| _startPan | FieldDeclaration | L95–95 | Vector Drilling.UI.Views.CManualInspectionMapControl._startPan |
| _pan | FieldDeclaration | L96–96 | Vector Drilling.UI.Views.CManualInspectionMapControl._pan |
| _zoom | FieldDeclaration | L97–97 | double Drilling.UI.Views.CManualInspectionMapControl._zoom |
| _hoverKey | FieldDeclaration | L98–98 | string? Drilling.UI.Views.CManualInspectionMapControl._hoverKey |
| _tip | FieldDeclaration | L99–99 | ToolTip Drilling.UI.Views.CManualInspectionMapControl._tip |
| _measurementBlinkTimer | FieldDeclaration | L100–100 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkTimer |
| _measurementBlinkKeys | FieldDeclaration | L101–101 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkKeys |
| _measurementBlinkVisible | FieldDeclaration | L102–102 | bool Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkVisible |
| _locationBlinkTimer | FieldDeclaration | L103–103 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTimer |
| _locatedPointKey | FieldDeclaration | L104–104 | string? Drilling.UI.Views.CManualInspectionMapControl._locatedPointKey |
| _locationBlinkVisible | FieldDeclaration | L105–105 | bool Drilling.UI.Views.CManualInspectionMapControl._locationBlinkVisible |
| _locationBlinkTicks | FieldDeclaration | L106–106 | int Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTicks |
| SelectionRequested | EventFieldDeclaration | L108–108 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.SelectionRequested |
| OperationRequested | EventFieldDeclaration | L109–109 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.OperationRequested |
| ValueInputRequested | EventFieldDeclaration | L110–110 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.ValueInputRequested |
| ViewChanged | EventFieldDeclaration | L111–111 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.ViewChanged |
| CellRequested | EventFieldDeclaration | L112–112 | System.EventHandler<int>? Drilling.UI.Views.CManualInspectionMapControl.CellRequested |
| AllCellsRequested | EventFieldDeclaration | L113–113 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.AllCellsRequested |
| MessageRequested | EventFieldDeclaration | L114–114 | System.Action<string>? Drilling.UI.Views.CManualInspectionMapControl.MessageRequested |
| OperationMenuFactory | PropertyDeclaration | L115–115 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory |
| get_OperationMenuFactory | GetAccessorDeclaration | L115–115 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory.get |
| set_OperationMenuFactory | SetAccessorDeclaration | L115–115 | void Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory.set |
| Zoom | PropertyDeclaration | L116–116 | double Drilling.UI.Views.CManualInspectionMapControl.Zoom |
| Pan | PropertyDeclaration | L117–117 | Vector Drilling.UI.Views.CManualInspectionMapControl.Pan |
| IsPanTool | PropertyDeclaration | L118–118 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool |
| get_IsPanTool | GetAccessorDeclaration | L118–118 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool.get |
| set_IsPanTool | SetAccessorDeclaration | L118–118 | void Drilling.UI.Views.CManualInspectionMapControl.IsPanTool.set |
| IsReadOnly | PropertyDeclaration | L119–119 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly |
| get_IsReadOnly | GetAccessorDeclaration | L119–119 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.get |
| set_IsReadOnly | SetAccessorDeclaration | L119–119 | void Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.set |
| UseCompactShotToolTips | PropertyDeclaration | L120–120 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips |
| get_UseCompactShotToolTips | GetAccessorDeclaration | L120–120 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.get |
| set_UseCompactShotToolTips | SetAccessorDeclaration | L120–120 | void Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.set |
| DisplayValuesInMm | PropertyDeclaration | L121–125 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm |
| get_DisplayValuesInMm | GetAccessorDeclaration | L123–123 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.get |
| set_DisplayValuesInMm | SetAccessorDeclaration | L124–124 | void Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.set |
| ShowTileValues | PropertyDeclaration | L126–130 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues |
| get_ShowTileValues | GetAccessorDeclaration | L128–128 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.get |
| set_ShowTileValues | SetAccessorDeclaration | L129–129 | void Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.set |
| _showMeasuredTileValues | FieldDeclaration | L131–131 | bool Drilling.UI.Views.CManualInspectionMapControl._showMeasuredTileValues |
| ShowMeasuredTileValues | PropertyDeclaration | L132–136 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues |
| get_ShowMeasuredTileValues | GetAccessorDeclaration | L134–134 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.get |
| set_ShowMeasuredTileValues | SetAccessorDeclaration | L135–135 | void Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.set |
| ShowMapDescription | PropertyDeclaration | L137–147 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription |
| get_ShowMapDescription | GetAccessorDeclaration | L139–139 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.get |
| set_ShowMapDescription | SetAccessorDeclaration | L140–146 | void Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.set |
| ShowAllCellsButton | PropertyDeclaration | L148–158 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton |
| get_ShowAllCellsButton | GetAccessorDeclaration | L150–150 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.get |
| set_ShowAllCellsButton | SetAccessorDeclaration | L151–157 | void Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.set |
| _showTileValues | FieldDeclaration | L159–159 | bool Drilling.UI.Views.CManualInspectionMapControl._showTileValues |
| _displayValuesInMm | FieldDeclaration | L160–160 | bool Drilling.UI.Views.CManualInspectionMapControl._displayValuesInMm |
| _showMapDescription | FieldDeclaration | L161–161 | bool Drilling.UI.Views.CManualInspectionMapControl._showMapDescription |
| _showAllCellsButton | FieldDeclaration | L162–162 | bool Drilling.UI.Views.CManualInspectionMapControl._showAllCellsButton |
| _maximumTileHeight | FieldDeclaration | L163–163 | double Drilling.UI.Views.CManualInspectionMapControl._maximumTileHeight |
| _limitShotTileSize | FieldDeclaration | L164–164 | bool Drilling.UI.Views.CManualInspectionMapControl._limitShotTileSize |
| LimitShotTileSize | PropertyDeclaration | L166–176 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize |
| get_LimitShotTileSize | GetAccessorDeclaration | L168–168 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.get |
| set_LimitShotTileSize | SetAccessorDeclaration | L169–175 | void Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.set |
| MaximumTileHeight | PropertyDeclaration | L178–189 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight |
| get_MaximumTileHeight | GetAccessorDeclaration | L180–180 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.get |
| set_MaximumTileHeight | SetAccessorDeclaration | L181–188 | void Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.set |
| .ctor | ConstructorDeclaration | L191–223 | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() |
| OnCreateAutomationPeer | MethodDeclaration | L226–226 | AutomationPeer Drilling.UI.Views.CManualInspectionMapControl.OnCreateAutomationPeer() |
| Configure | MethodDeclaration | L228–333 | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) |
| ResetView | MethodDeclaration | L335–341 | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() |
| RestoreView | MethodDeclaration | L343–350 | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) |
| PanBy | MethodDeclaration | L352–357 | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) |
| TryCancelGesture | MethodDeclaration | L358–363 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() |
| ZoomAt | MethodDeclaration | L365–376 | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) |
| BuildLayout | MethodDeclaration | L378–610 | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() |
| TryGetCompactCellGrid | MethodDeclaration | L612–645 | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) |
| CenterX | LocalFunctionStatement | L624–624 | double CenterX(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| CenterY | LocalFunctionStatement | L625–625 | double CenterY(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| SpanX | LocalFunctionStatement | L626–627 | double SpanX(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| SpanY | LocalFunctionStatement | L628–629 | double SpanY(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| TryGetPhysicalCellGroupGrid | MethodDeclaration | L647–678 | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) |
| AxisBands | MethodDeclaration | L680–698 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) |
| ClosestBand | MethodDeclaration | L700–706 | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) |
| ValidCompactLayout | MethodDeclaration | L708–712 | bool Drilling.UI.Views.CManualInspectionMapControl.ValidCompactLayout(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| BuildRecipeOverview | MethodDeclaration | L714–781 | bool Drilling.UI.Views.CManualInspectionMapControl.BuildRecipeOverview(double, double) |
| Display | LocalFunctionStatement | L742–743 | Point Display(double, double) |
| Affine | LocalFunctionStatement | L763–763 | Point Affine(double, double) |
| Bounds | MethodDeclaration | L783–784 | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) |
| OnRender | MethodDeclaration | L786–970 | void Drilling.UI.Views.CManualInspectionMapControl.OnRender(DrawingContext) |
| RedrawPointerOverlay | MethodDeclaration | L972–981 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() |
| RedrawSelectionOverlay | MethodDeclaration | L983–992 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() |
| DrawHitOutline | MethodDeclaration | L994–1020 | void Drilling.UI.Views.CManualInspectionMapControl.DrawHitOutline(DrawingContext, int, Brush, bool, bool) |
| CompactFrameTitle | MethodDeclaration | L1022–1024 | string Drilling.UI.Views.CManualInspectionMapControl.CompactFrameTitle(string) |
| DrawTileValues | MethodDeclaration | L1026–1057 | void Drilling.UI.Views.CManualInspectionMapControl.DrawTileValues(DrawingContext, Drilling.UI.Views.CManualInspectionUiPoint, Rect, Brush, bool) |
| TileValueFontSize | MethodDeclaration | L1059–1060 | double Drilling.UI.Views.CManualInspectionMapControl.TileValueFontSize(Size, int) |
| IsOffsetMode | PropertyDeclaration | L1062–1062 | bool Drilling.UI.Views.CManualInspectionMapControl.IsOffsetMode |
| DisplayNumber | MethodDeclaration | L1064–1072 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) |
| DisplayPair | MethodDeclaration | L1074–1074 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) |
| DisplayUnit | PropertyDeclaration | L1075–1075 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayUnit |
| MatrixShotName | MethodDeclaration | L1077–1089 | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) |
| PointDisplayIdentity | MethodDeclaration | L1091–1095 | string Drilling.UI.Views.CManualInspectionMapControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) |
| BuildCellLabels | MethodDeclaration | L1097–1139 | void Drilling.UI.Views.CManualInspectionMapControl.BuildCellLabels(Rect) |
| At | LocalFunctionStatement | L1121–1122 | Rect At(double) |
| InsideCell | LocalFunctionStatement | L1131–1132 | bool InsideCell(Rect) |
| ClipToViewport | MethodDeclaration | L1141–1163 | System.Collections.Generic.IReadOnlyList<Point> Drilling.UI.Views.CManualInspectionMapControl.ClipToViewport(System.Collections.Generic.IReadOnlyList<Point>, Rect) |
| Clip | LocalFunctionStatement | L1143–1156 | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) |
| AtX | LocalFunctionStatement | L1157–1157 | Point AtX(Point, Point, double) |
| AtY | LocalFunctionStatement | L1158–1158 | Point AtY(Point, Point, double) |
| UpdateMeasurementBlink | MethodDeclaration | L1165–1186 | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() |
| AdvanceMeasurementBlink | MethodDeclaration | L1188–1194 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() |
| LocatePoint | MethodDeclaration | L1197–1204 | bool Drilling.UI.Views.CManualInspectionMapControl.LocatePoint(string) |
| ClearLocationBlink | MethodDeclaration | L1206–1210 | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() |
| AdvanceLocationBlink | MethodDeclaration | L1212–1217 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() |
| DrawMeasurementBlink | MethodDeclaration | L1219–1243 | void Drilling.UI.Views.CManualInspectionMapControl.DrawMeasurementBlink(DrawingContext, Rect) |
| Screen | MethodDeclaration | L1245–1245 | Point Drilling.UI.Views.CManualInspectionMapControl.Screen(Point) |
| Screen | MethodDeclaration | L1246–1246 | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) |
| Inset | MethodDeclaration | L1247–1251 | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) |
| SelectionOutlineMetrics | MethodDeclaration | L1253–1264 | (double Inset, double OuterThickness, double AccentThickness) Drilling.UI.Views.CManualInspectionMapControl.SelectionOutlineMetrics(double, bool) |
| InsetPolygon | MethodDeclaration | L1265–1272 | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) |
| PolygonGeometry | MethodDeclaration | L1273–1279 | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) |
| DrawPolygon | MethodDeclaration | L1280–1285 | void Drilling.UI.Views.CManualInspectionMapControl.DrawPolygon(DrawingContext, Point[], Brush?, Pen?) |
| AxisAligned | MethodDeclaration | L1286–1287 | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) |
| ContainsPolygon | MethodDeclaration | L1288–1298 | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) |
| TileTextBrush | MethodDeclaration | L1299–1305 | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) |
| Linear | LocalFunctionStatement | L1302–1302 | double Linear(byte) |
| AddHit | MethodDeclaration | L1306–1319 | void Drilling.UI.Views.CManualInspectionMapControl.AddHit(Drilling.UI.Views.CManualInspectionUiPoint, Rect, Rect, Point[]?) |
| Hit | MethodDeclaration | L1320–1331 | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) |
| HitCell | MethodDeclaration | L1333–1341 | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) |
| HitOverviewCell | MethodDeclaration | L1342–1359 | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) |
| HitAllCells | MethodDeclaration | L1360–1362 | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) |
| ActivateCellHeader | MethodDeclaration | L1363–1379 | bool Drilling.UI.Views.CManualInspectionMapControl.ActivateCellHeader(Point, bool) |
| OnMouseLeftButtonDown | MethodDeclaration | L1381–1389 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeftButtonDown(MouseButtonEventArgs) |
| BeginPointerGesture | MethodDeclaration | L1391–1421 | void Drilling.UI.Views.CManualInspectionMapControl.BeginPointerGesture(Point, ModifierKeys, int) |
| TryResetOnDoubleClick | MethodDeclaration | L1423–1432 | bool Drilling.UI.Views.CManualInspectionMapControl.TryResetOnDoubleClick(int) |
| RememberSelectionBeforeClick | MethodDeclaration | L1434–1438 | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() |
| CompleteClickSelectionTracking | MethodDeclaration | L1440–1444 | void Drilling.UI.Views.CManualInspectionMapControl.CompleteClickSelectionTracking(bool, bool) |
| InvalidateClickSelection | MethodDeclaration | L1446–1446 | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() |
| OnMouseMove | MethodDeclaration | L1448–1479 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseMove(MouseEventArgs) |
| BuildShotToolTip | MethodDeclaration | L1481–1505 | string Drilling.UI.Views.CManualInspectionMapControl.BuildShotToolTip(Drilling.UI.Views.CManualInspectionUiPoint) |
| Axis | LocalFunctionStatement | L1491–1492 | string Axis(double?) |
| OnMouseLeftButtonUp | MethodDeclaration | L1507–1511 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeftButtonUp(MouseButtonEventArgs) |
| UpdatePointerGesture | MethodDeclaration | L1513–1520 | void Drilling.UI.Views.CManualInspectionMapControl.UpdatePointerGesture(Point) |
| CompletePointerGesture | MethodDeclaration | L1522–1554 | bool Drilling.UI.Views.CManualInspectionMapControl.CompletePointerGesture(Point) |
| SelectRectangle | MethodDeclaration | L1556–1561 | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) |
| OnLostMouseCapture | MethodDeclaration | L1563–1567 | void Drilling.UI.Views.CManualInspectionMapControl.OnLostMouseCapture(MouseEventArgs) |
| OnMouseLeave | MethodDeclaration | L1569–1573 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeave(MouseEventArgs) |
| OnMouseWheel | MethodDeclaration | L1575–1581 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseWheel(MouseWheelEventArgs) |
| OnMouseRightButtonDown | MethodDeclaration | L1583–1603 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseRightButtonDown(MouseButtonEventArgs) |
| ShowOperationMenu | MethodDeclaration | L1605–1675 | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() |
| OnPreviewKeyDown | MethodDeclaration | L1677–1684 | void Drilling.UI.Views.CManualInspectionMapControl.OnPreviewKeyDown(KeyEventArgs) |
| HandleMapKey | MethodDeclaration | L1686–1704 | bool Drilling.UI.Views.CManualInspectionMapControl.HandleMapKey(Key, ModifierKeys, bool) |
| TryCloseOperationMenu | MethodDeclaration | L1706–1712 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() |
| SelectDirectionalPoint | MethodDeclaration | L1714–1768 | void Drilling.UI.Views.CManualInspectionMapControl.SelectDirectionalPoint(Key, bool, bool) |
| Centre | LocalFunctionStatement | L1726–1726 | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| RevealPoint | MethodDeclaration | L1770–1784 | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) |
| CancelGesture | MethodDeclaration | L1786–1797 | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) |
| BrushesByColor | FieldDeclaration | L1802–1802 | System.Collections.Generic.Dictionary<string, Brush> Drilling.UI.Views.CManualInspectionDrawing.BrushesByColor |
| FlatMenuStyles | FieldDeclaration | L1805–1864 | ResourceDictionary Drilling.UI.Views.CManualInspectionDrawing.FlatMenuStyles |
| CreateContextMenu | MethodDeclaration | L1866–1872 | ContextMenu Drilling.UI.Views.CManualInspectionDrawing.CreateContextMenu(UIElement) |
| HeadColors | FieldDeclaration | L1873–1873 | string[] Drilling.UI.Views.CManualInspectionDrawing.HeadColors |
| Color | MethodDeclaration | L1874–1879 | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) |
| Resource | MethodDeclaration | L1880–1880 | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) |
| Level | MethodDeclaration | L1881–1885 | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| AppliedLevel | MethodDeclaration | L1886–1887 | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| PointBrush | MethodDeclaration | L1888–1909 | Brush Drilling.UI.Views.CManualInspectionDrawing.PointBrush(FrameworkElement, Drilling.UI.Views.CManualInspectionUiPoint, string, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| MeasurementOrigin | MethodDeclaration | L1910–1916 | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) |
| LevelBrush | MethodDeclaration | L1917–1920 | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| Marker | MethodDeclaration | L1921–1939 | void Drilling.UI.Views.CManualInspectionDrawing.Marker(DrawingContext, Point, double, Brush, string, bool) |
| Text | MethodDeclaration | L1940–1949 | void Drilling.UI.Views.CManualInspectionDrawing.Text(DrawingContext, FrameworkElement, string, Point, double, Brush?, bool, double, bool) |
| GetClassNameCore | MethodDeclaration | L1955–1955 | string Drilling.UI.Views.CManualInspectionSurfacePeer.GetClassNameCore() |
| GetAutomationControlTypeCore | MethodDeclaration | L1956–1956 | AutomationControlType Drilling.UI.Views.CManualInspectionSurfacePeer.GetAutomationControlTypeCore() |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Keys` · L15–15

[Drilling.UI/Views/CManualInspectionMapControl.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionSelectionEventArgs.Keys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Keys` · L15–15

[Drilling.UI/Views/CManualInspectionMapControl.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionSelectionEventArgs.Keys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FocusKey` · L16–16

[Drilling.UI/Views/CManualInspectionMapControl.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSelectionEventArgs.FocusKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FocusKey` · L16–16

[Drilling.UI/Views/CManualInspectionMapControl.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSelectionEventArgs.FocusKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Additive` · L17–17

[Drilling.UI/Views/CManualInspectionMapControl.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Additive |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Additive` · L17–17

[Drilling.UI/Views/CManualInspectionMapControl.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Additive.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Toggle` · L18–18

[Drilling.UI/Views/CManualInspectionMapControl.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Toggle |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Toggle` · L18–18

[Drilling.UI/Views/CManualInspectionMapControl.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Toggle.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ClearFocus` · L19–19

[Drilling.UI/Views/CManualInspectionMapControl.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.ClearFocus |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ClearFocus` · L19–19

[Drilling.UI/Views/CManualInspectionMapControl.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.ClearFocus.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Action` · L25–25

[Drilling.UI/Views/CManualInspectionMapControl.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Drilling.UI.Views.CManualInspectionOperationEventArgs.Action |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Action` · L25–25

[Drilling.UI/Views/CManualInspectionMapControl.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Drilling.UI.Views.CManualInspectionOperationEventArgs.Action.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Keys` · L26–26

[Drilling.UI/Views/CManualInspectionMapControl.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionOperationEventArgs.Keys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Keys` · L26–26

[Drilling.UI/Views/CManualInspectionMapControl.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionOperationEventArgs.Keys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ExpectedVersion` · L27–27

[Drilling.UI/Views/CManualInspectionMapControl.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionOperationEventArgs.ExpectedVersion |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ExpectedVersion` · L27–27

[Drilling.UI/Views/CManualInspectionMapControl.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionOperationEventArgs.ExpectedVersion.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InspectionCardMinWidth` · L37–37

[Drilling.UI/Views/CManualInspectionMapControl.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.InspectionCardMinWidth |
| 접근/수식자 | Internal / internal, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: InspectionCardMinWidth = 108 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InspectionTileWidth` · L38–38

[Drilling.UI/Views/CManualInspectionMapControl.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.InspectionTileWidth |
| 접근/수식자 | Internal / internal, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: InspectionTileWidth = 22 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InspectionTileHeight` · L39–39

[Drilling.UI/Views/CManualInspectionMapControl.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.InspectionTileHeight |
| 접근/수식자 | Internal / internal, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: InspectionTileHeight = 20 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InspectionCardTitleHeight` · L40–40

[Drilling.UI/Views/CManualInspectionMapControl.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.InspectionCardTitleHeight |
| 접근/수식자 | Internal / internal, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: InspectionCardTitleHeight = 22 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_all` · L42–42

[Drilling.UI/Views/CManualInspectionMapControl.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L42-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionMapControl._all |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: _all = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_visible` · L43–43

[Drilling.UI/Views/CManualInspectionMapControl.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionMapControl._visible |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: _visible = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selected` · L44–44

[Drilling.UI/Views/CManualInspectionMapControl.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L44-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionMapControl._selected |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 44 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: _selected = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionTargets` · L45–45

[Drilling.UI/Views/CManualInspectionMapControl.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionMapControl._inspectionTargets |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 45 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionTargets = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_slots` · L46–46

[Drilling.UI/Views/CManualInspectionMapControl.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot> Drilling.UI.Views.CManualInspectionMapControl._slots |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: _slots = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hits` · L47–47

[Drilling.UI/Views/CManualInspectionMapControl.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)> Drilling.UI.Views.CManualInspectionMapControl._hits |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: _hits = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hitByKey` · L48–48

[Drilling.UI/Views/CManualInspectionMapControl.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, int> Drilling.UI.Views.CManualInspectionMapControl._hitByKey |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, int> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 48 | new | resolved | System.Collections.Generic.Dictionary<string, int>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: _hitByKey = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pointerOverlay` · L49–49

[Drilling.UI/Views/CManualInspectionMapControl.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DrawingGroup Drilling.UI.Views.CManualInspectionMapControl._pointerOverlay |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DrawingGroup |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 49 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: _pointerOverlay = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectionOverlay` · L50–50

[Drilling.UI/Views/CManualInspectionMapControl.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DrawingGroup Drilling.UI.Views.CManualInspectionMapControl._selectionOverlay |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DrawingGroup |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 50 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: _selectionOverlay = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_frames` · L51–51

[Drilling.UI/Views/CManualInspectionMapControl.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)> Drilling.UI.Views.CManualInspectionMapControl._frames |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: _frames = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellHeaders` · L52–52

[Drilling.UI/Views/CManualInspectionMapControl.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)> Drilling.UI.Views.CManualInspectionMapControl._cellHeaders |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: _cellHeaders = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellLabels` · L54–54

[Drilling.UI/Views/CManualInspectionMapControl.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel> Drilling.UI.Views.CManualInspectionMapControl._cellLabels |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: _cellLabels = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellLabelLayoutKey` · L55–55

[Drilling.UI/Views/CManualInspectionMapControl.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionMapControl._cellLabelLayoutKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: _cellLabelLayoutKey = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_overviewPolygons` · L56–56

[Drilling.UI/Views/CManualInspectionMapControl.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Point[]> Drilling.UI.Views.CManualInspectionMapControl._overviewPolygons |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Point[]> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 56 | new | resolved | System.Collections.Generic.Dictionary<string, Point[]>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: _overviewPolygons = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_overviewFrames` · L57–57

[Drilling.UI/Views/CManualInspectionMapControl.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<Point[]> Drilling.UI.Views.CManualInspectionMapControl._overviewFrames |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<Point[]> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: _overviewFrames = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hitPolygons` · L58–58

[Drilling.UI/Views/CManualInspectionMapControl.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<Point[]?> Drilling.UI.Views.CManualInspectionMapControl._hitPolygons |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<Point[]?> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: _hitPolygons = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showCellOverview` · L59–59

[Drilling.UI/Views/CManualInspectionMapControl.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showCellOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_preserveCellPlacement` · L60–60

[Drilling.UI/Views/CManualInspectionMapControl.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._preserveCellPlacement |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_arrangeHeadGroupsHorizontally` · L61–61

[Drilling.UI/Views/CManualInspectionMapControl.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeHeadGroupsHorizontally |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_arrangeCellGroupsByRecipeLayout` · L62–62

[Drilling.UI/Views/CManualInspectionMapControl.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeCellGroupsByRecipeLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fitCellGroupsToViewport` · L63–63

[Drilling.UI/Views/CManualInspectionMapControl.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fitCellGroupsToViewport |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasRecipeLayout` · L64–64

[Drilling.UI/Views/CManualInspectionMapControl.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._hasRecipeLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasCompactCellLayout` · L65–65

[Drilling.UI/Views/CManualInspectionMapControl.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._hasCompactCellLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellLayoutFingerprint` · L66–66

[Drilling.UI/Views/CManualInspectionMapControl.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionMapControl._cellLayoutFingerprint |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: _cellLayoutFingerprint = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintedLayouts` · L67–67

[Drilling.UI/Views/CManualInspectionMapControl.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? Drilling.UI.Views.CManualInspectionMapControl._fingerprintedLayouts |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintGlassWidth` · L68–68

[Drilling.UI/Views/CManualInspectionMapControl.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassWidth |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintGlassHeight` · L68–68

[Drilling.UI/Views/CManualInspectionMapControl.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassHeight |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintYDown` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintYDown |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintOverview` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintPlacement` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintPlacement |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintHeadRow` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintHeadRow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintCellGroupLayout` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintCellGroupLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintFitCellGroups` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintFitCellGroups |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_glassBounds` · L71–71

[Drilling.UI/Views/CManualInspectionMapControl.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionMapControl._glassBounds |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_allCellsButton` · L72–72

[Drilling.UI/Views/CManualInspectionMapControl.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionMapControl._allCellsButton |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hitBuckets` · L73–73

[Drilling.UI/Views/CManualInspectionMapControl.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>> Drilling.UI.Views.CManualInspectionMapControl._hitBuckets |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: _hitBuckets = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pointByKey` · L74–74

[Drilling.UI/Views/CManualInspectionMapControl.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionMapControl._pointByKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 74 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: _pointByKey = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_visibleKeys` · L75–75

[Drilling.UI/Views/CManualInspectionMapControl.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionMapControl._visibleKeys |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 75 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: _visibleKeys = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_snapshot` · L76–76

[Drilling.UI/Views/CManualInspectionMapControl.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.CManualInspectionMapControl._snapshot |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 76 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: _snapshot = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_representative` · L77–77

[Drilling.UI/Views/CManualInspectionMapControl.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._representative |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_focusKey` · L78–78

[Drilling.UI/Views/CManualInspectionMapControl.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._focusKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_keyboardAnchorKey` · L79–79

[Drilling.UI/Views/CManualInspectionMapControl.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._keyboardAnchorKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_publishingKeyboardSelection` · L80–80

[Drilling.UI/Views/CManualInspectionMapControl.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._publishingKeyboardSelection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_colorMode` · L81–81

[Drilling.UI/Views/CManualInspectionMapControl.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionMapControl._colorMode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: _colorMode = "level" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_layoutSignature` · L82–82

[Drilling.UI/Views/CManualInspectionMapControl.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionMapControl._layoutSignature |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: _layoutSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_layoutDirty` · L83–83

[Drilling.UI/Views/CManualInspectionMapControl.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._layoutDirty |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: _layoutDirty = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_gesture` · L84–84

[Drilling.UI/Views/CManualInspectionMapControl.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._gesture |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_panning` · L85–85

[Drilling.UI/Views/CManualInspectionMapControl.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._panning |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_additive` · L86–86

[Drilling.UI/Views/CManualInspectionMapControl.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._additive |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_moved` · L87–87

[Drilling.UI/Views/CManualInspectionMapControl.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._moved |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_overviewClickCell` · L88–88

[Drilling.UI/Views/CManualInspectionMapControl.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionMapControl._overviewClickCell |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectionBeforeClick` · L90–90

[Drilling.UI/Views/CManualInspectionMapControl.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection? Drilling.UI.Views.CManualInspectionMapControl._selectionBeforeClick |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_canRestoreClickSelection` · L91–91

[Drilling.UI/Views/CManualInspectionMapControl.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._canRestoreClickSelection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_previousPressWasOverview` · L92–92

[Drilling.UI/Views/CManualInspectionMapControl.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._previousPressWasOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_start` · L93–93

[Drilling.UI/Views/CManualInspectionMapControl.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Drilling.UI.Views.CManualInspectionMapControl._start |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_last` · L94–94

[Drilling.UI/Views/CManualInspectionMapControl.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Drilling.UI.Views.CManualInspectionMapControl._last |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_startPan` · L95–95

[Drilling.UI/Views/CManualInspectionMapControl.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl._startPan |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pan` · L96–96

[Drilling.UI/Views/CManualInspectionMapControl.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl._pan |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_zoom` · L97–97

[Drilling.UI/Views/CManualInspectionMapControl.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl._zoom |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: _zoom = 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hoverKey` · L98–98

[Drilling.UI/Views/CManualInspectionMapControl.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._hoverKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_tip` · L99–99

[Drilling.UI/Views/CManualInspectionMapControl.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ToolTip Drilling.UI.Views.CManualInspectionMapControl._tip |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | ToolTip |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 99 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 99 | assignment | 값을 대상에 대입합니다: Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint } |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: _tip = new() { Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementBlinkTimer` · L100–100

[Drilling.UI/Views/CManualInspectionMapControl.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkTimer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementBlinkKeys` · L101–101

[Drilling.UI/Views/CManualInspectionMapControl.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkKeys |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 101 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: _measurementBlinkKeys = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementBlinkVisible` · L102–102

[Drilling.UI/Views/CManualInspectionMapControl.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkVisible |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkTimer` · L103–103

[Drilling.UI/Views/CManualInspectionMapControl.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTimer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locatedPointKey` · L104–104

[Drilling.UI/Views/CManualInspectionMapControl.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._locatedPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkVisible` · L105–105

[Drilling.UI/Views/CManualInspectionMapControl.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._locationBlinkVisible |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkTicks` · L106–106

[Drilling.UI/Views/CManualInspectionMapControl.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L106-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTicks |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `SelectionRequested` · L108–108

[Drilling.UI/Views/CManualInspectionMapControl.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.SelectionRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `OperationRequested` · L109–109

[Drilling.UI/Views/CManualInspectionMapControl.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.OperationRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `ValueInputRequested` · L110–110

[Drilling.UI/Views/CManualInspectionMapControl.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.ValueInputRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `ViewChanged` · L111–111

[Drilling.UI/Views/CManualInspectionMapControl.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.ViewChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `CellRequested` · L112–112

[Drilling.UI/Views/CManualInspectionMapControl.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<int>? Drilling.UI.Views.CManualInspectionMapControl.CellRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<int>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `AllCellsRequested` · L113–113

[Drilling.UI/Views/CManualInspectionMapControl.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L113-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.AllCellsRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `MessageRequested` · L114–114

[Drilling.UI/Views/CManualInspectionMapControl.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string>? Drilling.UI.Views.CManualInspectionMapControl.MessageRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.Action<string>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OperationMenuFactory` · L115–115

[Drilling.UI/Views/CManualInspectionMapControl.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OperationMenuFactory` · L115–115

[Drilling.UI/Views/CManualInspectionMapControl.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_OperationMenuFactory` · L115–115

[Drilling.UI/Views/CManualInspectionMapControl.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory.set |
| 접근/수식자 | Internal / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Zoom` · L116–116

[Drilling.UI/Views/CManualInspectionMapControl.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.Zoom |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Pan` · L117–117

[Drilling.UI/Views/CManualInspectionMapControl.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl.Pan |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsPanTool` · L118–118

[Drilling.UI/Views/CManualInspectionMapControl.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsPanTool` · L118–118

[Drilling.UI/Views/CManualInspectionMapControl.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsPanTool` · L118–118

[Drilling.UI/Views/CManualInspectionMapControl.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.IsPanTool.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsReadOnly` · L119–119

[Drilling.UI/Views/CManualInspectionMapControl.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsReadOnly` · L119–119

[Drilling.UI/Views/CManualInspectionMapControl.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsReadOnly` · L119–119

[Drilling.UI/Views/CManualInspectionMapControl.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `UseCompactShotToolTips` · L120–120

[Drilling.UI/Views/CManualInspectionMapControl.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_UseCompactShotToolTips` · L120–120

[Drilling.UI/Views/CManualInspectionMapControl.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_UseCompactShotToolTips` · L120–120

[Drilling.UI/Views/CManualInspectionMapControl.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayValuesInMm` · L121–125

[Drilling.UI/Views/CManualInspectionMapControl.cs:121–125](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L121-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayValuesInMm` · L123–123

[Drilling.UI/Views/CManualInspectionMapControl.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L123-L123)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_DisplayValuesInMm` · L124–124

[Drilling.UI/Views/CManualInspectionMapControl.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L124-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 124 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 124 | assignment | 값을 대상에 대입합니다: _displayValuesInMm = value |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 124 | if | 조건에 따라 분기합니다: if (_displayValuesInMm == value) |
| 124 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_DisplayValuesInMm"]
 N0["L124 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowTileValues` · L126–130

[Drilling.UI/Views/CManualInspectionMapControl.cs:126–130](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L126-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowTileValues` · L128–128

[Drilling.UI/Views/CManualInspectionMapControl.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L128-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowTileValues` · L129–129

[Drilling.UI/Views/CManualInspectionMapControl.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L129-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 129 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 129 | assignment | 값을 대상에 대입합니다: _showTileValues = value |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 129 | if | 조건에 따라 분기합니다: if (_showTileValues == value) |
| 129 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowTileValues"]
 N0["L129 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showMeasuredTileValues` · L131–131

[Drilling.UI/Views/CManualInspectionMapControl.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L131-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showMeasuredTileValues |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowMeasuredTileValues` · L132–136

[Drilling.UI/Views/CManualInspectionMapControl.cs:132–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L132-L136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowMeasuredTileValues` · L134–134

[Drilling.UI/Views/CManualInspectionMapControl.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L134-L134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowMeasuredTileValues` · L135–135

[Drilling.UI/Views/CManualInspectionMapControl.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L135-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 135 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 135 | assignment | 값을 대상에 대입합니다: _showMeasuredTileValues = value |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 135 | if | 조건에 따라 분기합니다: if (_showMeasuredTileValues == value) |
| 135 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowMeasuredTileValues"]
 N0["L135 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowMapDescription` · L137–147

[Drilling.UI/Views/CManualInspectionMapControl.cs:137–147](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L137-L147)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowMapDescription` · L139–139

[Drilling.UI/Views/CManualInspectionMapControl.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L139-L139)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowMapDescription` · L140–146

[Drilling.UI/Views/CManualInspectionMapControl.cs:140–146](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L140-L146)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 145 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 142 | if | 조건에 따라 분기합니다: if (_showMapDescription == value) |
| 142 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 143 | assignment | 값을 대상에 대입합니다: _showMapDescription = value |
| 144 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowMapDescription"]
 N0["L142 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowAllCellsButton` · L148–158

[Drilling.UI/Views/CManualInspectionMapControl.cs:148–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L148-L158)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowAllCellsButton` · L150–150

[Drilling.UI/Views/CManualInspectionMapControl.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L150-L150)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowAllCellsButton` · L151–157

[Drilling.UI/Views/CManualInspectionMapControl.cs:151–157](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L151-L157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 156 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 153 | if | 조건에 따라 분기합니다: if (_showAllCellsButton == value) |
| 153 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 154 | assignment | 값을 대상에 대입합니다: _showAllCellsButton = value |
| 155 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowAllCellsButton"]
 N0["L153 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showTileValues` · L159–159

[Drilling.UI/Views/CManualInspectionMapControl.cs:159–159](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L159-L159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showTileValues |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_displayValuesInMm` · L160–160

[Drilling.UI/Views/CManualInspectionMapControl.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L160-L160)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._displayValuesInMm |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showMapDescription` · L161–161

[Drilling.UI/Views/CManualInspectionMapControl.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L161-L161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showMapDescription |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: _showMapDescription = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showAllCellsButton` · L162–162

[Drilling.UI/Views/CManualInspectionMapControl.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L162-L162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showAllCellsButton |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: _showAllCellsButton = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_maximumTileHeight` · L163–163

[Drilling.UI/Views/CManualInspectionMapControl.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L163-L163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl._maximumTileHeight |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: _maximumTileHeight = double.PositiveInfinity |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_limitShotTileSize` · L164–164

[Drilling.UI/Views/CManualInspectionMapControl.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L164-L164)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._limitShotTileSize |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LimitShotTileSize` · L166–176

[Drilling.UI/Views/CManualInspectionMapControl.cs:166–176](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L166-L176)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LimitShotTileSize` · L168–168

[Drilling.UI/Views/CManualInspectionMapControl.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L168-L168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LimitShotTileSize` · L169–175

[Drilling.UI/Views/CManualInspectionMapControl.cs:169–175](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L169-L175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.set |
| 접근/수식자 | Internal / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 174 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 171 | if | 조건에 따라 분기합니다: if (_limitShotTileSize == value) |
| 171 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 172 | assignment | 값을 대상에 대입합니다: _limitShotTileSize = value |
| 173 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_LimitShotTileSize"]
 N0["L171 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaximumTileHeight` · L178–189

[Drilling.UI/Views/CManualInspectionMapControl.cs:178–189](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L178-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MaximumTileHeight` · L180–180

[Drilling.UI/Views/CManualInspectionMapControl.cs:180–180](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L180-L180)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_MaximumTileHeight` · L181–188

[Drilling.UI/Views/CManualInspectionMapControl.cs:181–188](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L181-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 183 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 184 | _maximumTileHeight.Equals | resolved | bool double.Equals(double) |
| 187 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 183 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity |
| 183 | local-declaration | 지역 변수를 선언합니다: var next = double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity; |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: next = double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _maximumTileHeight.Equals(next) |
| 184 | if | 조건에 따라 분기합니다: if (_maximumTileHeight.Equals(next)) |
| 184 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 185 | assignment | 값을 대상에 대입합니다: _maximumTileHeight = next |
| 186 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_MaximumTileHeight"]
 N0["L184 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L191–223

[Drilling.UI/Views/CManualInspectionMapControl.cs:191–223](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L191-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L246-L246) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L271-L271) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L368-L368) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:406–406](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L406-L406) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:527–527](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L527-L527) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:572–572](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L572-L572) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MapFirstCases.cs#L136-L136) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L171-L171) | new CManualInspectionMapControl | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 193 | new DispatcherTimer | unresolved | None |
| 194 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 195 | AdvanceMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1188 |
| 196 | new DispatcherTimer | unresolved | None |
| 197 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 198 | AdvanceLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1212 |
| 204 | SetResourceReference | unresolved | None |
| 205 | SetResourceReference | unresolved | None |
| 206 | SetResourceReference | unresolved | None |
| 208 | _tip.SetResourceReference | unresolved | None |
| 209 | _tip.SetResourceReference | unresolved | None |
| 210 | ToolTipService.SetInitialShowDelay | unresolved | None |
| 211 | ToolTipService.SetShowDuration | unresolved | None |
| 212 | AutomationProperties.SetName | unresolved | None |
| 213 | AutomationProperties.SetHelpText | unresolved | None |
| 214 | InvalidateVisual | unresolved | None |
| 215 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1165 |
| 216 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1165 |
| 216 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1206 |
| 219 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |
| 220 | _measurementBlinkTimer.Stop | unresolved | None |
| 221 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1206 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 193 | assignment | 값을 대상에 대입합니다: _measurementBlinkTimer = new DispatcherTimer(DispatcherPriority.Render, Dispatcher) { Interval = TimeSpan.FromMilliseconds(500) } |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer(DispatcherPriority.Render, Dispatcher) { Interval = TimeSpan.FromMilliseconds(500) } |
| 194 | assignment | 값을 대상에 대입합니다: Interval = TimeSpan.FromMilliseconds(500) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(500) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AdvanceMeasurementBlink() |
| 195 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _measurementBlinkTimer.Tick += (_, _) => AdvanceMeasurementBlink() |
| 196 | assignment | 값을 대상에 대입합니다: _locationBlinkTimer=new DispatcherTimer(DispatcherPriority.Render,Dispatcher) { Interval=TimeSpan.FromMilliseconds(500) } |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer(DispatcherPriority.Render,Dispatcher) { Interval=TimeSpan.FromMilliseconds(500) } |
| 197 | assignment | 값을 대상에 대입합니다: Interval=TimeSpan.FromMilliseconds(500) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(500) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AdvanceLocationBlink() |
| 198 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _locationBlinkTimer.Tick+=(_,_)=>AdvanceLocationBlink() |
| 199 | assignment | 값을 대상에 대입합니다: Focusable = true |
| 200 | assignment | 값을 대상에 대입합니다: ClipToBounds = true |
| 201 | assignment | 값을 대상에 대입합니다: SnapsToDevicePixels = true |
| 202 | assignment | 값을 대상에 대입합니다: MinHeight = 100 |
| 203 | assignment | 값을 대상에 대입합니다: Cursor = Cursors.Cross |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(BackgroundProperty, "GridBackgroundBrush") |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(BorderBrushProperty, "GridLineBrush") |
| 207 | assignment | 값을 대상에 대입합니다: ToolTip = _tip |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(Control.BackgroundProperty, "PreviewHoverTipBackgroundBrush") |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(Control.ForegroundProperty, "PreviewHoverTipTextBrush") |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetInitialShowDelay(this, 180) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowDuration(this, 15000) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.SetName(this, "리뷰 측정 위치 논리 행렬") |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.SetHelpText(this, "전체 Cell 보기에서는 셀 내부를 클릭하면 해당 Cell을 엽니다. 드래그로 측정점을 선택하고 Ctrl 드래그로 추가합니다. 단일 Cell에서는 Ctrl 클릭으로 복수 선택합니다. 방향키는 한 점, Ctrl 방향키는 행·열 끝, Shift 방향키는 사각 범위, Ctrl Shift 방향키는 끝까지 범위를 선택합니다. Sp… |
| 214 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 214 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: SizeChanged += (_, _) => { _layoutDirty = true; InvalidateVisual(); } |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 215 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Loaded += (_, _) => UpdateMeasurementBlink() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 216 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: IsVisibleChanged += (_, _) => { UpdateMeasurementBlink(); if (!IsVisible) ClearLocationBlink(); } |
| 216 | if | 조건에 따라 분기합니다: if (!IsVisible) |
| 217 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Unloaded += (_, _) => { CancelGesture(true); _tip.IsOpen = false; if (ContextMenu is not null) ContextMenu.IsOpen = false; _measurementBlinkTimer.Stop(); _measurementBlinkVisible = false; ClearLocationBlink(); } |
| 219 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 219 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 219 | if | 조건에 따라 분기합니다: if (ContextMenu is not null) |
| 220 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = false |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L216 if"]
 M -->|포함| N0
 N1["L219 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnCreateAutomationPeer` · L226–226

[Drilling.UI/Views/CManualInspectionMapControl.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L226-L226)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | AutomationPeer Drilling.UI.Views.CManualInspectionMapControl.OnCreateAutomationPeer() |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | AutomationPeer |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 226 | new CManualInspectionSurfacePeer | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSurfacePeer(this) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Configure` · L228–333

[Drilling.UI/Views/CManualInspectionMapControl.cs:228–333](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L228-L333)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| allScopedPoints | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |
| visiblePoints | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |
| selectedKeys | System.Collections.Generic.IEnumerable<string> | None | False /  |
| focusKey | string? | None | False /  |
| representativeKey | string? | None | False /  |
| colorMode | string | None | False /  |
| scopeSignature | string | None | False /  |
| showCellOverview | bool | None | True / false |
| preserveCellPlacement | bool | None | True / false |
| arrangeHeadGroupsHorizontally | bool | None | True / false |
| arrangeCellGroupsByRecipeLayout | bool | None | True / false |
| fitCellGroupsToViewport | bool | None | True / false |
| inspectionTargetKeys | System.Collections.Generic.IEnumerable<string>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L248-L248) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L255-L255) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L279-L279) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L328-L328) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L345-L345) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L373-L373) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L380-L380) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L409-L409) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:576–576](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L576-L576) | map.Configure | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MapFirstCases.cs#L139-L139) | tileMap.Configure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 238 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1206 |
| 241 | _snapshot.LevelBoundsUm.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<double>.SequenceEqual<double>(System.Collections.Generic.IEnumerable<double>) |
| 242 | _snapshot.LevelColors.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 245 | _measurementBlinkTimer.Stop | unresolved | None |
| 245 | _measurementBlinkKeys.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 246 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 247 | _all.Zip(allScopedPoints).All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>.All<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>(System.Func<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second), bool>) |
| 247 | _all.Zip | resolved | System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Zip<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 247 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 248 | _all.Zip(allScopedPoints).All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>.All<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>(System.Func<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second), bool>) |
| 248 | _all.Zip | resolved | System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Zip<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 251 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 252 | visiblePoints.Select(p => p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 252 | visiblePoints.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 253 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 255 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 256 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 257 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 257 | _visibleKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 258 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 259 | _inspectionTargets.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 263 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 276 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 276 | snapshot.CellLayouts.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, string>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, string>) |
| 277 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 277 | cell.BoundaryMm.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Select<Drilling.UI.Views.CManualInspectionUiLayoutVertex, string>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, string>) |
| 277 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 278 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 286 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1446 |
| 289 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1446 |
| 292 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |
| 302 | allScopedPoints.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 304 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 305 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1206 |
| 311 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1165 |
| 312 | oldBlinkKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 320 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 324 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 326 | InvalidateVisual | unresolved | None |
| 327 | InvalidateVisual | unresolved | None |
| 330 | RedrawSelectionOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:983 |
| 331 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:972 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 236 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 236 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen == true) |
| 237 | if | 조건에 따라 분기합니다: if (_locatedPointKey is not null && (_snapshot.RecipeId!=snapshot.RecipeId &#124;&#124; _snapshot.RunId!=snapshot.RunId &#124;&#124; _snapshot.CoordinateSignature!=snapshot.CoordinateSignature)) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 239 | local-declaration | 지역 변수를 선언합니다: var hadHover = _hoverKey is not null; |
| 239 | variable-initializer | 변수의 초기값을 지정합니다: hadHover = _hoverKey is not null |
| 240 | local-declaration | 지역 변수를 선언합니다: var colorChanged = _colorMode != colorMode &#124;&#124; _snapshot.LevelMetric != snapshot.LevelMetric &#124;&#124; !_snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) &#124;&#124; !_snapshot.LevelColors.SequenceEqual(snapshot.LevelColors); |
| 240 | variable-initializer | 변수의 초기값을 지정합니다: colorChanged = _colorMode != colorMode &#124;&#124; _snapshot.LevelMetric != snapshot.LevelMetric &#124;&#124; !_snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) &#124;&#124; !_snapshot.LevelColors.SequenceEqual(snapshot.LevelColors) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelColors.SequenceEqual(snapshot.LevelColors) |
| 243 | if | 조건에 따라 분기합니다: if (_snapshot.RecipeId != snapshot.RecipeId &#124;&#124; _snapshot.RunId != snapshot.RunId &#124;&#124; _snapshot.CoordinateSignature != snapshot.CoordinateSignature) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.Clear() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_all, allScopedPoints) |
| 246 | local-declaration | 지역 변수를 선언합니다: var samePoints = ReferenceEquals(_all, allScopedPoints) &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)); |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: samePoints = ReferenceEquals(_all, allScopedPoints) &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(pair.First, pair.Second) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo == pair.Second.HeadNo && pair.First.Row == pair.Second.Row && pair.First.Column == p… |
| 248 | local-declaration | 지역 변수를 선언합니다: var sameGeometry = samePoints &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo == pair.Second.HeadNo  |
| 248 | variable-initializer | 변수의 초기값을 지정합니다: sameGeometry = samePoints &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo == pair.Second.HeadNo && p |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_visible, visiblePoints) |
| 251 | conditional-expression | 조건에 따라 결과식을 선택합니다: ReferenceEquals(_visible, visiblePoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 251 | local-declaration | 지역 변수를 선언합니다: var nextVisibleKeys = ReferenceEquals(_visible, visiblePoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal); |
| 251 | variable-initializer | 변수의 초기값을 지정합니다: nextVisibleKeys = ReferenceEquals(_visible, visiblePoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visiblePoints.Select(p => p.Key) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(selectedKeys, StringComparer.Ordinal) |
| 253 | local-declaration | 지역 변수를 선언합니다: var nextSelected = new HashSet<string>(selectedKeys, StringComparer.Ordinal); |
| 253 | variable-initializer | 변수의 초기값을 지정합니다: nextSelected = new HashSet<string>(selectedKeys, StringComparer.Ordinal) |
| 254 | conditional-expression | 조건에 따라 결과식을 선택합니다: inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 254 | local-declaration | 지역 변수를 선언합니다: var nextInspectionTargets = inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal); |
| 254 | variable-initializer | 변수의 초기값을 지정합니다: nextInspectionTargets = inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_visibleKeys, nextVisibleKeys) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.SetEquals(nextVisibleKeys) |
| 257 | local-declaration | 지역 변수를 선언합니다: var visibleChanged = !ReferenceEquals(_visibleKeys, nextVisibleKeys) && !_visibleKeys.SetEquals(nextVisibleKeys); |
| 257 | variable-initializer | 변수의 초기값을 지정합니다: visibleChanged = !ReferenceEquals(_visibleKeys, nextVisibleKeys) && !_visibleKeys.SetEquals(nextVisibleKeys) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(nextSelected) |
| 258 | local-declaration | 지역 변수를 선언합니다: var selectionChanged = !_selected.SetEquals(nextSelected); |
| 258 | variable-initializer | 변수의 초기값을 지정합니다: selectionChanged = !_selected.SetEquals(nextSelected) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionTargets.SetEquals(nextInspectionTargets) |
| 259 | local-declaration | 지역 변수를 선언합니다: var inspectionTargetsChanged = !_inspectionTargets.SetEquals(nextInspectionTargets); |
| 259 | variable-initializer | 변수의 초기값을 지정합니다: inspectionTargetsChanged = !_inspectionTargets.SetEquals(nextInspectionTargets) |
| 260 | local-declaration | 지역 변수를 선언합니다: var selectionPresentationChanged = selectionChanged &#124;&#124; _focusKey != focusKey; |
| 260 | variable-initializer | 변수의 초기값을 지정합니다: selectionPresentationChanged = selectionChanged &#124;&#124; _focusKey != focusKey |
| 261 | local-declaration | 지역 변수를 선언합니다: var presentationChanged = inspectionTargetsChanged &#124;&#124; _representative != representativeKey &#124;&#124; colorChanged; |
| 261 | variable-initializer | 변수의 초기값을 지정합니다: presentationChanged = inspectionTargetsChanged &#124;&#124; _representative != representativeKey &#124;&#124; colorChanged |
| 262 | local-declaration | 지역 변수를 선언합니다: var layoutFingerprint = _cellLayoutFingerprint; |
| 262 | variable-initializer | 변수의 초기값을 지정합니다: layoutFingerprint = _cellLayoutFingerprint |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_fingerprintedLayouts,snapshot.CellLayouts) |
| 263 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_fingerprintedLayouts,snapshot.CellLayouts) &#124;&#124; _fingerprintYDown!=snapshot.CellLayoutYDown &#124;&#124; _fingerprintGlassWidth!=snapshot.GlassWidthMm &#124;&#124; _fingerprintGlassHeight!=snapshot.GlassHeightMm &#124;&#124; _fingerpr…) |
| 270 | assignment | 값을 대상에 대입합니다: _fingerprintedLayouts=snapshot.CellLayouts |
| 270 | assignment | 값을 대상에 대입합니다: _fingerprintYDown=snapshot.CellLayoutYDown |
| 271 | assignment | 값을 대상에 대입합니다: _fingerprintGlassWidth=snapshot.GlassWidthMm |
| 271 | assignment | 값을 대상에 대입합니다: _fingerprintGlassHeight=snapshot.GlassHeightMm |
| 272 | assignment | 값을 대상에 대입합니다: _fingerprintOverview=showCellOverview |
| 272 | assignment | 값을 대상에 대입합니다: _fingerprintPlacement=preserveCellPlacement |
| 273 | assignment | 값을 대상에 대입합니다: _fingerprintHeadRow=arrangeHeadGroupsHorizontally |
| 274 | assignment | 값을 대상에 대입합니다: _fingerprintCellGroupLayout=arrangeCellGroupsByRecipeLayout |
| 275 | assignment | 값을 대상에 대입합니다: _fingerprintFitCellGroups=fitCellGroupsToViewport |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(";", snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}"))))) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")))) |
| 276 | assignment | 값을 대상에 대입합니다: layoutFingerprint = string.Join(";", snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")))))  |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}"))) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}") |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"&#124;{snapshot.CellLayoutYDown}&#124;{snapshot.GlassWidthMm:R}&#124;{snapshot.GlassHeightMm:R}&#124;{showCellOverview}&#124;{preserveCellPlacement}&#124;{arrangeHeadGroupsHorizontally}&#124;{arrangeCellGroupsByRecipeLayout}&#124;… |
| 280 | local-declaration | 지역 변수를 선언합니다: var scopeIdentity = snapshot.RunId + "&#124;" + scopeSignature + "&#124;" + allScopedPoints.Count + "&#124;" + layoutFingerprint; |
| 280 | variable-initializer | 변수의 초기값을 지정합니다: scopeIdentity = snapshot.RunId + "&#124;" + scopeSignature + "&#124;" + allScopedPoints.Count + "&#124;" + layoutFingerprint |
| 281 | local-declaration | 지역 변수를 선언합니다: var scopeChanged = _layoutSignature != scopeIdentity; |
| 281 | variable-initializer | 변수의 초기값을 지정합니다: scopeChanged = _layoutSignature != scopeIdentity |
| 282 | if | 조건에 따라 분기합니다: if (!sameGeometry &#124;&#124; visibleChanged &#124;&#124; _layoutSignature != scopeIdentity &#124;&#124; !_publishingKeyboardSelection && (selectionChanged &#124;&#124; _focusKey != focusKey)) |
| 284 | assignment | 값을 대상에 대입합니다: _keyboardAnchorKey = null |
| 285 | if | 조건에 따라 분기합니다: if (_cellLayoutFingerprint != layoutFingerprint) |
| 286 | assignment | 값을 대상에 대입합니다: _cellLayoutFingerprint = layoutFingerprint |
| 286 | assignment | 값을 대상에 대입합니다: sameGeometry = false |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 287 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; visibleChanged &#124;&#124; _snapshot.Version != snapshot.Version &#124;&#124; _layoutSignature != scopeIdentity) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 290 | if | 조건에 따라 분기합니다: if (_gesture && (!sameGeometry &#124;&#124; visibleChanged &#124;&#124; _snapshot.Version != snapshot.Version &#124;&#124; _layoutSignature != scopeIdentity)) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 293 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 293 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 293 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; _snapshot.Version != snapshot.Version) |
| 294 | assignment | 값을 대상에 대입합니다: _snapshot = snapshot |
| 295 | assignment | 값을 대상에 대입합니다: _showCellOverview = showCellOverview |
| 296 | assignment | 값을 대상에 대입합니다: _preserveCellPlacement = preserveCellPlacement |
| 297 | assignment | 값을 대상에 대입합니다: _arrangeHeadGroupsHorizontally = arrangeHeadGroupsHorizontally |
| 298 | assignment | 값을 대상에 대입합니다: _arrangeCellGroupsByRecipeLayout = arrangeCellGroupsByRecipeLayout |
| 299 | assignment | 값을 대상에 대입합니다: _fitCellGroupsToViewport = fitCellGroupsToViewport |
| 300 | assignment | 값을 대상에 대입합니다: _all = allScopedPoints |
| 301 | assignment | 값을 대상에 대입합니다: _visible = visiblePoints |
| 302 | assignment | 값을 대상에 대입합니다: _pointByKey = allScopedPoints.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: allScopedPoints.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 302 | if | 조건에 따라 분기합니다: if (!samePoints) |
| 303 | assignment | 값을 대상에 대입합니다: _visibleKeys = nextVisibleKeys |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(located) |
| 304 | if | 조건에 따라 분기합니다: if (_locatedPointKey is {} located && (snapshot.CurrentPositionPointKey!=located &#124;&#124; !_visibleKeys.Contains(located))) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 306 | assignment | 값을 대상에 대입합니다: _selected = nextSelected |
| 307 | assignment | 값을 대상에 대입합니다: _inspectionTargets = nextInspectionTargets |
| 308 | assignment | 값을 대상에 대입합니다: _focusKey = focusKey |
| 309 | local-declaration | 지역 변수를 선언합니다: var oldBlinkKeys = _measurementBlinkKeys; |
| 309 | variable-initializer | 변수의 초기값을 지정합니다: oldBlinkKeys = _measurementBlinkKeys |
| 310 | local-declaration | 지역 변수를 선언합니다: var oldBlinkVisible = _measurementBlinkVisible; |
| 310 | variable-initializer | 변수의 초기값을 지정합니다: oldBlinkVisible = _measurementBlinkVisible |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: oldBlinkKeys.SetEquals(_measurementBlinkKeys) |
| 312 | local-declaration | 지역 변수를 선언합니다: var blinkChanged = oldBlinkVisible != _measurementBlinkVisible &#124;&#124; !oldBlinkKeys.SetEquals(_measurementBlinkKeys); |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: blinkChanged = oldBlinkVisible != _measurementBlinkVisible &#124;&#124; !oldBlinkKeys.SetEquals(_measurementBlinkKeys) |
| 313 | assignment | 값을 대상에 대입합니다: _representative = representativeKey |
| 314 | assignment | 값을 대상에 대입합니다: _colorMode = colorMode |
| 315 | local-declaration | 지역 변수를 선언합니다: var nextSignature = scopeIdentity; |
| 315 | variable-initializer | 변수의 초기값을 지정합니다: nextSignature = scopeIdentity |
| 316 | if | 조건에 따라 분기합니다: if (_layoutSignature != nextSignature) |
| 318 | assignment | 값을 대상에 대입합니다: _layoutSignature = nextSignature |
| 319 | assignment | 값을 대상에 대입합니다: _zoom = 1 |
| 319 | assignment | 값을 대상에 대입합니다: _pan = default |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 323 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 323 | if | 조건에 따라 분기합니다: if (!sameGeometry) |
| 324 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 324 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(_hoverKey) |
| 324 | if | 조건에 따라 분기합니다: if (_hoverKey is not null && !_visibleKeys.Contains(_hoverKey)) |
| 325 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; !sameGeometry &#124;&#124; visibleChanged &#124;&#124; presentationChanged &#124;&#124; scopeChanged) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 327 | else | 앞 조건이 거짓인 경로입니다: else |
| 327 | if | 조건에 따라 분기합니다: if (blinkChanged) |
| 328 | else | 앞 조건이 거짓인 경로입니다: else |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawSelectionOverlay() |
| 330 | if | 조건에 따라 분기합니다: if (selectionPresentationChanged) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 331 | if | 조건에 따라 분기합니다: if (selectionPresentationChanged &#124;&#124; hadHover && _hoverKey is null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Configure"]
 N0["L236 if"]
 M -->|포함| N0
 N1["L237 if"]
 M -->|포함| N1
 N2["L243 if"]
 M -->|포함| N2
 N3["L263 if"]
 M -->|포함| N3
 N4["L282 if"]
 M -->|포함| N4
 N5["L285 if"]
 M -->|포함| N5
 N6["L287 if"]
 M -->|포함| N6
 N7["L290 if"]
 M -->|포함| N7
 N8["L293 if"]
 M -->|포함| N8
 N9["L302 if"]
 M -->|포함| N9
 N10["L304 if"]
 M -->|포함| N10
 N11["L316 if"]
 M -->|포함| N11
 N12["L323 if"]
 M -->|포함| N12
 N13["L324 if"]
 M -->|포함| N13
 N14["L325 if"]
 M -->|포함| N14
 N15["L327 else"]
 N14 -->|포함| N15
 N16["L327 if"]
 N14 -->|포함| N16
 N17["L328 else"]
 N15 -->|포함| N17
 N18["L330 if"]
 N17 -->|포함| N18
 N19["L331 if"]
 N17 -->|포함| N19
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetView` · L335–341

[Drilling.UI/Views/CManualInspectionMapControl.cs:335–341](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L335-L341)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1431–1431](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1431-L1431) | ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L141-L141) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L278-L278) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:417–417](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L417-L417) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:639–639](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L639-L639) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MapFirstCases.cs#L46-L46) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MapFirstCases.cs#L163-L163) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/Program.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L77-L77) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/Program.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L82-L82) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L113-L113) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L138-L138) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L144-L144) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L301-L301) | map.ResetView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 337 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |
| 339 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 340 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 337 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 337 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 338 | assignment | 값을 대상에 대입합니다: _zoom = 1 |
| 338 | assignment | 값을 대상에 대입합니다: _pan = default |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreView` · L343–350

[Drilling.UI/Views/CManualInspectionMapControl.cs:343–350](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L343-L350)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| zoom | double | None | False /  |
| pan | Vector | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L126-L126) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L132-L132) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L200-L200) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L211-L211) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L342-L342) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L345-L345) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:480–480](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L480-L480) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:541–541](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L541-L541) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:552–552](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L552-L552) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L212-L212) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L214-L214) | map.RestoreView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 345 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 345 | double.IsFinite | candidate | OverloadResolutionFailure |
| 345 | double.IsFinite | candidate | OverloadResolutionFailure |
| 346 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 346 | nameof | unresolved | None |
| 347 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |
| 348 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 349 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 349 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(zoom) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.X) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.Y) |
| 345 | if | 조건에 따라 분기합니다: if (!double.IsFinite(zoom) &#124;&#124; !double.IsFinite(pan.X) &#124;&#124; !double.IsFinite(pan.Y)) |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(zoom), "보기 배율과 이동값은 유한한 숫자여야 합니다.") |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(zoom) |
| 346 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(zoom), "보기 배율과 이동값은 유한한 숫자여야 합니다."); |
| 347 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 347 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 348 | assignment | 값을 대상에 대입합니다: _zoom = Math.Clamp(zoom, .4, 12) |
| 348 | assignment | 값을 대상에 대입합니다: _pan = pan |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(zoom, .4, 12) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreView"]
 N0["L345 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PanBy` · L352–357

[Drilling.UI/Views/CManualInspectionMapControl.cs:352–357](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L352-L357)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| delta | Vector | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1695–1695](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1695-L1695) | PanBy | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1782–1782](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1782-L1782) | PanBy | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MapFirstCases.cs#L91-L91) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MapFirstCases.cs#L101-L101) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/Program.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L80-L80) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L101-L101) | map.PanBy | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 354 | double.IsFinite | candidate | OverloadResolutionFailure |
| 354 | double.IsFinite | candidate | OverloadResolutionFailure |
| 355 | double.IsFinite | candidate | OverloadResolutionFailure |
| 355 | double.IsFinite | candidate | OverloadResolutionFailure |
| 356 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(delta.X) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(delta.Y) |
| 354 | if | 조건에 따라 분기합니다: if (!double.IsFinite(delta.X) &#124;&#124; !double.IsFinite(delta.Y)) |
| 354 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(next.X) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(next.Y) |
| 355 | if | 조건에 따라 분기합니다: if (!double.IsFinite(next.X) &#124;&#124; !double.IsFinite(next.Y)) |
| 355 | local-declaration | 지역 변수를 선언합니다: var next = _pan + delta; |
| 355 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 355 | variable-initializer | 변수의 초기값을 지정합니다: next = _pan + delta |
| 356 | assignment | 값을 대상에 대입합니다: _pan = next |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PanBy"]
 N0["L354 if"]
 M -->|포함| N0
 N1["L355 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryCancelGesture` · L358–363

[Drilling.UI/Views/CManualInspectionMapControl.cs:358–363](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L358-L363)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L332-L332) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:494–494](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L494-L494) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L122-L122) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L137-L137) | map.TryCancelGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 360 | TryCloseOperationMenu | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1706 |
| 362 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryCloseOperationMenu() |
| 360 | if | 조건에 따라 분기합니다: if (TryCloseOperationMenu()) |
| 360 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 361 | if | 조건에 따라 분기합니다: if (!_gesture) |
| 361 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 362 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryCancelGesture"]
 N0["L360 if"]
 M -->|포함| N0
 N1["L361 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ZoomAt` · L365–376

[Drilling.UI/Views/CManualInspectionMapControl.cs:365–376](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L365-L376)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| factor | double | None | False /  |
| origin | Point | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MapFirstCases.cs#L91-L91) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MapFirstCases.cs#L101-L101) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L89-L89) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L72-L72) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L74-L74) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L76-L76) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L101-L101) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L140-L140) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L142-L142) | map.ZoomAt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 367 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 367 | double.IsFinite | candidate | OverloadResolutionFailure |
| 367 | double.IsFinite | candidate | OverloadResolutionFailure |
| 369 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 370 | new Vector | unresolved | None |
| 372 | double.IsFinite | candidate | OverloadResolutionFailure |
| 372 | double.IsFinite | candidate | OverloadResolutionFailure |
| 374 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 375 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(factor) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(origin.X) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(origin.Y) |
| 367 | if | 조건에 따라 분기합니다: if (!double.IsFinite(factor) &#124;&#124; factor <= 0 &#124;&#124; !double.IsFinite(origin.X) &#124;&#124; !double.IsFinite(origin.Y)) |
| 367 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 368 | local-declaration | 지역 변수를 선언합니다: var old = _zoom; |
| 368 | variable-initializer | 변수의 초기값을 지정합니다: old = _zoom |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(old * factor, 0.4, 12) |
| 369 | local-declaration | 지역 변수를 선언합니다: var zoom = Math.Clamp(old * factor, 0.4, 12); |
| 369 | variable-initializer | 변수의 초기값을 지정합니다: zoom = Math.Clamp(old * factor, 0.4, 12) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old) |
| 370 | local-declaration | 지역 변수를 선언합니다: var pan = new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old); |
| 370 | variable-initializer | 변수의 초기값을 지정합니다: pan = new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.X) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.Y) |
| 372 | if | 조건에 따라 분기합니다: if (!double.IsFinite(pan.X) &#124;&#124; !double.IsFinite(pan.Y)) |
| 372 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 373 | assignment | 값을 대상에 대입합니다: _zoom = zoom |
| 373 | assignment | 값을 대상에 대입합니다: _pan = pan |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ZoomAt"]
 N0["L367 if"]
 M -->|포함| N0
 N1["L372 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildLayout` · L378–610

[Drilling.UI/Views/CManualInspectionMapControl.cs:378–610](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L378-L610)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:789–789](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L789-L789) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1346–1346](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1346-L1346) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1718–1718](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1718-L1718) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1772–1772](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1772-L1772) | BuildLayout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 382 | _slots.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Clear() |
| 382 | _frames.Clear | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Clear() |
| 382 | _cellHeaders.Clear | resolved | void System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.Clear() |
| 382 | _overviewPolygons.Clear | resolved | void System.Collections.Generic.Dictionary<string, Point[]>.Clear() |
| 382 | _overviewFrames.Clear | resolved | void System.Collections.Generic.List<Point[]>.Clear() |
| 383 | _cellLabels.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Clear() |
| 386 | Math.Max | candidate | OverloadResolutionFailure |
| 387 | Math.Max | candidate | OverloadResolutionFailure |
| 389 | new Rect | unresolved | None |
| 389 | Math.Max | candidate | OverloadResolutionFailure |
| 390 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy(g => g.Key.HeadNo is >= 1 and <= 8 ? g.Key.He… | resolved | System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ToArray<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>() |
| 390 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy(g => g.Key.HeadNo is >= 1 and <= 8 ? g.Key.He… | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 390 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 390 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.OrderBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 390 | _all.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 398 | BuildRecipeOverview | candidate | OverloadResolutionFailure |
| 403 | groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray | resolved | (int Columns, int Rows)[] System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.ToArray<(int Columns, int Rows)>() |
| 403 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int Columns, int Rows)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int Columns, int Rows)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int Columns, int Rows)>) |
| 403 | g.Select(p => p.Column).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 403 | g.Select(p => p.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 403 | g.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 403 | g.Select(p => p.Row).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 403 | g.Select(p => p.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 403 | g.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 404 | new Dictionary<int, (int Column, int Row)> | resolved | System.Collections.Generic.Dictionary<int, (int Column, int Row)>.Dictionary() |
| 407 | new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)> | resolved | System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>.Dictionary() |
| 411 | TryGetPhysicalCellGroupGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:647 |
| 411 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int CellNo, int HeadNo)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int CellNo, int HeadNo)>) |
| 414 | TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:612 |
| 414 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 416 | groups.Select(group => group.Key.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 416 | groups.Select(group => group.Key.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 416 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 423 | Math.Max | resolved | double System.Math.Max(double, double) |
| 423 | shapes.Min | resolved | double System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.Min<(int Columns, int Rows)>(System.Func<(int Columns, int Rows), double>) |
| 423 | Math.Max | resolved | int System.Math.Max(int, int) |
| 424 | Math.Min | candidate | OverloadResolutionFailure |
| 424 | Math.Max | candidate | OverloadResolutionFailure |
| 425 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 425 | Math.Sqrt | candidate | OverloadResolutionFailure |
| 428 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 429 | Math.Min | candidate | OverloadResolutionFailure |
| 429 | Math.Max | candidate | OverloadResolutionFailure |
| 430 | Math.Max | candidate | OverloadResolutionFailure |
| 431 | Math.Max | candidate | OverloadResolutionFailure |
| 432 | Math.Min | candidate | OverloadResolutionFailure |
| 433 | shapes.Min | resolved | ? System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.Min<(int Columns, int Rows), >(System.Func<(int Columns, int Rows), >) |
| 433 | Math.Min | candidate | OverloadResolutionFailure |
| 433 | Math.Max | resolved | int System.Math.Max(int, int) |
| 434 | Math.Max | resolved | int System.Math.Max(int, int) |
| 437 | Math.Max | resolved | int System.Math.Max(int, int) |
| 437 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 444 | Math.Min | candidate | OverloadResolutionFailure |
| 444 | Math.Max | candidate | OverloadResolutionFailure |
| 444 | Math.Max | resolved | int System.Math.Max(int, int) |
| 445 | groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToArray | resolved | (int, int)[] System.Collections.Generic.IEnumerable<(int, int)>.ToArray<(int, int)>() |
| 445 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int, int)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int, int)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int, (int, int)>) |
| 457 | placements.Select(placement => placement.Item2).Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 457 | placements.Select(placement => placement.Item2).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 457 | placements.Select(placement => placement.Item2).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 457 | placements.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<(int, int)>.Select<(int, int), int>(System.Func<(int, int), int>) |
| 458 | Math.Min | candidate | OverloadResolutionFailure |
| 458 | Math.Max | candidate | OverloadResolutionFailure |
| 459 | Math.Max | resolved | int System.Math.Max(int, int) |
| 459 | Math.Max | resolved | int System.Math.Max(int, int) |
| 460 | rowNumbers.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int[]> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, int[]>(System.Func<int, int>, System.Func<int, int[]>) |
| 461 | Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 461 | Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 461 | Enumerable.Range(0, groups.Length).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 461 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 471 | indexes.Max | resolved | double System.Collections.Generic.IEnumerable<int>.Max<int>(System.Func<int, double>) |
| 471 | Math.Max | resolved | double System.Math.Max(double, double) |
| 472 | Math.Max | resolved | int System.Math.Max(int, int) |
| 476 | Math.Max | resolved | double System.Math.Max(double, double) |
| 477 | Math.Max | resolved | int System.Math.Max(int, int) |
| 482 | Math.Min | resolved | double System.Math.Min(double, double) |
| 493 | Math.Max | candidate | OverloadResolutionFailure |
| 494 | Math.Max | resolved | int System.Math.Max(int, int) |
| 495 | Math.Max | resolved | int System.Math.Max(int, int) |
| 500 | Math.Max | candidate | OverloadResolutionFailure |
| 501 | Math.Max | resolved | int System.Math.Max(int, int) |
| 502 | Math.Max | resolved | int System.Math.Max(int, int) |
| 510 | Math.Min | candidate | OverloadResolutionFailure |
| 518 | rowIndexes.Values.Min | resolved | ? System.Collections.Generic.IEnumerable<int[]>.Min<int[], >(System.Func<int[], >) |
| 519 | Math.Max | candidate | OverloadResolutionFailure |
| 519 | Math.Max | resolved | int System.Math.Max(int, int) |
| 520 | Math.Max | resolved | int System.Math.Max(int, int) |
| 520 | indexes.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum<int>(System.Func<int, int>) |
| 520 | Math.Max | resolved | int System.Math.Max(int, int) |
| 521 | rowNumbers.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, int>(System.Func<int, int>, System.Func<int, int>) |
| 522 | rowIndexes[row].Max | resolved | int System.Collections.Generic.IEnumerable<int>.Max<int>(System.Func<int, int>) |
| 522 | Math.Max | resolved | int System.Math.Max(int, int) |
| 523 | Math.Max | resolved | int System.Math.Max(int, int) |
| 525 | Math.Min | candidate | OverloadResolutionFailure |
| 525 | Math.Max | candidate | OverloadResolutionFailure |
| 526 | Math.Max | resolved | int System.Math.Max(int, int) |
| 526 | maximumRows.Values.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum() |
| 531 | indexes.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum<int>(System.Func<int, int>) |
| 531 | Math.Max | resolved | int System.Math.Max(int, int) |
| 532 | Math.Max | resolved | int System.Math.Max(int, int) |
| 533 | Math.Max | candidate | OverloadResolutionFailure |
| 538 | Math.Max | candidate | OverloadResolutionFailure |
| 538 | Math.Max | resolved | int System.Math.Max(int, int) |
| 539 | Math.Max | candidate | OverloadResolutionFailure |
| 539 | Math.Max | resolved | int System.Math.Max(int, int) |
| 549 | Math.Max | candidate | OverloadResolutionFailure |
| 550 | Math.Max | candidate | OverloadResolutionFailure |
| 551 | Math.Min | candidate | OverloadResolutionFailure |
| 570 | Math.Max | resolved | double System.Math.Max(double, double) |
| 573 | group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 573 | group.Select(p => p.Column).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 573 | group.Select(p => p.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 573 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 574 | group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 574 | group.Select(p => p.Row).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 574 | group.Select(p => p.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 574 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 580 | Math.Min | resolved | double System.Math.Min(double, double) |
| 581 | Math.Min | resolved | double System.Math.Min(double, double) |
| 586 | _frames.Add | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Add((Rect Bounds, Rect Grid, string Title, string Extents)) |
| 586 | new Rect | unresolved | None |
| 586 | new Rect | unresolved | None |
| 591 | new Rect | unresolved | None |
| 591 | Math.Min | resolved | double System.Math.Min(double, double) |
| 592 | _cellHeaders.Add | resolved | void System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.Add((int CellNo, Rect Header, Rect AllCells)) |
| 592 | new Rect | unresolved | None |
| 592 | Math.Min | resolved | double System.Math.Min(double, double) |
| 594 | columnKeys.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 594 | columnKeys.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 595 | rowKeys.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 595 | rowKeys.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 596 | group.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int Row, int Column), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>) |
| 598 | bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 598 | bucket.OrderBy(p => p.BeamNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IComparer<string>?) |
| 598 | bucket.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 599 | Math.Max | resolved | int System.Math.Max(int, int) |
| 599 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 599 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 600 | Math.Max | resolved | int System.Math.Max(int, int) |
| 600 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 604 | _slots.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Add(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| 604 | new Slot | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot.Slot(Drilling.UI.Views.CManualInspectionUiPoint, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:41 |
| 604 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 380 | if | 조건에 따라 분기합니다: if (!_layoutDirty) |
| 380 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 381 | assignment | 값을 대상에 대입합니다: _layoutDirty = false |
| 382 | assignment | 값을 대상에 대입합니다: _glassBounds = Rect.Empty |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Clear() |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Clear() |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Clear() |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.Clear() |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames.Clear() |
| 383 | assignment | 값을 대상에 대입합니다: _cellLabelLayoutKey = "" |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Clear() |
| 384 | assignment | 값을 대상에 대입합니다: _hasRecipeLayout = false |
| 385 | assignment | 값을 대상에 대입합니다: _hasCompactCellLayout = false |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, ActualWidth) |
| 386 | local-declaration | 지역 변수를 선언합니다: var width = Math.Max(80, ActualWidth); |
| 386 | variable-initializer | 변수의 초기값을 지정합니다: width = Math.Max(80, ActualWidth) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, ActualHeight) |
| 387 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(80, ActualHeight); |
| 387 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(80, ActualHeight) |
| 388 | assignment | 값을 대상에 대입합니다: _allCellsButton = ShowAllCellsButton && !_showCellOverview && (_snapshot.Points.Count > 0 &#124;&#124; _snapshot.CellLayouts.Count > 0) ? new Rect(Math.Max(8, width - 93), 1, 82, 18) : Rect.Empty |
| 388 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowAllCellsButton && !_showCellOverview && (_snapshot.Points.Count > 0 &#124;&#124; _snapshot.CellLayouts.Count > 0) ? new Rect(Math.Max(8, width - 93), 1, 82, 18) : Rect.Empty |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(Math.Max(8, width - 93), 1, 82, 18) |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(8, width - 93) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 390 | local-declaration | 지역 변수를 선언합니다: var groups = _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigne |
| 390 | variable-initializer | 변수의 초기값을 지정합니다: groups = _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/in |
| 395 | conditional-expression | 조건에 따라 결과식을 선택합니다: g.Key.HeadNo is >= 1 and <= 8 ? g.Key.HeadNo : int.MaxValue |
| 398 | assignment | 값을 대상에 대입합니다: _hasRecipeLayout = true |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildRecipeOverview(width, height) |
| 398 | if | 조건에 따라 분기합니다: if (_showCellOverview && BuildRecipeOverview(width, height)) |
| 398 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 399 | if | 조건에 따라 분기합니다: if (groups.Length == 0) |
| 399 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column).Distinct().Count() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column).Distinct() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row).Distinct().Count() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row).Distinct() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row) |
| 403 | local-declaration | 지역 변수를 선언합니다: var shapes = groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray(); |
| 403 | variable-initializer | 변수의 초기값을 지정합니다: shapes = groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray() |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, (int Column, int Row)>() |
| 404 | local-declaration | 지역 변수를 선언합니다: var compactPlacement = new Dictionary<int, (int Column, int Row)>(); |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: compactPlacement = new Dictionary<int, (int Column, int Row)>() |
| 405 | local-declaration | 지역 변수를 선언합니다: var compactColumns = 0; |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: compactColumns = 0 |
| 406 | local-declaration | 지역 변수를 선언합니다: var compactRows = 0; |
| 406 | variable-initializer | 변수의 초기값을 지정합니다: compactRows = 0 |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>() |
| 407 | local-declaration | 지역 변수를 선언합니다: var groupPlacement = new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>(); |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: groupPlacement = new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>() |
| 408 | local-declaration | 지역 변수를 선언합니다: var groupColumns = 0; |
| 408 | variable-initializer | 변수의 초기값을 지정합니다: groupColumns = 0 |
| 409 | local-declaration | 지역 변수를 선언합니다: var groupRows = 0; |
| 409 | variable-initializer | 변수의 초기값을 지정합니다: groupRows = 0 |
| 410 | local-declaration | 지역 변수를 선언합니다: var hasRecipeGroupPlacement = _arrangeCellGroupsByRecipeLayout && TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows); |
| 410 | variable-initializer | 변수의 초기값을 지정합니다: hasRecipeGroupPlacement = _arrangeCellGroupsByRecipeLayout && TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows) |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key) |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows) |
| 413 | local-declaration | 지역 변수를 선언합니다: var hasCompactPlacement = !hasRecipeGroupPlacement && _preserveCellPlacement && TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows); |
| 413 | variable-initializer | 변수의 초기값을 지정합니다: hasCompactPlacement = !hasRecipeGroupPlacement && _preserveCellPlacement && TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo) |
| 415 | local-declaration | 지역 변수를 선언합니다: var horizontalHeadRow = _arrangeHeadGroupsHorizontally && groups.Select(group => group.Key.CellNo).Distinct().Count() == 1; |
| 415 | variable-initializer | 변수의 초기값을 지정합니다: horizontalHeadRow = _arrangeHeadGroupsHorizontally && groups.Select(group => group.Key.CellNo).Distinct().Count() == 1 |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo).Distinct().Count() |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo).Distinct() |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo) |
| 417 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 417 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 417 | conditional-expression | 조건에 따라 결과식을 선택합니다: horizontalHeadRow ? groups.Length : 1 |
| 417 | local-declaration | 지역 변수를 선언합니다: var columns = hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1; |
| 417 | variable-initializer | 변수의 초기값을 지정합니다: columns = hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 418 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1 |
| 418 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactRows : 1 |
| 418 | local-declaration | 지역 변수를 선언합니다: var rows = hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1; |
| 418 | variable-initializer | 변수의 초기값을 지정합니다: rows = hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1 |
| 419 | assignment | 값을 대상에 대입합니다: _hasCompactCellLayout = true |
| 419 | if | 조건에 따라 분기합니다: if (hasCompactPlacement &#124;&#124; hasRecipeGroupPlacement) |
| 420 | if | 조건에 따라 분기합니다: if (!hasRecipeGroupPlacement && !hasCompactPlacement && !horizontalHeadRow) |
| 422 | local-declaration | 지역 변수를 선언합니다: var bestPitch = 0d; |
| 422 | variable-initializer | 변수의 초기값을 지정합니다: bestPitch = 0d |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))) |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows)) |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Rows) |
| 423 | local-declaration | 지역 변수를 선언합니다: var narrowestAspect = Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))); |
| 423 | variable-initializer | 변수의 초기값을 지정합니다: narrowestAspect = Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8) |
| 424 | local-declaration | 지역 변수를 선언합니다: var maximumColumns = Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)); |
| 424 | variable-initializer | 변수의 초기값을 지정합니다: maximumColumns = Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(groups.Length * width / height / narrowestAspect) |
| 426 | variable-initializer | 변수의 초기값을 지정합니다: candidate = 1 |
| 426 | for | 초기화·조건·증감이 있는 반복입니다: for (var candidate = 1; candidate <= maximumColumns; candidate++) |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)groups.Length / candidate) |
| 428 | local-declaration | 지역 변수를 선언합니다: var lines = (int)Math.Ceiling((double)groups.Length / candidate); |
| 428 | variable-initializer | 변수의 초기값을 지정합니다: lines = (int)Math.Ceiling((double)groups.Length / candidate) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(17, Math.Max(.1, height / lines / 8)) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, height / lines / 8) |
| 429 | local-declaration | 지역 변수를 선언합니다: var candidateGap = Math.Min(17, Math.Max(.1, height / lines / 8)); |
| 429 | variable-initializer | 변수의 초기값을 지정합니다: candidateGap = Math.Min(17, Math.Max(.1, height / lines / 8)) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate) |
| 430 | local-declaration | 지역 변수를 선언합니다: var candidateWidth = Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate); |
| 430 | variable-initializer | 변수의 초기값을 지정합니다: candidateWidth = Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines) |
| 431 | local-declaration | 지역 변수를 선언합니다: var candidateHeight = Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines); |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: candidateHeight = Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, candidateHeight * .2) |
| 432 | local-declaration | 지역 변수를 선언합니다: var candidateTitle = Math.Min(22, candidateHeight * .2); |
| 432 | variable-initializer | 변수의 초기값을 지정합니다: candidateTitle = Math.Min(22, candidateHeight * .2) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Columns) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows)) |
| 433 | local-declaration | 지역 변수를 선언합니다: var pitch = shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))); |
| 433 | variable-initializer | 변수의 초기값을 지정합니다: pitch = shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Rows) |
| 435 | assignment | 값을 대상에 대입합니다: bestPitch = pitch |
| 435 | assignment | 값을 대상에 대입합니다: columns = candidate |
| 435 | if | 조건에 따라 분기합니다: if (pitch > bestPitch) |
| 437 | assignment | 값을 대상에 대입합니다: rows = Math.Max(1, (int)Math.Ceiling((double)groups.Length / columns)) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)groups.Length / columns)) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)groups.Length / columns) |
| 439 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d |
| 439 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowMapDescription ? 20d : 8d |
| 439 | local-declaration | 지역 변수를 선언합니다: var margin = hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d; |
| 439 | variable-initializer | 변수의 초기값을 지정합니다: margin = hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d |
| 442 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 442 | local-declaration | 지역 변수를 선언합니다: var gap = hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)); |
| 442 | variable-initializer | 변수의 초기값을 지정합니다: gap = hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0.1, height / Math.Max(1, rows) / 8) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rows) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToArra… |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)) |
| 445 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 445 | local-declaration | 지역 변수를 선언합니다: var placements = groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)) |
| 445 | variable-initializer | 변수의 초기값을 지정합니다: placements = groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToA |
| 447 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 448 | conditional-expression | 조건에 따라 결과식을 선택합니다: horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 449 | local-declaration | 지역 변수를 선언합니다: var frameX = new double[groups.Length]; |
| 449 | variable-initializer | 변수의 초기값을 지정합니다: frameX = new double[groups.Length] |
| 450 | local-declaration | 지역 변수를 선언합니다: var frameY = new double[groups.Length]; |
| 450 | variable-initializer | 변수의 초기값을 지정합니다: frameY = new double[groups.Length] |
| 451 | local-declaration | 지역 변수를 선언합니다: var frameWidth = new double[groups.Length]; |
| 451 | variable-initializer | 변수의 초기값을 지정합니다: frameWidth = new double[groups.Length] |
| 452 | local-declaration | 지역 변수를 선언합니다: var frameHeight = new double[groups.Length]; |
| 452 | variable-initializer | 변수의 초기값을 지정합니다: frameHeight = new double[groups.Length] |
| 453 | local-declaration | 지역 변수를 선언합니다: var frameTitle = new double[groups.Length]; |
| 453 | variable-initializer | 변수의 초기값을 지정합니다: frameTitle = new double[groups.Length] |
| 454 | local-declaration | 지역 변수를 선언합니다: var equalizeShotSize = hasRecipeGroupPlacement &#124;&#124; hasCompactPlacement &#124;&#124; horizontalHeadRow; |
| 454 | variable-initializer | 변수의 초기값을 지정합니다: equalizeShotSize = hasRecipeGroupPlacement &#124;&#124; hasCompactPlacement &#124;&#124; horizontalHeadRow |
| 455 | if | 조건에 따라 분기합니다: if (equalizeShotSize) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct().Order().ToArray() |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct().Order() |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct() |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2) |
| 457 | local-declaration | 지역 변수를 선언합니다: var rowNumbers = placements.Select(placement => placement.Item2).Distinct().Order().ToArray(); |
| 457 | variable-initializer | 변수의 초기값을 지정합니다: rowNumbers = placements.Select(placement => placement.Item2).Distinct().Order().ToArray() |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2) |
| 458 | local-declaration | 지역 변수를 선언합니다: var title = Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)); |
| 458 | variable-initializer | 변수의 초기값을 지정합니다: title = Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rowNumbers.Length) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()) |
| 460 | local-declaration | 지역 변수를 선언합니다: var rowIndexes = rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()); |
| 460 | variable-initializer | 변수의 초기값을 지정합니다: rowIndexes = rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray() |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1) |
| 463 | if | 조건에 따라 분기합니다: if (hasRecipeGroupPlacement && !_fitCellGroupsToViewport) |
| 467 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 467 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 468 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 470 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 470 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight) |
| 471 | local-declaration | 지역 변수를 선언합니다: var rowHeight = indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)); |
| 471 | variable-initializer | 변수의 초기값을 지정합니다: rowHeight = indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 473 | local-declaration | 지역 변수를 선언합니다: var x = margin; |
| 473 | variable-initializer | 변수의 초기값을 지정합니다: x = margin |
| 474 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth) |
| 476 | local-declaration | 지역 변수를 선언합니다: var cardWidth = Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth); |
| 476 | variable-initializer | 변수의 초기값을 지정합니다: cardWidth = Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 478 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 479 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 480 | assignment | 값을 대상에 대입합니다: frameWidth[index] = cardWidth |
| 481 | assignment | 값을 대상에 대입합니다: frameHeight[index] = rowHeight |
| 482 | assignment | 값을 대상에 대입합니다: frameTitle[index] = Math.Min(InspectionCardTitleHeight, rowHeight * .35) |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(InspectionCardTitleHeight, rowHeight * .35) |
| 483 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += cardWidth + gap |
| 485 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += rowHeight + gap |
| 488 | else | 앞 조건이 거짓인 경로입니다: else |
| 488 | if | 조건에 따라 분기합니다: if (hasRecipeGroupPlacement) |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)) |
| 493 | local-declaration | 지역 변수를 선언합니다: var rowHeight = Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)); |
| 493 | variable-initializer | 변수의 초기값을 지정합니다: rowHeight = Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rowNumbers.Length) |
| 496 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 496 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 497 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 499 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 499 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)) |
| 500 | local-declaration | 지역 변수를 선언합니다: var groupWidth = Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)); |
| 500 | variable-initializer | 변수의 초기값을 지정합니다: groupWidth = Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, indexes.Length) |
| 503 | local-declaration | 지역 변수를 선언합니다: var x = margin; |
| 503 | variable-initializer | 변수의 초기값을 지정합니다: x = margin |
| 504 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 506 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 507 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 508 | assignment | 값을 대상에 대입합니다: frameWidth[index] = groupWidth |
| 509 | assignment | 값을 대상에 대입합니다: frameHeight[index] = rowHeight |
| 510 | assignment | 값을 대상에 대입합니다: frameTitle[index] = Math.Min(title, rowHeight * .35) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(title, rowHeight * .35) |
| 511 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += groupWidth + gap |
| 513 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += rowHeight + gap |
| 516 | else | 앞 조건이 거짓인 경로입니다: else |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))) |
| 518 | local-declaration | 지역 변수를 선언합니다: var tileWidth = rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))); |
| 518 | variable-initializer | 변수의 초기값을 지정합니다: tileWidth = rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))) |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns)))) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Sum(index => Math.Max(1, shapes[index].Columns)) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))) |
| 521 | local-declaration | 지역 변수를 선언합니다: var maximumRows = rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))); |
| 521 | variable-initializer | 변수의 초기값을 지정합니다: maximumRows = rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows)) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 523 | local-declaration | 지역 변수를 선언합니다: var availableGridHeight = height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1) - title * rowNumbers.Length; |
| 523 | variable-initializer | 변수의 초기값을 지정합니다: availableGridHeight = height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1) - title * rowNumbers.Length |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))) |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum())) |
| 525 | local-declaration | 지역 변수를 선언합니다: var tileHeight = Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))); |
| 525 | variable-initializer | 변수의 초기값을 지정합니다: tileHeight = Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))) |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, maximumRows.Values.Sum()) |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maximumRows.Values.Sum() |
| 527 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 527 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 528 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 530 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 530 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 531 | local-declaration | 지역 변수를 선언합니다: var rowWidth = indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) + gap * Math.Max(0, indexes.Length - 1); |
| 531 | variable-initializer | 변수의 초기값을 지정합니다: rowWidth = indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) + gap * Math.Max(0, indexes.Length - 1) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, (width - margin * 2 - rowWidth) / 2) |
| 533 | local-declaration | 지역 변수를 선언합니다: var x = margin + Math.Max(0, (width - margin * 2 - rowWidth) / 2); |
| 533 | variable-initializer | 변수의 초기값을 지정합니다: x = margin + Math.Max(0, (width - margin * 2 - rowWidth) / 2) |
| 534 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 536 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 537 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 538 | assignment | 값을 대상에 대입합니다: frameWidth[index] = Math.Max(2, Math.Max(1, shapes[index].Columns) * tileWidth) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, Math.Max(1, shapes[index].Columns) * tileWidth) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 539 | assignment | 값을 대상에 대입합니다: frameHeight[index] = Math.Max(.1, title + Math.Max(1, shapes[index].Rows) * tileHeight) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, title + Math.Max(1, shapes[index].Rows) * tileHeight) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 540 | assignment | 값을 대상에 대입합니다: frameTitle[index] = title |
| 541 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += frameWidth[index] + gap |
| 543 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += title + maximumRows[row] * tileHeight + gap |
| 547 | else | 앞 조건이 거짓인 경로입니다: else |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns) |
| 549 | local-declaration | 지역 변수를 선언합니다: var groupWidth = Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns); |
| 549 | variable-initializer | 변수의 초기값을 지정합니다: groupWidth = Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns) |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows) |
| 550 | local-declaration | 지역 변수를 선언합니다: var groupHeight = Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows); |
| 550 | variable-initializer | 변수의 초기값을 지정합니다: groupHeight = Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, groupHeight * 0.2) |
| 551 | local-declaration | 지역 변수를 선언합니다: var title = Math.Min(22, groupHeight * 0.2); |
| 551 | variable-initializer | 변수의 초기값을 지정합니다: title = Math.Min(22, groupHeight * 0.2) |
| 552 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 552 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < groups.Length; index++) |
| 554 | assignment | 값을 대상에 대입합니다: frameX[index] = margin + placements[index].Item1 * (groupWidth + gap) |
| 555 | assignment | 값을 대상에 대입합니다: frameY[index] = margin + placements[index].Item2 * (groupHeight + gap) |
| 556 | assignment | 값을 대상에 대입합니다: frameWidth[index] = groupWidth |
| 557 | assignment | 값을 대상에 대입합니다: frameHeight[index] = groupHeight |
| 558 | assignment | 값을 대상에 대입합니다: frameTitle[index] = title |
| 561 | local-declaration | 지역 변수를 선언합니다: var allCellsPlaced = false; |
| 561 | variable-initializer | 변수의 초기값을 지정합니다: allCellsPlaced = false |
| 562 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 562 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < groups.Length; i++) |
| 564 | local-declaration | 지역 변수를 선언합니다: var group = groups[i]; |
| 564 | variable-initializer | 변수의 초기값을 지정합니다: group = groups[i] |
| 565 | local-declaration | 지역 변수를 선언합니다: var currentWidth = frameWidth[i]; |
| 565 | variable-initializer | 변수의 초기값을 지정합니다: currentWidth = frameWidth[i] |
| 566 | local-declaration | 지역 변수를 선언합니다: var currentHeight = frameHeight[i]; |
| 566 | variable-initializer | 변수의 초기값을 지정합니다: currentHeight = frameHeight[i] |
| 567 | local-declaration | 지역 변수를 선언합니다: var title = frameTitle[i]; |
| 567 | variable-initializer | 변수의 초기값을 지정합니다: title = frameTitle[i] |
| 568 | local-declaration | 지역 변수를 선언합니다: var gx = frameX[i]; |
| 568 | variable-initializer | 변수의 초기값을 지정합니다: gx = frameX[i] |
| 569 | local-declaration | 지역 변수를 선언합니다: var gy = frameY[i]; |
| 569 | variable-initializer | 변수의 초기값을 지정합니다: gy = frameY[i] |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, currentHeight - title) |
| 570 | local-declaration | 지역 변수를 선언합니다: var gridHeight = Math.Max(.01, currentHeight - title); |
| 570 | variable-initializer | 변수의 초기값을 지정합니다: gridHeight = Math.Max(.01, currentHeight - title) |
| 571 | local-declaration | 지역 변수를 선언합니다: var gridX = gx; |
| 571 | variable-initializer | 변수의 초기값을 지정합니다: gridX = gx |
| 572 | local-declaration | 지역 변수를 선언합니다: var gridY = gy + title; |
| 572 | variable-initializer | 변수의 초기값을 지정합니다: gridY = gy + title |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray() |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct().OrderBy(x => x) |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct() |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column) |
| 573 | local-declaration | 지역 변수를 선언합니다: var columnKeys = group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray(); |
| 573 | variable-initializer | 변수의 초기값을 지정합니다: columnKeys = group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray() |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray() |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct().OrderBy(x => x) |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct() |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row) |
| 574 | local-declaration | 지역 변수를 선언합니다: var rowKeys = group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray(); |
| 574 | variable-initializer | 변수의 초기값을 지정합니다: rowKeys = group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray() |
| 575 | local-declaration | 지역 변수를 선언합니다: var tileWidth = currentWidth / columnKeys.Length; |
| 575 | variable-initializer | 변수의 초기값을 지정합니다: tileWidth = currentWidth / columnKeys.Length |
| 576 | local-declaration | 지역 변수를 선언합니다: var tileHeight = gridHeight / rowKeys.Length; |
| 576 | variable-initializer | 변수의 초기값을 지정합니다: tileHeight = gridHeight / rowKeys.Length |
| 577 | if | 조건에 따라 분기합니다: if (_limitShotTileSize) |
| 580 | assignment | 값을 대상에 대입합니다: tileWidth = Math.Min(tileWidth, 104) |
| 580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(tileWidth, 104) |
| 581 | assignment | 값을 대상에 대입합니다: tileHeight = Math.Min(tileHeight, _maximumTileHeight) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(tileHeight, _maximumTileHeight) |
| 582 | assignment | 값을 대상에 대입합니다: currentWidth = columnKeys.Length * tileWidth |
| 583 | assignment | 값을 대상에 대입합니다: gridHeight = rowKeys.Length * tileHeight |
| 584 | assignment | 값을 대상에 대입합니다: currentHeight = title + gridHeight |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx, gy, currentWidth, currentHeight) |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gridX, gridY, currentWidth, gridHeight) |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Add((new Rect(gx, gy, currentWidth, currentHeight), new Rect(gridX, gridY, currentWidth, gridHeight), $"CELL {group.Key.CellNo} · " + (group.Key.HeadNo > 0 ? $"H{group.Key.HeadNo:00}" : "미배정"), $"{rowKeys.Length}… |
| 587 | conditional-expression | 조건에 따라 결과식을 선택합니다: group.Key.HeadNo > 0 ? $"H{group.Key.HeadNo:00}" : "미배정" |
| 590 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty |
| 590 | local-declaration | 지역 변수를 선언합니다: var allCells = ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty; |
| 590 | variable-initializer | 변수의 초기값을 지정합니다: allCells = ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(18, title - 2) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Add((group.Key.CellNo, new Rect(gx, gy, Math.Min(currentWidth, 160), title), allCells)) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx, gy, Math.Min(currentWidth, 160), title) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(currentWidth, 160) |
| 593 | assignment | 값을 대상에 대입합니다: allCellsPlaced = true |
| 593 | assignment | 값을 대상에 대입합니다: _allCellsButton = Rect.Empty |
| 593 | if | 조건에 따라 분기합니다: if (!allCells.IsEmpty) |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columnKeys.Select((key, index) => (key, index)) |
| 594 | local-declaration | 지역 변수를 선언합니다: var columnMap = columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index); |
| 594 | variable-initializer | 변수의 초기값을 지정합니다: columnMap = columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowKeys.Select((key, index) => (key, index)) |
| 595 | local-declaration | 지역 변수를 선언합니다: var rowMap = rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index); |
| 595 | variable-initializer | 변수의 초기값을 지정합니다: rowMap = rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.GroupBy(p => (p.Row, p.Column)) |
| 596 | foreach | 컬렉션 요소를 순회합니다: foreach (var bucket in group.GroupBy(p => (p.Row, p.Column))) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray() |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo) |
| 598 | local-declaration | 지역 변수를 선언합니다: var points = bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray(); |
| 598 | variable-initializer | 변수의 초기값을 지정합니다: points = bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray() |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(points.Length)) |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(points.Length) |
| 599 | local-declaration | 지역 변수를 선언합니다: var subColumns = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))); |
| 599 | variable-initializer | 변수의 초기값을 지정합니다: subColumns = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)points.Length / subColumns) |
| 600 | local-declaration | 지역 변수를 선언합니다: var subRows = Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)); |
| 600 | variable-initializer | 변수의 초기값을 지정합니다: subRows = Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)) |
| 601 | variable-initializer | 변수의 초기값을 지정합니다: j = 0 |
| 601 | for | 초기화·조건·증감이 있는 반복입니다: for (var j = 0; j < points.Length; j++) |
| 603 | local-declaration | 지역 변수를 선언합니다: var p = points[j]; |
| 603 | variable-initializer | 변수의 초기값을 지정합니다: p = points[j] |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Add(new Slot(p, new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileH… |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Slot(p, new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileHeight / sub… |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileHeight / subRows) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildLayout"]
 N0["L380 if"]
 M -->|포함| N0
 N1["L398 if"]
 M -->|포함| N1
 N2["L399 if"]
 M -->|포함| N2
 N3["L419 if"]
 M -->|포함| N3
 N4["L420 if"]
 M -->|포함| N4
 N5["L426 for"]
 N4 -->|포함| N5
 N6["L435 if"]
 N5 -->|포함| N6
 N7["L455 if"]
 M -->|포함| N7
 N8["L463 if"]
 N7 -->|포함| N8
 N9["L468 foreach"]
 N8 -->|포함| N9
 N10["L474 foreach"]
 N9 -->|포함| N10
 N11["L488 else"]
 N8 -->|포함| N11
 N12["L488 if"]
 N8 -->|포함| N12
 N13["L497 foreach"]
 N11 -->|포함| N13
 N14["L504 foreach"]
 N13 -->|포함| N14
 N15["L516 else"]
 N11 -->|포함| N15
 N16["L528 foreach"]
 N15 -->|포함| N16
 N17["L534 foreach"]
 N16 -->|포함| N17
 N18["L547 else"]
 N7 -->|포함| N18
 N19["L552 for"]
 N18 -->|포함| N19
 N20["L562 for"]
 M -->|포함| N20
 N21["L577 if"]
 N20 -->|포함| N21
 N22["L593 if"]
 N20 -->|포함| N22
 N23["L596 foreach"]
 N20 -->|포함| N23
 N24["L601 for"]
 N23 -->|포함| N24
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetCompactCellGrid` · L612–645

[Drilling.UI/Views/CManualInspectionMapControl.cs:612–645](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L612-L645)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| cellNumbers | System.Collections.Generic.IEnumerable<int> | None | False /  |
| placement | System.Collections.Generic.Dictionary<int, (int Column, int Row)> | Out | False /  |
| columns | int | Out | False /  |
| rows | int | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:414–414](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L414-L414) | TryGetCompactCellGrid | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:656–657](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L656-L657) | TryGetCompactCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1535–1535](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1535-L1535) | CManualInspectionMapControl.TryGetCompactCellGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 617 | cellNumbers.Where(cell => cell > 0).Distinct().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 617 | cellNumbers.Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 617 | cellNumbers.Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 619 | requested.ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 620 | snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 620 | snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 620 | requestedSet.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 621 | layouts.Select(layout => layout.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 621 | layouts.Select(layout => layout.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 621 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 622 | layouts.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Any<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 622 | ValidCompactLayout | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ValidCompactLayout(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:708 |
| 630 | Math.Max | resolved | double System.Math.Max(double, double) |
| 630 | layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average | resolved | double System.Collections.Generic.IEnumerable<double>.Average() |
| 630 | layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 630 | layouts.Select(SpanX).Where | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Where<double>(System.Func<double, bool>) |
| 630 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 631 | Math.Max | resolved | double System.Math.Max(double, double) |
| 631 | layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average | resolved | double System.Collections.Generic.IEnumerable<double>.Average() |
| 631 | layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 631 | layouts.Select(SpanY).Where | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Where<double>(System.Func<double, bool>) |
| 631 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 632 | AxisBands | resolved | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:680 |
| 632 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 633 | AxisBands | resolved | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:680 |
| 633 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 638 | ClosestBand | resolved | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:700 |
| 638 | CenterX | resolved | double CenterX(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:624 |
| 638 | ClosestBand | resolved | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:700 |
| 638 | CenterY | resolved | double CenterY(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:625 |
| 639 | placement.Values.Contains | resolved | bool System.Collections.Generic.IEnumerable<(int, int)>.Contains<(int, int)>((int, int)) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 615 | assignment | 값을 대상에 대입합니다: placement = [] |
| 616 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 616 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0).Distinct().ToArray() |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0).Distinct() |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0) |
| 617 | local-declaration | 지역 변수를 선언합니다: var requested = cellNumbers.Where(cell => cell > 0).Distinct().ToArray(); |
| 617 | variable-initializer | 변수의 초기값을 지정합니다: requested = cellNumbers.Where(cell => cell > 0).Distinct().ToArray() |
| 618 | if | 조건에 따라 분기합니다: if (requested.Length == 0 &#124;&#124; snapshot.CellLayouts.Count == 0) |
| 618 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.ToHashSet() |
| 619 | local-declaration | 지역 변수를 선언합니다: var requestedSet = requested.ToHashSet(); |
| 619 | variable-initializer | 변수의 초기값을 지정합니다: requestedSet = requested.ToHashSet() |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray() |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)) |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedSet.Contains(layout.CellNo) |
| 620 | local-declaration | 지역 변수를 선언합니다: var layouts = snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray(); |
| 620 | variable-initializer | 변수의 초기값을 지정합니다: layouts = snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray() |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo).Distinct().Count() |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo).Distinct() |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo) |
| 621 | if | 조건에 따라 분기합니다: if (layouts.Length != requested.Length &#124;&#124; layouts.Select(layout => layout.CellNo).Distinct().Count() != requested.Length &#124;&#124; layouts.Any(layout => !ValidCompactLayout(layout))) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Any(layout => !ValidCompactLayout(layout)) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidCompactLayout(layout) |
| 622 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX) |
| 630 | local-declaration | 지역 변수를 선언합니다: var xTolerance = Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2); |
| 630 | variable-initializer | 변수의 초기값을 지정합니다: xTolerance = Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY) |
| 631 | local-declaration | 지역 변수를 선언합니다: var yTolerance = Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2); |
| 631 | variable-initializer | 변수의 초기값을 지정합니다: yTolerance = Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisBands(layouts.Select(CenterX), xTolerance, ascending: true) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(CenterX) |
| 632 | local-declaration | 지역 변수를 선언합니다: var xBands = AxisBands(layouts.Select(CenterX), xTolerance, ascending: true); |
| 632 | variable-initializer | 변수의 초기값을 지정합니다: xBands = AxisBands(layouts.Select(CenterX), xTolerance, ascending: true) |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown) |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(CenterY) |
| 633 | local-declaration | 지역 변수를 선언합니다: var yBands = AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown); |
| 633 | variable-initializer | 변수의 초기값을 지정합니다: yBands = AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown) |
| 634 | if | 조건에 따라 분기합니다: if (xBands.Count == 0 &#124;&#124; yBands.Count == 0) |
| 634 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 636 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in layouts) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClosestBand(xBands, CenterX(layout)) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CenterX(layout) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClosestBand(yBands, CenterY(layout)) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CenterY(layout) |
| 638 | local-declaration | 지역 변수를 선언합니다: var slot = (ClosestBand(xBands, CenterX(layout)), ClosestBand(yBands, CenterY(layout))); |
| 638 | variable-initializer | 변수의 초기값을 지정합니다: slot = (ClosestBand(xBands, CenterX(layout)), ClosestBand(yBands, CenterY(layout))) |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placement.Values.Contains(slot) |
| 639 | if | 조건에 따라 분기합니다: if (placement.Values.Contains(slot)) |
| 639 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 640 | assignment | 값을 대상에 대입합니다: placement[layout.CellNo] = slot |
| 642 | assignment | 값을 대상에 대입합니다: columns = xBands.Count |
| 643 | assignment | 값을 대상에 대입합니다: rows = yBands.Count |
| 644 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetCompactCellGrid"]
 N0["L618 if"]
 M -->|포함| N0
 N1["L621 if"]
 M -->|포함| N1
 N2["L634 if"]
 M -->|포함| N2
 N3["L636 foreach"]
 M -->|포함| N3
 N4["L639 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CenterX` · L624–624

[Drilling.UI/Views/CManualInspectionMapControl.cs:624–624](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L624-L624)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double CenterX(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| layout | Drilling.UI.Views.CManualInspectionUiCellLayout | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L638-L638) | CenterX | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 624 | layout.BoundaryMm.Average | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Average<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Average(vertex => vertex.Xmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CenterY` · L625–625

[Drilling.UI/Views/CManualInspectionMapControl.cs:625–625](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L625-L625)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double CenterY(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| layout | Drilling.UI.Views.CManualInspectionUiCellLayout | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L638-L638) | CenterY | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 625 | layout.BoundaryMm.Average | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Average<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Average(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SpanX` · L626–627

[Drilling.UI/Views/CManualInspectionMapControl.cs:626–627](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L626-L627)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double SpanX(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| layout | Drilling.UI.Views.CManualInspectionUiCellLayout | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 627 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 627 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Xmm) |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Xmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SpanY` · L628–629

[Drilling.UI/Views/CManualInspectionMapControl.cs:628–629](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L628-L629)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double SpanY(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| layout | Drilling.UI.Views.CManualInspectionUiCellLayout | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 629 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 629 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Ymm) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetPhysicalCellGroupGrid` · L647–678

[Drilling.UI/Views/CManualInspectionMapControl.cs:647–678](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L647-L678)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| groupKeys | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> | None | False /  |
| placement | System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)> | Out | False /  |
| columns | int | Out | False /  |
| rows | int | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:411–412](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L411-L412) | TryGetPhysicalCellGroupGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1544–1544](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1544-L1544) | CManualInspectionMapControl.TryGetPhysicalCellGroupGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 655 | groupKeys.Distinct().ToArray | resolved | (int CellNo, int HeadNo)[] System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.ToArray<(int CellNo, int HeadNo)>() |
| 655 | groupKeys.Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Distinct<(int CellNo, int HeadNo)>() |
| 656 | TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:612 |
| 656 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Select<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 662 | groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>>.OrderBy<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>, int>(System.Func<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>, int>) |
| 662 | groups.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.GroupBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 664 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray | resolved | (int CellNo, int HeadNo)[] System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.ToArray<(int CellNo, int HeadNo)>() |
| 664 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 664 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 664 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 664 | row .OrderBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.OrderBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 674 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 653 | assignment | 값을 대상에 대입합니다: placement = [] |
| 654 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 654 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groupKeys.Distinct().ToArray() |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groupKeys.Distinct() |
| 655 | local-declaration | 지역 변수를 선언합니다: var groups = groupKeys.Distinct().ToArray(); |
| 655 | variable-initializer | 변수의 초기값을 지정합니다: groups = groupKeys.Distinct().ToArray() |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.CellNo) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetCompactCellGrid(snapshot, groups.Select(group => group.CellNo), out var cellPlacement, out _, out var cellRows) |
| 656 | if | 조건에 따라 분기합니다: if (groups.Length == 0 &#124;&#124; !TryGetCompactCellGrid(snapshot, groups.Select(group => group.CellNo), out var cellPlacement, out _, out var cellRows)) |
| 659 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy(group => group.Key) |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.GroupBy(group => cellPlacement[group.CellNo].Row) |
| 662 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy(group => group.Key)) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray() |
| 664 | local-declaration | 지역 변수를 선언합니다: var ordered = row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray(); |
| 664 | variable-initializer | 변수의 초기값을 지정합니다: ordered = row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray() |
| 667 | conditional-expression | 조건에 따라 결과식을 선택합니다: group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue |
| 670 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 670 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < ordered.Length; column++) |
| 672 | assignment | 값을 대상에 대입합니다: placement[ordered[column]] = (column, row.Key) |
| 674 | assignment | 값을 대상에 대입합니다: columns = Math.Max(columns, ordered.Length) |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(columns, ordered.Length) |
| 676 | assignment | 값을 대상에 대입합니다: rows = cellRows |
| 677 | return | 호출자에게 값 또는 제어를 반환합니다: return placement.Count == groups.Length && columns > 0 && rows > 0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetPhysicalCellGroupGrid"]
 N0["L656 if"]
 M -->|포함| N0
 N1["L662 foreach"]
 M -->|포함| N1
 N2["L670 for"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisBands` · L680–698

[Drilling.UI/Views/CManualInspectionMapControl.cs:680–698](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L680-L698)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<double> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IEnumerable<double> | None | False /  |
| tolerance | double | None | False /  |
| ascending | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:632–632](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L632-L632) | AxisBands | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:633–633](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L633-L633) | AxisBands | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 682 | values.Order().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 682 | values.Order | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.Order<double>() |
| 682 | values.OrderDescending().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 682 | values.OrderDescending | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.OrderDescending<double>() |
| 683 | new List<double> | resolved | System.Collections.Generic.List<double>.List() |
| 684 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 687 | Math.Abs | resolved | double System.Math.Abs(double) |
| 689 | bands.Add | resolved | void System.Collections.Generic.List<double>.Add(double) |
| 690 | counts.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Order().ToArray() |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Order() |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.OrderDescending().ToArray() |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.OrderDescending() |
| 682 | conditional-expression | 조건에 따라 결과식을 선택합니다: ascending ? values.Order().ToArray() : values.OrderDescending().ToArray() |
| 682 | local-declaration | 지역 변수를 선언합니다: var ordered = ascending ? values.Order().ToArray() : values.OrderDescending().ToArray(); |
| 682 | variable-initializer | 변수의 초기값을 지정합니다: ordered = ascending ? values.Order().ToArray() : values.OrderDescending().ToArray() |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<double>() |
| 683 | local-declaration | 지역 변수를 선언합니다: var bands = new List<double>(); |
| 683 | variable-initializer | 변수의 초기값을 지정합니다: bands = new List<double>() |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 684 | local-declaration | 지역 변수를 선언합니다: var counts = new List<int>(); |
| 684 | variable-initializer | 변수의 초기값을 지정합니다: counts = new List<int>() |
| 685 | foreach | 컬렉션 요소를 순회합니다: foreach (var value in ordered) |
| 687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value - bands[^1]) |
| 687 | if | 조건에 따라 분기합니다: if (bands.Count == 0 &#124;&#124; Math.Abs(value - bands[^1]) > tolerance) |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bands.Add(value) |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: counts.Add(1) |
| 691 | continue | 다음 반복으로 진행합니다: continue; |
| 693 | local-declaration | 지역 변수를 선언합니다: var count = counts[^1] + 1; |
| 693 | variable-initializer | 변수의 초기값을 지정합니다: count = counts[^1] + 1 |
| 694 | assignment | 값을 대상에 대입합니다: bands[^1] = (bands[^1] * counts[^1] + value) / count |
| 695 | assignment | 값을 대상에 대입합니다: counts[^1] = count |
| 697 | return | 호출자에게 값 또는 제어를 반환합니다: return bands; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AxisBands"]
 N0["L685 foreach"]
 M -->|포함| N0
 N1["L687 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClosestBand` · L700–706

[Drilling.UI/Views/CManualInspectionMapControl.cs:700–706](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L700-L706)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bands | System.Collections.Generic.IReadOnlyList<double> | None | False /  |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L638-L638) | ClosestBand | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L638-L638) | ClosestBand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 704 | Math.Abs | resolved | double System.Math.Abs(double) |
| 704 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 702 | local-declaration | 지역 변수를 선언합니다: var best = 0; |
| 702 | variable-initializer | 변수의 초기값을 지정합니다: best = 0 |
| 703 | variable-initializer | 변수의 초기값을 지정합니다: index = 1 |
| 703 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 1; index < bands.Count; index++) |
| 704 | assignment | 값을 대상에 대입합니다: best = index |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(bands[index] - value) |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(bands[best] - value) |
| 704 | if | 조건에 따라 분기합니다: if (Math.Abs(bands[index] - value) < Math.Abs(bands[best] - value)) |
| 705 | return | 호출자에게 값 또는 제어를 반환합니다: return best; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ClosestBand"]
 N0["L703 for"]
 M -->|포함| N0
 N1["L704 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidCompactLayout` · L708–712

[Drilling.UI/Views/CManualInspectionMapControl.cs:708–712](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L708-L712)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ValidCompactLayout(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| layout | Drilling.UI.Views.CManualInspectionUiCellLayout | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:622–622](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L622-L622) | ValidCompactLayout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 710 | layout.BoundaryMm.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.All<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, bool>) |
| 710 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 710 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 711 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 711 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 712 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 712 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.All(vertex => double.IsFinite(vertex.Xmm) && double.IsFinite(vertex.Ymm)) |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Xmm) |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Ymm) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Xmm) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Xmm) |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Ymm) |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildRecipeOverview` · L714–781

[Drilling.UI/Views/CManualInspectionMapControl.cs:714–781](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L714-L781)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.BuildRecipeOverview(double, double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| width | double | None | False /  |
| height | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 716 | _all.GroupBy(point => point.CellNo).ToArray | resolved | System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToArray<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>() |
| 716 | _all.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 717 | grouped.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>) |
| 717 | group.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 718 | _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiPoint[]> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int, Drilling.UI.Views.CManualInspectionUiPoint[]>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CManualInspectionUiPoint[]>) |
| 718 | _snapshot.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 718 | group.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 719 | new Dictionary<int, CManualInspectionUiCellLayout> | resolved | System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.Dictionary() |
| 723 | layout.BoundaryMm.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Any<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, bool>) |
| 723 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 723 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 724 | cells.TryAdd | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.TryAdd(int, Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 726 | Math.Abs | resolved | double System.Math.Abs(double) |
| 728 | Math.Abs | resolved | double System.Math.Abs(double) |
| 728 | Math.Abs | resolved | double System.Math.Abs(double) |
| 730 | grouped.Any | resolved | bool System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.Any<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, bool>) |
| 730 | cells.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.ContainsKey(int) |
| 731 | cells.Values.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 732 | layouts.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Min<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 732 | cell.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 733 | layouts.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Max<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 733 | cell.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 734 | layouts.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Min<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 734 | cell.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 735 | layouts.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Max<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 735 | cell.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 736 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 737 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 738 | Math.Min | resolved | double System.Math.Min(double, double) |
| 738 | Math.Min | resolved | double System.Math.Min(double, double) |
| 738 | Math.Max | resolved | double System.Math.Max(double, double) |
| 738 | Math.Max | resolved | double System.Math.Max(double, double) |
| 739 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 739 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 740 | Math.Min | resolved | double System.Math.Min(double, double) |
| 740 | Math.Max | resolved | double System.Math.Max(double, double) |
| 740 | Math.Max | resolved | double System.Math.Max(double, double) |
| 746 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:742 |
| 746 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:742 |
| 747 | new Rect | unresolved | None |
| 751 | layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 751 | layout.BoundaryMm.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Select<Drilling.UI.Views.CManualInspectionUiLayoutVertex, Point>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, Point>) |
| 751 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:742 |
| 752 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:783 |
| 753 | completeByCell.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint[]? System.Collections.Generic.IReadOnlyDictionary<int, Drilling.UI.Views.CManualInspectionUiPoint[]>.GetValueOrDefault<int, Drilling.UI.Views.CManualInspectionUiPoint[]>(int) |
| 754 | wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 754 | wholeCell.Select(point => point.Row).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 754 | wholeCell.Select(point => point.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 754 | wholeCell.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 755 | wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 755 | wholeCell.Select(point => point.Column).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 755 | wholeCell.Select(point => point.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 755 | wholeCell.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 756 | _frames.Add | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Add((Rect Bounds, Rect Grid, string Title, string Extents)) |
| 757 | _overviewFrames.Add | resolved | void System.Collections.Generic.List<Point[]>.Add(Point[]) |
| 758 | _cellHeaders.Add | candidate | OverloadResolutionFailure |
| 758 | new Rect | unresolved | None |
| 758 | Math.Min | candidate | OverloadResolutionFailure |
| 758 | Math.Min | candidate | OverloadResolutionFailure |
| 758 | Math.Max | candidate | OverloadResolutionFailure |
| 760 | rows.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 760 | rows.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 761 | columns.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 761 | columns.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 762 | scopedByCell.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>.TryGetValue(int, out System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 764 | wholeCell.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int Row, int Column), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>) |
| 766 | bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 766 | bucket.OrderBy(point => point.BeamNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IComparer<string>?) |
| 766 | bucket.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 767 | Math.Max | resolved | int System.Math.Max(int, int) |
| 767 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 767 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 767 | Math.Max | resolved | int System.Math.Max(int, int) |
| 767 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 770 | cellPoints.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 775 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:763 |
| 775 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:763 |
| 775 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:763 |
| 775 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:763 |
| 776 | _slots.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Add(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| 776 | new | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot.Slot(Drilling.UI.Views.CManualInspectionUiPoint, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:41 |
| 776 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:783 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(point => point.CellNo).ToArray() |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(point => point.CellNo) |
| 716 | local-declaration | 지역 변수를 선언합니다: var grouped = _all.GroupBy(point => point.CellNo).ToArray(); |
| 716 | variable-initializer | 변수의 초기값을 지정합니다: grouped = _all.GroupBy(point => point.CellNo).ToArray() |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)) |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToDictionary(point => point.Key, StringComparer.Ordinal) |
| 717 | local-declaration | 지역 변수를 선언합니다: var scopedByCell = grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)); |
| 717 | variable-initializer | 변수의 초기값을 지정합니다: scopedByCell = grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)) |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()) |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.GroupBy(point => point.CellNo) |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToArray() |
| 718 | local-declaration | 지역 변수를 선언합니다: var completeByCell = _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()); |
| 718 | variable-initializer | 변수의 초기값을 지정합니다: completeByCell = _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()) |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, CManualInspectionUiCellLayout>() |
| 719 | local-declaration | 지역 변수를 선언합니다: var cells = new Dictionary<int, CManualInspectionUiCellLayout>(); |
| 719 | variable-initializer | 변수의 초기값을 지정합니다: cells = new Dictionary<int, CManualInspectionUiCellLayout>() |
| 720 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in _snapshot.CellLayouts) |
| 722 | if | 조건에 따라 분기합니다: if (layout.CellNo <= 0 &#124;&#124; layout.BoundaryMm.Count != 4 &#124;&#124; layout.BoundaryMm.Any(vertex => !double.IsFinite(vertex.Xmm) &#124;&#124; !double.IsFinite(vertex.Ymm)) &#124;&#124; !cells.TryAdd(layout.CellNo, layout)) |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Any(vertex => !double.IsFinite(vertex.Xmm) &#124;&#124; !double.IsFinite(vertex.Ymm)) |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Xmm) |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Ymm) |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.TryAdd(layout.CellNo, layout) |
| 724 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 725 | local-declaration | 지역 변수를 선언합니다: var a = layout.BoundaryMm[0]; |
| 725 | local-declaration | 지역 변수를 선언합니다: var b = layout.BoundaryMm[1]; |
| 725 | local-declaration | 지역 변수를 선언합니다: var d = layout.BoundaryMm[3]; |
| 725 | variable-initializer | 변수의 초기값을 지정합니다: a = layout.BoundaryMm[0] |
| 725 | variable-initializer | 변수의 초기값을 지정합니다: b = layout.BoundaryMm[1] |
| 725 | variable-initializer | 변수의 초기값을 지정합니다: d = layout.BoundaryMm[3] |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs((b.Xmm - a.Xmm) * (d.Ymm - a.Ymm) - (b.Ymm - a.Ymm) * (d.Xmm - a.Xmm)) |
| 726 | if | 조건에 따라 분기합니다: if (Math.Abs((b.Xmm - a.Xmm) * (d.Ymm - a.Ymm) - (b.Ymm - a.Ymm) * (d.Xmm - a.Xmm)) < 1e-12) |
| 726 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 727 | local-declaration | 지역 변수를 선언합니다: var c = layout.BoundaryMm[2]; |
| 727 | variable-initializer | 변수의 초기값을 지정합니다: c = layout.BoundaryMm[2] |
| 728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(c.Xmm - (b.Xmm + d.Xmm - a.Xmm)) |
| 728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(c.Ymm - (b.Ymm + d.Ymm - a.Ymm)) |
| 728 | if | 조건에 따라 분기합니다: if (Math.Abs(c.Xmm - (b.Xmm + d.Xmm - a.Xmm)) > .000001 &#124;&#124; Math.Abs(c.Ymm - (b.Ymm + d.Ymm - a.Ymm)) > .000001) |
| 728 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grouped.Any(group => !cells.ContainsKey(group.Key)) |
| 730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.ContainsKey(group.Key) |
| 730 | if | 조건에 따라 분기합니다: if (grouped.Any(group => !cells.ContainsKey(group.Key))) |
| 730 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.ToArray() |
| 731 | if | 조건에 따라 분기합니다: if (layouts.Length == 0) |
| 731 | local-declaration | 지역 변수를 선언합니다: var layouts = cells.Values.ToArray(); |
| 731 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 731 | variable-initializer | 변수의 초기값을 지정합니다: layouts = cells.Values.ToArray() |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)) |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Min(vertex => vertex.Xmm) |
| 732 | local-declaration | 지역 변수를 선언합니다: var xmin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)); |
| 732 | variable-initializer | 변수의 초기값을 지정합니다: xmin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)) |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)) |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Max(vertex => vertex.Xmm) |
| 733 | local-declaration | 지역 변수를 선언합니다: var xmax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)); |
| 733 | variable-initializer | 변수의 초기값을 지정합니다: xmax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)) |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)) |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Min(vertex => vertex.Ymm) |
| 734 | local-declaration | 지역 변수를 선언합니다: var ymin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)); |
| 734 | variable-initializer | 변수의 초기값을 지정합니다: ymin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)) |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)) |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Max(vertex => vertex.Ymm) |
| 735 | local-declaration | 지역 변수를 선언합니다: var ymax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)); |
| 735 | variable-initializer | 변수의 초기값을 지정합니다: ymax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_snapshot.GlassWidthMm) |
| 736 | local-declaration | 지역 변수를 선언합니다: var hasGlass = double.IsFinite(_snapshot.GlassWidthMm) && _snapshot.GlassWidthMm > 0 && double.IsFinite(_snapshot.GlassHeightMm) && _snapshot.GlassHeightMm > 0; |
| 736 | variable-initializer | 변수의 초기값을 지정합니다: hasGlass = double.IsFinite(_snapshot.GlassWidthMm) && _snapshot.GlassWidthMm > 0 && double.IsFinite(_snapshot.GlassHeightMm) && _snapshot.GlassHeightMm > 0 |
| 737 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_snapshot.GlassHeightMm) |
| 738 | assignment | 값을 대상에 대입합니다: xmin = Math.Min(xmin, 0) |
| 738 | assignment | 값을 대상에 대입합니다: ymin = Math.Min(ymin, 0) |
| 738 | assignment | 값을 대상에 대입합니다: xmax = Math.Max(xmax, _snapshot.GlassWidthMm) |
| 738 | assignment | 값을 대상에 대입합니다: ymax = Math.Max(ymax, _snapshot.GlassHeightMm) |
| 738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(xmin, 0) |
| 738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(ymin, 0) |
| 738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(xmax, _snapshot.GlassWidthMm) |
| 738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(ymax, _snapshot.GlassHeightMm) |
| 738 | if | 조건에 따라 분기합니다: if (hasGlass) |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(xmax - xmin) |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(ymax - ymin) |
| 739 | if | 조건에 따라 분기합니다: if (!double.IsFinite(xmax - xmin) &#124;&#124; !double.IsFinite(ymax - ymin) &#124;&#124; xmax <= xmin &#124;&#124; ymax <= ymin) |
| 739 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, width - 48) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, height - 56) |
| 740 | local-declaration | 지역 변수를 선언합니다: var scale = Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)); |
| 740 | variable-initializer | 변수의 초기값을 지정합니다: scale = Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)) |
| 741 | local-declaration | 지역 변수를 선언합니다: var ox = (width - (xmax - xmin) * scale) / 2; |
| 741 | local-declaration | 지역 변수를 선언합니다: var oy = 32 + (height - 48 - (ymax - ymin) * scale) / 2; |
| 741 | variable-initializer | 변수의 초기값을 지정합니다: ox = (width - (xmax - xmin) * scale) / 2 |
| 741 | variable-initializer | 변수의 초기값을 지정합니다: oy = 32 + (height - 48 - (ymax - ymin) * scale) / 2 |
| 744 | if | 조건에 따라 분기합니다: if (hasGlass) |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(0, 0) |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm) |
| 746 | local-declaration | 지역 변수를 선언합니다: var a = Display(0, 0); |
| 746 | local-declaration | 지역 변수를 선언합니다: var b = Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm); |
| 746 | variable-initializer | 변수의 초기값을 지정합니다: a = Display(0, 0) |
| 746 | variable-initializer | 변수의 초기값을 지정합니다: b = Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm) |
| 747 | assignment | 값을 대상에 대입합니다: _glassBounds = new Rect(a, b) |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(a, b) |
| 749 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in layouts) |
| 751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray() |
| 751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)) |
| 751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(vertex.Xmm, vertex.Ymm) |
| 751 | local-declaration | 지역 변수를 선언합니다: var corners = layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray(); |
| 751 | variable-initializer | 변수의 초기값을 지정합니다: corners = layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray() |
| 752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(corners) |
| 752 | local-declaration | 지역 변수를 선언합니다: var bounds = Bounds(corners); |
| 752 | variable-initializer | 변수의 초기값을 지정합니다: bounds = Bounds(corners) |
| 753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: completeByCell.GetValueOrDefault(layout.CellNo) |
| 753 | local-declaration | 지역 변수를 선언합니다: var wholeCell = completeByCell.GetValueOrDefault(layout.CellNo) ?? []; |
| 753 | variable-initializer | 변수의 초기값을 지정합니다: wholeCell = completeByCell.GetValueOrDefault(layout.CellNo) ?? [] |
| 754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray() |
| 754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row) |
| 754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct() |
| 754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row) |
| 754 | local-declaration | 지역 변수를 선언합니다: var rows = wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray(); |
| 754 | variable-initializer | 변수의 초기값을 지정합니다: rows = wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray() |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray() |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct() |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column) |
| 755 | local-declaration | 지역 변수를 선언합니다: var columns = wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray(); |
| 755 | variable-initializer | 변수의 초기값을 지정합니다: columns = wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray() |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Add((bounds, bounds, $"CELL {layout.CellNo}" + (layout.Enabled ? "" : " · 미사용"), $"{rows.Length}행 × {columns.Length}열")) |
| 756 | conditional-expression | 조건에 따라 결과식을 선택합니다: layout.Enabled ? "" : " · 미사용" |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames.Add(corners) |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Add((layout.CellNo, new Rect(bounds.Left, bounds.Top, Math.Min(bounds.Width, 170), Math.Min(19, Math.Max(4, bounds.Height * .2))), Rect.Empty)) |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(bounds.Left, bounds.Top, Math.Min(bounds.Width, 170), Math.Min(19, Math.Max(4, bounds.Height * .2))) |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(bounds.Width, 170) |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(19, Math.Max(4, bounds.Height * .2)) |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(4, bounds.Height * .2) |
| 759 | continue | 다음 반복으로 진행합니다: continue; |
| 759 | if | 조건에 따라 분기합니다: if (rows.Length == 0 &#124;&#124; columns.Length == 0) |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select((key, index) => (key, index)) |
| 760 | local-declaration | 지역 변수를 선언합니다: var rowIndices = rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index); |
| 760 | variable-initializer | 변수의 초기값을 지정합니다: rowIndices = rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columns.Select((key, index) => (key, index)) |
| 761 | local-declaration | 지역 변수를 선언합니다: var columnIndices = columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index); |
| 761 | variable-initializer | 변수의 초기값을 지정합니다: columnIndices = columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scopedByCell.TryGetValue(layout.CellNo, out var cellPoints) |
| 762 | continue | 다음 반복으로 진행합니다: continue; |
| 762 | if | 조건에 따라 분기합니다: if (!scopedByCell.TryGetValue(layout.CellNo, out var cellPoints)) |
| 764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.GroupBy(point => (point.Row, point.Column)) |
| 764 | foreach | 컬렉션 요소를 순회합니다: foreach (var bucket in wholeCell.GroupBy(point => (point.Row, point.Column))) |
| 766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray() |
| 766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal) |
| 766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo) |
| 766 | local-declaration | 지역 변수를 선언합니다: var points = bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray(); |
| 766 | variable-initializer | 변수의 초기값을 지정합니다: points = bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray() |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(points.Length)) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(points.Length) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)points.Length / nc) |
| 767 | local-declaration | 지역 변수를 선언합니다: var nc = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))); |
| 767 | local-declaration | 지역 변수를 선언합니다: var nr = Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)); |
| 767 | variable-initializer | 변수의 초기값을 지정합니다: nc = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 767 | variable-initializer | 변수의 초기값을 지정합니다: nr = Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)) |
| 768 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 768 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < points.Length; index++) |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellPoints.TryGetValue(points[index].Key, out var point) |
| 770 | continue | 다음 반복으로 진행합니다: continue; |
| 770 | if | 조건에 따라 분기합니다: if (!cellPoints.TryGetValue(points[index].Key, out var point)) |
| 771 | local-declaration | 지역 변수를 선언합니다: var u0 = (columnIndices[point.Column] + (double)(index % nc) / nc) / columns.Length; |
| 771 | variable-initializer | 변수의 초기값을 지정합니다: u0 = (columnIndices[point.Column] + (double)(index % nc) / nc) / columns.Length |
| 772 | local-declaration | 지역 변수를 선언합니다: var u1 = (columnIndices[point.Column] + (double)(index % nc + 1) / nc) / columns.Length; |
| 772 | variable-initializer | 변수의 초기값을 지정합니다: u1 = (columnIndices[point.Column] + (double)(index % nc + 1) / nc) / columns.Length |
| 773 | local-declaration | 지역 변수를 선언합니다: var v0 = (rowIndices[point.Row] + (double)(index / nc) / nr) / rows.Length; |
| 773 | variable-initializer | 변수의 초기값을 지정합니다: v0 = (rowIndices[point.Row] + (double)(index / nc) / nr) / rows.Length |
| 774 | local-declaration | 지역 변수를 선언합니다: var v1 = (rowIndices[point.Row] + (double)(index / nc + 1) / nr) / rows.Length; |
| 774 | variable-initializer | 변수의 초기값을 지정합니다: v1 = (rowIndices[point.Row] + (double)(index / nc + 1) / nr) / rows.Length |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u0, v0) |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u1, v0) |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u1, v1) |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u0, v1) |
| 775 | local-declaration | 지역 변수를 선언합니다: var polygon = new[] { Affine(u0, v0), Affine(u1, v0), Affine(u1, v1), Affine(u0, v1) }; |
| 775 | variable-initializer | 변수의 초기값을 지정합니다: polygon = new[] { Affine(u0, v0), Affine(u1, v0), Affine(u1, v1), Affine(u0, v1) } |
| 776 | assignment | 값을 대상에 대입합니다: _overviewPolygons[point.Key] = polygon |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Add(new(point, Bounds(polygon))) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point, Bounds(polygon)) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(polygon) |
| 780 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildRecipeOverview"]
 N0["L720 foreach"]
 M -->|포함| N0
 N1["L722 if"]
 N0 -->|포함| N1
 N2["L726 if"]
 N0 -->|포함| N2
 N3["L728 if"]
 N0 -->|포함| N3
 N4["L730 if"]
 M -->|포함| N4
 N5["L731 if"]
 M -->|포함| N5
 N6["L738 if"]
 M -->|포함| N6
 N7["L739 if"]
 M -->|포함| N7
 N8["L744 if"]
 M -->|포함| N8
 N9["L749 foreach"]
 M -->|포함| N9
 N10["L759 if"]
 N9 -->|포함| N10
 N11["L762 if"]
 N9 -->|포함| N11
 N12["L764 foreach"]
 N9 -->|포함| N12
 N13["L768 for"]
 N12 -->|포함| N13
 N14["L770 if"]
 N13 -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Display` · L742–743

[Drilling.UI/Views/CManualInspectionMapControl.cs:742–743](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L742-L743)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Display(double, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:746–746](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L746-L746) | Display | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:746–746](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L746-L746) | Display | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:751–751](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L751-L751) | Display | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 742 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ox + (x - xmin) * scale, oy + (_snapshot.CellLayoutYDown ? y - ymin : ymax - y) * scale) |
| 743 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.CellLayoutYDown ? y - ymin : ymax - y |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Affine` · L763–763

[Drilling.UI/Views/CManualInspectionMapControl.cs:763–763](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L763-L763)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Affine(double, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| u | double | None | False /  |
| v | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:775–775](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L775-L775) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:775–775](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L775-L775) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:775–775](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L775-L775) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:775–775](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L775-L775) | Affine | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Bounds` · L783–784

[Drilling.UI/Views/CManualInspectionMapControl.cs:783–784](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L783-L784)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IEnumerable<Point> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:752–752](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L752-L752) | Bounds | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:776–776](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L776-L776) | Bounds | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1283–1283](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1283-L1283) | Bounds | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 784 | points.ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 784 | new Rect | unresolved | None |
| 784 | new Point | unresolved | None |
| 784 | values.Min | resolved | ? System.Collections.Generic.IEnumerable<Point>.Min<Point, >(System.Func<Point, >) |
| 784 | values.Min | resolved | ? System.Collections.Generic.IEnumerable<Point>.Min<Point, >(System.Func<Point, >) |
| 784 | new Point | unresolved | None |
| 784 | values.Max | resolved | ? System.Collections.Generic.IEnumerable<Point>.Max<Point, >(System.Func<Point, >) |
| 784 | values.Max | resolved | ? System.Collections.Generic.IEnumerable<Point>.Max<Point, >(System.Func<Point, >) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToArray() |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(new Point(values.Min(point => point.X), values.Min(point => point.Y)), new Point(values.Max(point => point.X), values.Max(point => point.Y))) |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(values.Min(point => point.X), values.Min(point => point.Y)) |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Min(point => point.X) |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Min(point => point.Y) |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(values.Max(point => point.X), values.Max(point => point.Y)) |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Max(point => point.X) |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Max(point => point.Y) |
| 784 | local-declaration | 지역 변수를 선언합니다: var values = points.ToArray(); |
| 784 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(new Point(values.Min(point => point.X), values.Min(point => point.Y)), new Point(values.Max(point => point.X), values.Max(point => point.Y))); |
| 784 | variable-initializer | 변수의 초기값을 지정합니다: values = points.ToArray() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnRender` · L786–970

[Drilling.UI/Views/CManualInspectionMapControl.cs:786–970](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L786-L970)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.OnRender(DrawingContext) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 788 | base.OnRender | unresolved | None |
| 789 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:378 |
| 789 | _hits.Clear | resolved | void System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)>.Clear() |
| 789 | _hitBuckets.Clear | resolved | void System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.Clear() |
| 789 | _hitPolygons.Clear | resolved | void System.Collections.Generic.List<Point[]?>.Clear() |
| 789 | _hitByKey.Clear | resolved | void System.Collections.Generic.Dictionary<string, int>.Clear() |
| 790 | context.DrawRectangle | unresolved | None |
| 790 | new Rect | unresolved | None |
| 791 | context.PushClip | unresolved | None |
| 791 | new RectangleGeometry | unresolved | None |
| 791 | new Rect | unresolved | None |
| 792 | new Rect | unresolved | None |
| 794 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 795 | new Pen | unresolved | None |
| 796 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 799 | new Point | unresolved | None |
| 800 | Math.Max | candidate | OverloadResolutionFailure |
| 801 | context.DrawRectangle | unresolved | None |
| 801 | new Pen | unresolved | None |
| 801 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1246 |
| 805 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1246 |
| 806 | r.IntersectsWith | unresolved | None |
| 809 | DrawPolygon | candidate | OverloadResolutionFailure |
| 809 | _overviewFrames[frameIndex].Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 809 | _overviewFrames[frameIndex].Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 809 | new Pen | unresolved | None |
| 810 | context.DrawRoundedRectangle | unresolved | None |
| 810 | new Pen | unresolved | None |
| 819 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 819 | new Point | unresolved | None |
| 820 | Math.Max | candidate | OverloadResolutionFailure |
| 821 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 822 | new Point | unresolved | None |
| 825 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1246 |
| 826 | context.DrawRoundedRectangle | unresolved | None |
| 826 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 826 | new Pen | unresolved | None |
| 827 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 827 | new Point | unresolved | None |
| 832 | CompactFrameTitle | resolved | string Drilling.UI.Views.CManualInspectionMapControl.CompactFrameTitle(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1022 |
| 833 | compactTitle.Sum | resolved | double System.Collections.Generic.IEnumerable<char>.Sum<char>(System.Func<char, double>) |
| 834 | Math.Clamp | candidate | OverloadResolutionFailure |
| 834 | Math.Max | resolved | double System.Math.Max(double, double) |
| 835 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 836 | new Point | unresolved | None |
| 837 | Math.Max | candidate | OverloadResolutionFailure |
| 843 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 844 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1246 |
| 845 | r.IntersectsWith | unresolved | None |
| 846 | _pointByKey.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.GetValueOrDefault<string, Drilling.UI.Views.CManualInspectionUiPoint>(string) |
| 849 | _overviewPolygons.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Point[]>.TryGetValue(string, out Point[]) |
| 849 | AxisAligned | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1286 |
| 850 | sourcePolygon.Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 850 | sourcePolygon.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 851 | Math.Min | candidate | OverloadResolutionFailure |
| 852 | Math.Min | candidate | OverloadResolutionFailure |
| 853 | _inspectionTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 854 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 857 | Math.Min | candidate | OverloadResolutionFailure |
| 858 | new Rect | unresolved | None |
| 858 | Math.Max | candidate | OverloadResolutionFailure |
| 858 | Math.Max | candidate | OverloadResolutionFailure |
| 859 | TileTextBrush | resolved | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) · Drilling.UI/Views/CManualInspectionMapControl.cs:1299 |
| 860 | InsetPolygon | candidate | OverloadResolutionFailure |
| 862 | DrawPolygon | candidate | OverloadResolutionFailure |
| 862 | context.PushClip | unresolved | None |
| 862 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1273 |
| 863 | context.DrawRectangle | unresolved | None |
| 868 | Math.Min | candidate | OverloadResolutionFailure |
| 868 | new Pen | unresolved | None |
| 869 | context.DrawLine | unresolved | None |
| 869 | new | unresolved | None |
| 869 | new | unresolved | None |
| 870 | context.DrawLine | unresolved | None |
| 870 | new | unresolved | None |
| 870 | new | unresolved | None |
| 878 | SelectionOutlineMetrics | candidate | OverloadResolutionFailure |
| 879 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |
| 885 | DrawPolygon | candidate | OverloadResolutionFailure |
| 885 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1265 |
| 887 | context.DrawRectangle | unresolved | None |
| 891 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1265 |
| 892 | DrawPolygon | candidate | OverloadResolutionFailure |
| 892 | new Pen | unresolved | None |
| 893 | DrawPolygon | candidate | OverloadResolutionFailure |
| 893 | new Pen | unresolved | None |
| 897 | context.DrawRectangle | unresolved | None |
| 897 | new Pen | unresolved | None |
| 898 | context.DrawRectangle | unresolved | None |
| 898 | new Pen | unresolved | None |
| 905 | DrawPolygon | candidate | OverloadResolutionFailure |
| 905 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1265 |
| 905 | new Pen | unresolved | None |
| 906 | DrawPolygon | candidate | OverloadResolutionFailure |
| 906 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1265 |
| 906 | new Pen | unresolved | None |
| 906 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 908 | context.DrawRectangle | unresolved | None |
| 908 | new Pen | unresolved | None |
| 908 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |
| 908 | context.DrawRectangle | unresolved | None |
| 908 | new Pen | unresolved | None |
| 908 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 908 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |
| 913 | DrawTileValues | resolved | void Drilling.UI.Views.CManualInspectionMapControl.DrawTileValues(DrawingContext, Drilling.UI.Views.CManualInspectionUiPoint, Rect, Brush, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1026 |
| 925 | Math.Max | candidate | OverloadResolutionFailure |
| 925 | Math.Min | candidate | OverloadResolutionFailure |
| 926 | polygon.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 927 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 927 | new Point | unresolved | None |
| 927 | Math.Max | candidate | OverloadResolutionFailure |
| 928 | Math.Clamp | candidate | OverloadResolutionFailure |
| 931 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 931 | new Point | unresolved | None |
| 932 | context.Pop | unresolved | None |
| 933 | AddHit | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AddHit(Drilling.UI.Views.CManualInspectionUiPoint, Rect, Rect, Point[]?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1306 |
| 937 | BuildCellLabels | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildCellLabels(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1097 |
| 942 | context.PushClip | unresolved | None |
| 942 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1273 |
| 944 | new Point | unresolved | None |
| 945 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 945 | new Vector | unresolved | None |
| 946 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 948 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 949 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 951 | context.Pop | unresolved | None |
| 956 | context.DrawRoundedRectangle | unresolved | None |
| 956 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 956 | new Pen | unresolved | None |
| 957 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 957 | new Point | unresolved | None |
| 960 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 960 | new Point | unresolved | None |
| 961 | DrawMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.DrawMeasurementBlink(DrawingContext, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1219 |
| 962 | RedrawSelectionOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:983 |
| 963 | context.DrawDrawing | unresolved | None |
| 964 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:972 |
| 965 | context.DrawDrawing | unresolved | None |
| 966 | context.Pop | unresolved | None |
| 968 | context.DrawRectangle | unresolved | None |
| 968 | new Pen | unresolved | None |
| 968 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 969 | new Rect | unresolved | None |
| 969 | Math.Max | candidate | OverloadResolutionFailure |
| 969 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnRender(context) |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Clear() |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.Clear() |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitPolygons.Clear() |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.Clear() |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(Background ?? Brushes.Transparent, null, new Rect(0, 0, ActualWidth, ActualHeight)) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(new RectangleGeometry(new Rect(0, 0, ActualWidth, ActualHeight))) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RectangleGeometry(new Rect(0, 0, ActualWidth, ActualHeight)) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 792 | local-declaration | 지역 변수를 선언합니다: var viewport = new Rect(0, 0, ActualWidth, ActualHeight); |
| 792 | variable-initializer | 변수의 초기값을 지정합니다: viewport = new Rect(0, 0, ActualWidth, ActualHeight) |
| 793 | local-declaration | 지역 변수를 선언합니다: var line = BorderBrush ?? Brushes.Gray; |
| 793 | variable-initializer | 변수의 초기값을 지정합니다: line = BorderBrush ?? Brushes.Gray |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 794 | local-declaration | 지역 변수를 선언합니다: var accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue); |
| 794 | variable-initializer | 변수의 초기값을 지정합니다: accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, .8) |
| 795 | local-declaration | 지역 변수를 선언합니다: var compactInspectionPen = new Pen(accent, .8); |
| 795 | variable-initializer | 변수의 초기값을 지정합니다: compactInspectionPen = new Pen(accent, .8) |
| 796 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, _hasRecipeLayout ? "전체 CELL · 레시피 실제 배치 / 타일은 논리 측정 격자 / 이동은 원래 계획 좌표 사용" : _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정… |
| 796 | if | 조건에 따라 분기합니다: if (ShowMapDescription && _frames.Count > 0) |
| 797 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasRecipeLayout ? "전체 CELL · 레시피 실제 배치 / 타일은 논리 측정 격자 / 이동은 원래 계획 좌표 사용" : _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 798 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(12, 2) |
| 799 | conditional-expression | 조건에 따라 결과식을 선택합니다: _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualWidth - (_allCellsButton.IsEmpty ? 24 : 112)) |
| 800 | conditional-expression | 조건에 따라 결과식을 선택합니다: _allCellsButton.IsEmpty ? 24 : 112 |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(line, 1), Screen(_glassBounds)) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, 1) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_glassBounds) |
| 801 | if | 조건에 따라 분기합니다: if (!_glassBounds.IsEmpty) |
| 802 | variable-initializer | 변수의 초기값을 지정합니다: frameIndex = 0 |
| 802 | for | 초기화·조건·증감이 있는 반복입니다: for (var frameIndex = 0; frameIndex < _frames.Count; frameIndex++) |
| 804 | local-declaration | 지역 변수를 선언합니다: var frame = _frames[frameIndex]; |
| 804 | variable-initializer | 변수의 초기값을 지정합니다: frame = _frames[frameIndex] |
| 805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(frame.Bounds) |
| 805 | local-declaration | 지역 변수를 선언합니다: var r = Screen(frame.Bounds); |
| 805 | variable-initializer | 변수의 초기값을 지정합니다: r = Screen(frame.Bounds) |
| 806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.IntersectsWith(viewport) |
| 806 | continue | 다음 반복으로 진행합니다: continue; |
| 806 | if | 조건에 따라 분기합니다: if (!r.IntersectsWith(viewport)) |
| 807 | if | 조건에 따라 분기합니다: if (r.Width > 25 && r.Height > 22) |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, _overviewFrames[frameIndex].Select(Screen).ToArray(), null, new Pen(line, 1)) |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[frameIndex].Select(Screen).ToArray() |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[frameIndex].Select(Screen) |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, 1) |
| 809 | if | 조건에 따라 분기합니다: if (_hasRecipeLayout) |
| 810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRoundedRectangle(null, new Pen(line, .7), r, 5, 5) |
| 810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, .7) |
| 810 | else | 앞 조건이 거짓인 경로입니다: else |
| 812 | if | 조건에 따라 분기합니다: if (!_hasRecipeLayout && r.Height > 28 && r.Width > 32) |
| 814 | local-declaration | 지역 변수를 선언합니다: var all = _cellHeaders[frameIndex].AllCells; |
| 814 | variable-initializer | 변수의 초기값을 지정합니다: all = _cellHeaders[frameIndex].AllCells |
| 815 | local-declaration | 지역 변수를 선언합니다: var fullTitle = r.Width > 95 && r.Height > 48; |
| 815 | variable-initializer | 변수의 초기값을 지정합니다: fullTitle = r.Width > 95 && r.Height > 48 |
| 816 | if | 조건에 따라 분기합니다: if (fullTitle) |
| 818 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 195 : 245 |
| 818 | local-declaration | 지역 변수를 선언합니다: var extents = r.Width > (all.IsEmpty ? 195 : 245); |
| 818 | variable-initializer | 변수의 초기값을 지정합니다: extents = r.Width > (all.IsEmpty ? 195 : 245) |
| 819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Left + 6, r.Top + 2) |
| 819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, frame.Title, new Point(r.Left + 6, r.Top + 2), 11, Foreground, true, Math.Max(1, r.Width - (all.IsEmpty ? 12 : extents ? 164 : 88)), singleLine: true) |
| 820 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, r.Width - (all.IsEmpty ? 12 : extents ? 164 : 88)) |
| 820 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 12 : extents ? 164 : 88 |
| 820 | conditional-expression | 조건에 따라 결과식을 선택합니다: extents ? 164 : 88 |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, frame.Extents, new Point(r.Right - (all.IsEmpty ? 94 : 154), r.Top + 3), 9, Foreground, false, all.IsEmpty ? 88 : 68, singleLine: true) |
| 821 | if | 조건에 따라 분기합니다: if (extents) |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Right - (all.IsEmpty ? 94 : 154), r.Top + 3) |
| 822 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 94 : 154 |
| 822 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 88 : 68 |
| 823 | if | 조건에 따라 분기합니다: if (!all.IsEmpty) |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(all) |
| 825 | local-declaration | 지역 변수를 선언합니다: var button = Screen(all); |
| 825 | variable-initializer | 변수의 초기값을 지정합니다: button = Screen(all) |
| 826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRoundedRectangle(CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent), new Pen(accent, .8), button, 3, 3) |
| 826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent) |
| 826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, .8) |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "전체 Cell", new Point(button.Left + 6, button.Top + 1), 10, Foreground, true, button.Width - 8, singleLine: true) |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(button.Left + 6, button.Top + 1) |
| 830 | else | 앞 조건이 거짓인 경로입니다: else |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompactFrameTitle(frame.Title) |
| 832 | local-declaration | 지역 변수를 선언합니다: var compactTitle = CompactFrameTitle(frame.Title); |
| 832 | variable-initializer | 변수의 초기값을 지정합니다: compactTitle = CompactFrameTitle(frame.Title) |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: compactTitle.Sum(character => character > 127 ? 1d : .58d) |
| 833 | conditional-expression | 조건에 따라 결과식을 선택합니다: character > 127 ? 1d : .58d |
| 833 | local-declaration | 지역 변수를 선언합니다: var textUnits = compactTitle.Sum(character => character > 127 ? 1d : .58d); |
| 833 | variable-initializer | 변수의 초기값을 지정합니다: textUnits = compactTitle.Sum(character => character > 127 ? 1d : .58d) |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5) |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, textUnits) |
| 834 | local-declaration | 지역 변수를 선언합니다: var fontSize = Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5); |
| 834 | variable-initializer | 변수의 초기값을 지정합니다: fontSize = Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5) |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, compactTitle, new Point(r.Left + 3, r.Top + 1), fontSize, Foreground, true, Math.Max(1, r.Width - 6), singleLine: true) |
| 836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Left + 3, r.Top + 1) |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, r.Width - 6) |
| 841 | foreach | 컬렉션 요소를 순회합니다: foreach (var slot in _slots) |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(slot.Point.Key) |
| 843 | continue | 다음 반복으로 진행합니다: continue; |
| 843 | if | 조건에 따라 분기합니다: if (!_visibleKeys.Contains(slot.Point.Key)) |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 844 | local-declaration | 지역 변수를 선언합니다: var r = Screen(slot.Bounds); |
| 844 | variable-initializer | 변수의 초기값을 지정합니다: r = Screen(slot.Bounds) |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.IntersectsWith(viewport) |
| 845 | continue | 다음 반복으로 진행합니다: continue; |
| 845 | if | 조건에 따라 분기합니다: if (!r.IntersectsWith(viewport)) |
| 846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.GetValueOrDefault(slot.Point.Key) |
| 846 | local-declaration | 지역 변수를 선언합니다: var p = _pointByKey.GetValueOrDefault(slot.Point.Key) ?? slot.Point; |
| 846 | variable-initializer | 변수의 초기값을 지정합니다: p = _pointByKey.GetValueOrDefault(slot.Point.Key) ?? slot.Point |
| 849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) |
| 849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisAligned(sourcePolygon) |
| 849 | conditional-expression | 조건에 따라 결과식을 선택합니다: _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null |
| 849 | local-declaration | 지역 변수를 선언합니다: var polygon = _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null; |
| 849 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourcePolygon.Select(Screen).ToArray() |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourcePolygon.Select(Screen) |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(r.Width, r.Height) |
| 851 | local-declaration | 지역 변수를 선언합니다: var minimum = Math.Min(r.Width, r.Height); |
| 851 | variable-initializer | 변수의 초기값을 지정합니다: minimum = Math.Min(r.Width, r.Height) |
| 852 | assignment | 값을 대상에 대입합니다: minimum = Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 852 | if | 조건에 따라 분기합니다: if (polygon is not null) |
| 853 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionTargets.Contains(p.Key) |
| 853 | local-declaration | 지역 변수를 선언합니다: var inspectionTarget = _inspectionTargets.Contains(p.Key); |
| 853 | variable-initializer | 변수의 초기값을 지정합니다: inspectionTarget = _inspectionTargets.Contains(p.Key) |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot) |
| 854 | local-declaration | 지역 변수를 선언합니다: var brush = CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot); |
| 854 | variable-initializer | 변수의 초기값을 지정합니다: brush = CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot) |
| 857 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.5, minimum * .04) |
| 857 | local-declaration | 지역 변수를 선언합니다: var gap = Math.Min(1.5, minimum * .04); |
| 857 | variable-initializer | 변수의 초기값을 지정합니다: gap = Math.Min(1.5, minimum * .04) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.001, r.Width - gap) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.001, r.Height - gap) |
| 858 | local-declaration | 지역 변수를 선언합니다: var tile = new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)); |
| 858 | variable-initializer | 변수의 초기값을 지정합니다: tile = new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TileTextBrush(brush) |
| 859 | local-declaration | 지역 변수를 선언합니다: var textBrush = TileTextBrush(brush); |
| 859 | variable-initializer | 변수의 초기값을 지정합니다: textBrush = TileTextBrush(brush) |
| 860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(polygon, gap / 2) |
| 860 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? null : InsetPolygon(polygon, gap / 2) |
| 860 | local-declaration | 지역 변수를 선언합니다: Point[]? filledPolygon = polygon is null ? null : InsetPolygon(polygon, gap / 2); |
| 860 | variable-initializer | 변수의 초기값을 지정합니다: filledPolygon = polygon is null ? null : InsetPolygon(polygon, gap / 2) |
| 861 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, filledPolygon, brush, null) |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(PolygonGeometry(filledPolygon)) |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PolygonGeometry(filledPolygon) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(brush, null, tile) |
| 863 | else | 앞 조건이 거짓인 경로입니다: else |
| 864 | if | 조건에 따라 분기합니다: if (p.IsMasked) |
| 866 | if | 조건에 따라 분기합니다: if (minimum > 4) |
| 868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(5, minimum * .2) |
| 868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, minimum > 12 ? 1.1 : .6) |
| 868 | conditional-expression | 조건에 따라 결과식을 선택합니다: minimum > 12 ? 1.1 : .6 |
| 868 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(5, minimum * .2); |
| 868 | local-declaration | 지역 변수를 선언합니다: var pen = new Pen(textBrush, minimum > 12 ? 1.1 : .6); |
| 868 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(5, minimum * .2) |
| 868 | variable-initializer | 변수의 초기값을 지정합니다: pen = new Pen(textBrush, minimum > 12 ? 1.1 : .6) |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new(tile.Left + inset, tile.Top + inset), new(tile.Right - inset, tile.Bottom - inset)) |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Left + inset, tile.Top + inset) |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Right - inset, tile.Bottom - inset) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new(tile.Right - inset, tile.Top + inset), new(tile.Left + inset, tile.Bottom - inset)) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Right - inset, tile.Top + inset) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Left + inset, tile.Bottom - inset) |
| 873 | if | 조건에 따라 분기합니다: if (inspectionTarget) |
| 878 | assignment | 값을 대상에 대입합니다: var (outlineInset, outerThickness, accentThickness) = SelectionOutlineMetrics(minimum, true) |
| 878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectionOutlineMetrics(minimum, true) |
| 879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(tile, outlineInset) |
| 879 | local-declaration | 지역 변수를 선언합니다: var outline = Inset(tile, outlineInset); |
| 879 | variable-initializer | 변수의 초기값을 지정합니다: outline = Inset(tile, outlineInset) |
| 882 | if | 조건에 따라 분기합니다: if (minimum <= 5) |
| 884 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, InsetPolygon(filledPolygon, outlineInset), null, compactInspectionPen) |
| 885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, outlineInset) |
| 886 | else | 앞 조건이 거짓인 경로입니다: else |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, compactInspectionPen, outline) |
| 889 | else | 앞 조건이 거짓인 경로입니다: else |
| 889 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, outlineInset) |
| 891 | local-declaration | 지역 변수를 선언합니다: var outlinePolygon = InsetPolygon(filledPolygon, outlineInset); |
| 891 | variable-initializer | 변수의 초기값을 지정합니다: outlinePolygon = InsetPolygon(filledPolygon, outlineInset) |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outlinePolygon, null, new Pen(textBrush, outerThickness)) |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, outerThickness) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outlinePolygon, null, new Pen(accent, accentThickness)) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, accentThickness) |
| 895 | else | 앞 조건이 거짓인 경로입니다: else |
| 897 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(textBrush, outerThickness), outline) |
| 897 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, outerThickness) |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(accent, accentThickness), outline) |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, accentThickness) |
| 901 | if | 조건에 따라 분기합니다: if (p.Key == _representative && minimum > 12) |
| 903 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, InsetPolygon(filledPolygon, 3), null, new Pen(textBrush, 3.8)) |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, 3) |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, 3.8) |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, InsetPolygon(filledPolygon, 3), null, new Pen(CManualInspectionDrawing.Color("#D18B00"), 2)) |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, 3) |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Color("#D18B00"), 2) |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#D18B00") |
| 908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(textBrush, 3.8), Inset(tile, 3)) |
| 908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, 3.8) |
| 908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(tile, 3) |
| 908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(CManualInspectionDrawing.Color("#D18B00"), 2), Inset(tile, 3)) |
| 908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Color("#D18B00"), 2) |
| 908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#D18B00") |
| 908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(tile, 3) |
| 908 | else | 앞 조건이 거짓인 경로입니다: else |
| 910 | local-declaration | 지역 변수를 선언합니다: var showValues = ShowTileValues &#124;&#124; (ShowMeasuredTileValues && p.HasMeasurementHistory); |
| 910 | variable-initializer | 변수의 초기값을 지정합니다: showValues = ShowTileValues &#124;&#124; (ShowMeasuredTileValues && p.HasMeasurementHistory) |
| 911 | if | 조건에 따라 분기합니다: if (showValues && r.Width > 18 && r.Height > 15 && (polygon is null &#124;&#124; minimum > 15)) |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawTileValues(context, p, tile, textBrush, false) |
| 915 | else | 앞 조건이 거짓인 경로입니다: else |
| 915 | if | 조건에 따라 분기합니다: if (ShowTileValues && r.Width > 28 && r.Height > 18 && (polygon is null &#124;&#124; minimum > 18)) |
| 919 | conditional-expression | 조건에 따라 결과식을 선택합니다: _colorMode == "applied" ? p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" : p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsM |
| 919 | local-declaration | 지역 변수를 선언합니다: var state = _colorMode == "applied" ? p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" : p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ?  |
| 919 | variable-initializer | 변수의 초기값을 지정합니다: state = _colorMode == "applied" ? p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" : p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" |
| 920 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" |
| 920 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.HasAppliedOffset ? "" : "값 없음" |
| 921 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 921 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 921 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 922 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 922 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 923 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Width > 115 ? $" / B{p.BeamNo}" : "" |
| 923 | local-declaration | 지역 변수를 선언합니다: var label = "S" + p.ShotNo + (r.Width > 115 ? $" / B{p.BeamNo}" : "") + (r.Width > 75 && state.Length > 0 ? " · " + state : ""); |
| 923 | variable-initializer | 변수의 초기값을 지정합니다: label = "S" + p.ShotNo + (r.Width > 115 ? $" / B{p.BeamNo}" : "") + (r.Width > 75 && state.Length > 0 ? " · " + state : "") |
| 924 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Width > 75 && state.Length > 0 ? " · " + state : "" |
| 925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7)) |
| 925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(tile.Width - 10, minimum * .7) |
| 925 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7) |
| 925 | local-declaration | 지역 변수를 선언합니다: var textWidth = Math.Max(1, polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7)); |
| 925 | variable-initializer | 변수의 초기값을 지정합니다: textWidth = Math.Max(1, polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7)) |
| 926 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: polygon.Average(point => point.X) |
| 926 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? tile.Left + 5 : polygon.Average(point => point.X) - textWidth / 2 |
| 926 | local-declaration | 지역 변수를 선언합니다: var textX = polygon is null ? tile.Left + 5 : polygon.Average(point => point.X) - textWidth / 2; |
| 926 | variable-initializer | 변수의 초기값을 지정합니다: textX = polygon is null ? tile.Left + 5 : polygon.Average(point => point.X) - textWidth / 2 |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(textX, tile.Top + Math.Max(2, tile.Height / 2 - 7)) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, tile.Height / 2 - 7) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, label, new Point(textX, tile.Top + Math.Max(2, tile.Height / 2 - 7)), Math.Clamp(tile.Height / 3.3, 9, 12), textBrush, false, textWidth, singleLine: true) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(tile.Height / 3.3, 9, 12) |
| 930 | else | 앞 조건이 거짓인 경로입니다: else |
| 930 | if | 조건에 따라 분기합니다: if (ShowTileValues && minimum > 12 && r.Width > 18 && p.WorkingJudge == "NG") |
| 931 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "NG", new Point(tile.Left + 2, tile.Top + 1), 9, textBrush, true) |
| 931 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(tile.Left + 2, tile.Top + 1) |
| 932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 932 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddHit(p, r, viewport, polygon) |
| 935 | if | 조건에 따라 분기합니다: if (_showCellOverview) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCellLabels(viewport) |
| 938 | foreach | 컬렉션 요소를 순회합니다: foreach (var label in _cellLabels) |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(PolygonGeometry(polygon)) |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PolygonGeometry(polygon) |
| 942 | if | 조건에 따라 분기합니다: if (label.CellPolygon is { } polygon) |
| 943 | local-declaration | 지역 변수를 선언합니다: var pad = label.FontSize * .16; |
| 943 | variable-initializer | 변수의 초기값을 지정합니다: pad = label.FontSize * .16 |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(label.Bounds.Left + pad, label.Bounds.Top) |
| 944 | local-declaration | 지역 변수를 선언합니다: var origin = new Point(label.Bounds.Left + pad, label.Bounds.Top); |
| 944 | variable-initializer | 변수의 초기값을 지정합니다: origin = new Point(label.Bounds.Left + pad, label.Bounds.Top) |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(label.FontSize * .04, label.FontSize * .04) |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, label.Text, origin + new Vector(label.FontSize * .04, label.FontSize * .04), label.FontSize, CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brus… |
| 946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent) |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, label.Text, origin, label.FontSize, label.Enabled ? Foreground : CManualInspectionDrawing.Resource(this, "TextSecondaryBrush", Foreground ?? Brushes.Gray), true, label.Bounds.… |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "TextSecondaryBrush", Foreground ?? Brushes.Gray) |
| 949 | conditional-expression | 조건에 따라 결과식을 선택합니다: label.Enabled ? Foreground : CManualInspectionDrawing.Resource(this, "TextSecondaryBrush", Foreground ?? Brushes.Gray) |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 951 | if | 조건에 따라 분기합니다: if (label.CellPolygon is not null) |
| 954 | if | 조건에 따라 분기합니다: if (!_allCellsButton.IsEmpty) |
| 956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRoundedRectangle(CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent), new Pen(accent, .8), _allCellsButton, 3, 3) |
| 956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent) |
| 956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, .8) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "전체 Cell", new Point(_allCellsButton.Left + 9, _allCellsButton.Top + 1), 10, Foreground, true, 67, singleLine: true) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(_allCellsButton.Left + 9, _allCellsButton.Top + 1) |
| 959 | if | 조건에 따라 분기합니다: if (_slots.Count == 0 && !_showCellOverview) |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "표시할 위치가 없습니다. 현재 Recipe를 불러오거나 필터를 바꾸세요.", new Point(18, 30), 13, Foreground) |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(18, 30) |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawMeasurementBlink(context, viewport) |
| 962 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawSelectionOverlay() |
| 963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawDrawing(_selectionOverlay) |
| 964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawDrawing(_pointerOverlay) |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 967 | if | 조건에 따라 분기합니다: if (IsKeyboardFocusWithin) |
| 968 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), 2) |
| 968 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 968 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), 2), new Rect(1, 1, Math.Max(1, ActualWidth - 2), Math.Max(1, ActualHeight - 2))) |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(1, 1, Math.Max(1, ActualWidth - 2), Math.Max(1, ActualHeight - 2)) |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualWidth - 2) |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualHeight - 2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnRender"]
 N0["L796 if"]
 M -->|포함| N0
 N1["L801 if"]
 M -->|포함| N1
 N2["L802 for"]
 M -->|포함| N2
 N3["L806 if"]
 N2 -->|포함| N3
 N4["L807 if"]
 N2 -->|포함| N4
 N5["L809 if"]
 N4 -->|포함| N5
 N6["L810 else"]
 N5 -->|포함| N6
 N7["L812 if"]
 N2 -->|포함| N7
 N8["L816 if"]
 N7 -->|포함| N8
 N9["L821 if"]
 N8 -->|포함| N9
 N10["L823 if"]
 N8 -->|포함| N10
 N11["L830 else"]
 N8 -->|포함| N11
 N12["L841 foreach"]
 M -->|포함| N12
 N13["L843 if"]
 N12 -->|포함| N13
 N14["L845 if"]
 N12 -->|포함| N14
 N15["L852 if"]
 N12 -->|포함| N15
 N16["L861 if"]
 N12 -->|포함| N16
 N17["L863 else"]
 N16 -->|포함| N17
 N18["L864 if"]
 N12 -->|포함| N18
 N19["L866 if"]
 N18 -->|포함| N19
 N20["L873 if"]
 N12 -->|포함| N20
 N21["L882 if"]
 N20 -->|포함| N21
 N22["L884 if"]
 N21 -->|포함| N22
 N23["L886 else"]
 N22 -->|포함| N23
 N24["L889 else"]
 N21 -->|포함| N24
 N25["L889 if"]
 N21 -->|포함| N25
 N26["L895 else"]
 N24 -->|포함| N26
 N27["L901 if"]
 N12 -->|포함| N27
 N28["L903 if"]
 N27 -->|포함| N28
 N29["L908 else"]
 N28 -->|포함| N29
 N30["L911 if"]
 N12 -->|포함| N30
 N31["L915 else"]
 N30 -->|포함| N31
 N32["L915 if"]
 N30 -->|포함| N32
 N33["L930 else"]
 N31 -->|포함| N33
 N34["L930 if"]
 N31 -->|포함| N34
 N35["L932 if"]
 N12 -->|포함| N35
 N36["L935 if"]
 M -->|포함| N36
 N37["L938 foreach"]
 N36 -->|포함| N37
 N38["L942 if"]
 N37 -->|포함| N38
 N39["L951 if"]
 N37 -->|포함| N39
 N40["L954 if"]
 M -->|포함| N40
 N41["L959 if"]
 M -->|포함| N41
 N42["L967 if"]
 M -->|포함| N42
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RedrawPointerOverlay` · L972–981

[Drilling.UI/Views/CManualInspectionMapControl.cs:972–981](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L972-L981)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:331–331](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L331-L331) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:964–964](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L964-L964) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1469–1469](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1469-L1469) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1476–1476](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1476-L1476) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1519–1519](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1519-L1519) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1553–1553](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1553-L1553) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1572–1572](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1572-L1572) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1796–1796](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1796-L1796) | RedrawPointerOverlay | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 975 | _pointerOverlay.Open | unresolved | None |
| 976 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 977 | _hitByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, int>.TryGetValue(string, out int) |
| 978 | DrawHitOutline | candidate | OverloadResolutionFailure |
| 978 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 978 | _inspectionTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 980 | context.DrawRectangle | unresolved | None |
| 980 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 980 | new Pen | unresolved | None |
| 980 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointerOverlay.Open() |
| 975 | using-declaration | 정리할 자원을 선언합니다: using var context = _pointerOverlay.Open(); |
| 975 | variable-initializer | 변수의 초기값을 지정합니다: context = _pointerOverlay.Open() |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 976 | local-declaration | 지역 변수를 선언합니다: var accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue); |
| 976 | variable-initializer | 변수의 초기값을 지정합니다: accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 977 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.TryGetValue(key, out var index) |
| 977 | if | 조건에 따라 분기합니다: if (_hoverKey is { } key && _hitByKey.TryGetValue(key, out var index)) |
| 978 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawHitOutline(context, index, accent, _selected.Contains(key) &#124;&#124; _inspectionTargets.Contains(key), false) |
| 978 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(key) |
| 978 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionTargets.Contains(key) |
| 979 | if | 조건에 따라 분기합니다: if (_gesture && !_panning && _moved) |
| 980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(CManualInspectionDrawing.Color("#223F83B5"), new Pen(accent, 1), new Rect(_start, _last)) |
| 980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#223F83B5") |
| 980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, 1) |
| 980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(_start, _last) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RedrawPointerOverlay"]
 N0["L977 if"]
 M -->|포함| N0
 N1["L979 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RedrawSelectionOverlay` · L983–992

[Drilling.UI/Views/CManualInspectionMapControl.cs:983–992](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L983-L992)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:330–330](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L330-L330) | RedrawSelectionOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:962–962](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L962-L962) | RedrawSelectionOverlay | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 985 | _selectionOverlay.Open | unresolved | None |
| 986 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 988 | _hitByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, int>.TryGetValue(string, out int) |
| 989 | DrawHitOutline | candidate | OverloadResolutionFailure |
| 990 | _hitByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, int>.TryGetValue(string, out int) |
| 991 | DrawHitOutline | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 985 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectionOverlay.Open() |
| 985 | using-declaration | 정리할 자원을 선언합니다: using var context = _selectionOverlay.Open(); |
| 985 | variable-initializer | 변수의 초기값을 지정합니다: context = _selectionOverlay.Open() |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 986 | local-declaration | 지역 변수를 선언합니다: var accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue); |
| 986 | variable-initializer | 변수의 초기값을 지정합니다: accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 987 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in _selected) |
| 988 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.TryGetValue(key, out var index) |
| 988 | if | 조건에 따라 분기합니다: if (_hitByKey.TryGetValue(key, out var index)) |
| 989 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawHitOutline(context, index, accent, true, false) |
| 990 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.TryGetValue(focus, out var focusIndex) |
| 990 | if | 조건에 따라 분기합니다: if (_focusKey is { } focus && _hitByKey.TryGetValue(focus, out var focusIndex)) |
| 991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawHitOutline(context, focusIndex, accent, true, true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RedrawSelectionOverlay"]
 N0["L987 foreach"]
 M -->|포함| N0
 N1["L988 if"]
 N0 -->|포함| N1
 N2["L990 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawHitOutline` · L994–1020

[Drilling.UI/Views/CManualInspectionMapControl.cs:994–1020](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L994-L1020)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.DrawHitOutline(DrawingContext, int, Brush, bool, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| index | int | None | False /  |
| accent | Brush | None | False /  |
| strong | bool | None | False /  |
| focus | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 999 | Math.Min | candidate | OverloadResolutionFailure |
| 1000 | Math.Min | candidate | OverloadResolutionFailure |
| 1002 | Math.Min | candidate | OverloadResolutionFailure |
| 1003 | SelectionOutlineMetrics | candidate | OverloadResolutionFailure |
| 1004 | TileTextBrush | resolved | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) · Drilling.UI/Views/CManualInspectionMapControl.cs:1299 |
| 1004 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 1006 | new Pen | unresolved | None |
| 1006 | new Pen | unresolved | None |
| 1007 | new Pen | unresolved | None |
| 1010 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1265 |
| 1010 | InsetPolygon | candidate | OverloadResolutionFailure |
| 1011 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1012 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1016 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |
| 1016 | Inset | candidate | OverloadResolutionFailure |
| 1017 | context.DrawRectangle | unresolved | None |
| 1018 | context.DrawRectangle | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 996 | local-declaration | 지역 변수를 선언합니다: var hit = _hits[index]; |
| 996 | variable-initializer | 변수의 초기값을 지정합니다: hit = _hits[index] |
| 997 | local-declaration | 지역 변수를 선언합니다: var bounds = hit.Bounds; |
| 997 | variable-initializer | 변수의 초기값을 지정합니다: bounds = hit.Bounds |
| 998 | local-declaration | 지역 변수를 선언합니다: var polygon = _hitPolygons[index]; |
| 998 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _hitPolygons[index] |
| 999 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(bounds.Width, bounds.Height) |
| 999 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 999 | local-declaration | 지역 변수를 선언합니다: var size = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length); |
| 999 | variable-initializer | 변수의 초기값을 지정합니다: size = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1000 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1001 | if | 조건에 따라 분기합니다: if (focus && size <= 12) |
| 1001 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1002 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.5, size * .04) |
| 1002 | local-declaration | 지역 변수를 선언합니다: var gap = Math.Min(1.5, size * .04); |
| 1002 | variable-initializer | 변수의 초기값을 지정합니다: gap = Math.Min(1.5, size * .04) |
| 1003 | assignment | 값을 대상에 대입합니다: var (inset, outer, inner) = SelectionOutlineMetrics(size, strong) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectionOutlineMetrics(size, strong) |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TileTextBrush(CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot)) |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot) |
| 1004 | local-declaration | 지역 변수를 선언합니다: var brush = TileTextBrush(CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot)); |
| 1004 | variable-initializer | 변수의 초기값을 지정합니다: brush = TileTextBrush(CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot)) |
| 1005 | assignment | 값을 대상에 대입합니다: inset = 4.5 |
| 1005 | if | 조건에 따라 분기합니다: if (focus) |
| 1006 | assignment | 값을 대상에 대입합니다: DashStyle = DashStyles.Dot |
| 1006 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } |
| 1006 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(brush, outer) |
| 1006 | conditional-expression | 조건에 따라 결과식을 선택합니다: focus ? new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } : new Pen(brush, outer) |
| 1006 | local-declaration | 지역 변수를 선언합니다: var pen = focus ? new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } : new Pen(brush, outer); |
| 1006 | variable-initializer | 변수의 초기값을 지정합니다: pen = focus ? new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } : new Pen(brush, outer) |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, inner) |
| 1007 | conditional-expression | 조건에 따라 결과식을 선택합니다: focus ? null : new Pen(accent, inner) |
| 1007 | local-declaration | 지역 변수를 선언합니다: var accentPen = focus ? null : new Pen(accent, inner); |
| 1007 | variable-initializer | 변수의 초기값을 지정합니다: accentPen = focus ? null : new Pen(accent, inner) |
| 1008 | if | 조건에 따라 분기합니다: if (polygon is not null) |
| 1010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(InsetPolygon(polygon, gap / 2), inset) |
| 1010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(polygon, gap / 2) |
| 1010 | local-declaration | 지역 변수를 선언합니다: var outline = InsetPolygon(InsetPolygon(polygon, gap / 2), inset); |
| 1010 | variable-initializer | 변수의 초기값을 지정합니다: outline = InsetPolygon(InsetPolygon(polygon, gap / 2), inset) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outline, null, pen) |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outline, null, accentPen) |
| 1012 | if | 조건에 따라 분기합니다: if (accentPen is not null) |
| 1014 | else | 앞 조건이 거짓인 경로입니다: else |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(Inset(bounds, gap / 2), inset) |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(bounds, gap / 2) |
| 1016 | local-declaration | 지역 변수를 선언합니다: var outline = Inset(Inset(bounds, gap / 2), inset); |
| 1016 | variable-initializer | 변수의 초기값을 지정합니다: outline = Inset(Inset(bounds, gap / 2), inset) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, pen, outline) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, accentPen, outline) |
| 1018 | if | 조건에 따라 분기합니다: if (accentPen is not null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawHitOutline"]
 N0["L1001 if"]
 M -->|포함| N0
 N1["L1005 if"]
 M -->|포함| N1
 N2["L1008 if"]
 M -->|포함| N2
 N3["L1012 if"]
 N2 -->|포함| N3
 N4["L1014 else"]
 N2 -->|포함| N4
 N5["L1018 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompactFrameTitle` · L1022–1024

[Drilling.UI/Views/CManualInspectionMapControl.cs:1022–1024](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1022-L1024)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionMapControl.CompactFrameTitle(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| title | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:832–832](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L832-L832) | CompactFrameTitle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1022 | title .Replace("CELL ", "C", StringComparison.Ordinal) .Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1022 | title .Replace | resolved | string string.Replace(string, string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1022 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: title .Replace("CELL ", "C", StringComparison.Ordinal) |
| 1022 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: title .Replace("CELL ", "C", StringComparison.Ordinal) .Replace(" · ", "-", StringComparison.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawTileValues` · L1026–1057

[Drilling.UI/Views/CManualInspectionMapControl.cs:1026–1057](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1026-L1057)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.DrawTileValues(DrawingContext, Drilling.UI.Views.CManualInspectionUiPoint, Rect, Brush, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| tile | Rect | None | False /  |
| brush | Brush | None | False /  |
| emphasized | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:913–913](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L913-L913) | DrawTileValues | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1028 | MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1077 |
| 1043 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1064 |
| 1044 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1064 |
| 1046 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1046 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1047 | TileValueFontSize | candidate | OverloadResolutionFailure |
| 1049 | Math.Max | candidate | OverloadResolutionFailure |
| 1050 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1051 | Math.Max | candidate | OverloadResolutionFailure |
| 1051 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1052 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1052 | new Point | unresolved | None |
| 1053 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1054 | new Point | unresolved | None |
| 1055 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1056 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatrixShotName(point) |
| 1028 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.ShotNo > 0 ? MatrixShotName(point) : "" |
| 1028 | local-declaration | 지역 변수를 선언합니다: var shot = point.ShotNo > 0 ? MatrixShotName(point) : ""; |
| 1028 | variable-initializer | 변수의 초기값을 지정합니다: shot = point.ShotNo > 0 ? MatrixShotName(point) : "" |
| 1029 | local-declaration | 지역 변수를 선언합니다: double? x; |
| 1030 | local-declaration | 지역 변수를 선언합니다: double? y; |
| 1031 | if | 조건에 따라 분기합니다: if (IsOffsetMode) |
| 1033 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1033 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1034 | assignment | 값을 대상에 대입합니다: x = hasValue ? point.BaseXUm : null |
| 1034 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 1035 | assignment | 값을 대상에 대입합니다: y = hasValue ? point.BaseYUm : null |
| 1035 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 1037 | else | 앞 조건이 거짓인 경로입니다: else |
| 1039 | assignment | 값을 대상에 대입합니다: x = point.MeasurementXUm |
| 1040 | assignment | 값을 대상에 대입합니다: y = point.MeasurementYUm |
| 1043 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(x, true) |
| 1043 | local-declaration | 지역 변수를 선언합니다: var xText = "X " + DisplayNumber(x, true); |
| 1043 | variable-initializer | 변수의 초기값을 지정합니다: xText = "X " + DisplayNumber(x, true) |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(y, true) |
| 1044 | local-declaration | 지역 변수를 선언합니다: var yText = "Y " + DisplayNumber(y, true); |
| 1044 | variable-initializer | 변수의 초기값을 지정합니다: yText = "Y " + DisplayNumber(y, true) |
| 1046 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)) |
| 1046 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(xText.Length, yText.Length) |
| 1046 | local-declaration | 지역 변수를 선언합니다: var textLength = Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)); |
| 1046 | variable-initializer | 변수의 초기값을 지정합니다: textLength = Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)) |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TileValueFontSize(tile.Size, textLength) |
| 1047 | local-declaration | 지역 변수를 선언합니다: var font = TileValueFontSize(tile.Size, textLength); |
| 1047 | variable-initializer | 변수의 초기값을 지정합니다: font = TileValueFontSize(tile.Size, textLength) |
| 1048 | local-declaration | 지역 변수를 선언합니다: var lineHeight = font * 1.10; |
| 1048 | variable-initializer | 변수의 초기값을 지정합니다: lineHeight = font * 1.10 |
| 1049 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (tile.Height - lineHeight * 3) / 2) |
| 1049 | local-declaration | 지역 변수를 선언합니다: var top = tile.Top + Math.Max(1, (tile.Height - lineHeight * 3) / 2); |
| 1049 | variable-initializer | 변수의 초기값을 지정합니다: top = tile.Top + Math.Max(1, (tile.Height - lineHeight * 3) / 2) |
| 1050 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1.5, font * .25) |
| 1050 | local-declaration | 지역 변수를 선언합니다: var left = tile.Left + Math.Max(1.5, font * .25); |
| 1050 | variable-initializer | 변수의 초기값을 지정합니다: left = tile.Left + Math.Max(1.5, font * .25) |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, tile.Width - Math.Max(3, font * .5)) |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(3, font * .5) |
| 1051 | local-declaration | 지역 변수를 선언합니다: var width = Math.Max(1, tile.Width - Math.Max(3, font * .5)); |
| 1051 | variable-initializer | 변수의 초기값을 지정합니다: width = Math.Max(1, tile.Width - Math.Max(3, font * .5)) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, shot, new Point(left, top), font, brush, true, width, singleLine: true) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top) |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, xText, new Point(left, top + lineHeight), font, brush, emphasized, width, singleLine: true) |
| 1054 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top + lineHeight) |
| 1055 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, yText, new Point(left, top + lineHeight * 2), font, brush, emphasized, width, singleLine: true) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top + lineHeight * 2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawTileValues"]
 N0["L1031 if"]
 M -->|포함| N0
 N1["L1037 else"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TileValueFontSize` · L1059–1060

[Drilling.UI/Views/CManualInspectionMapControl.cs:1059–1060](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1059-L1060)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.TileValueFontSize(Size, int) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tile | Size | None | False /  |
| textLength | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1060 | Math.Clamp | candidate | OverloadResolutionFailure |
| 1060 | Math.Min | candidate | OverloadResolutionFailure |
| 1060 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1060 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(Math.Min((tile.Height - 2) / 3.6, (tile.Width - 3) / (Math.Max(9, textLength) * .55)), 5.5, 13) |
| 1060 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((tile.Height - 2) / 3.6, (tile.Width - 3) / (Math.Max(9, textLength) * .55)) |
| 1060 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(9, textLength) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOffsetMode` · L1062–1062

[Drilling.UI/Views/CManualInspectionMapControl.cs:1062–1062](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1062-L1062)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsOffsetMode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayNumber` · L1064–1072

[Drilling.UI/Views/CManualInspectionMapControl.cs:1064–1072](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1064-L1072)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |
| sign | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1043–1043](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1043-L1043) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1044–1044](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1044-L1044) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1074–1074](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1074-L1074) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1074–1074](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1074-L1074) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1492–1492](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1492-L1492) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1492–1492](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1492-L1492) | DisplayNumber | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1066 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 1071 | displayed.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1066 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(value) |
| 1066 | if | 조건에 따라 분기합니다: if (!CManualInspectionUiPoint.Finite(value)) |
| 1066 | return | 호출자에게 값 또는 제어를 반환합니다: return "—"; |
| 1067 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? value!.Value / 1000.0 : value!.Value |
| 1067 | local-declaration | 지역 변수를 선언합니다: var displayed = _displayValuesInMm ? value!.Value / 1000.0 : value!.Value; |
| 1067 | variable-initializer | 변수의 초기값을 지정합니다: displayed = _displayValuesInMm ? value!.Value / 1000.0 : value!.Value |
| 1068 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1068 | local-declaration | 지역 변수를 선언합니다: var format = _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000"; |
| 1068 | variable-initializer | 변수의 초기값을 지정합니다: format = _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1069 | conditional-expression | 조건에 따라 결과식을 선택합니다: sign ? "+0.0000;-0.0000;0.0000" : "0.0000" |
| 1070 | conditional-expression | 조건에 따라 결과식을 선택합니다: sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1071 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayed.ToString(format, CultureInfo.InvariantCulture) |
| 1071 | return | 호출자에게 값 또는 제어를 반환합니다: return displayed.ToString(format, CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DisplayNumber"]
 N0["L1066 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayPair` · L1074–1074

[Drilling.UI/Views/CManualInspectionMapControl.cs:1074–1074](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1074-L1074)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double? | None | False /  |
| y | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1486–1486](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1486-L1486) | DisplayPair | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1488–1488](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1488-L1488) | DisplayPair | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1074 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1064 |
| 1074 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1064 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1074 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(x, true) |
| 1074 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(y, true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayUnit` · L1075–1075

[Drilling.UI/Views/CManualInspectionMapControl.cs:1075–1075](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1075-L1075)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayUnit |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1075 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? "mm" : "µm" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MatrixShotName` · L1077–1089

[Drilling.UI/Views/CManualInspectionMapControl.cs:1077–1089](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1077-L1089)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1028–1028](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1028-L1028) | MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1093–1093](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1093-L1093) | MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L102-L102) | CManualInspectionMapControl.MatrixShotName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1079 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1080 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1088 | row.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1079 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.Column) |
| 1079 | local-declaration | 지역 변수를 선언합니다: var column = Math.Max(0, point.Column) + 1; |
| 1079 | variable-initializer | 변수의 초기값을 지정합니다: column = Math.Max(0, point.Column) + 1 |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.Row) |
| 1080 | local-declaration | 지역 변수를 선언합니다: var row = Math.Max(0, point.Row) + 1; |
| 1080 | variable-initializer | 변수의 초기값을 지정합니다: row = Math.Max(0, point.Row) + 1 |
| 1081 | local-declaration | 지역 변수를 선언합니다: var letters = ""; |
| 1081 | variable-initializer | 변수의 초기값을 지정합니다: letters = "" |
| 1082 | while | 조건을 먼저 확인하며 반복합니다: while (column > 0) |
| 1085 | assignment | 값을 대상에 대입합니다: letters = (char)('A' + column % 26) + letters |
| 1086 | assignment | 값을 대상에 대입합니다: column /= 26 |
| 1088 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ToString(CultureInfo.InvariantCulture) |
| 1088 | return | 호출자에게 값 또는 제어를 반환합니다: return letters + row.ToString(CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MatrixShotName"]
 N0["L1082 while"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PointDisplayIdentity` · L1091–1095

[Drilling.UI/Views/CManualInspectionMapControl.cs:1091–1095](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1091-L1095)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionMapControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1483–1483](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1483-L1483) | PointDisplayIdentity | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1093 | MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1077 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatrixShotName(point) |
| 1093 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.ShotNo > 0 ? MatrixShotName(point) : "-" |
| 1093 | local-declaration | 지역 변수를 선언합니다: var shot = point.ShotNo > 0 ? MatrixShotName(point) : "-"; |
| 1093 | variable-initializer | 변수의 초기값을 지정합니다: shot = point.ShotNo > 0 ? MatrixShotName(point) : "-" |
| 1094 | return | 호출자에게 값 또는 제어를 반환합니다: return $"CELL {point.CellNo:00} / H{point.HeadNo:00} / {shot} / B{point.BeamNo}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCellLabels` · L1097–1139

[Drilling.UI/Views/CManualInspectionMapControl.cs:1097–1139](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1097-L1139)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.BuildCellLabels(Rect) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| viewport | Rect | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:937–937](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L937-L937) | BuildCellLabels | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1099 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 1102 | _cellLabels.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Clear() |
| 1104 | _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>> System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>.GroupBy<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), int>(System.Func<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), int>) |
| 1104 | _cellHeaders.Select | resolved | System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)> System.Collections.Generic.IEnumerable<(int CellNo, Rect Header, Rect AllCells)>.Select<(int CellNo, Rect Header, Rect AllCells), ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>(System.Func<(int CellNo, Rect Header, Rect AllCells), int, ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>) |
| 1106 | group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray | resolved | Rect[] System.Collections.Generic.IEnumerable<Rect>.ToArray<Rect>() |
| 1106 | group.Select(item => Screen(item.Frame.Bounds)).Where | resolved | System.Collections.Generic.IEnumerable<Rect> System.Collections.Generic.IEnumerable<Rect>.Where<Rect>(System.Func<Rect, bool>) |
| 1106 | group.Select | resolved | System.Collections.Generic.IEnumerable<Rect> System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>.Select<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), Rect>(System.Func<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), Rect>) |
| 1106 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1246 |
| 1106 | rect.IntersectsWith | unresolved | None |
| 1108 | displayed.Aggregate | candidate | OverloadResolutionFailure |
| 1109 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1111 | _cellHeaders.FindIndex | resolved | int System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.FindIndex(System.Predicate<(int CellNo, Rect Header, Rect AllCells)>) |
| 1112 | _overviewFrames[index].Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 1112 | _overviewFrames[index].Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 1115 | new Point | unresolved | None |
| 1119 | Math.Max | candidate | OverloadResolutionFailure |
| 1119 | Math.Min | candidate | OverloadResolutionFailure |
| 1119 | Math.Min | candidate | OverloadResolutionFailure |
| 1120 | Math.Min | candidate | OverloadResolutionFailure |
| 1120 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1123 | At | candidate | OverloadResolutionFailure |
| 1124 | viewport.Contains | unresolved | None |
| 1126 | ClipToViewport | candidate | OverloadResolutionFailure |
| 1128 | new | unresolved | None |
| 1128 | visibleShape.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 1128 | visibleShape.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 1129 | At | candidate | OverloadResolutionFailure |
| 1133 | InsideCell | resolved | bool InsideCell(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1131 |
| 1135 | At | candidate | OverloadResolutionFailure |
| 1137 | _cellLabels.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Add(Drilling.UI.Views.CManualInspectionMapControl.CellLabel) |
| 1137 | new | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1099 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}") |
| 1099 | local-declaration | 지역 변수를 선언합니다: var key = FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}"); |
| 1099 | variable-initializer | 변수의 초기값을 지정합니다: key = FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}") |
| 1100 | if | 조건에 따라 분기합니다: if (_cellLabelLayoutKey == key) |
| 1100 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1101 | assignment | 값을 대상에 대입합니다: _cellLabelLayoutKey = key |
| 1102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Clear() |
| 1103 | if | 조건에 따라 분기합니다: if (ActualWidth < 45 &#124;&#124; ActualHeight < 48) |
| 1103 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy(item => item.Header.CellNo) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])) |
| 1104 | foreach | 컬렉션 요소를 순회합니다: foreach (var group in _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy(item => item.Header.CellNo)) |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray() |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)) |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)) |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(item.Frame.Bounds) |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rect.IntersectsWith(viewport) |
| 1106 | local-declaration | 지역 변수를 선언합니다: var displayed = group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray(); |
| 1106 | variable-initializer | 변수의 초기값을 지정합니다: displayed = group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray() |
| 1107 | continue | 다음 반복으로 진행합니다: continue; |
| 1107 | if | 조건에 따라 분기합니다: if (displayed.Length == 0) |
| 1108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayed.Aggregate(Rect.Union) |
| 1108 | local-declaration | 지역 변수를 선언합니다: var frame = displayed.Aggregate(Rect.Union); |
| 1108 | variable-initializer | 변수의 초기값을 지정합니다: frame = displayed.Aggregate(Rect.Union) |
| 1109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key) |
| 1109 | local-declaration | 지역 변수를 선언합니다: var enabled = _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key)?.Enabled != false; |
| 1109 | variable-initializer | 변수의 초기값을 지정합니다: enabled = _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key)?.Enabled != false |
| 1110 | conditional-expression | 조건에 따라 결과식을 선택합니다: enabled ? "" : " · 미사용" |
| 1110 | local-declaration | 지역 변수를 선언합니다: var text = $"CELL {group.Key}" + (enabled ? "" : " · 미사용"); |
| 1110 | variable-initializer | 변수의 초기값을 지정합니다: text = $"CELL {group.Key}" + (enabled ? "" : " · 미사용") |
| 1111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.FindIndex(header => header.CellNo == group.Key) |
| 1111 | local-declaration | 지역 변수를 선언합니다: var index = _cellHeaders.FindIndex(header => header.CellNo == group.Key); |
| 1111 | variable-initializer | 변수의 초기값을 지정합니다: index = _cellHeaders.FindIndex(header => header.CellNo == group.Key) |
| 1112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[index].Select(Screen).ToArray() |
| 1112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[index].Select(Screen) |
| 1112 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null |
| 1112 | local-declaration | 지역 변수를 선언합니다: var polygon = _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null; |
| 1112 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null |
| 1113 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length |
| 1113 | local-declaration | 지역 변수를 선언합니다: var edgeWidth = polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length; |
| 1113 | variable-initializer | 변수의 초기값을 지정합니다: edgeWidth = polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length |
| 1114 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length |
| 1114 | local-declaration | 지역 변수를 선언합니다: var edgeHeight = polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length; |
| 1114 | variable-initializer | 변수의 초기값을 지정합니다: edgeHeight = polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) |
| 1115 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16 |
| 1115 | local-declaration | 지역 변수를 선언합니다: var center = polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16; |
| 1115 | variable-initializer | 변수의 초기값을 지정합니다: center = polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16 |
| 1119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))) |
| 1119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18))) |
| 1119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)) |
| 1119 | local-declaration | 지역 변수를 선언합니다: var font = Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))); |
| 1119 | variable-initializer | 변수의 초기값을 지정합니다: font = Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))) |
| 1120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18) |
| 1120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, text.Length * .7) |
| 1123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1123 | local-declaration | 지역 변수를 선언합니다: var bounds = At(font); |
| 1123 | variable-initializer | 변수의 초기값을 지정합니다: bounds = At(font) |
| 1124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewport.Contains(bounds) |
| 1124 | if | 조건에 따라 분기합니다: if (!viewport.Contains(bounds)) |
| 1126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport) |
| 1126 | local-declaration | 지역 변수를 선언합니다: var visibleShape = ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport); |
| 1126 | variable-initializer | 변수의 초기값을 지정합니다: visibleShape = ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport) |
| 1127 | continue | 다음 반복으로 진행합니다: continue; |
| 1127 | if | 조건에 따라 분기합니다: if (visibleShape.Count < 3) |
| 1128 | assignment | 값을 대상에 대입합니다: center = new(visibleShape.Average(at => at.X), visibleShape.Average(at => at.Y)) |
| 1128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(visibleShape.Average(at => at.X), visibleShape.Average(at => at.Y)) |
| 1128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visibleShape.Average(at => at.X) |
| 1128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visibleShape.Average(at => at.Y) |
| 1129 | assignment | 값을 대상에 대입합니다: bounds = At(font) |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsideCell(bounds) |
| 1133 | variable-initializer | 변수의 초기값을 지정합니다: attempt = 0 |
| 1133 | for | 초기화·조건·증감이 있는 반복입니다: for (var attempt = 0; attempt < 24 && !InsideCell(bounds); attempt++) |
| 1135 | assignment | 값을 대상에 대입합니다: font *= .8 |
| 1135 | assignment | 값을 대상에 대입합니다: bounds = At(font) |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Add(new(group.Key, bounds, text, enabled, font, polygon)) |
| 1137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(group.Key, bounds, text, enabled, font, polygon) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCellLabels"]
 N0["L1100 if"]
 M -->|포함| N0
 N1["L1103 if"]
 M -->|포함| N1
 N2["L1104 foreach"]
 M -->|포함| N2
 N3["L1107 if"]
 N2 -->|포함| N3
 N4["L1124 if"]
 N2 -->|포함| N4
 N5["L1127 if"]
 N4 -->|포함| N5
 N6["L1133 for"]
 N2 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `At` · L1121–1122

[Drilling.UI/Views/CManualInspectionMapControl.cs:1121–1122](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1121-L1122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect At(double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| size | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1121 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(center.X - size * (text.Length * .7 + .32) / 2, center.Y - size * .72, size * (text.Length * .7 + .32), size * 1.44) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `InsideCell` · L1131–1132

[Drilling.UI/Views/CManualInspectionMapControl.cs:1131–1132](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1131-L1132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool InsideCell(Rect) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rect | Rect | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1133–1133](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1133-L1133) | InsideCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1131 | viewport.Contains | unresolved | None |
| 1131 | frame.Contains | unresolved | None |
| 1132 | new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All | resolved | bool System.Collections.Generic.IEnumerable<>.All<>(System.Func<, bool>) |
| 1132 | ContainsPolygon | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewport.Contains(rect) |
| 1131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Contains(rect) |
| 1131 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Contains(rect) : new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All(at => ContainsPolygon(polygon, at)) |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All(at => ContainsPolygon(polygon, at)) |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, at) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClipToViewport` · L1141–1163

[Drilling.UI/Views/CManualInspectionMapControl.cs:1141–1163](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1141-L1163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Point> Drilling.UI.Views.CManualInspectionMapControl.ClipToViewport(System.Collections.Generic.IReadOnlyList<Point>, Rect) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Point> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| polygon | System.Collections.Generic.IReadOnlyList<Point> | None | False /  |
| viewport | Rect | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1159 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1143 |
| 1159 | AtX | candidate | OverloadResolutionFailure |
| 1160 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1143 |
| 1160 | AtX | candidate | OverloadResolutionFailure |
| 1161 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1143 |
| 1161 | AtY | candidate | OverloadResolutionFailure |
| 1162 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1143 |
| 1162 | AtY | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)) |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtX(a, b, viewport.Left) |
| 1159 | local-declaration | 지역 변수를 선언합니다: var clipped = Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)); |
| 1159 | variable-initializer | 변수의 초기값을 지정합니다: clipped = Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)) |
| 1160 | assignment | 값을 대상에 대입합니다: clipped = Clip(clipped, p => p.X <= viewport.Right, (a, b) => AtX(a, b, viewport.Right)) |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.X <= viewport.Right, (a, b) => AtX(a, b, viewport.Right)) |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtX(a, b, viewport.Right) |
| 1161 | assignment | 값을 대상에 대입합니다: clipped = Clip(clipped, p => p.Y >= viewport.Top, (a, b) => AtY(a, b, viewport.Top)) |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.Y >= viewport.Top, (a, b) => AtY(a, b, viewport.Top)) |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtY(a, b, viewport.Top) |
| 1162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.Y <= viewport.Bottom, (a, b) => AtY(a, b, viewport.Bottom)) |
| 1162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtY(a, b, viewport.Bottom) |
| 1162 | return | 호출자에게 값 또는 제어를 반환합니다: return Clip(clipped, p => p.Y <= viewport.Bottom, (a, b) => AtY(a, b, viewport.Bottom)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Clip` · L1143–1156

[Drilling.UI/Views/CManualInspectionMapControl.cs:1143–1156](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1143-L1156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Collections.Generic.List<Point> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| input | System.Collections.Generic.IReadOnlyList<Point> | None | False /  |
| inside | System.Func<Point, bool> | None | False /  |
| crossing | System.Func<Point, Point, Point> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1159–1159](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1159-L1159) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1160–1160](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1160-L1160) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1161–1161](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1161-L1161) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1162–1162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1162-L1162) | Clip | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1145 | new List<Point> | resolved | System.Collections.Generic.List<Point>.List() |
| 1150 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1151 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1151 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1151 | crossing | resolved · 동적 구현 선택 가능 | Point System.Func<Point, Point, Point>.Invoke(Point, Point) |
| 1151 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1152 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1152 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1152 | crossing | resolved · 동적 구현 선택 가능 | Point System.Func<Point, Point, Point>.Invoke(Point, Point) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Point>() |
| 1145 | local-declaration | 지역 변수를 선언합니다: var output = new List<Point>(); |
| 1145 | variable-initializer | 변수의 초기값을 지정합니다: output = new List<Point>() |
| 1146 | if | 조건에 따라 분기합니다: if (input.Count == 0) |
| 1146 | return | 호출자에게 값 또는 제어를 반환합니다: return output; |
| 1147 | local-declaration | 지역 변수를 선언합니다: var previous = input[^1]; |
| 1147 | variable-initializer | 변수의 초기값을 지정합니다: previous = input[^1] |
| 1148 | foreach | 컬렉션 요소를 순회합니다: foreach (var current in input) |
| 1150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(current) |
| 1150 | if | 조건에 따라 분기합니다: if (inside(current)) |
| 1151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(previous) |
| 1151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(crossing(previous, current)) |
| 1151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: crossing(previous, current) |
| 1151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(current) |
| 1151 | if | 조건에 따라 분기합니다: if (!inside(previous)) |
| 1152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(previous) |
| 1152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(crossing(previous, current)) |
| 1152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: crossing(previous, current) |
| 1152 | else | 앞 조건이 거짓인 경로입니다: else |
| 1152 | if | 조건에 따라 분기합니다: if (inside(previous)) |
| 1153 | assignment | 값을 대상에 대입합니다: previous = current |
| 1155 | return | 호출자에게 값 또는 제어를 반환합니다: return output; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Clip"]
 N0["L1146 if"]
 M -->|포함| N0
 N1["L1148 foreach"]
 M -->|포함| N1
 N2["L1150 if"]
 N1 -->|포함| N2
 N3["L1151 if"]
 N2 -->|포함| N3
 N4["L1152 else"]
 N2 -->|포함| N4
 N5["L1152 if"]
 N2 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AtX` · L1157–1157

[Drilling.UI/Views/CManualInspectionMapControl.cs:1157–1157](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1157-L1157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point AtX(Point, Point, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| a | Point | None | False /  |
| b | Point | None | False /  |
| x | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1157 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(x, a.Y + (b.Y - a.Y) * (x - a.X) / (b.X - a.X)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AtY` · L1158–1158

[Drilling.UI/Views/CManualInspectionMapControl.cs:1158–1158](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1158-L1158)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point AtY(Point, Point, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| a | Point | None | False /  |
| b | Point | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1158 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(a.X + (b.X - a.X) * (y - a.Y) / (b.Y - a.Y), y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateMeasurementBlink` · L1165–1186

[Drilling.UI/Views/CManualInspectionMapControl.cs:1165–1186](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1165-L1186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L215-L215) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L216-L216) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:311–311](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L311-L311) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1191–1191](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1191-L1191) | UpdateMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1169 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1169 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 1169 | _snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1171 | keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1171 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1171 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1171 | _pointByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1172 | disabledCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1173 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 1174 | _measurementBlinkKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1178 | _measurementBlinkTimer.Stop | unresolved | None |
| 1184 | _measurementBlinkTimer.Start | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1167 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1167 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<string> keys = _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : []; |
| 1167 | variable-initializer | 변수의 초기값을 지정합니다: keys = _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1168 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo) |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled) |
| 1169 | local-declaration | 지역 변수를 선언합니다: var disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet(); |
| 1169 | variable-initializer | 변수의 초기값을 지정합니다: disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1170 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(StringComp |
| 1170 | local-declaration | 지역 변수를 선언합니다: var next = _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet |
| 1170 | variable-initializer | 변수의 초기값을 지정합니다: next = _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(Str |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.TryGetValue(key, out var point) |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(StringComparer.Ordinal) |
| 1172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: disabledCells.Contains(point.CellNo) |
| 1173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 1174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.SetEquals(next) |
| 1174 | local-declaration | 지역 변수를 선언합니다: var changed = !_measurementBlinkKeys.SetEquals(next); |
| 1174 | variable-initializer | 변수의 초기값을 지정합니다: changed = !_measurementBlinkKeys.SetEquals(next) |
| 1175 | assignment | 값을 대상에 대입합니다: _measurementBlinkKeys = next |
| 1176 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; next.Count == 0) |
| 1178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 1179 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = false |
| 1181 | else | 앞 조건이 거짓인 경로입니다: else |
| 1183 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = true |
| 1183 | if | 조건에 따라 분기합니다: if (changed &#124;&#124; !_measurementBlinkTimer.IsEnabled) |
| 1184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Start() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateMeasurementBlink"]
 N0["L1176 if"]
 M -->|포함| N0
 N1["L1181 else"]
 N0 -->|포함| N1
 N2["L1183 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AdvanceMeasurementBlink` · L1188–1194

[Drilling.UI/Views/CManualInspectionMapControl.cs:1188–1194](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1188-L1194)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L195-L195) | AdvanceMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1191 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1165 |
| 1193 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1190 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; !_snapshot.IsBusy &#124;&#124; !_snapshot.IsMeasurementInProgress &#124;&#124; _measurementBlinkKeys.Count == 0) |
| 1191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 1191 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1192 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = !_measurementBlinkVisible |
| 1193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AdvanceMeasurementBlink"]
 N0["L1190 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LocatePoint` · L1197–1204

[Drilling.UI/Views/CManualInspectionMapControl.cs:1197–1204](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1197-L1204)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.LocatePoint(string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Reveal an explicitly verified point. This method neither finds a nearest target nor dispatches an equipment command.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L77-L77) | map.LocatePoint | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L80-L80) | map.LocatePoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1199 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1199 | _pointByKey.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.ContainsKey(string) |
| 1200 | RevealPoint | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1770 |
| 1200 | Focus | unresolved | None |
| 1202 | _locationBlinkTimer.Start | unresolved | None |
| 1203 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.ContainsKey(key) |
| 1199 | if | 조건에 따라 분기합니다: if (!_visibleKeys.Contains(key) &#124;&#124; !_pointByKey.ContainsKey(key) &#124;&#124; _snapshot.CurrentPositionPointKey!=key) |
| 1199 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RevealPoint(key) |
| 1200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1201 | assignment | 값을 대상에 대입합니다: _locatedPointKey=key |
| 1201 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=true |
| 1201 | assignment | 값을 대상에 대입합니다: _locationBlinkTicks=8 |
| 1202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _locationBlinkTimer.Start() |
| 1202 | if | 조건에 따라 분기합니다: if (IsLoaded && IsVisible) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1203 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LocatePoint"]
 N0["L1199 if"]
 M -->|포함| N0
 N1["L1202 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearLocationBlink` · L1206–1210

[Drilling.UI/Views/CManualInspectionMapControl.cs:1206–1210](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1206-L1210)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L216-L216) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L221-L221) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L238-L238) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:305–305](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L305-L305) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1215–1215](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1215-L1215) | ClearLocationBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1208 | _locationBlinkTimer.Stop | unresolved | None |
| 1209 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1208 | assignment | 값을 대상에 대입합니다: _locatedPointKey=null |
| 1208 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=false |
| 1208 | assignment | 값을 대상에 대입합니다: _locationBlinkTicks=0 |
| 1208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _locationBlinkTimer.Stop() |
| 1209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AdvanceLocationBlink` · L1212–1217

[Drilling.UI/Views/CManualInspectionMapControl.cs:1212–1217](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1212-L1217)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L198-L198) | AdvanceLocationBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1215 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1206 |
| 1216 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1214 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; _locatedPointKey is null &#124;&#124; --_locationBlinkTicks<=0) |
| 1215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 1215 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1216 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=!_locationBlinkVisible |
| 1216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AdvanceLocationBlink"]
 N0["L1214 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawMeasurementBlink` · L1219–1243

[Drilling.UI/Views/CManualInspectionMapControl.cs:1219–1243](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1219-L1243)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.DrawMeasurementBlink(DrawingContext, Rect) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| viewport | Rect | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:961–961](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L961-L961) | DrawMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1224 | _measurementBlinkKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1226 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1246 |
| 1227 | bounds.IntersectsWith | unresolved | None |
| 1228 | _overviewPolygons.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Point[]>.TryGetValue(string, out Point[]) |
| 1228 | shape.Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 1228 | shape.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 1230 | Math.Min | candidate | OverloadResolutionFailure |
| 1231 | Math.Min | candidate | OverloadResolutionFailure |
| 1232 | new Pen | unresolved | None |
| 1232 | Math.Min | candidate | OverloadResolutionFailure |
| 1233 | new Pen | unresolved | None |
| 1233 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1233 | Math.Min | candidate | OverloadResolutionFailure |
| 1235 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1235 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1237 | context.DrawRectangle | unresolved | None |
| 1237 | context.DrawRectangle | unresolved | None |
| 1238 | new Point | unresolved | None |
| 1239 | Math.Min | candidate | OverloadResolutionFailure |
| 1240 | context.DrawLine | unresolved | None |
| 1240 | new Vector | unresolved | None |
| 1240 | new Vector | unresolved | None |
| 1241 | context.DrawLine | unresolved | None |
| 1241 | new Vector | unresolved | None |
| 1241 | new Vector | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1221 | if | 조건에 따라 분기합니다: if (!_measurementBlinkVisible && !_locationBlinkVisible) |
| 1221 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1222 | foreach | 컬렉션 요소를 순회합니다: foreach (var slot in _slots) |
| 1224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.Contains(slot.Point.Key) |
| 1224 | local-declaration | 지역 변수를 선언합니다: var measuring=_measurementBlinkVisible && _measurementBlinkKeys.Contains(slot.Point.Key); |
| 1224 | variable-initializer | 변수의 초기값을 지정합니다: measuring=_measurementBlinkVisible && _measurementBlinkKeys.Contains(slot.Point.Key) |
| 1225 | continue | 다음 반복으로 진행합니다: continue; |
| 1225 | if | 조건에 따라 분기합니다: if (!measuring && !(_locationBlinkVisible && slot.Point.Key==_locatedPointKey)) |
| 1226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 1226 | local-declaration | 지역 변수를 선언합니다: var bounds = Screen(slot.Bounds); |
| 1226 | variable-initializer | 변수의 초기값을 지정합니다: bounds = Screen(slot.Bounds) |
| 1227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.IntersectsWith(viewport) |
| 1227 | continue | 다음 반복으로 진행합니다: continue; |
| 1227 | if | 조건에 따라 분기합니다: if (!bounds.IntersectsWith(viewport)) |
| 1228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) |
| 1228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shape.Select(Screen).ToArray() |
| 1228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shape.Select(Screen) |
| 1228 | conditional-expression | 조건에 따라 결과식을 선택합니다: _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null |
| 1228 | local-declaration | 지역 변수를 선언합니다: var polygon = _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null; |
| 1228 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(bounds.Width, bounds.Height) |
| 1230 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1230 | local-declaration | 지역 변수를 선언합니다: var extent = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length); |
| 1230 | variable-initializer | 변수의 초기값을 지정합니다: extent = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(Brushes.Black, Math.Min(4, extent * .12)) |
| 1232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(4, extent * .12) |
| 1232 | local-declaration | 지역 변수를 선언합니다: var dark = new Pen(Brushes.Black, Math.Min(4, extent * .12)); |
| 1232 | variable-initializer | 변수의 초기값을 지정합니다: dark = new Pen(Brushes.Black, Math.Min(4, extent * .12)) |
| 1233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)) |
| 1233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5") |
| 1233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(2, extent * .06) |
| 1233 | conditional-expression | 조건에 따라 결과식을 선택합니다: measuring?"#FFFFD54F":"#FF27C9D5" |
| 1233 | local-declaration | 지역 변수를 선언합니다: var bright = new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)); |
| 1233 | variable-initializer | 변수의 초기값을 지정합니다: bright = new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)) |
| 1234 | if | 조건에 따라 분기합니다: if (polygon is not null) |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, polygon, null, dark) |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, polygon, null, bright) |
| 1236 | else | 앞 조건이 거짓인 경로입니다: else |
| 1237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, dark, bounds) |
| 1237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, bright, bounds) |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2) |
| 1238 | local-declaration | 지역 변수를 선언합니다: var centre = new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2); |
| 1238 | variable-initializer | 변수의 초기값을 지정합니다: centre = new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2) |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(12, extent * .15) |
| 1239 | local-declaration | 지역 변수를 선언합니다: var length = Math.Min(12, extent * .15); |
| 1239 | variable-initializer | 변수의 초기값을 지정합니다: length = Math.Min(12, extent * .15) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(bright, centre - new Vector(length, 0), centre + new Vector(length, 0)) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(length, 0) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(length, 0) |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(bright, centre - new Vector(0, length), centre + new Vector(0, length)) |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, length) |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, length) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawMeasurementBlink"]
 N0["L1221 if"]
 M -->|포함| N0
 N1["L1222 foreach"]
 M -->|포함| N1
 N2["L1225 if"]
 N1 -->|포함| N2
 N3["L1227 if"]
 N1 -->|포함| N3
 N4["L1234 if"]
 N1 -->|포함| N4
 N5["L1236 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Screen` · L1245–1245

[Drilling.UI/Views/CManualInspectionMapControl.cs:1245–1245](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1245-L1245)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Drilling.UI.Views.CManualInspectionMapControl.Screen(Point) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Point | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1245 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.X * _zoom + _pan.X, point.Y * _zoom + _pan.Y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Screen` · L1246–1246

[Drilling.UI/Views/CManualInspectionMapControl.cs:1246–1246](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1246-L1246)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rect | Rect | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:801–801](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L801-L801) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:805–805](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L805-L805) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:825–825](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L825-L825) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:844–844](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L844-L844) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1106–1106](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1106-L1106) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1226–1226](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1226-L1226) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1339–1339](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1339-L1339) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1362–1362](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1362-L1362) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1775–1775](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1775-L1775) | Screen | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1246 | new | unresolved | None |
| 1246 | Screen | candidate | OverloadResolutionFailure |
| 1246 | new Size | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Screen(rect.TopLeft), new Size(rect.Width * _zoom, rect.Height * _zoom)) |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(rect.TopLeft) |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(rect.Width * _zoom, rect.Height * _zoom) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Inset` · L1247–1251

[Drilling.UI/Views/CManualInspectionMapControl.cs:1247–1251](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1247-L1251)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rect | Rect | None | False /  |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:879–879](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L879-L879) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:908–908](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L908-L908) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:908–908](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L908-L908) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1016–1016](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1016-L1016) | Inset | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1249 | Math.Min | candidate | OverloadResolutionFailure |
| 1249 | Math.Max | candidate | OverloadResolutionFailure |
| 1249 | Math.Min | candidate | OverloadResolutionFailure |
| 1250 | new Rect | unresolved | None |
| 1250 | Math.Max | candidate | OverloadResolutionFailure |
| 1250 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)) |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1) |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(rect.Width, rect.Height) |
| 1249 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)); |
| 1249 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)) |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(rect.Left + inset, rect.Top + inset, Math.Max(.1, rect.Width - inset * 2), Math.Max(.1, rect.Height - inset * 2)) |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, rect.Width - inset * 2) |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, rect.Height - inset * 2) |
| 1250 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(rect.Left + inset, rect.Top + inset, Math.Max(.1, rect.Width - inset * 2), Math.Max(.1, rect.Height - inset * 2)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectionOutlineMetrics` · L1253–1264

[Drilling.UI/Views/CManualInspectionMapControl.cs:1253–1264](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1253-L1264)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double Inset, double OuterThickness, double AccentThickness) Drilling.UI.Views.CManualInspectionMapControl.SelectionOutlineMetrics(double, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | (double Inset, double OuterThickness, double AccentThickness) |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| minimum | double | None | False /  |
| strongOutline | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1256 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1256 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1258 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1258 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1259 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1259 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1261 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1261 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1262 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1262 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.4, Math.Max(.05, minimum * .18)) |
| 1256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, minimum * .18) |
| 1256 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(1.4, Math.Max(.05, minimum * .18)); |
| 1256 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(1.4, Math.Max(.05, minimum * .18)) |
| 1257 | conditional-expression | 조건에 따라 결과식을 선택합니다: strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1257 | local-declaration | 지역 변수를 선언합니다: var outer = strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)); |
| 1257 | variable-initializer | 변수의 초기값을 지정합니다: outer = strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(3.8, Math.Max(.7, minimum * .62)) |
| 1258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.7, minimum * .62) |
| 1259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.6, minimum * .42) |
| 1260 | conditional-expression | 조건에 따라 결과식을 선택합니다: strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1260 | local-declaration | 지역 변수를 선언합니다: var accent = strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)); |
| 1260 | variable-initializer | 변수의 초기값을 지정합니다: accent = strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.8, Math.Max(.55, minimum * .3)) |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.55, minimum * .3) |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.45, minimum * .22) |
| 1263 | return | 호출자에게 값 또는 제어를 반환합니다: return (inset, outer, accent); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InsetPolygon` · L1265–1272

[Drilling.UI/Views/CManualInspectionMapControl.cs:1265–1272](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1265-L1272)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Point[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| polygon | Point[] | None | False /  |
| inset | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:885–885](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L885-L885) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:891–891](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L891-L891) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:905–905](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L905-L905) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:906–906](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L906-L906) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1010–1010](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1010-L1010) | InsetPolygon | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1268 | Math.Min | candidate | OverloadResolutionFailure |
| 1268 | Math.Max | candidate | OverloadResolutionFailure |
| 1268 | Math.Max | candidate | OverloadResolutionFailure |
| 1269 | Math.Min | candidate | OverloadResolutionFailure |
| 1269 | Math.Max | candidate | OverloadResolutionFailure |
| 1269 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1267 | local-declaration | 지역 변수를 선언합니다: var a = polygon[0]; |
| 1267 | local-declaration | 지역 변수를 선언합니다: var u = polygon[1] - a; |
| 1267 | local-declaration | 지역 변수를 선언합니다: var v = polygon[3] - a; |
| 1267 | variable-initializer | 변수의 초기값을 지정합니다: a = polygon[0] |
| 1267 | variable-initializer | 변수의 초기값을 지정합니다: u = polygon[1] - a |
| 1267 | variable-initializer | 변수의 초기값을 지정합니다: v = polygon[3] - a |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))) |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, inset / Math.Max(.000001, u.Length)) |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, u.Length) |
| 1268 | local-declaration | 지역 변수를 선언합니다: var du = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))); |
| 1268 | variable-initializer | 변수의 초기값을 지정합니다: du = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))) |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))) |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, inset / Math.Max(.000001, v.Length)) |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, v.Length) |
| 1269 | local-declaration | 지역 변수를 선언합니다: var dv = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))); |
| 1269 | variable-initializer | 변수의 초기값을 지정합니다: dv = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))) |
| 1270 | return | 호출자에게 값 또는 제어를 반환합니다: return [a + u * du + v * dv, a + u * (1 - du) + v * dv, a + u * (1 - du) + v * (1 - dv), a + u * du + v * (1 - dv)]; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PolygonGeometry` · L1273–1279

[Drilling.UI/Views/CManualInspectionMapControl.cs:1273–1279](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1273-L1279)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | StreamGeometry |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| polygon | Point[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:862–862](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L862-L862) | PolygonGeometry | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:942–942](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L942-L942) | PolygonGeometry | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1284–1284](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1284-L1284) | PolygonGeometry | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1275 | new StreamGeometry | unresolved | None |
| 1276 | geometry.Open | unresolved | None |
| 1277 | drawing.BeginFigure | unresolved | None |
| 1277 | drawing.LineTo | unresolved | None |
| 1278 | geometry.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 1275 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 1275 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 1276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 1276 | variable-initializer | 변수의 초기값을 지정합니다: drawing = geometry.Open() |
| 1276 | using | 자원 사용과 정리 범위를 지정합니다: using (var drawing = geometry.Open()) |
| 1277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.BeginFigure(polygon[0], true, true) |
| 1277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(polygon[i], true, false) |
| 1277 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 1; i < polygon.Length; i++) |
| 1277 | variable-initializer | 변수의 초기값을 지정합니다: i = 1 |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 1278 | return | 호출자에게 값 또는 제어를 반환합니다: return geometry; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PolygonGeometry"]
 N0["L1276 using"]
 M -->|포함| N0
 N1["L1277 for"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawPolygon` · L1280–1285

[Drilling.UI/Views/CManualInspectionMapControl.cs:1280–1285](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1280-L1285)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.DrawPolygon(DrawingContext, Point[], Brush?, Pen?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| polygon | Point[] | None | False /  |
| fill | Brush? | None | False /  |
| outline | Pen? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1282 | AxisAligned | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1286 |
| 1283 | context.DrawRectangle | unresolved | None |
| 1283 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:783 |
| 1284 | context.DrawGeometry | unresolved | None |
| 1284 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1273 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisAligned(polygon) |
| 1282 | if | 조건에 따라 분기합니다: if (AxisAligned(polygon)) |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(fill, outline, Bounds(polygon)) |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(polygon) |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(fill, outline, PolygonGeometry(polygon)) |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PolygonGeometry(polygon) |
| 1284 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawPolygon"]
 N0["L1282 if"]
 M -->|포함| N0
 N1["L1284 else"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisAligned` · L1286–1287

[Drilling.UI/Views/CManualInspectionMapControl.cs:1286–1287](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1286-L1287)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| polygon | Point[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:849–849](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L849-L849) | AxisAligned | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1282–1282](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1282-L1282) | AxisAligned | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1286 | Math.Abs | candidate | OverloadResolutionFailure |
| 1286 | Math.Abs | candidate | OverloadResolutionFailure |
| 1287 | Math.Abs | candidate | OverloadResolutionFailure |
| 1287 | Math.Abs | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].Y - polygon[1].Y) |
| 1286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].X - polygon[3].X) |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].X - polygon[1].X) |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].Y - polygon[3].Y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ContainsPolygon` · L1288–1298

[Drilling.UI/Views/CManualInspectionMapControl.cs:1288–1298](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1288-L1298)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| polygon | Point[] | None | False /  |
| at | Point | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1328–1328](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1328-L1328) | ContainsPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1338–1338](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1338-L1338) | ContainsPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1354–1354](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1354-L1354) | ContainsPolygon | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1290 | local-declaration | 지역 변수를 선언합니다: var positive = false; |
| 1290 | local-declaration | 지역 변수를 선언합니다: var negative = false; |
| 1290 | variable-initializer | 변수의 초기값을 지정합니다: positive = false |
| 1290 | variable-initializer | 변수의 초기값을 지정합니다: negative = false |
| 1291 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 1291 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < polygon.Length; i++) |
| 1293 | local-declaration | 지역 변수를 선언합니다: var a = polygon[i]; |
| 1293 | local-declaration | 지역 변수를 선언합니다: var b = polygon[(i + 1) % polygon.Length]; |
| 1293 | variable-initializer | 변수의 초기값을 지정합니다: a = polygon[i] |
| 1293 | variable-initializer | 변수의 초기값을 지정합니다: b = polygon[(i + 1) % polygon.Length] |
| 1294 | local-declaration | 지역 변수를 선언합니다: var cross = (b.X - a.X) * (at.Y - a.Y) - (b.Y - a.Y) * (at.X - a.X); |
| 1294 | variable-initializer | 변수의 초기값을 지정합니다: cross = (b.X - a.X) * (at.Y - a.Y) - (b.Y - a.Y) * (at.X - a.X) |
| 1295 | assignment | 값을 대상에 대입합니다: positive &#124;= cross > .000001 |
| 1295 | assignment | 값을 대상에 대입합니다: negative &#124;= cross < -.000001 |
| 1297 | return | 호출자에게 값 또는 제어를 반환합니다: return !(positive && negative); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ContainsPolygon"]
 N0["L1291 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TileTextBrush` · L1299–1305

[Drilling.UI/Views/CManualInspectionMapControl.cs:1299–1305](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1299-L1305)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| fill | Brush | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:859–859](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L859-L859) | TileTextBrush | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1004–1004](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1004-L1004) | TileTextBrush | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1303 | Linear | candidate | OverloadResolutionFailure |
| 1303 | Linear | candidate | OverloadResolutionFailure |
| 1303 | Linear | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1301 | if | 조건에 따라 분기합니다: if (fill is not SolidColorBrush solid) |
| 1301 | return | 호출자에게 값 또는 제어를 반환합니다: return Brushes.Black; |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.R) |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.G) |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.B) |
| 1303 | local-declaration | 지역 변수를 선언합니다: var luminance = .2126 * Linear(solid.Color.R) + .7152 * Linear(solid.Color.G) + .0722 * Linear(solid.Color.B); |
| 1303 | variable-initializer | 변수의 초기값을 지정합니다: luminance = .2126 * Linear(solid.Color.R) + .7152 * Linear(solid.Color.G) + .0722 * Linear(solid.Color.B) |
| 1304 | conditional-expression | 조건에 따라 결과식을 선택합니다: (luminance + .05) / .05 >= 1.05 / (luminance + .05) ? Brushes.Black : Brushes.White |
| 1304 | return | 호출자에게 값 또는 제어를 반환합니다: return (luminance + .05) / .05 >= 1.05 / (luminance + .05) ? Brushes.Black : Brushes.White; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TileTextBrush"]
 N0["L1301 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Linear` · L1302–1302

[Drilling.UI/Views/CManualInspectionMapControl.cs:1302–1302](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1302-L1302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Linear(byte) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| channel | byte | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1302 | Math.Pow | resolved | double System.Math.Pow(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Pow((value + .055) / 1.055, 2.4) |
| 1302 | conditional-expression | 조건에 따라 결과식을 선택합니다: value <= .04045 ? value / 12.92 : Math.Pow((value + .055) / 1.055, 2.4) |
| 1302 | local-declaration | 지역 변수를 선언합니다: var value = channel / 255d; |
| 1302 | return | 호출자에게 값 또는 제어를 반환합니다: return value <= .04045 ? value / 12.92 : Math.Pow((value + .055) / 1.055, 2.4); |
| 1302 | variable-initializer | 변수의 초기값을 지정합니다: value = channel / 255d |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddHit` · L1306–1319

[Drilling.UI/Views/CManualInspectionMapControl.cs:1306–1319](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1306-L1319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.AddHit(Drilling.UI.Views.CManualInspectionUiPoint, Rect, Rect, Point[]?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| rect | Rect | None | False /  |
| viewport | Rect | None | False /  |
| polygon | Point[]? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:933–933](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L933-L933) | AddHit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1308 | _hits.Add | resolved | void System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)>.Add((Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)) |
| 1310 | _hitPolygons.Add | resolved | void System.Collections.Generic.List<Point[]?>.Add(Point[]?) |
| 1311 | Rect.Intersect | unresolved | None |
| 1316 | _hitBuckets.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.TryGetValue((int X, int Y), out System.Collections.Generic.List<int>) |
| 1317 | bucket.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Add((point, rect)) |
| 1308 | local-declaration | 지역 변수를 선언합니다: var index = _hits.Count; |
| 1308 | variable-initializer | 변수의 초기값을 지정합니다: index = _hits.Count |
| 1309 | assignment | 값을 대상에 대입합니다: _hitByKey[point.Key] = index |
| 1310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitPolygons.Add(polygon) |
| 1311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rect.Intersect(rect, viewport) |
| 1311 | local-declaration | 지역 변수를 선언합니다: var clipped = Rect.Intersect(rect, viewport); |
| 1311 | variable-initializer | 변수의 초기값을 지정합니다: clipped = Rect.Intersect(rect, viewport) |
| 1312 | if | 조건에 따라 분기합니다: if (clipped.IsEmpty) |
| 1312 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1313 | variable-initializer | 변수의 초기값을 지정합니다: y = (int)(clipped.Top / 32) |
| 1313 | for | 초기화·조건·증감이 있는 반복입니다: for (var y = (int)(clipped.Top / 32); y <= (int)(clipped.Bottom / 32); y++) |
| 1314 | variable-initializer | 변수의 초기값을 지정합니다: x = (int)(clipped.Left / 32) |
| 1314 | for | 초기화·조건·증감이 있는 반복입니다: for (var x = (int)(clipped.Left / 32); x <= (int)(clipped.Right / 32); x++) |
| 1316 | assignment | 값을 대상에 대입합니다: _hitBuckets[(x, y)] = bucket = [] |
| 1316 | assignment | 값을 대상에 대입합니다: bucket = [] |
| 1316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.TryGetValue((x, y), out var bucket) |
| 1316 | if | 조건에 따라 분기합니다: if (!_hitBuckets.TryGetValue((x, y), out var bucket)) |
| 1317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.Add(index) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddHit"]
 N0["L1312 if"]
 M -->|포함| N0
 N1["L1313 for"]
 M -->|포함| N1
 N2["L1314 for"]
 N1 -->|포함| N2
 N3["L1316 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Hit` · L1320–1331

[Drilling.UI/Views/CManualInspectionMapControl.cs:1320–1331](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1320-L1331)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Point | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1398–1398](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1398-L1398) | Hit | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1543–1543](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1543-L1543) | Hit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1322 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1322 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1323 | HitAllCells | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1360 |
| 1324 | _hitBuckets.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.TryGetValue((int X, int Y), out System.Collections.Generic.List<int>) |
| 1328 | _hits[index].Bounds.Contains | unresolved | None |
| 1328 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1288 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.X) |
| 1322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.Y) |
| 1322 | if | 조건에 따라 분기합니다: if (!double.IsFinite(point.X) &#124;&#124; !double.IsFinite(point.Y) &#124;&#124; point.X < 0 &#124;&#124; point.Y < 0 &#124;&#124; point.X > ActualWidth &#124;&#124; point.Y > ActualHeight) |
| 1322 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(point) |
| 1323 | if | 조건에 따라 분기합니다: if (HitAllCells(point)) |
| 1323 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.TryGetValue(((int)(point.X / 32), (int)(point.Y / 32)), out var bucket) |
| 1324 | if | 조건에 따라 분기합니다: if (!_hitBuckets.TryGetValue(((int)(point.X / 32), (int)(point.Y / 32)), out var bucket)) |
| 1324 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1325 | variable-initializer | 변수의 초기값을 지정합니다: i = bucket.Count - 1 |
| 1325 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = bucket.Count - 1; i >= 0; i--) |
| 1327 | local-declaration | 지역 변수를 선언합니다: var index = bucket[i]; |
| 1327 | variable-initializer | 변수의 초기값을 지정합니다: index = bucket[i] |
| 1328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits[index].Bounds.Contains(point) |
| 1328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, point) |
| 1328 | if | 조건에 따라 분기합니다: if (_hits[index].Bounds.Contains(point) && (_hitPolygons[index] is not { } polygon &#124;&#124; ContainsPolygon(polygon, point))) |
| 1328 | return | 호출자에게 값 또는 제어를 반환합니다: return _hits[index].Point; |
| 1330 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Hit"]
 N0["L1322 if"]
 M -->|포함| N0
 N1["L1323 if"]
 M -->|포함| N1
 N2["L1324 if"]
 M -->|포함| N2
 N3["L1325 for"]
 M -->|포함| N3
 N4["L1328 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitCell` · L1333–1341

[Drilling.UI/Views/CManualInspectionMapControl.cs:1333–1341](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1333-L1341)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| at | Point | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1349–1349](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1349-L1349) | HitCell | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1367–1367](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1367-L1367) | HitCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1337 | _cellLabels[i].Bounds.Contains | unresolved | None |
| 1338 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1288 |
| 1339 | Screen(_cellHeaders[i].Header).Contains | unresolved | None |
| 1339 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1246 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1335 | if | 조건에 따라 분기합니다: if (_showCellOverview) |
| 1336 | variable-initializer | 변수의 초기값을 지정합니다: i = _cellLabels.Count - 1 |
| 1336 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = _cellLabels.Count - 1; i >= 0; i--) |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels[i].Bounds.Contains(at) |
| 1337 | if | 조건에 따라 분기합니다: if (_cellLabels[i].Bounds.Contains(at) && (_cellLabels[i].CellPolygon is not { } polygon &#124;&#124; ContainsPolygon(polygon, at))) |
| 1338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, at) |
| 1338 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellLabels[i].CellNo; |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_cellHeaders[i].Header).Contains(at) |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_cellHeaders[i].Header) |
| 1339 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = _cellHeaders.Count - 1; i >= 0; i--) |
| 1339 | if | 조건에 따라 분기합니다: if (Screen(_cellHeaders[i].Header).Contains(at)) |
| 1339 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellHeaders[i].CellNo; |
| 1339 | variable-initializer | 변수의 초기값을 지정합니다: i = _cellHeaders.Count - 1 |
| 1340 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HitCell"]
 N0["L1335 if"]
 M -->|포함| N0
 N1["L1336 for"]
 N0 -->|포함| N1
 N2["L1337 if"]
 N1 -->|포함| N2
 N3["L1339 for"]
 M -->|포함| N3
 N4["L1339 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitOverviewCell` · L1342–1359

[Drilling.UI/Views/CManualInspectionMapControl.cs:1342–1359](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1342-L1359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| at | Point | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1418–1418](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1418-L1418) | HitOverviewCell | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1539–1539](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1539-L1539) | HitOverviewCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1344 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1344 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1346 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:378 |
| 1349 | HitCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1333 |
| 1350 | new Point | unresolved | None |
| 1354 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1288 |
| 1355 | _frames[i].Bounds.Contains | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1344 | if | 조건에 따라 분기합니다: if (!_showCellOverview &#124;&#124; !double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y) &#124;&#124; at.X<0 &#124;&#124; at.Y<0 &#124;&#124; at.X>ActualWidth &#124;&#124; at.Y>ActualHeight) |
| 1345 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1349 | if | 조건에 따라 분기합니다: if (HitCell(at) is int headerCell) |
| 1349 | return | 호출자에게 값 또는 제어를 반환합니다: return headerCell; |
| 1350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom) |
| 1350 | local-declaration | 지역 변수를 선언합니다: var modelAt=new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom); |
| 1350 | variable-initializer | 변수의 초기값을 지정합니다: modelAt=new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom) |
| 1351 | variable-initializer | 변수의 초기값을 지정합니다: i=_frames.Count-1 |
| 1351 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=_frames.Count-1; i>=0; i--) |
| 1353 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt) |
| 1353 | local-declaration | 지역 변수를 선언합니다: var inside=_hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt); |
| 1353 | variable-initializer | 변수의 초기값을 지정합니다: inside=_hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt) |
| 1354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(_overviewFrames[i],modelAt) |
| 1355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames[i].Bounds.Contains(modelAt) |
| 1356 | if | 조건에 따라 분기합니다: if (inside) |
| 1356 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellHeaders[i].CellNo; |
| 1358 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HitOverviewCell"]
 N0["L1344 if"]
 M -->|포함| N0
 N1["L1349 if"]
 M -->|포함| N1
 N2["L1351 for"]
 M -->|포함| N2
 N3["L1356 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitAllCells` · L1360–1362

[Drilling.UI/Views/CManualInspectionMapControl.cs:1360–1362](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1360-L1362)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| at | Point | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1323–1323](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1323-L1323) | HitAllCells | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1365–1365](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1365-L1365) | HitAllCells | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1361 | _allCellsButton.Contains | unresolved | None |
| 1362 | _cellHeaders.Any | resolved | bool System.Collections.Generic.IEnumerable<(int CellNo, Rect Header, Rect AllCells)>.Any<(int CellNo, Rect Header, Rect AllCells)>(System.Func<(int CellNo, Rect Header, Rect AllCells), bool>) |
| 1362 | Screen(header.AllCells).Contains | unresolved | None |
| 1362 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1246 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _allCellsButton.Contains(at) |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Any(header => !header.AllCells.IsEmpty && Screen(header.AllCells).Contains(at)) |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(header.AllCells).Contains(at) |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(header.AllCells) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ActivateCellHeader` · L1363–1379

[Drilling.UI/Views/CManualInspectionMapControl.cs:1363–1379](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1363-L1379)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ActivateCellHeader(Point, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| at | Point | None | False /  |
| control | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1365 | HitAllCells | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1360 |
| 1366 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |
| 1366 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 1367 | HitCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1333 |
| 1368 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |
| 1369 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<int>.Invoke(object?, int) |
| 1372 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1373 | _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1373 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1374 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1374 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1374 | points.Select(point => point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1374 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1375 | points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1375 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1376 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(at) |
| 1365 | if | 조건에 따라 분기합니다: if (HitAllCells(at)) |
| 1366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 1366 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1367 | if | 조건에 따라 분기합니다: if (cell is null) |
| 1367 | local-declaration | 지역 변수를 선언합니다: var cell = HitCell(at); |
| 1367 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1367 | variable-initializer | 변수의 초기값을 지정합니다: cell = HitCell(at) |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, cell.Value) |
| 1369 | if | 조건에 따라 분기합니다: if (_showCellOverview &#124;&#124; !control) |
| 1370 | else | 앞 조건이 거짓인 경로입니다: else |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value) |
| 1372 | local-declaration | 지역 변수를 선언합니다: var enabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value)?.Enabled != false; |
| 1372 | variable-initializer | 변수의 초기값을 지정합니다: enabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value)?.Enabled != false |
| 1373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray() |
| 1373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled) |
| 1373 | local-declaration | 지역 변수를 선언합니다: var points = _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray(); |
| 1373 | variable-initializer | 변수의 초기값을 지정합니다: points = _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray() |
| 1374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToArray() |
| 1374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 1374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(points.Select(point => point.Key).ToArray(), points[0].Key, additive: true, toggle: points.All(point => _selected.Contains(point.Key)))) |
| 1374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points.Select(point => point.Key).ToArray(), points[0].Key, additive: true, toggle: points.All(point => _selected.Contains(point.Key))) |
| 1374 | if | 조건에 따라 분기합니다: if (points.Length > 0) |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.All(point => _selected.Contains(point.Key)) |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke($"셀 {cell.Value}에는 선택할 측정 대상이 없습니다.") |
| 1376 | else | 앞 조건이 거짓인 경로입니다: else |
| 1378 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ActivateCellHeader"]
 N0["L1365 if"]
 M -->|포함| N0
 N1["L1367 if"]
 M -->|포함| N1
 N2["L1369 if"]
 M -->|포함| N2
 N3["L1370 else"]
 N2 -->|포함| N3
 N4["L1374 if"]
 N3 -->|포함| N4
 N5["L1376 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeftButtonDown` · L1381–1389

[Drilling.UI/Views/CManualInspectionMapControl.cs:1381–1389](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1381-L1389)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeftButtonDown(MouseButtonEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | MouseButtonEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1383 | base.OnMouseLeftButtonDown | unresolved | None |
| 1385 | Focus | unresolved | None |
| 1386 | BeginPointerGesture | candidate | OverloadResolutionFailure |
| 1386 | e.GetPosition | unresolved | None |
| 1387 | CaptureMouse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeftButtonDown(e) |
| 1384 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1384 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1384 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1385 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginPointerGesture(e.GetPosition(this),Keyboard.Modifiers,e.ClickCount) |
| 1386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CaptureMouse() |
| 1387 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1388 | assignment | 값을 대상에 대입합니다: e.Handled=true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeftButtonDown"]
 N0["L1384 if"]
 M -->|포함| N0
 N1["L1387 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginPointerGesture` · L1391–1421

[Drilling.UI/Views/CManualInspectionMapControl.cs:1391–1421](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1391-L1421)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.BeginPointerGesture(Point, ModifierKeys, int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| at | Point | None | False /  |
| modifiers | ModifierKeys | None | False /  |
| clickCount | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1393 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1393 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1394 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |
| 1398 | Hit | resolved | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1320 |
| 1400 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1446 |
| 1403 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1403 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1404 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1404 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1408 | TryResetOnDoubleClick | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryResetOnDoubleClick(int) · Drilling.UI/Views/CManualInspectionMapControl.cs:1423 |
| 1409 | modifiers.HasFlag | unresolved | None |
| 1412 | ActivateCellHeader | candidate | OverloadResolutionFailure |
| 1412 | modifiers.HasFlag | unresolved | None |
| 1413 | RememberSelectionBeforeClick | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() · Drilling.UI/Views/CManualInspectionMapControl.cs:1434 |
| 1416 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1446 |
| 1417 | modifiers.HasFlag | unresolved | None |
| 1418 | HitOverviewCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1342 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1393 | if | 조건에 따라 분기합니다: if (!double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y)) |
| 1393 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1394 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1395 | local-declaration | 지역 변수를 선언합니다: var followedOverviewClick = clickCount >= 2 && _previousPressWasOverview; |
| 1395 | variable-initializer | 변수의 초기값을 지정합니다: followedOverviewClick = clickCount >= 2 && _previousPressWasOverview |
| 1396 | assignment | 값을 대상에 대입합니다: _previousPressWasOverview = _showCellOverview |
| 1397 | if | 조건에 따라 분기합니다: if (clickCount == 2 && !followedOverviewClick && !_showCellOverview && !IsPanTool && modifiers == ModifierKeys.None && Hit(at) is { IsMasked: false } inputPoint) |
| 1398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(at) |
| 1400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1401 | if | 조건에 따라 분기합니다: if (!_snapshot.IsBusy && !_snapshot.IsOffsetEditPending) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([inputPoint.Key], inputPoint.Key)) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([inputPoint.Key], inputPoint.Key) |
| 1404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [inputPoint.Key], _snapshot.Version)) |
| 1404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [inputPoint.Key], _snapshot.Version) |
| 1406 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryResetOnDoubleClick(clickCount) |
| 1408 | if | 조건에 따라 분기합니다: if (TryResetOnDoubleClick(clickCount)) |
| 1408 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Alt) |
| 1409 | local-declaration | 지역 변수를 선언합니다: var pan=IsPanTool &#124;&#124; modifiers.HasFlag(ModifierKeys.Alt); |
| 1409 | variable-initializer | 변수의 초기값을 지정합니다: pan=IsPanTool &#124;&#124; modifiers.HasFlag(ModifierKeys.Alt) |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActivateCellHeader(at,modifiers.HasFlag(ModifierKeys.Control)) |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1412 | if | 조건에 따라 분기합니다: if (!pan && !_showCellOverview && ActivateCellHeader(at,modifiers.HasFlag(ModifierKeys.Control))) |
| 1412 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RememberSelectionBeforeClick() |
| 1414 | assignment | 값을 대상에 대입합니다: _gesture = true |
| 1414 | assignment | 값을 대상에 대입합니다: _moved = false |
| 1415 | assignment | 값을 대상에 대입합니다: _panning = pan |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1416 | if | 조건에 따라 분기합니다: if (_panning) |
| 1417 | assignment | 값을 대상에 대입합니다: _additive = modifiers.HasFlag(ModifierKeys.Control) |
| 1417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1418 | assignment | 값을 대상에 대입합니다: _overviewClickCell=!pan?HitOverviewCell(at):null |
| 1418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(at) |
| 1418 | conditional-expression | 조건에 따라 결과식을 선택합니다: !pan?HitOverviewCell(at):null |
| 1419 | assignment | 값을 대상에 대입합니다: _start = _last = at |
| 1419 | assignment | 값을 대상에 대입합니다: _last = at |
| 1419 | assignment | 값을 대상에 대입합니다: _startPan = _pan |
| 1420 | assignment | 값을 대상에 대입합니다: Cursor = _panning ? Cursors.ScrollAll : Cursors.Cross |
| 1420 | conditional-expression | 조건에 따라 결과식을 선택합니다: _panning ? Cursors.ScrollAll : Cursors.Cross |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BeginPointerGesture"]
 N0["L1393 if"]
 M -->|포함| N0
 N1["L1394 if"]
 M -->|포함| N1
 N2["L1397 if"]
 M -->|포함| N2
 N3["L1401 if"]
 N2 -->|포함| N3
 N4["L1408 if"]
 M -->|포함| N4
 N5["L1412 if"]
 M -->|포함| N5
 N6["L1416 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryResetOnDoubleClick` · L1423–1432

[Drilling.UI/Views/CManualInspectionMapControl.cs:1423–1432](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1423-L1432)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.TryResetOnDoubleClick(int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| clickCount | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1408–1408](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1408-L1408) | TryResetOnDoubleClick | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1428 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1446 |
| 1429 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1430 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1430 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1431 | ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:335 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1425 | if | 조건에 따라 분기합니다: if (clickCount < 2) |
| 1425 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1426 | conditional-expression | 조건에 따라 결과식을 선택합니다: _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null |
| 1426 | local-declaration | 지역 변수를 선언합니다: var before = _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null; |
| 1426 | variable-initializer | 변수의 초기값을 지정합니다: before = _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(before.Keys) |
| 1429 | if | 조건에 따라 분기합니다: if (before is not null && (!_selected.SetEquals(before.Keys) &#124;&#124; _focusKey != before.FocusKey)) |
| 1430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(before.Keys, before.FocusKey, clearFocus: before.FocusKey is null)) |
| 1430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(before.Keys, before.FocusKey, clearFocus: before.FocusKey is null) |
| 1431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetView() |
| 1431 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryResetOnDoubleClick"]
 N0["L1425 if"]
 M -->|포함| N0
 N1["L1429 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RememberSelectionBeforeClick` · L1434–1438

[Drilling.UI/Views/CManualInspectionMapControl.cs:1434–1438](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1434-L1438)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1413–1413](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1413-L1413) | RememberSelectionBeforeClick | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1436 | new | resolved | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection.ClickSelection(string[], string?, long, string) · Drilling.UI/Views/CManualInspectionMapControl.cs:89 |
| 1436 | _selected.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1436 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = new(_selected.ToArray(), _focusKey, _snapshot.Version, _layoutSignature) |
| 1436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_selected.ToArray(), _focusKey, _snapshot.Version, _layoutSignature) |
| 1436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.ToArray() |
| 1437 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompleteClickSelectionTracking` · L1440–1444

[Drilling.UI/Views/CManualInspectionMapControl.cs:1440–1444](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1440-L1444)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.CompleteClickSelectionTracking(bool, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| panning | bool | None | False /  |
| moved | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1530–1530](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1530-L1530) | CompleteClickSelectionTracking | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1442 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1446 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1442 | if | 조건에 따라 분기합니다: if (panning &#124;&#124; moved) |
| 1442 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1443 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = _selectionBeforeClick is not null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompleteClickSelectionTracking"]
 N0["L1442 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InvalidateClickSelection` · L1446–1446

[Drilling.UI/Views/CManualInspectionMapControl.cs:1446–1446](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1446-L1446)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:286–286](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L286-L286) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L289-L289) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1400–1400](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1400-L1400) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1416–1416](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1416-L1416) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1428–1428](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1428-L1428) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1442–1442](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1442-L1442) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1517–1517](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1517-L1517) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1717–1717](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1717-L1717) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1788–1788](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1788-L1788) | InvalidateClickSelection | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1446 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = null |
| 1446 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseMove` · L1448–1479

[Drilling.UI/Views/CManualInspectionMapControl.cs:1448–1479](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1448-L1479)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseMove(MouseEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | MouseEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1450 | base.OnMouseMove | unresolved | None |
| 1451 | e.GetPosition | unresolved | None |
| 1454 | UpdatePointerGesture | candidate | OverloadResolutionFailure |
| 1456 | HitOverviewCell | candidate | OverloadResolutionFailure |
| 1457 | HitCell | candidate | OverloadResolutionFailure |
| 1458 | HitAllCells | candidate | OverloadResolutionFailure |
| 1462 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1463 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1467 | Equals | candidate | OverloadResolutionFailure |
| 1469 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:972 |
| 1473 | Hit | candidate | OverloadResolutionFailure |
| 1476 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:972 |
| 1477 | BuildShotToolTip | resolved | string Drilling.UI.Views.CManualInspectionMapControl.BuildShotToolTip(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1481 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseMove(e) |
| 1451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1451 | local-declaration | 지역 변수를 선언합니다: var at = e.GetPosition(this); |
| 1451 | variable-initializer | 변수의 초기값을 지정합니다: at = e.GetPosition(this) |
| 1452 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1454 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdatePointerGesture(at) |
| 1454 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(at) |
| 1456 | local-declaration | 지역 변수를 선언합니다: var overviewCell=HitOverviewCell(at); |
| 1456 | variable-initializer | 변수의 초기값을 지정합니다: overviewCell=HitOverviewCell(at) |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1457 | local-declaration | 지역 변수를 선언합니다: var cell = overviewCell ?? HitCell(at); |
| 1457 | variable-initializer | 변수의 초기값을 지정합니다: cell = overviewCell ?? HitCell(at) |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(at) |
| 1458 | local-declaration | 지역 변수를 선언합니다: var allCells = HitAllCells(at); |
| 1458 | variable-initializer | 변수의 초기값을 지정합니다: allCells = HitAllCells(at) |
| 1459 | if | 조건에 따라 분기합니다: if (cell.HasValue &#124;&#124; allCells) |
| 1461 | local-declaration | 지역 변수를 선언합니다: var hadHover = _hoverKey is not null; |
| 1461 | variable-initializer | 변수의 초기값을 지정합니다: hadHover = _hoverKey is not null |
| 1462 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 1462 | assignment | 값을 대상에 대입합니다: Cursor = IsReadOnly ? Cursors.Arrow : IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Alt) |
| 1462 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? Cursors.Arrow : IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1462 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell) |
| 1463 | local-declaration | 지역 변수를 선언합니다: var disabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell)?.Enabled == false; |
| 1463 | variable-initializer | 변수의 초기값을 지정합니다: disabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell)?.Enabled == false |
| 1464 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? $"셀 {cell}" + (disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset") : allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview?" 열기 · 드래그: 측정점 선택 · Ct |
| 1464 | local-declaration | 지역 변수를 선언합니다: var tip = IsReadOnly ? $"셀 {cell}" + (disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset") : allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview?" 열기 · 드래그: 측 |
| 1464 | variable-initializer | 변수의 초기값을 지정합니다: tip = IsReadOnly ? $"셀 {cell}" + (disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset") : allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview?" 열기 · 드래그: 측정점 선 |
| 1465 | conditional-expression | 조건에 따라 결과식을 선택합니다: disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset" |
| 1465 | conditional-expression | 조건에 따라 결과식을 선택합니다: UseCompactShotToolTips ? "" : " · 현재 Review Offset" |
| 1466 | conditional-expression | 조건에 따라 결과식을 선택합니다: allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview?" 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택":" 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제") |
| 1466 | conditional-expression | 조건에 따라 결과식을 선택합니다: disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview?" 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택":" 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제" |
| 1466 | conditional-expression | 조건에 따라 결과식을 선택합니다: _showCellOverview?" 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택":" 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제" |
| 1467 | assignment | 값을 대상에 대입합니다: _tip.Content = tip |
| 1467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(_tip.Content, tip) |
| 1467 | if | 조건에 따라 분기합니다: if (!Equals(_tip.Content, tip)) |
| 1468 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = true |
| 1469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1469 | if | 조건에 따라 분기합니다: if (hadHover) |
| 1470 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1472 | assignment | 값을 대상에 대입합니다: Cursor = IsReadOnly ? Cursors.Arrow : IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1472 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? Cursors.Arrow : IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1472 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(at) |
| 1473 | local-declaration | 지역 변수를 선언합니다: var point = Hit(at); |
| 1473 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(at) |
| 1474 | if | 조건에 따라 분기합니다: if (_hoverKey == point?.Key && (point is not null &#124;&#124; !_tip.IsOpen)) |
| 1474 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1475 | assignment | 값을 대상에 대입합니다: _hoverKey = point?.Key |
| 1476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1477 | assignment | 값을 대상에 대입합니다: _tip.Content = point is null ? null : BuildShotToolTip(point) |
| 1477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildShotToolTip(point) |
| 1477 | conditional-expression | 조건에 따라 결과식을 선택합니다: point is null ? null : BuildShotToolTip(point) |
| 1478 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = point is not null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseMove"]
 N0["L1452 if"]
 M -->|포함| N0
 N1["L1459 if"]
 M -->|포함| N1
 N2["L1467 if"]
 N1 -->|포함| N2
 N3["L1469 if"]
 N1 -->|포함| N3
 N4["L1474 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildShotToolTip` · L1481–1505

[Drilling.UI/Views/CManualInspectionMapControl.cs:1481–1505](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1481-L1505)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionMapControl.BuildShotToolTip(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1477–1477](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1477-L1477) | BuildShotToolTip | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1483 | PointDisplayIdentity | resolved | string Drilling.UI.Views.CManualInspectionMapControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1091 |
| 1486 | DisplayPair | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1074 |
| 1488 | DisplayPair | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1074 |
| 1488 | CManualInspectionDrawing.MeasurementOrigin | resolved | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1910 |
| 1494 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1491 |
| 1494 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1491 |
| 1498 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1491 |
| 1498 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1491 |
| 1504 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1491 |
| 1504 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1491 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PointDisplayIdentity(point) |
| 1483 | local-declaration | 지역 변수를 선언합니다: var identity = PointDisplayIdentity(point); |
| 1483 | variable-initializer | 변수의 초기값을 지정합니다: identity = PointDisplayIdentity(point) |
| 1484 | if | 조건에 따라 분기합니다: if (!UseCompactShotToolTips) |
| 1485 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetMode ? $"{identity}\n현재 Review Offset X/Y {DisplayPair(point.BaseXUm, point.BaseYUm)} {DisplayUnit}\n" + (point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음") : $"{ide |
| 1485 | return | 호출자에게 값 또는 제어를 반환합니다: return IsOffsetMode ? $"{identity}\n현재 Review Offset X/Y {DisplayPair(point.BaseXUm, point.BaseYUm)} {DisplayUnit}\n" + (point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음") : |
| 1486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayPair(point.BaseXUm, point.BaseYUm) |
| 1487 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음" |
| 1487 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음" |
| 1488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayPair(point.MeasurementXUm, point.MeasurementYUm) |
| 1488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.MeasurementOrigin(point) |
| 1489 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "\nMasking · 측정 제외" : point.Key == _representative ? "\n대표값으로 선택됨" : "" |
| 1489 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Key == _representative ? "\n대표값으로 선택됨" : "" |
| 1493 | if | 조건에 따라 분기합니다: if (_colorMode == "offsetpreview") |
| 1494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementXUm) |
| 1494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementYUm) |
| 1494 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(point.MeasurementXUm)}\nY: {Axis(point.MeasurementYUm)}"; |
| 1495 | if | 조건에 따라 분기합니다: if (IsOffsetMode) |
| 1497 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1497 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(hasValue ? point.BaseXUm : null) |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(hasValue ? point.BaseYUm : null) |
| 1498 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 1498 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 1498 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(hasValue ? point.BaseXUm : null)}\nY: {Axis(hasValue ? point.BaseYUm : null)}"; |
| 1501 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1501 | local-declaration | 지역 변수를 선언합니다: var result = point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정"; |
| 1501 | variable-initializer | 변수의 초기값을 지정합니다: result = point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1502 | conditional-expression | 조건에 따라 결과식을 선택합니다: !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementXUm) |
| 1504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementYUm) |
| 1504 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(point.MeasurementXUm)}\nY: {Axis(point.MeasurementYUm)}\nRESULT: {result}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildShotToolTip"]
 N0["L1484 if"]
 M -->|포함| N0
 N1["L1493 if"]
 M -->|포함| N1
 N2["L1495 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Axis` · L1491–1492

[Drilling.UI/Views/CManualInspectionMapControl.cs:1491–1492](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1491-L1492)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Axis(double?) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1494–1494](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1494-L1494) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1494–1494](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1494-L1494) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1498–1498](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1498-L1498) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1498–1498](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1498-L1498) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1504–1504](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1504-L1504) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1504–1504](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1504-L1504) | Axis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1491 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 1492 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1064 |
| 1492 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1064 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(value) |
| 1491 | conditional-expression | 조건에 따라 결과식을 선택합니다: CManualInspectionUiPoint.Finite(value) ? $"{DisplayNumber(value, true)} {DisplayUnit}" : DisplayNumber(null) |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(value, true) |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeftButtonUp` · L1507–1511

[Drilling.UI/Views/CManualInspectionMapControl.cs:1507–1511](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1507-L1511)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeftButtonUp(MouseButtonEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | MouseButtonEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1509 | base.OnMouseLeftButtonUp | unresolved | None |
| 1510 | CompletePointerGesture | candidate | OverloadResolutionFailure |
| 1510 | e.GetPosition | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeftButtonUp(e) |
| 1510 | assignment | 값을 대상에 대입합니다: e.Handled=true |
| 1510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompletePointerGesture(e.GetPosition(this)) |
| 1510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1510 | if | 조건에 따라 분기합니다: if (CompletePointerGesture(e.GetPosition(this))) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeftButtonUp"]
 N0["L1510 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdatePointerGesture` · L1513–1520

[Drilling.UI/Views/CManualInspectionMapControl.cs:1513–1520](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1513-L1520)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.UpdatePointerGesture(Point) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| at | Point | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1526–1526](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1526-L1526) | UpdatePointerGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1515 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1515 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1517 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1446 |
| 1518 | InvalidateVisual | unresolved | None |
| 1519 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:972 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1515 | if | 조건에 따라 분기합니다: if (!_gesture &#124;&#124; !double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y)) |
| 1515 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1516 | assignment | 값을 대상에 대입합니다: _last=at |
| 1516 | assignment | 값을 대상에 대입합니다: _moved&#124;=(at-_start).Length>4 |
| 1517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1517 | if | 조건에 따라 분기합니다: if (_moved) |
| 1518 | assignment | 값을 대상에 대입합니다: _pan = _startPan + at - _start |
| 1518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1518 | if | 조건에 따라 분기합니다: if (_panning) |
| 1519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1519 | else | 앞 조건이 거짓인 경로입니다: else |
| 1519 | if | 조건에 따라 분기합니다: if (_moved) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdatePointerGesture"]
 N0["L1515 if"]
 M -->|포함| N0
 N1["L1517 if"]
 M -->|포함| N1
 N2["L1518 if"]
 M -->|포함| N2
 N3["L1519 else"]
 N2 -->|포함| N3
 N4["L1519 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompletePointerGesture` · L1522–1554

[Drilling.UI/Views/CManualInspectionMapControl.cs:1522–1554](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1522-L1554)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.CompletePointerGesture(Point) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| end | Point | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1525 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1525 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1525 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |
| 1526 | UpdatePointerGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdatePointerGesture(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1513 |
| 1529 | ReleaseMouseCapture | unresolved | None |
| 1530 | CompleteClickSelectionTracking | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CompleteClickSelectionTracking(bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1440 |
| 1535 | SelectRectangle | resolved | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1556 |
| 1535 | new Rect | unresolved | None |
| 1539 | HitOverviewCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1342 |
| 1539 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<int>.Invoke(object?, int) |
| 1543 | Hit | resolved | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1320 |
| 1546 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1546 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1547 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1549 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1549 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1550 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1550 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1553 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:972 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1524 | if | 조건에 따라 분기합니다: if (!_gesture) |
| 1524 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(end.X) |
| 1525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(end.Y) |
| 1525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1525 | if | 조건에 따라 분기합니다: if (!double.IsFinite(end.X) &#124;&#124; !double.IsFinite(end.Y)) |
| 1525 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdatePointerGesture(end) |
| 1527 | local-declaration | 지역 변수를 선언합니다: var panning = _panning; |
| 1527 | local-declaration | 지역 변수를 선언합니다: var moved = _moved; |
| 1527 | local-declaration | 지역 변수를 선언합니다: var additive = _additive; |
| 1527 | variable-initializer | 변수의 초기값을 지정합니다: panning = _panning |
| 1527 | variable-initializer | 변수의 초기값을 지정합니다: moved = _moved |
| 1527 | variable-initializer | 변수의 초기값을 지정합니다: additive = _additive |
| 1528 | assignment | 값을 대상에 대입합니다: _overviewClickCell=null |
| 1528 | assignment | 값을 대상에 대입합니다: _gesture = false |
| 1528 | local-declaration | 지역 변수를 선언합니다: var overviewCell=_overviewClickCell; |
| 1528 | variable-initializer | 변수의 초기값을 지정합니다: overviewCell=_overviewClickCell |
| 1529 | assignment | 값을 대상에 대입합니다: Cursor = IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseMouseCapture() |
| 1529 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompleteClickSelectionTracking(panning, moved) |
| 1531 | if | 조건에 따라 분기합니다: if (!panning) |
| 1533 | if | 조건에 따라 분기합니다: if (moved) |
| 1535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectRectangle(new Rect(_start, end), additive) |
| 1535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(_start, end) |
| 1537 | else | 앞 조건이 거짓인 경로입니다: else |
| 1537 | if | 조건에 따라 분기합니다: if (overviewCell is int cell) |
| 1539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(end) |
| 1539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this,cell) |
| 1539 | if | 조건에 따라 분기합니다: if (HitOverviewCell(end)==cell) |
| 1541 | else | 앞 조건이 거짓인 경로입니다: else |
| 1541 | if | 조건에 따라 분기합니다: if (!_showCellOverview) |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(end) |
| 1543 | local-declaration | 지역 변수를 선언합니다: var point = Hit(end); |
| 1543 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(end) |
| 1544 | if | 조건에 따라 분기합니다: if (point?.IsMasked == true) |
| 1546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("Masking 위치는 대표점으로 지정할 수 있으며 이동·측정 대상에서는 제외됩니다.") |
| 1549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([point.Key], point.Key, additive, additive)) |
| 1549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([point.Key], point.Key, additive, additive) |
| 1549 | else | 앞 조건이 거짓인 경로입니다: else |
| 1549 | if | 조건에 따라 분기합니다: if (point is not null) |
| 1550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], null)) |
| 1550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], null) |
| 1550 | else | 앞 조건이 거짓인 경로입니다: else |
| 1550 | if | 조건에 따라 분기합니다: if (!additive) |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1553 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompletePointerGesture"]
 N0["L1524 if"]
 M -->|포함| N0
 N1["L1525 if"]
 M -->|포함| N1
 N2["L1531 if"]
 M -->|포함| N2
 N3["L1533 if"]
 N2 -->|포함| N3
 N4["L1537 else"]
 N3 -->|포함| N4
 N5["L1537 if"]
 N3 -->|포함| N5
 N6["L1539 if"]
 N4 -->|포함| N6
 N7["L1541 else"]
 N4 -->|포함| N7
 N8["L1541 if"]
 N4 -->|포함| N8
 N9["L1544 if"]
 N7 -->|포함| N9
 N10["L1549 else"]
 N9 -->|포함| N10
 N11["L1549 if"]
 N9 -->|포함| N11
 N12["L1550 else"]
 N10 -->|포함| N12
 N13["L1550 if"]
 N10 -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectRectangle` · L1556–1561

[Drilling.UI/Views/CManualInspectionMapControl.cs:1556–1561](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1556-L1561)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rectangle | Rect | None | False /  |
| additive | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1535–1535](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1535-L1535) | SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L89-L89) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L91-L91) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L127-L127) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L117-L117) | map.SelectRectangle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1558 | _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray | unresolved | None |
| 1558 | _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select | unresolved | None |
| 1558 | _hits.Where | candidate | OverloadResolutionFailure |
| 1558 | rectangle.Contains | unresolved | None |
| 1559 | new Point | unresolved | None |
| 1560 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1560 | new | candidate | OverloadResolutionFailure |
| 1560 | points.Select(x => x.Key).ToArray | unresolved | None |
| 1560 | points.Select | unresolved | None |
| 1560 | points.LastOrDefault | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray() |
| 1558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point) |
| 1558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))) |
| 1558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2)) |
| 1558 | local-declaration | 지역 변수를 선언합니다: var points = _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray(); |
| 1558 | variable-initializer | 변수의 초기값을 지정합니다: points = _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray() |
| 1559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2) |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(points.Select(x => x.Key).ToArray(), points.LastOrDefault()?.Key, additive)) |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points.Select(x => x.Key).ToArray(), points.LastOrDefault()?.Key, additive) |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(x => x.Key).ToArray() |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(x => x.Key) |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.LastOrDefault() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnLostMouseCapture` · L1563–1567

[Drilling.UI/Views/CManualInspectionMapControl.cs:1563–1567](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1563-L1567)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.OnLostMouseCapture(MouseEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | MouseEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1565 | base.OnLostMouseCapture | unresolved | None |
| 1566 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnLostMouseCapture(e) |
| 1566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1566 | if | 조건에 따라 분기합니다: if (_gesture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnLostMouseCapture"]
 N0["L1566 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeave` · L1569–1573

[Drilling.UI/Views/CManualInspectionMapControl.cs:1569–1573](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1569-L1573)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeave(MouseEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | MouseEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1571 | base.OnMouseLeave | unresolved | None |
| 1572 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:972 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeave(e) |
| 1572 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1572 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 1572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1572 | if | 조건에 따라 분기합니다: if (!_gesture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeave"]
 N0["L1572 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseWheel` · L1575–1581

[Drilling.UI/Views/CManualInspectionMapControl.cs:1575–1581](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1575-L1581)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseWheel(MouseWheelEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | MouseWheelEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1577 | base.OnMouseWheel | unresolved | None |
| 1578 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1578 | base.OnMouseWheel | unresolved | None |
| 1579 | ZoomAt | candidate | OverloadResolutionFailure |
| 1579 | Math.Exp | candidate | OverloadResolutionFailure |
| 1579 | Math.Sign | candidate | OverloadResolutionFailure |
| 1579 | e.GetPosition | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseWheel(e) |
| 1577 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1577 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Control) |
| 1578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseWheel(e) |
| 1578 | if | 조건에 따라 분기합니다: if (!Keyboard.Modifiers.HasFlag(ModifierKeys.Control)) |
| 1578 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ZoomAt(Math.Exp(Math.Sign(e.Delta) * 0.14), e.GetPosition(this)) |
| 1579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Exp(Math.Sign(e.Delta) * 0.14) |
| 1579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(e.Delta) |
| 1579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1580 | assignment | 값을 대상에 대입합니다: e.Handled = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseWheel"]
 N0["L1577 if"]
 M -->|포함| N0
 N1["L1578 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseRightButtonDown` · L1583–1603

[Drilling.UI/Views/CManualInspectionMapControl.cs:1583–1603](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1583-L1603)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseRightButtonDown(MouseButtonEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | MouseButtonEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1585 | base.OnMouseRightButtonDown | unresolved | None |
| 1587 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |
| 1588 | Hit | candidate | OverloadResolutionFailure |
| 1588 | e.GetPosition | unresolved | None |
| 1590 | Focus | unresolved | None |
| 1593 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1593 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1594 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1598 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1598 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1598 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1599 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1599 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1600 | ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseRightButtonDown(e) |
| 1586 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1586 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1586 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(e.GetPosition(this)) |
| 1588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1588 | local-declaration | 지역 변수를 선언합니다: var point = Hit(e.GetPosition(this)); |
| 1588 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(e.GetPosition(this)) |
| 1589 | if | 조건에 따라 분기합니다: if (point is null) |
| 1589 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1591 | if | 조건에 따라 분기합니다: if (point.IsMasked) |
| 1593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("Masking 위치는 대표점으로 지정할 수 있으며 이동·측정·보정 대상에서는 제외됩니다.") |
| 1596 | else | 앞 조건이 거짓인 경로입니다: else |
| 1598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([point.Key], point.Key)) |
| 1598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([point.Key], point.Key) |
| 1598 | if | 조건에 따라 분기합니다: if (!_selected.Contains(point.Key)) |
| 1599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1599 | else | 앞 조건이 거짓인 경로입니다: else |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowOperationMenu() |
| 1602 | assignment | 값을 대상에 대입합니다: e.Handled = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseRightButtonDown"]
 N0["L1586 if"]
 M -->|포함| N0
 N1["L1589 if"]
 M -->|포함| N1
 N2["L1591 if"]
 M -->|포함| N2
 N3["L1596 else"]
 N2 -->|포함| N3
 N4["L1598 if"]
 N3 -->|포함| N4
 N5["L1599 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowOperationMenu` · L1605–1675

[Drilling.UI/Views/CManualInspectionMapControl.cs:1605–1675](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1605-L1675)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1600–1600](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1600-L1600) | ShowOperationMenu | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1701–1701](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1701-L1701) | ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L24-L24) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L373-L373) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:393–393](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L393-L393) | initialMap.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L157-L157) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L167-L167) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L171-L171) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L175-L175) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L94-L94) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L97-L97) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L99-L99) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L193-L193) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L198-L198) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L289-L289) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L161-L161) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L207-L207) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L46-L46) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L53-L53) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L63-L63) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L85-L85) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L287-L287) | map.ShowOperationMenu | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1608 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |
| 1610 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1610 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1611 | _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1611 | _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1611 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1611 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1612 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1615 | createMenu | resolved · 동적 구현 선택 가능 | ContextMenu? System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>.Invoke(System.Collections.Generic.IReadOnlyList<string>, string?) |
| 1623 | CManualInspectionDrawing.CreateContextMenu | candidate | OverloadResolutionFailure |
| 1624 | keys.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 1624 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1625 | menu.Items.Add | unresolved | None |
| 1625 | new MenuItem | unresolved | None |
| 1628 | menu.Items.Add | unresolved | None |
| 1628 | new Separator | unresolved | None |
| 1635 | new MenuItem | unresolved | None |
| 1637 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1638 | item.SetResourceReference | unresolved | None |
| 1639 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1639 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1640 | menu.Items.Add | unresolved | None |
| 1642 | menu.Items.Add | unresolved | None |
| 1642 | new Separator | unresolved | None |
| 1643 | new MenuItem | unresolved | None |
| 1646 | force.SetResourceReference | unresolved | None |
| 1647 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1648 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1648 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1649 | menu.Items.Add | unresolved | None |
| 1650 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1651 | _snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1652 | new MenuItem | unresolved | None |
| 1655 | edit.SetResourceReference | unresolved | None |
| 1656 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1657 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1657 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1658 | menu.Items.Add | unresolved | None |
| 1665 | new MenuItem | unresolved | None |
| 1669 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1670 | item.SetResourceReference | unresolved | None |
| 1671 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1671 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1672 | menu.Items.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1607 | if | 조건에 따라 분기합니다: if (IsReadOnly &#124;&#124; ContextMenu?.IsOpen == true) |
| 1607 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1608 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1609 | if | 조건에 따라 분기합니다: if (_selected.Count == 0 && _focusKey is not null) |
| 1610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([_focusKey], _focusKey)) |
| 1610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([_focusKey], _focusKey) |
| 1611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray() |
| 1611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key) |
| 1611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked) |
| 1611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(p.Key) |
| 1611 | local-declaration | 지역 변수를 선언합니다: var keys = _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray(); |
| 1611 | variable-initializer | 변수의 초기값을 지정합니다: keys = _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray() |
| 1612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("먼저 작업할 위치를 선택하세요.") |
| 1612 | if | 조건에 따라 분기합니다: if (keys.Length == 0) |
| 1612 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1613 | if | 조건에 따라 분기합니다: if (OperationMenuFactory is { } createMenu) |
| 1615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: createMenu(keys, _focusKey) |
| 1615 | if | 조건에 따라 분기합니다: if (createMenu(keys, _focusKey) is { } custom) |
| 1617 | assignment | 값을 대상에 대입합니다: ContextMenu = custom |
| 1618 | assignment | 값을 대상에 대입합니다: custom.IsOpen = true |
| 1620 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1622 | local-declaration | 지역 변수를 선언합니다: var version = _snapshot.Version; |
| 1622 | variable-initializer | 변수의 초기값을 지정합니다: version = _snapshot.Version |
| 1623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.CreateContextMenu(this) |
| 1623 | local-declaration | 지역 변수를 선언합니다: var menu = CManualInspectionDrawing.CreateContextMenu(this); |
| 1623 | variable-initializer | 변수의 초기값을 지정합니다: menu = CManualInspectionDrawing.CreateContextMenu(this) |
| 1624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Count(key => !_visibleKeys.Contains(key)) |
| 1624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1624 | local-declaration | 지역 변수를 선언합니다: var hidden = keys.Count(key => !_visibleKeys.Contains(key)); |
| 1624 | variable-initializer | 변수의 초기값을 지정합니다: hidden = keys.Count(key => !_visibleKeys.Contains(key)) |
| 1625 | conditional-expression | 조건에 따라 결과식을 선택합니다: hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "" |
| 1625 | assignment | 값을 대상에 대입합니다: Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}" |
| 1625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new MenuItem { Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}", IsEnabled = false }) |
| 1625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}", IsEnabled = false } |
| 1626 | assignment | 값을 대상에 대입합니다: IsEnabled = false |
| 1627 | assignment | 값을 대상에 대입합니다: menu.ToolTip = "숨김 선택도 대상에 포함됩니다. 이동 동작은 대상 확인 후 실행합니다." |
| 1628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 1628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 1629 | foreach | 컬렉션 요소를 순회합니다: foreach (var (title, action) in new[] { ("이동만", EN_MANUAL_INSPECTION_UI_ACTION.Move), ("이동 후 측정", EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure) }) { var item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapsh |
| 1635 | assignment | 값을 대상에 대입합니다: Header = title |
| 1635 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title } |
| 1635 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title }; |
| 1635 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title } |
| 1636 | assignment | 값을 대상에 대입합니다: ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title |
| 1636 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title |
| 1637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(item, true) |
| 1638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(action, keys, version)) |
| 1639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(action, keys, version) |
| 1639 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += (_, _) => OperationRequested?.Invoke(this, new(action, keys, version)) |
| 1640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |
| 1642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 1642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 1643 | assignment | 값을 대상에 대입합니다: Header = $"측정 완료 · OK로 변경 · {keys.Length}점" |
| 1643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." } |
| 1643 | local-declaration | 지역 변수를 선언합니다: var force = new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." }; |
| 1643 | variable-initializer | 변수의 초기값을 지정합니다: force = new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." } |
| 1644 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1645 | assignment | 값을 대상에 대입합니다: ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." |
| 1646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: force.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(force, true) |
| 1648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version)) |
| 1648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version) |
| 1648 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: force.Click += (_, _) => OperationRequested?.Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version)) |
| 1649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(force) |
| 1650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) |
| 1650 | local-declaration | 지역 변수를 선언합니다: var focus = _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) ?? _snapshot.Points.First(p => p.Key == keys[0]); |
| 1650 | variable-initializer | 변수의 초기값을 지정합니다: focus = _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) ?? _snapshot.Points.First(p => p.Key == keys[0]) |
| 1651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.First(p => p.Key == keys[0]) |
| 1652 | assignment | 값을 대상에 대입합니다: Header = "편차 직접 입력 · " + focus.Key |
| 1652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." } |
| 1652 | local-declaration | 지역 변수를 선언합니다: var edit = new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." }; |
| 1652 | variable-initializer | 변수의 초기값을 지정합니다: edit = new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." } |
| 1653 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1654 | assignment | 값을 대상에 대입합니다: ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." |
| 1655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edit.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(edit, true) |
| 1657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version)) |
| 1657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version) |
| 1657 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: edit.Click += (_, _) => ValueInputRequested?.Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version)) |
| 1658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(edit) |
| 1659 | foreach | 컬렉션 요소를 순회합니다: foreach (var (title, action) in new[] { ("현재 위치 한 점 측정", EN_MANUAL_INSPECTION_UI_ACTION.Measure), ("측정 · 출처 상세", EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint) }) { var item = new MenuItem { Header = title + " · " + focus.Key, IsEnable |
| 1665 | assignment | 값을 대상에 대입합니다: Header = title + " · " + focus.Key |
| 1665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTI… |
| 1665 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACT |
| 1665 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTION. |
| 1666 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending) |
| 1667 | assignment | 값을 대상에 대입합니다: ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 측정하세요." : title |
| 1667 | conditional-expression | 조건에 따라 결과식을 선택합니다: action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 측정하세요." : title |
| 1669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(item, true) |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(action, [focus.Key], version)) |
| 1671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(action, [focus.Key], version) |
| 1671 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += (_, _) => OperationRequested?.Invoke(this, new(action, [focus.Key], version)) |
| 1672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |
| 1674 | assignment | 값을 대상에 대입합니다: ContextMenu = menu |
| 1674 | assignment | 값을 대상에 대입합니다: menu.IsOpen = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowOperationMenu"]
 N0["L1607 if"]
 M -->|포함| N0
 N1["L1609 if"]
 M -->|포함| N1
 N2["L1612 if"]
 M -->|포함| N2
 N3["L1613 if"]
 M -->|포함| N3
 N4["L1615 if"]
 N3 -->|포함| N4
 N5["L1629 foreach"]
 M -->|포함| N5
 N6["L1659 foreach"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnPreviewKeyDown` · L1677–1684

[Drilling.UI/Views/CManualInspectionMapControl.cs:1677–1684](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1677-L1684)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.OnPreviewKeyDown(KeyEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | KeyEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1679 | base.OnPreviewKeyDown | unresolved | None |
| 1681 | HandleMapKey | candidate | OverloadResolutionFailure |
| 1683 | base.OnPreviewKeyDown | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnPreviewKeyDown(e) |
| 1679 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1679 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1680 | conditional-expression | 조건에 따라 결과식을 선택합니다: e.Key == Key.System ? e.SystemKey : e.Key |
| 1680 | local-declaration | 지역 변수를 선언합니다: var key = e.Key == Key.System ? e.SystemKey : e.Key; |
| 1680 | variable-initializer | 변수의 초기값을 지정합니다: key = e.Key == Key.System ? e.SystemKey : e.Key |
| 1681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HandleMapKey(key, Keyboard.Modifiers, e.IsRepeat) |
| 1681 | if | 조건에 따라 분기합니다: if (HandleMapKey(key, Keyboard.Modifiers, e.IsRepeat)) |
| 1682 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1682 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnPreviewKeyDown(e) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnPreviewKeyDown"]
 N0["L1679 if"]
 M -->|포함| N0
 N1["L1681 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HandleMapKey` · L1686–1704

[Drilling.UI/Views/CManualInspectionMapControl.cs:1686–1704](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1686-L1704)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.HandleMapKey(Key, ModifierKeys, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | Key | None | False /  |
| modifiers | ModifierKeys | None | False /  |
| isRepeat | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1691 | TryCloseOperationMenu | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1706 |
| 1692 | modifiers.HasFlag | unresolved | None |
| 1694 | modifiers.HasFlag | unresolved | None |
| 1695 | PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:352 |
| 1695 | new Vector | unresolved | None |
| 1695 | new Vector | unresolved | None |
| 1695 | new Vector | unresolved | None |
| 1695 | new Vector | unresolved | None |
| 1699 | SelectDirectionalPoint | candidate | OverloadResolutionFailure |
| 1699 | modifiers.HasFlag | unresolved | None |
| 1699 | modifiers.HasFlag | unresolved | None |
| 1700 | modifiers.HasFlag | unresolved | None |
| 1701 | ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 1702 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1690 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen == true) |
| 1691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryCloseOperationMenu() |
| 1691 | return | 호출자에게 값 또는 제어를 반환합니다: return key == Key.Escape && TryCloseOperationMenu(); |
| 1692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Alt) |
| 1692 | if | 조건에 따라 분기합니다: if (modifiers.HasFlag(ModifierKeys.Alt) && key is Key.Left or Key.Right or Key.Up or Key.Down) |
| 1694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1694 | conditional-expression | 조건에 따라 결과식을 선택합니다: modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40 |
| 1694 | local-declaration | 지역 변수를 선언합니다: var step = modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40; |
| 1694 | variable-initializer | 변수의 초기값을 지정합니다: step = modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40 |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PanBy(key switch { Key.Left => new Vector(-step, 0), Key.Right => new Vector(step, 0), Key.Up => new Vector(0, -step), _ => new Vector(0, step) }) |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-step, 0) |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(step, 0) |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, -step) |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, step) |
| 1695 | switch-expression | 값별 결과식을 선택합니다: key switch { Key.Left => new Vector(-step, 0), Key.Right => new Vector(step, 0), Key.Up => new Vector(0, -step), _ => new Vector(0, step) } |
| 1696 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1698 | if | 조건에 따라 분기합니다: if (key is Key.Left or Key.Right or Key.Up or Key.Down) |
| 1699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectDirectionalPoint(key, modifiers.HasFlag(ModifierKeys.Control), modifiers.HasFlag(ModifierKeys.Shift)) |
| 1699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1699 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1700 | if | 조건에 따라 분기합니다: if (key == Key.Space &#124;&#124; key == Key.Apps &#124;&#124; key == Key.F10 && modifiers.HasFlag(ModifierKeys.Shift)) |
| 1701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowOperationMenu() |
| 1701 | if | 조건에 따라 분기합니다: if (!isRepeat) |
| 1701 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1702 | if | 조건에 따라 분기합니다: if (key == Key.Escape && _gesture) |
| 1702 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1703 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HandleMapKey"]
 N0["L1690 if"]
 M -->|포함| N0
 N1["L1692 if"]
 M -->|포함| N1
 N2["L1695 switch-expression"]
 N1 -->|포함| N2
 N3["L1698 if"]
 M -->|포함| N3
 N4["L1700 if"]
 M -->|포함| N4
 N5["L1701 if"]
 N4 -->|포함| N5
 N6["L1702 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryCloseOperationMenu` · L1706–1712

[Drilling.UI/Views/CManualInspectionMapControl.cs:1706–1712](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1706-L1712)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:360–360](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L360-L360) | TryCloseOperationMenu | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1691–1691](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1691-L1691) | TryCloseOperationMenu | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1710 | Focus | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1708 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen != true) |
| 1708 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1709 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 1710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1711 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryCloseOperationMenu"]
 N0["L1708 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectDirectionalPoint` · L1714–1768

[Drilling.UI/Views/CManualInspectionMapControl.cs:1714–1768](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1714-L1768)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.SelectDirectionalPoint(Key, bool, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| direction | Key | None | False /  |
| toEnd | bool | None | False /  |
| extend | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1716 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1786 |
| 1717 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1446 |
| 1718 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:378 |
| 1719 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1719 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 1719 | _snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1722 | _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ToArray<Drilling.UI.Views.CManualInspectionMapControl.Slot>() |
| 1722 | _slots.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1722 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1723 | _pointByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1724 | disabledCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1727 | eligible.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1730 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.First<Drilling.UI.Views.CManualInspectionMapControl.Slot>() |
| 1730 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ThenBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>, System.Collections.Generic.IComparer<string>?) |
| 1730 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ThenBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, >(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, >) |
| 1730 | eligible.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.OrderBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, >(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, >) |
| 1730 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1726 |
| 1730 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1726 |
| 1734 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1726 |
| 1735 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); return (Slot: slot, Forward: forward, Cross: cr… | unresolved | None |
| 1735 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); return (Slot: slot, Forward: forward, Cross: cr… | unresolved | None |
| 1735 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select | candidate | OverloadResolutionFailure |
| 1735 | eligible.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1737 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1726 |
| 1739 | Math.Abs | candidate | OverloadResolutionFailure |
| 1745 | candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray | unresolved | None |
| 1745 | candidates.Where | unresolved | None |
| 1747 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault | unresolved | None |
| 1747 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select | unresolved | None |
| 1747 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy | unresolved | None |
| 1747 | line.OrderByDescending(candidate => candidate.Forward).ThenBy | unresolved | None |
| 1747 | line.OrderByDescending | unresolved | None |
| 1749 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidat… | unresolved | None |
| 1749 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select | unresolved | None |
| 1749 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy | unresolved | None |
| 1749 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy | unresolved | None |
| 1749 | candidates.Where | unresolved | None |
| 1750 | Math.Sqrt | candidate | OverloadResolutionFailure |
| 1756 | eligible.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1758 | new Rect | unresolved | None |
| 1758 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1726 |
| 1758 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1726 |
| 1759 | range.Inflate | unresolved | None |
| 1760 | eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1760 | eligible.Where(slot => range.Contains(Centre(slot))).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Select<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>) |
| 1760 | eligible.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1760 | range.Contains | unresolved | None |
| 1760 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1726 |
| 1761 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1764 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1764 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1767 | RevealPoint | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1770 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1716 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1717 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo) |
| 1719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled) |
| 1719 | local-declaration | 지역 변수를 선언합니다: var disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet(); |
| 1719 | variable-initializer | 변수의 초기값을 지정합니다: disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(slot.Point.Key) |
| 1722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray() |
| 1722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) |
| 1722 | local-declaration | 지역 변수를 선언합니다: var eligible = _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray(); |
| 1722 | variable-initializer | 변수의 초기값을 지정합니다: eligible = _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray() |
| 1723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.TryGetValue(slot.Point.Key, out var point) |
| 1724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: disabledCells.Contains(point.CellNo) |
| 1725 | if | 조건에 따라 분기합니다: if (eligible.Length == 0) |
| 1725 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey) |
| 1727 | local-declaration | 지역 변수를 선언합니다: var current = eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey); |
| 1727 | variable-initializer | 변수의 초기값을 지정합니다: current = eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey) |
| 1728 | local-declaration | 지역 변수를 선언합니다: Slot? next; |
| 1729 | if | 조건에 따라 분기합니다: if (current is null) |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y) |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1730 | assignment | 값을 대상에 대입합니다: next = eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First() |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First() |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal) |
| 1732 | else | 앞 조건이 거짓인 경로입니다: else |
| 1734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(current) |
| 1734 | local-declaration | 지역 변수를 선언합니다: var origin = Centre(current); |
| 1734 | variable-initializer | 변수의 초기값을 지정합니다: origin = Centre(current) |
| 1735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key) |
| 1735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1735 | local-declaration | 지역 변수를 선언합니다: var candidates = eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => |
| 1735 | variable-initializer | 변수의 초기값을 지정합니다: candidates = eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => del |
| 1737 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1737 | local-declaration | 지역 변수를 선언합니다: var delta = Centre(slot) - origin; |
| 1737 | variable-initializer | 변수의 초기값을 지정합니다: delta = Centre(slot) - origin |
| 1738 | local-declaration | 지역 변수를 선언합니다: var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; |
| 1738 | switch-expression | 값별 결과식을 선택합니다: direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y } |
| 1738 | variable-initializer | 변수의 초기값을 지정합니다: forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y } |
| 1739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X) |
| 1739 | conditional-expression | 조건에 따라 결과식을 선택합니다: direction is Key.Left or Key.Right ? delta.Y : delta.X |
| 1739 | local-declaration | 지역 변수를 선언합니다: var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); |
| 1739 | variable-initializer | 변수의 초기값을 지정합니다: cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X) |
| 1740 | return | 호출자에게 값 또는 제어를 반환합니다: return (Slot: slot, Forward: forward, Cross: cross); |
| 1744 | conditional-expression | 조건에 따라 결과식을 선택합니다: direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width |
| 1744 | local-declaration | 지역 변수를 선언합니다: var halfBand = (direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width) / 2; |
| 1744 | variable-initializer | 변수의 초기값을 지정합니다: halfBand = (direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width) / 2 |
| 1745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray() |
| 1745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7) |
| 1745 | local-declaration | 지역 변수를 선언합니다: var line = candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray(); |
| 1745 | variable-initializer | 변수의 초기값을 지정합니다: line = candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray() |
| 1746 | if | 조건에 따라 분기합니다: if (toEnd) |
| 1747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) |
| 1747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward) |
| 1747 | assignment | 값을 대상에 대입합니다: next = line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault() |
| 1747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault() |
| 1747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot) |
| 1747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal) |
| 1749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross <= candidate.Forward) |
| 1749 | conditional-expression | 조건에 따라 결과식을 선택합니다: line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward) |
| 1749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1749 | assignment | 값을 대상에 대입합니다: next = (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate. |
| 1749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1749 | else | 앞 조건이 거짓인 경로입니다: else |
| 1750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) |
| 1754 | assignment | 값을 대상에 대입합니다: next ??= current |
| 1755 | if | 조건에 따라 분기합니다: if (next is null) |
| 1755 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) |
| 1756 | conditional-expression | 조건에 따라 결과식을 선택합니다: extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next |
| 1756 | local-declaration | 지역 변수를 선언합니다: var anchor = extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next; |
| 1756 | variable-initializer | 변수의 초기값을 지정합니다: anchor = extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next |
| 1757 | assignment | 값을 대상에 대입합니다: _keyboardAnchorKey = anchor.Point.Key |
| 1758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(Centre(anchor), Centre(next)) |
| 1758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(anchor) |
| 1758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(next) |
| 1758 | local-declaration | 지역 변수를 선언합니다: var range = new Rect(Centre(anchor), Centre(next)); |
| 1758 | variable-initializer | 변수의 초기값을 지정합니다: range = new Rect(Centre(anchor), Centre(next)) |
| 1759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.Inflate(1e-7, 1e-7) |
| 1760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() |
| 1760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key) |
| 1760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))) |
| 1760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.Contains(Centre(slot)) |
| 1760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1760 | conditional-expression | 조건에 따라 결과식을 선택합니다: extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key] |
| 1760 | local-declaration | 지역 변수를 선언합니다: var keys = extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key]; |
| 1760 | variable-initializer | 변수의 초기값을 지정합니다: keys = extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key] |
| 1761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(keys) |
| 1761 | if | 조건에 따라 분기합니다: if (!_selected.SetEquals(keys) &#124;&#124; _focusKey != next.Point.Key) |
| 1763 | assignment | 값을 대상에 대입합니다: _publishingKeyboardSelection = true |
| 1764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(keys, next.Point.Key)) |
| 1764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(keys, next.Point.Key) |
| 1764 | try | 예외 처리 범위입니다: try |
| 1765 | assignment | 값을 대상에 대입합니다: _publishingKeyboardSelection = false |
| 1765 | finally | 종료 정리 구간입니다: finally |
| 1767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RevealPoint(next.Point.Key) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectDirectionalPoint"]
 N0["L1716 if"]
 M -->|포함| N0
 N1["L1725 if"]
 M -->|포함| N1
 N2["L1729 if"]
 M -->|포함| N2
 N3["L1732 else"]
 N2 -->|포함| N3
 N4["L1738 switch-expression"]
 N3 -->|포함| N4
 N5["L1746 if"]
 N3 -->|포함| N5
 N6["L1749 else"]
 N5 -->|포함| N6
 N7["L1755 if"]
 M -->|포함| N7
 N8["L1761 if"]
 M -->|포함| N8
 N9["L1764 try"]
 N8 -->|포함| N9
 N10["L1765 finally"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Centre` · L1726–1726

[Drilling.UI/Views/CManualInspectionMapControl.cs:1726–1726](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1726-L1726)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| slot | Drilling.UI.Views.CManualInspectionMapControl.Slot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1730–1730](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1730-L1730) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1730–1730](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1730-L1730) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1734–1734](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1734-L1734) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1737–1737](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1737-L1737) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1758–1758](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1758-L1758) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1758–1758](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1758-L1758) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1760–1760](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1760-L1760) | Centre | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1726 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(slot.Bounds.Left + slot.Bounds.Width / 2, slot.Bounds.Top + slot.Bounds.Height / 2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RevealPoint` · L1770–1784

[Drilling.UI/Views/CManualInspectionMapControl.cs:1770–1784](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1770-L1784)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1200–1200](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1200-L1200) | RevealPoint | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1767–1767](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1767-L1767) | RevealPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1772 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:378 |
| 1773 | _slots.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1775 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1246 |
| 1782 | PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:352 |
| 1782 | new | unresolved | None |
| 1783 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.FirstOrDefault(item => item.Point.Key == key) |
| 1773 | local-declaration | 지역 변수를 선언합니다: var slot = _slots.FirstOrDefault(item => item.Point.Key == key); |
| 1773 | variable-initializer | 변수의 초기값을 지정합니다: slot = _slots.FirstOrDefault(item => item.Point.Key == key) |
| 1774 | if | 조건에 따라 분기합니다: if (slot is null &#124;&#124; ActualWidth <= 0 &#124;&#124; ActualHeight <= 0) |
| 1774 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 1775 | local-declaration | 지역 변수를 선언합니다: var rect = Screen(slot.Bounds); |
| 1775 | variable-initializer | 변수의 초기값을 지정합니다: rect = Screen(slot.Bounds) |
| 1776 | local-declaration | 지역 변수를 선언합니다: const double margin = 12; |
| 1776 | variable-initializer | 변수의 초기값을 지정합니다: margin = 12 |
| 1777 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1777 | local-declaration | 지역 변수를 선언합니다: var dx = rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0; |
| 1777 | variable-initializer | 변수의 초기값을 지정합니다: dx = rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1778 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1778 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1779 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1779 | local-declaration | 지역 변수를 선언합니다: var dy = rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0; |
| 1779 | variable-initializer | 변수의 초기값을 지정합니다: dy = rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1780 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1780 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1781 | if | 조건에 따라 분기합니다: if (dx == 0 && dy == 0) |
| 1781 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PanBy(new(dx, dy)) |
| 1782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(dx, dy) |
| 1783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RevealPoint"]
 N0["L1774 if"]
 M -->|포함| N0
 N1["L1781 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelGesture` · L1786–1797

[Drilling.UI/Views/CManualInspectionMapControl.cs:1786–1797](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1786-L1797)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| restorePan | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L219-L219) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:292–292](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L292-L292) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:337–337](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L337-L337) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:347–347](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L347-L347) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L362-L362) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1366–1366](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1366-L1366) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1368–1368](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1368-L1368) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1394–1394](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1394-L1394) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1525–1525](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1525-L1525) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1566–1566](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1566-L1566) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1587–1587](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1587-L1587) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1608–1608](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1608-L1608) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1702–1702](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1702-L1702) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1716–1716](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1716-L1716) | CancelGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1788 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1446 |
| 1793 | ReleaseMouseCapture | unresolved | None |
| 1795 | InvalidateVisual | unresolved | None |
| 1796 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:972 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1789 | local-declaration | 지역 변수를 선언합니다: var panChanged = restorePan && _gesture && _panning && _pan != _startPan; |
| 1789 | variable-initializer | 변수의 초기값을 지정합니다: panChanged = restorePan && _gesture && _panning && _pan != _startPan |
| 1790 | assignment | 값을 대상에 대입합니다: _pan = _startPan |
| 1790 | if | 조건에 따라 분기합니다: if (panChanged) |
| 1791 | assignment | 값을 대상에 대입합니다: _gesture = false |
| 1792 | assignment | 값을 대상에 대입합니다: _panning = false |
| 1792 | assignment | 값을 대상에 대입합니다: _moved = false |
| 1792 | assignment | 값을 대상에 대입합니다: _overviewClickCell=null |
| 1793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseMouseCapture() |
| 1793 | if | 조건에 따라 분기합니다: if (IsMouseCaptured) |
| 1794 | assignment | 값을 대상에 대입합니다: Cursor = IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1794 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1795 | if | 조건에 따라 분기합니다: if (panChanged) |
| 1796 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CancelGesture"]
 N0["L1790 if"]
 M -->|포함| N0
 N1["L1793 if"]
 M -->|포함| N1
 N2["L1795 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `BrushesByColor` · L1802–1802

[Drilling.UI/Views/CManualInspectionMapControl.cs:1802–1802](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1802-L1802)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Brush> Drilling.UI.Views.CManualInspectionDrawing.BrushesByColor |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Brush> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1802 | new | resolved | System.Collections.Generic.Dictionary<string, Brush>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 1802 | variable-initializer | 변수의 초기값을 지정합니다: BrushesByColor = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FlatMenuStyles` · L1805–1864

[Drilling.UI/Views/CManualInspectionMapControl.cs:1805–1864](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1805-L1864)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ResourceDictionary Drilling.UI.Views.CManualInspectionDrawing.FlatMenuStyles |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | ResourceDictionary |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1805 | System.Windows.Markup.XamlReader.Parse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Windows.Markup.XamlReader.Parse(""" <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"> <Style TargetType="ContextMenu"> <Setter Property="OverridesDefaultStyle" Value="True" /> … |
| 1805 | variable-initializer | 변수의 초기값을 지정합니다: FlatMenuStyles = (ResourceDictionary)System.Windows.Markup.XamlReader.Parse(""" <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"> <Style TargetType="ContextMenu"> <Setter Property="OverridesDef |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateContextMenu` · L1866–1872

[Drilling.UI/Views/CManualInspectionMapControl.cs:1866–1872](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1866-L1872)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ContextMenu Drilling.UI.Views.CManualInspectionDrawing.CreateContextMenu(UIElement) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | ContextMenu |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | UIElement | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1868 | new ContextMenu | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1868 | assignment | 값을 대상에 대입합니다: PlacementTarget = owner |
| 1868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ContextMenu { PlacementTarget = owner } |
| 1868 | local-declaration | 지역 변수를 선언합니다: var menu = new ContextMenu { PlacementTarget = owner }; |
| 1868 | variable-initializer | 변수의 초기값을 지정합니다: menu = new ContextMenu { PlacementTarget = owner } |
| 1869 | assignment | 값을 대상에 대입합니다: menu.Resources[key] = FlatMenuStyles[key] |
| 1869 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in FlatMenuStyles.Keys) |
| 1870 | assignment | 값을 대상에 대입합니다: menu.Style = (Style)FlatMenuStyles[typeof(ContextMenu)] |
| 1871 | return | 호출자에게 값 또는 제어를 반환합니다: return menu; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateContextMenu"]
 N0["L1869 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `HeadColors` · L1873–1873

[Drilling.UI/Views/CManualInspectionMapControl.cs:1873–1873](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1873-L1873)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Views.CManualInspectionDrawing.HeadColors |
| 접근/수식자 | Internal / internal, static, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1873 | variable-initializer | 변수의 초기값을 지정합니다: HeadColors = ["#2B7AA7", "#5A9A76", "#A36A9D", "#B38649", "#697DB5", "#B66575", "#5A9BA2", "#8C9454"] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Color` · L1874–1879

[Drilling.UI/Views/CManualInspectionMapControl.cs:1874–1879](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1874-L1879)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:906–906](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L906-L906) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:908–908](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L908-L908) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:980–980](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L980-L980) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1233–1233](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1233-L1233) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1890–1890](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1890-L1890) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1891–1891](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1891-L1891) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1894–1894](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1894-L1894) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1895–1895](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1895-L1895) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1896–1896](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1896-L1896) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1901–1901](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1901-L1901) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1902–1902](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1902-L1902) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1902–1902](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1902-L1902) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1904–1904](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1904-L1904) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1906–1906](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1906-L1906) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1906–1906](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1906-L1906) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1906–1906](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1906-L1906) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1906–1906](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1906-L1906) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1906–1906](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1906-L1906) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1907–1907](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1907-L1907) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1908–1908](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1908-L1908) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1908–1908](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1908-L1908) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1908–1908](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1908-L1908) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1908–1908](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1908-L1908) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1919–1919](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1919-L1919) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1920–1920](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1920-L1920) | Color | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1599–1599](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1599-L1599) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionScatterControl.cs#L308-L308) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionScatterControl.cs#L317-L317) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionScatterControl.cs#L343-L343) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:344–344](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionScatterControl.cs#L344-L344) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionScatterControl.cs#L345-L345) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionScatterControl.cs#L385-L385) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionView.xaml.cs#L638-L638) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:640–640](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionView.xaml.cs#L640-L640) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:641–641](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionView.xaml.cs#L641-L641) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:690–690](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionView.xaml.cs#L690-L690) | CManualInspectionDrawing.Color | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1876 | BrushesByColor.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Brush>.TryGetValue(string, out Brush) |
| 1877 | new BrushConverter().ConvertFromString | unresolved | None |
| 1877 | new BrushConverter | unresolved | None |
| 1877 | brush.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BrushesByColor.TryGetValue(value, out var existing) |
| 1876 | if | 조건에 따라 분기합니다: if (BrushesByColor.TryGetValue(value, out var existing)) |
| 1876 | return | 호출자에게 값 또는 제어를 반환합니다: return existing; |
| 1877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new BrushConverter().ConvertFromString(value) |
| 1877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new BrushConverter() |
| 1877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: brush.Freeze() |
| 1877 | local-declaration | 지역 변수를 선언합니다: var brush = (SolidColorBrush)new BrushConverter().ConvertFromString(value)!; |
| 1877 | variable-initializer | 변수의 초기값을 지정합니다: brush = (SolidColorBrush)new BrushConverter().ConvertFromString(value)! |
| 1878 | assignment | 값을 대상에 대입합니다: BrushesByColor[value] = brush |
| 1878 | return | 호출자에게 값 또는 제어를 반환합니다: return brush; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Color"]
 N0["L1876 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Resource` · L1880–1880

[Drilling.UI/Views/CManualInspectionMapControl.cs:1880–1880](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1880-L1880)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | FrameworkElement | None | False /  |
| key | string | None | False /  |
| fallback | Brush | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1891–1891](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1891-L1891) | Resource | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1880 | owner.TryFindResource | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.TryFindResource(key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Level` · L1881–1885

[Drilling.UI/Views/CManualInspectionMapControl.cs:1881–1885](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1881-L1885)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1905–1905](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1905-L1905) | Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:459–459](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionView.xaml.cs#L459-L459) | CManualInspectionDrawing.Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:533–533](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionView.xaml.cs#L533-L533) | CManualInspectionDrawing.Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:550–550](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionView.xaml.cs#L550-L550) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L94-L94) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L61-L61) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L63-L63) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L66-L66) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L69-L69) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L71-L71) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L75-L75) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L76-L76) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L146-L146) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L35-L35) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L36-L36) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/OffsetInitCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L24-L24) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L59-L59) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L48-L48) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L58-L58) | CManualInspectionDrawing.Level | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1884 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1883 | if | 조건에 따라 분기합니다: if (point.IsMeasurementOffsetInitialized &#124;&#124; !point.HasMeasurementHistory) |
| 1883 | return | 호출자에게 값 또는 제어를 반환합니다: return -1; |
| 1884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(point.MeasurementXUm, point.MeasurementYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) |
| 1884 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionLevels.Evaluate(point.MeasurementXUm, point.MeasurementYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) ?? -1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Level"]
 N0["L1883 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppliedLevel` · L1886–1887

[Drilling.UI/Views/CManualInspectionMapControl.cs:1886–1887](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1886-L1887)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1892–1892](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1892-L1892) | AppliedLevel | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L66-L66) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L264-L264) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L302-L302) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/Program.cs#L303-L303) | CManualInspectionDrawing.AppliedLevel | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1887 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1886 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked &#124;&#124; point.IsMeasurementOffsetInitialized &#124;&#124; !point.HasAppliedOffset ? -1 : CManualInspectionLevels.Evaluate(point.BaseXUm, point.BaseYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) ?? -1 |
| 1887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(point.BaseXUm, point.BaseYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PointBrush` · L1888–1909

[Drilling.UI/Views/CManualInspectionMapControl.cs:1888–1909](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1888-L1909)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.PointBrush(FrameworkElement, Drilling.UI.Views.CManualInspectionUiPoint, string, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | FrameworkElement | None | False /  |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| mode | string | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1890 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1891 | Resource | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) · Drilling.UI/Views/CManualInspectionMapControl.cs:1880 |
| 1891 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1892 | LevelBrush | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1917 |
| 1892 | AppliedLevel | resolved | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1886 |
| 1894 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1895 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1896 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1899 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1899 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1900 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1900 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1900 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1900 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1901 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1902 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1902 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1904 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1904 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1905 | LevelBrush | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1917 |
| 1905 | Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 1906 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1906 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1906 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1906 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1906 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1907 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1908 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1908 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1908 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1908 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1890 | if | 조건에 따라 분기합니다: if (mode == "offsetplain") |
| 1890 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#DBE4EA"); |
| 1891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Resource(owner, "ReviewMaskBackgroundBrush", Color("#EFF2F5")) |
| 1891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#EFF2F5") |
| 1891 | if | 조건에 따라 분기합니다: if (point.IsMasked) |
| 1891 | return | 호출자에게 값 또는 제어를 반환합니다: return Resource(owner, "ReviewMaskBackgroundBrush", Color("#EFF2F5")); |
| 1892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelBrush(AppliedLevel(point, snapshot), snapshot) |
| 1892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppliedLevel(point, snapshot) |
| 1892 | if | 조건에 따라 분기합니다: if (mode == "applied") |
| 1892 | return | 호출자에게 값 또는 제어를 반환합니다: return LevelBrush(AppliedLevel(point, snapshot), snapshot); |
| 1894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1894 | if | 조건에 따라 분기합니다: if (point.WorkingJudge == "NG") |
| 1894 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D16776"); |
| 1895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D39A45") |
| 1895 | if | 조건에 따라 분기합니다: if (point.WorkingJudge == "ERROR") |
| 1895 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D39A45"); |
| 1896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1896 | if | 조건에 따라 분기합니다: if (point.IsMeasurementOffsetInitialized) |
| 1896 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#DBE4EA"); |
| 1897 | if | 조건에 따라 분기합니다: if (mode == "offsetdiff") |
| 1899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateDeltaXUm ?? 0) |
| 1899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateDeltaYUm ?? 0) |
| 1899 | local-declaration | 지역 변수를 선언합니다: var dx=Math.Abs(point.CandidateDeltaXUm ?? 0); |
| 1899 | local-declaration | 지역 변수를 선언합니다: var dy=Math.Abs(point.CandidateDeltaYUm ?? 0); |
| 1899 | variable-initializer | 변수의 초기값을 지정합니다: dx=Math.Abs(point.CandidateDeltaXUm ?? 0) |
| 1899 | variable-initializer | 변수의 초기값을 지정합니다: dy=Math.Abs(point.CandidateDeltaYUm ?? 0) |
| 1900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(dx,dy) |
| 1900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)) |
| 1900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateXUm ?? point.BaseXUm) |
| 1900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateYUm ?? point.BaseYUm) |
| 1900 | local-declaration | 지역 변수를 선언합니다: var change=Math.Max(dx,dy); |
| 1900 | local-declaration | 지역 변수를 선언합니다: var total=Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)); |
| 1900 | variable-initializer | 변수의 초기값을 지정합니다: change=Math.Max(dx,dy) |
| 1900 | variable-initializer | 변수의 초기값을 지정합니다: total=Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)) |
| 1901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1901 | if | 조건에 따라 분기합니다: if (change>snapshot.DeltaLimitUm+1e-9&#124;&#124;total>snapshot.TotalLimitUm+1e-9) |
| 1901 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D16776"); |
| 1902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#4A8FD8") |
| 1902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#AAB7C4") |
| 1902 | conditional-expression | 조건에 따라 결과식을 선택합니다: change>5e-4?Color("#4A8FD8"):Color("#AAB7C4") |
| 1902 | return | 호출자에게 값 또는 제어를 반환합니다: return change>5e-4?Color("#4A8FD8"):Color("#AAB7C4"); |
| 1904 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(HeadColors[Math.Max(0, point.HeadNo - 1) % HeadColors.Length]) |
| 1904 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.HeadNo - 1) |
| 1904 | if | 조건에 따라 분기합니다: if (mode == "head") |
| 1904 | return | 호출자에게 값 또는 제어를 반환합니다: return Color(HeadColors[Math.Max(0, point.HeadNo - 1) % HeadColors.Length]); |
| 1905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelBrush(Level(point, snapshot), snapshot) |
| 1905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Level(point, snapshot) |
| 1905 | if | 조건에 따라 분기합니다: if (mode is "level" or "offsetpreview") |
| 1905 | return | 호출자에게 값 또는 제어를 반환합니다: return LevelBrush(Level(point, snapshot), snapshot); |
| 1906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#3B9870") |
| 1906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#7899A8") |
| 1906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#77A6CD") |
| 1906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#A482BE") |
| 1906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1906 | if | 조건에 따라 분기합니다: if (mode == "source") |
| 1906 | return | 호출자에게 값 또는 제어를 반환합니다: return point.Source switch { "MEASURED" => Color("#3B9870"), "IMPORTED" => Color("#7899A8"), "INTERPOLATED" => Color("#77A6CD"), "MANUAL" => Color("#A482BE"), _ => Color("#DBE4EA") }; |
| 1906 | switch-expression | 값별 결과식을 선택합니다: point.Source switch { "MEASURED" => Color("#3B9870"), "IMPORTED" => Color("#7899A8"), "INTERPOLATED" => Color("#77A6CD"), "MANUAL" => Color("#A482BE"), _ => Color("#DBE4EA") } |
| 1907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#638CA8") |
| 1907 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.UsesAppliedMeasurement ? Color("#638CA8") : point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") } |
| 1907 | return | 호출자에게 값 또는 제어를 반환합니다: return point.UsesAppliedMeasurement ? Color("#638CA8") : point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") }; |
| 1908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#3B9870") |
| 1908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D39A45") |
| 1908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1908 | switch-expression | 값별 결과식을 선택합니다: point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PointBrush"]
 N0["L1890 if"]
 M -->|포함| N0
 N1["L1891 if"]
 M -->|포함| N1
 N2["L1892 if"]
 M -->|포함| N2
 N3["L1894 if"]
 M -->|포함| N3
 N4["L1895 if"]
 M -->|포함| N4
 N5["L1896 if"]
 M -->|포함| N5
 N6["L1897 if"]
 M -->|포함| N6
 N7["L1901 if"]
 N6 -->|포함| N7
 N8["L1904 if"]
 M -->|포함| N8
 N9["L1905 if"]
 M -->|포함| N9
 N10["L1906 if"]
 M -->|포함| N10
 N11["L1906 switch-expression"]
 M -->|포함| N11
 N12["L1908 switch-expression"]
 M -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MeasurementOrigin` · L1910–1916

[Drilling.UI/Views/CManualInspectionMapControl.cs:1910–1916](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1910-L1916)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1488–1488](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1488-L1488) | CManualInspectionDrawing.MeasurementOrigin | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:498–498](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionScatterControl.cs#L498-L498) | CManualInspectionDrawing.MeasurementOrigin | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1910 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "사용 제외" : point.IsMeasurementOffsetInitialized ? "측정 보정 초기화 · 새 측정 전" : point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" :  |
| 1911 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMeasurementOffsetInitialized ? "측정 보정 초기화 · 새 측정 전" : point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED"  |
| 1912 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1913 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1914 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1915 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Source == "MEASURED" ? "실측" : "측정 전" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LevelBrush` · L1917–1920

[Drilling.UI/Views/CManualInspectionMapControl.cs:1917–1920](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1917-L1920)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| level | int | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1892–1892](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1892-L1892) | LevelBrush | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1905–1905](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1905-L1905) | LevelBrush | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1919 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1920 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1918 | conditional-expression | 조건에 따라 결과식을 선택합니다: level >= 0 && level < snapshot.LevelColors.Count ? Color(snapshot.LevelColors[level]) : Color("#DBE4EA") |
| 1919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(snapshot.LevelColors[level]) |
| 1920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Marker` · L1921–1939

[Drilling.UI/Views/CManualInspectionMapControl.cs:1921–1939](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1921-L1939)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionDrawing.Marker(DrawingContext, Point, double, Brush, string, bool) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| dc | DrawingContext | None | False /  |
| at | Point | None | False /  |
| radius | double | None | False /  |
| color | Brush | None | False /  |
| shape | string | None | False /  |
| hollow | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:347–348](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionScatterControl.cs#L347-L348) | CManualInspectionDrawing.Marker | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionScatterControl.cs#L386-L386) | CManualInspectionDrawing.Marker | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1923 | new Pen | unresolved | None |
| 1925 | dc.DrawRectangle | unresolved | None |
| 1925 | new Rect | unresolved | None |
| 1928 | new StreamGeometry | unresolved | None |
| 1929 | geometry.Open | unresolved | None |
| 1931 | drawing.BeginFigure | unresolved | None |
| 1931 | new Point | unresolved | None |
| 1932 | drawing.LineTo | unresolved | None |
| 1932 | new Point | unresolved | None |
| 1933 | drawing.LineTo | unresolved | None |
| 1933 | new Point | unresolved | None |
| 1934 | drawing.LineTo | unresolved | None |
| 1934 | new Point | unresolved | None |
| 1936 | geometry.Freeze | unresolved | None |
| 1936 | dc.DrawGeometry | unresolved | None |
| 1938 | dc.DrawEllipse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(color, 1.5) |
| 1923 | conditional-expression | 조건에 따라 결과식을 선택합니다: hollow ? new Pen(color, 1.5) : null |
| 1923 | local-declaration | 지역 변수를 선언합니다: var pen = hollow ? new Pen(color, 1.5) : null; |
| 1923 | variable-initializer | 변수의 초기값을 지정합니다: pen = hollow ? new Pen(color, 1.5) : null |
| 1924 | conditional-expression | 조건에 따라 결과식을 선택합니다: hollow ? null : color |
| 1924 | local-declaration | 지역 변수를 선언합니다: var fill = hollow ? null : color; |
| 1924 | variable-initializer | 변수의 초기값을 지정합니다: fill = hollow ? null : color |
| 1925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawRectangle(fill, pen, new Rect(at.X - radius, at.Y - radius, radius * 2, radius * 2)) |
| 1925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(at.X - radius, at.Y - radius, radius * 2, radius * 2) |
| 1925 | if | 조건에 따라 분기합니다: if (shape == "square") |
| 1926 | else | 앞 조건이 거짓인 경로입니다: else |
| 1926 | if | 조건에 따라 분기합니다: if (shape == "diamond") |
| 1928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 1928 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 1928 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 1929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 1929 | variable-initializer | 변수의 초기값을 지정합니다: drawing = geometry.Open() |
| 1929 | using | 자원 사용과 정리 범위를 지정합니다: using (var drawing = geometry.Open()) |
| 1931 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.BeginFigure(new Point(at.X, at.Y - radius), !hollow, true) |
| 1931 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X, at.Y - radius) |
| 1932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X + radius, at.Y), true, false) |
| 1932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X + radius, at.Y) |
| 1933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X, at.Y + radius), true, false) |
| 1933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X, at.Y + radius) |
| 1934 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X - radius, at.Y), true, false) |
| 1934 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X - radius, at.Y) |
| 1936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 1936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawGeometry(fill, pen, geometry) |
| 1938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawEllipse(fill, pen, at, radius, radius) |
| 1938 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Marker"]
 N0["L1925 if"]
 M -->|포함| N0
 N1["L1926 else"]
 N0 -->|포함| N1
 N2["L1926 if"]
 N0 -->|포함| N2
 N3["L1929 using"]
 N1 -->|포함| N3
 N4["L1938 else"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Text` · L1940–1949

[Drilling.UI/Views/CManualInspectionMapControl.cs:1940–1949](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1940-L1949)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionDrawing.Text(DrawingContext, FrameworkElement, string, Point, double, Brush?, bool, double, bool) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102313:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| drawing | DrawingContext | None | False /  |
| owner | FrameworkElement | None | False /  |
| text | string | None | False /  |
| origin | Point | None | False /  |
| size | double | None | False /  |
| color | Brush? | None | False /  |
| bold | bool | None | True / false |
| maxWidth | double | None | True / Infinity |
| singleLine | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1943 | new FormattedText | unresolved | None |
| 1944 | new Typeface | unresolved | None |
| 1944 | new FontFamily | unresolved | None |
| 1945 | VisualTreeHelper.GetDpi | unresolved | None |
| 1946 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1946 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1948 | drawing.DrawText | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, … |
| 1943 | local-declaration | 지역 변수를 선언합니다: var ft = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, c |
| 1943 | variable-initializer | 변수의 초기값을 지정합니다: ft = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, color |
| 1944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal) |
| 1944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FontFamily("Segoe UI") |
| 1944 | conditional-expression | 조건에 따라 결과식을 선택합니다: bold ? FontWeights.SemiBold : FontWeights.Normal |
| 1945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualTreeHelper.GetDpi(owner) |
| 1946 | assignment | 값을 대상에 대입합니다: ft.MaxTextWidth = Math.Max(1, maxWidth) |
| 1946 | assignment | 값을 대상에 대입합니다: ft.Trimming = TextTrimming.CharacterEllipsis |
| 1946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(maxWidth) |
| 1946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, maxWidth) |
| 1946 | if | 조건에 따라 분기합니다: if (double.IsFinite(maxWidth)) |
| 1947 | assignment | 값을 대상에 대입합니다: ft.MaxLineCount = 1 |
| 1947 | if | 조건에 따라 분기합니다: if (singleLine) |
| 1948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.DrawText(ft, origin) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Text"]
 N0["L1946 if"]
 M -->|포함| N0
 N1["L1947 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetClassNameCore` · L1955–1955

[Drilling.UI/Views/CManualInspectionMapControl.cs:1955–1955](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1955-L1955)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSurfacePeer.GetClassNameCore() |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:113124:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1955 | Owner.GetType | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1955 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Owner.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAutomationControlTypeCore` · L1956–1956

[Drilling.UI/Views/CManualInspectionMapControl.cs:1956–1956](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionMapControl.cs#L1956-L1956)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | AutomationControlType Drilling.UI.Views.CManualInspectionSurfacePeer.GetAutomationControlTypeCore() |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | AutomationControlType |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:113124:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionMapControl.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
