# Drilling.UI/Views/CManualInspectionMapControl.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 334508dfcdd0c95cd1d90d08f0948aef58be70add715032f7b7f0363dd755237 |
| 파일 분류 | code |
| 원본 크기/행 | 113,117 bytes / 1,903 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/717db3c6a3d9813f8e17.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSelectionEventArgs | ClassDeclaration | 12–20 | CManualInspectionSelectionEventArgs: EventArgs |
| CManualInspectionOperationEventArgs | ClassDeclaration | 22–28 | CManualInspectionOperationEventArgs: EventArgs |
| CManualInspectionMapControl | ClassDeclaration | 35–1744 | CManualInspectionMapControl: Control |
| Slot | RecordDeclaration | 41–41 | Slot |
| CellLabel | RecordDeclaration | 50–50 | CellLabel |
| ClickSelection | RecordDeclaration | 86–86 | ClickSelection |
| CManualInspectionDrawing | ClassDeclaration | 1746–1896 | CManualInspectionDrawing |
| CManualInspectionSurfacePeer | ClassDeclaration | 1899–1903 | CManualInspectionSurfacePeer: FrameworkElementAutomationPeer(owner) |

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
| _frames | FieldDeclaration | L48–48 | System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)> Drilling.UI.Views.CManualInspectionMapControl._frames |
| _cellHeaders | FieldDeclaration | L49–49 | System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)> Drilling.UI.Views.CManualInspectionMapControl._cellHeaders |
| _cellLabels | FieldDeclaration | L51–51 | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel> Drilling.UI.Views.CManualInspectionMapControl._cellLabels |
| _cellLabelLayoutKey | FieldDeclaration | L52–52 | string Drilling.UI.Views.CManualInspectionMapControl._cellLabelLayoutKey |
| _overviewPolygons | FieldDeclaration | L53–53 | System.Collections.Generic.Dictionary<string, Point[]> Drilling.UI.Views.CManualInspectionMapControl._overviewPolygons |
| _overviewFrames | FieldDeclaration | L54–54 | System.Collections.Generic.List<Point[]> Drilling.UI.Views.CManualInspectionMapControl._overviewFrames |
| _hitPolygons | FieldDeclaration | L55–55 | System.Collections.Generic.List<Point[]?> Drilling.UI.Views.CManualInspectionMapControl._hitPolygons |
| _showCellOverview | FieldDeclaration | L56–56 | bool Drilling.UI.Views.CManualInspectionMapControl._showCellOverview |
| _preserveCellPlacement | FieldDeclaration | L57–57 | bool Drilling.UI.Views.CManualInspectionMapControl._preserveCellPlacement |
| _arrangeHeadGroupsHorizontally | FieldDeclaration | L58–58 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeHeadGroupsHorizontally |
| _arrangeCellGroupsByRecipeLayout | FieldDeclaration | L59–59 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeCellGroupsByRecipeLayout |
| _fitCellGroupsToViewport | FieldDeclaration | L60–60 | bool Drilling.UI.Views.CManualInspectionMapControl._fitCellGroupsToViewport |
| _hasRecipeLayout | FieldDeclaration | L61–61 | bool Drilling.UI.Views.CManualInspectionMapControl._hasRecipeLayout |
| _hasCompactCellLayout | FieldDeclaration | L62–62 | bool Drilling.UI.Views.CManualInspectionMapControl._hasCompactCellLayout |
| _cellLayoutFingerprint | FieldDeclaration | L63–63 | string Drilling.UI.Views.CManualInspectionMapControl._cellLayoutFingerprint |
| _fingerprintedLayouts | FieldDeclaration | L64–64 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? Drilling.UI.Views.CManualInspectionMapControl._fingerprintedLayouts |
| _fingerprintGlassWidth | FieldDeclaration | L65–65 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassWidth |
| _fingerprintGlassHeight | FieldDeclaration | L65–65 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassHeight |
| _fingerprintYDown | FieldDeclaration | L66–67 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintYDown |
| _fingerprintOverview | FieldDeclaration | L66–67 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintOverview |
| _fingerprintPlacement | FieldDeclaration | L66–67 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintPlacement |
| _fingerprintHeadRow | FieldDeclaration | L66–67 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintHeadRow |
| _fingerprintCellGroupLayout | FieldDeclaration | L66–67 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintCellGroupLayout |
| _fingerprintFitCellGroups | FieldDeclaration | L66–67 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintFitCellGroups |
| _glassBounds | FieldDeclaration | L68–68 | Rect Drilling.UI.Views.CManualInspectionMapControl._glassBounds |
| _allCellsButton | FieldDeclaration | L69–69 | Rect Drilling.UI.Views.CManualInspectionMapControl._allCellsButton |
| _hitBuckets | FieldDeclaration | L70–70 | System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>> Drilling.UI.Views.CManualInspectionMapControl._hitBuckets |
| _pointByKey | FieldDeclaration | L71–71 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionMapControl._pointByKey |
| _visibleKeys | FieldDeclaration | L72–72 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionMapControl._visibleKeys |
| _snapshot | FieldDeclaration | L73–73 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.CManualInspectionMapControl._snapshot |
| _representative | FieldDeclaration | L74–74 | string? Drilling.UI.Views.CManualInspectionMapControl._representative |
| _focusKey | FieldDeclaration | L75–75 | string? Drilling.UI.Views.CManualInspectionMapControl._focusKey |
| _keyboardAnchorKey | FieldDeclaration | L76–76 | string? Drilling.UI.Views.CManualInspectionMapControl._keyboardAnchorKey |
| _publishingKeyboardSelection | FieldDeclaration | L77–77 | bool Drilling.UI.Views.CManualInspectionMapControl._publishingKeyboardSelection |
| _colorMode | FieldDeclaration | L78–78 | string Drilling.UI.Views.CManualInspectionMapControl._colorMode |
| _layoutSignature | FieldDeclaration | L79–79 | string Drilling.UI.Views.CManualInspectionMapControl._layoutSignature |
| _layoutDirty | FieldDeclaration | L80–80 | bool Drilling.UI.Views.CManualInspectionMapControl._layoutDirty |
| _gesture | FieldDeclaration | L81–81 | bool Drilling.UI.Views.CManualInspectionMapControl._gesture |
| _panning | FieldDeclaration | L82–82 | bool Drilling.UI.Views.CManualInspectionMapControl._panning |
| _additive | FieldDeclaration | L83–83 | bool Drilling.UI.Views.CManualInspectionMapControl._additive |
| _moved | FieldDeclaration | L84–84 | bool Drilling.UI.Views.CManualInspectionMapControl._moved |
| _overviewClickCell | FieldDeclaration | L85–85 | int? Drilling.UI.Views.CManualInspectionMapControl._overviewClickCell |
| _selectionBeforeClick | FieldDeclaration | L87–87 | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection? Drilling.UI.Views.CManualInspectionMapControl._selectionBeforeClick |
| _canRestoreClickSelection | FieldDeclaration | L88–88 | bool Drilling.UI.Views.CManualInspectionMapControl._canRestoreClickSelection |
| _previousPressWasOverview | FieldDeclaration | L89–89 | bool Drilling.UI.Views.CManualInspectionMapControl._previousPressWasOverview |
| _start | FieldDeclaration | L90–90 | Point Drilling.UI.Views.CManualInspectionMapControl._start |
| _last | FieldDeclaration | L91–91 | Point Drilling.UI.Views.CManualInspectionMapControl._last |
| _startPan | FieldDeclaration | L92–92 | Vector Drilling.UI.Views.CManualInspectionMapControl._startPan |
| _pan | FieldDeclaration | L93–93 | Vector Drilling.UI.Views.CManualInspectionMapControl._pan |
| _zoom | FieldDeclaration | L94–94 | double Drilling.UI.Views.CManualInspectionMapControl._zoom |
| _hoverKey | FieldDeclaration | L95–95 | string? Drilling.UI.Views.CManualInspectionMapControl._hoverKey |
| _tip | FieldDeclaration | L96–96 | ToolTip Drilling.UI.Views.CManualInspectionMapControl._tip |
| _measurementBlinkTimer | FieldDeclaration | L97–97 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkTimer |
| _measurementBlinkKeys | FieldDeclaration | L98–98 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkKeys |
| _measurementBlinkVisible | FieldDeclaration | L99–99 | bool Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkVisible |
| _locationBlinkTimer | FieldDeclaration | L100–100 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTimer |
| _locatedPointKey | FieldDeclaration | L101–101 | string? Drilling.UI.Views.CManualInspectionMapControl._locatedPointKey |
| _locationBlinkVisible | FieldDeclaration | L102–102 | bool Drilling.UI.Views.CManualInspectionMapControl._locationBlinkVisible |
| _locationBlinkTicks | FieldDeclaration | L103–103 | int Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTicks |
| SelectionRequested | EventFieldDeclaration | L105–105 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.SelectionRequested |
| OperationRequested | EventFieldDeclaration | L106–106 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.OperationRequested |
| ValueInputRequested | EventFieldDeclaration | L107–107 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.ValueInputRequested |
| ViewChanged | EventFieldDeclaration | L108–108 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.ViewChanged |
| CellRequested | EventFieldDeclaration | L109–109 | System.EventHandler<int>? Drilling.UI.Views.CManualInspectionMapControl.CellRequested |
| AllCellsRequested | EventFieldDeclaration | L110–110 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.AllCellsRequested |
| MessageRequested | EventFieldDeclaration | L111–111 | System.Action<string>? Drilling.UI.Views.CManualInspectionMapControl.MessageRequested |
| OperationMenuFactory | PropertyDeclaration | L112–112 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory |
| get_OperationMenuFactory | GetAccessorDeclaration | L112–112 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory.get |
| set_OperationMenuFactory | SetAccessorDeclaration | L112–112 | void Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory.set |
| Zoom | PropertyDeclaration | L113–113 | double Drilling.UI.Views.CManualInspectionMapControl.Zoom |
| Pan | PropertyDeclaration | L114–114 | Vector Drilling.UI.Views.CManualInspectionMapControl.Pan |
| IsPanTool | PropertyDeclaration | L115–115 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool |
| get_IsPanTool | GetAccessorDeclaration | L115–115 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool.get |
| set_IsPanTool | SetAccessorDeclaration | L115–115 | void Drilling.UI.Views.CManualInspectionMapControl.IsPanTool.set |
| IsReadOnly | PropertyDeclaration | L116–116 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly |
| get_IsReadOnly | GetAccessorDeclaration | L116–116 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.get |
| set_IsReadOnly | SetAccessorDeclaration | L116–116 | void Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.set |
| UseCompactShotToolTips | PropertyDeclaration | L117–117 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips |
| get_UseCompactShotToolTips | GetAccessorDeclaration | L117–117 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.get |
| set_UseCompactShotToolTips | SetAccessorDeclaration | L117–117 | void Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.set |
| DisplayValuesInMm | PropertyDeclaration | L118–122 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm |
| get_DisplayValuesInMm | GetAccessorDeclaration | L120–120 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.get |
| set_DisplayValuesInMm | SetAccessorDeclaration | L121–121 | void Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.set |
| ShowTileValues | PropertyDeclaration | L123–127 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues |
| get_ShowTileValues | GetAccessorDeclaration | L125–125 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.get |
| set_ShowTileValues | SetAccessorDeclaration | L126–126 | void Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.set |
| _showMeasuredTileValues | FieldDeclaration | L128–128 | bool Drilling.UI.Views.CManualInspectionMapControl._showMeasuredTileValues |
| ShowMeasuredTileValues | PropertyDeclaration | L129–133 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues |
| get_ShowMeasuredTileValues | GetAccessorDeclaration | L131–131 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.get |
| set_ShowMeasuredTileValues | SetAccessorDeclaration | L132–132 | void Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.set |
| ShowMapDescription | PropertyDeclaration | L134–144 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription |
| get_ShowMapDescription | GetAccessorDeclaration | L136–136 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.get |
| set_ShowMapDescription | SetAccessorDeclaration | L137–143 | void Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.set |
| ShowAllCellsButton | PropertyDeclaration | L145–155 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton |
| get_ShowAllCellsButton | GetAccessorDeclaration | L147–147 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.get |
| set_ShowAllCellsButton | SetAccessorDeclaration | L148–154 | void Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.set |
| _showTileValues | FieldDeclaration | L156–156 | bool Drilling.UI.Views.CManualInspectionMapControl._showTileValues |
| _displayValuesInMm | FieldDeclaration | L157–157 | bool Drilling.UI.Views.CManualInspectionMapControl._displayValuesInMm |
| _showMapDescription | FieldDeclaration | L158–158 | bool Drilling.UI.Views.CManualInspectionMapControl._showMapDescription |
| _showAllCellsButton | FieldDeclaration | L159–159 | bool Drilling.UI.Views.CManualInspectionMapControl._showAllCellsButton |
| _maximumTileHeight | FieldDeclaration | L160–160 | double Drilling.UI.Views.CManualInspectionMapControl._maximumTileHeight |
| _limitShotTileSize | FieldDeclaration | L161–161 | bool Drilling.UI.Views.CManualInspectionMapControl._limitShotTileSize |
| LimitShotTileSize | PropertyDeclaration | L163–173 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize |
| get_LimitShotTileSize | GetAccessorDeclaration | L165–165 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.get |
| set_LimitShotTileSize | SetAccessorDeclaration | L166–172 | void Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.set |
| MaximumTileHeight | PropertyDeclaration | L175–186 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight |
| get_MaximumTileHeight | GetAccessorDeclaration | L177–177 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.get |
| set_MaximumTileHeight | SetAccessorDeclaration | L178–185 | void Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.set |
| .ctor | ConstructorDeclaration | L188–220 | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() |
| OnCreateAutomationPeer | MethodDeclaration | L222–222 | AutomationPeer Drilling.UI.Views.CManualInspectionMapControl.OnCreateAutomationPeer() |
| Configure | MethodDeclaration | L224–325 | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) |
| ResetView | MethodDeclaration | L327–333 | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() |
| RestoreView | MethodDeclaration | L335–342 | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) |
| PanBy | MethodDeclaration | L344–349 | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) |
| TryCancelGesture | MethodDeclaration | L350–355 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() |
| ZoomAt | MethodDeclaration | L357–368 | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) |
| BuildLayout | MethodDeclaration | L370–602 | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() |
| TryGetCompactCellGrid | MethodDeclaration | L604–637 | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) |
| CenterX | LocalFunctionStatement | L616–616 | double CenterX(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| CenterY | LocalFunctionStatement | L617–617 | double CenterY(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| SpanX | LocalFunctionStatement | L618–619 | double SpanX(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| SpanY | LocalFunctionStatement | L620–621 | double SpanY(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| TryGetPhysicalCellGroupGrid | MethodDeclaration | L639–670 | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) |
| AxisBands | MethodDeclaration | L672–690 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) |
| ClosestBand | MethodDeclaration | L692–698 | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) |
| ValidCompactLayout | MethodDeclaration | L700–704 | bool Drilling.UI.Views.CManualInspectionMapControl.ValidCompactLayout(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| BuildRecipeOverview | MethodDeclaration | L706–773 | bool Drilling.UI.Views.CManualInspectionMapControl.BuildRecipeOverview(double, double) |
| Display | LocalFunctionStatement | L734–735 | Point Display(double, double) |
| Affine | LocalFunctionStatement | L755–755 | Point Affine(double, double) |
| Bounds | MethodDeclaration | L775–776 | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) |
| OnRender | MethodDeclaration | L778–972 | void Drilling.UI.Views.CManualInspectionMapControl.OnRender(DrawingContext) |
| CompactFrameTitle | MethodDeclaration | L974–976 | string Drilling.UI.Views.CManualInspectionMapControl.CompactFrameTitle(string) |
| DrawTileValues | MethodDeclaration | L978–1009 | void Drilling.UI.Views.CManualInspectionMapControl.DrawTileValues(DrawingContext, Drilling.UI.Views.CManualInspectionUiPoint, Rect, Brush, bool) |
| TileValueFontSize | MethodDeclaration | L1011–1012 | double Drilling.UI.Views.CManualInspectionMapControl.TileValueFontSize(Size, int) |
| IsOffsetMode | PropertyDeclaration | L1014–1014 | bool Drilling.UI.Views.CManualInspectionMapControl.IsOffsetMode |
| DisplayNumber | MethodDeclaration | L1016–1024 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) |
| DisplayPair | MethodDeclaration | L1026–1026 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) |
| DisplayUnit | PropertyDeclaration | L1027–1027 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayUnit |
| MatrixShotName | MethodDeclaration | L1029–1041 | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) |
| PointDisplayIdentity | MethodDeclaration | L1043–1047 | string Drilling.UI.Views.CManualInspectionMapControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) |
| BuildCellLabels | MethodDeclaration | L1049–1091 | void Drilling.UI.Views.CManualInspectionMapControl.BuildCellLabels(Rect) |
| At | LocalFunctionStatement | L1073–1074 | Rect At(double) |
| InsideCell | LocalFunctionStatement | L1083–1084 | bool InsideCell(Rect) |
| ClipToViewport | MethodDeclaration | L1093–1115 | System.Collections.Generic.IReadOnlyList<Point> Drilling.UI.Views.CManualInspectionMapControl.ClipToViewport(System.Collections.Generic.IReadOnlyList<Point>, Rect) |
| Clip | LocalFunctionStatement | L1095–1108 | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) |
| AtX | LocalFunctionStatement | L1109–1109 | Point AtX(Point, Point, double) |
| AtY | LocalFunctionStatement | L1110–1110 | Point AtY(Point, Point, double) |
| UpdateMeasurementBlink | MethodDeclaration | L1117–1138 | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() |
| AdvanceMeasurementBlink | MethodDeclaration | L1140–1146 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() |
| LocatePoint | MethodDeclaration | L1149–1156 | bool Drilling.UI.Views.CManualInspectionMapControl.LocatePoint(string) |
| ClearLocationBlink | MethodDeclaration | L1158–1162 | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() |
| AdvanceLocationBlink | MethodDeclaration | L1164–1169 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() |
| DrawMeasurementBlink | MethodDeclaration | L1171–1195 | void Drilling.UI.Views.CManualInspectionMapControl.DrawMeasurementBlink(DrawingContext, Rect) |
| Screen | MethodDeclaration | L1197–1197 | Point Drilling.UI.Views.CManualInspectionMapControl.Screen(Point) |
| Screen | MethodDeclaration | L1198–1198 | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) |
| Inset | MethodDeclaration | L1199–1203 | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) |
| SelectionOutlineMetrics | MethodDeclaration | L1205–1216 | (double Inset, double OuterThickness, double AccentThickness) Drilling.UI.Views.CManualInspectionMapControl.SelectionOutlineMetrics(double, bool) |
| InsetPolygon | MethodDeclaration | L1217–1224 | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) |
| PolygonGeometry | MethodDeclaration | L1225–1231 | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) |
| DrawPolygon | MethodDeclaration | L1232–1237 | void Drilling.UI.Views.CManualInspectionMapControl.DrawPolygon(DrawingContext, Point[], Brush?, Pen?) |
| AxisAligned | MethodDeclaration | L1238–1239 | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) |
| ContainsPolygon | MethodDeclaration | L1240–1250 | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) |
| TileTextBrush | MethodDeclaration | L1251–1257 | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) |
| Linear | LocalFunctionStatement | L1254–1254 | double Linear(byte) |
| AddHit | MethodDeclaration | L1258–1270 | void Drilling.UI.Views.CManualInspectionMapControl.AddHit(Drilling.UI.Views.CManualInspectionUiPoint, Rect, Rect, Point[]?) |
| Hit | MethodDeclaration | L1271–1282 | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) |
| HitCell | MethodDeclaration | L1284–1292 | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) |
| HitOverviewCell | MethodDeclaration | L1293–1310 | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) |
| HitAllCells | MethodDeclaration | L1311–1313 | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) |
| ActivateCellHeader | MethodDeclaration | L1314–1330 | bool Drilling.UI.Views.CManualInspectionMapControl.ActivateCellHeader(Point, bool) |
| OnMouseLeftButtonDown | MethodDeclaration | L1332–1340 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeftButtonDown(MouseButtonEventArgs) |
| BeginPointerGesture | MethodDeclaration | L1342–1372 | void Drilling.UI.Views.CManualInspectionMapControl.BeginPointerGesture(Point, ModifierKeys, int) |
| TryResetOnDoubleClick | MethodDeclaration | L1374–1383 | bool Drilling.UI.Views.CManualInspectionMapControl.TryResetOnDoubleClick(int) |
| RememberSelectionBeforeClick | MethodDeclaration | L1385–1389 | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() |
| CompleteClickSelectionTracking | MethodDeclaration | L1391–1395 | void Drilling.UI.Views.CManualInspectionMapControl.CompleteClickSelectionTracking(bool, bool) |
| InvalidateClickSelection | MethodDeclaration | L1397–1397 | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() |
| OnMouseMove | MethodDeclaration | L1399–1427 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseMove(MouseEventArgs) |
| BuildShotToolTip | MethodDeclaration | L1429–1453 | string Drilling.UI.Views.CManualInspectionMapControl.BuildShotToolTip(Drilling.UI.Views.CManualInspectionUiPoint) |
| Axis | LocalFunctionStatement | L1439–1440 | string Axis(double?) |
| OnMouseLeftButtonUp | MethodDeclaration | L1455–1459 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeftButtonUp(MouseButtonEventArgs) |
| UpdatePointerGesture | MethodDeclaration | L1461–1468 | void Drilling.UI.Views.CManualInspectionMapControl.UpdatePointerGesture(Point) |
| CompletePointerGesture | MethodDeclaration | L1470–1502 | bool Drilling.UI.Views.CManualInspectionMapControl.CompletePointerGesture(Point) |
| SelectRectangle | MethodDeclaration | L1504–1509 | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) |
| OnLostMouseCapture | MethodDeclaration | L1511–1515 | void Drilling.UI.Views.CManualInspectionMapControl.OnLostMouseCapture(MouseEventArgs) |
| OnMouseLeave | MethodDeclaration | L1517–1521 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeave(MouseEventArgs) |
| OnMouseWheel | MethodDeclaration | L1523–1529 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseWheel(MouseWheelEventArgs) |
| OnMouseRightButtonDown | MethodDeclaration | L1531–1551 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseRightButtonDown(MouseButtonEventArgs) |
| ShowOperationMenu | MethodDeclaration | L1553–1623 | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() |
| OnPreviewKeyDown | MethodDeclaration | L1625–1632 | void Drilling.UI.Views.CManualInspectionMapControl.OnPreviewKeyDown(KeyEventArgs) |
| HandleMapKey | MethodDeclaration | L1634–1652 | bool Drilling.UI.Views.CManualInspectionMapControl.HandleMapKey(Key, ModifierKeys, bool) |
| TryCloseOperationMenu | MethodDeclaration | L1654–1660 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() |
| SelectDirectionalPoint | MethodDeclaration | L1662–1716 | void Drilling.UI.Views.CManualInspectionMapControl.SelectDirectionalPoint(Key, bool, bool) |
| Centre | LocalFunctionStatement | L1674–1674 | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| RevealPoint | MethodDeclaration | L1718–1732 | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) |
| CancelGesture | MethodDeclaration | L1734–1743 | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) |
| BrushesByColor | FieldDeclaration | L1748–1748 | System.Collections.Generic.Dictionary<string, Brush> Drilling.UI.Views.CManualInspectionDrawing.BrushesByColor |
| FlatMenuStyles | FieldDeclaration | L1751–1810 | ResourceDictionary Drilling.UI.Views.CManualInspectionDrawing.FlatMenuStyles |
| CreateContextMenu | MethodDeclaration | L1812–1818 | ContextMenu Drilling.UI.Views.CManualInspectionDrawing.CreateContextMenu(UIElement) |
| HeadColors | FieldDeclaration | L1819–1819 | string[] Drilling.UI.Views.CManualInspectionDrawing.HeadColors |
| Color | MethodDeclaration | L1820–1825 | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) |
| Resource | MethodDeclaration | L1826–1826 | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) |
| Level | MethodDeclaration | L1827–1831 | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| AppliedLevel | MethodDeclaration | L1832–1833 | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| PointBrush | MethodDeclaration | L1834–1855 | Brush Drilling.UI.Views.CManualInspectionDrawing.PointBrush(FrameworkElement, Drilling.UI.Views.CManualInspectionUiPoint, string, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| MeasurementOrigin | MethodDeclaration | L1856–1862 | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) |
| LevelBrush | MethodDeclaration | L1863–1866 | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| Marker | MethodDeclaration | L1867–1885 | void Drilling.UI.Views.CManualInspectionDrawing.Marker(DrawingContext, Point, double, Brush, string, bool) |
| Text | MethodDeclaration | L1886–1895 | void Drilling.UI.Views.CManualInspectionDrawing.Text(DrawingContext, FrameworkElement, string, Point, double, Brush?, bool, double, bool) |
| GetClassNameCore | MethodDeclaration | L1901–1901 | string Drilling.UI.Views.CManualInspectionSurfacePeer.GetClassNameCore() |
| GetAutomationControlTypeCore | MethodDeclaration | L1902–1902 | AutomationControlType Drilling.UI.Views.CManualInspectionSurfacePeer.GetAutomationControlTypeCore() |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Keys` · L15–15

[Drilling.UI/Views/CManualInspectionMapControl.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionSelectionEventArgs.Keys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Keys` · L15–15

[Drilling.UI/Views/CManualInspectionMapControl.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionSelectionEventArgs.Keys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FocusKey` · L16–16

[Drilling.UI/Views/CManualInspectionMapControl.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSelectionEventArgs.FocusKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FocusKey` · L16–16

[Drilling.UI/Views/CManualInspectionMapControl.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSelectionEventArgs.FocusKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Additive` · L17–17

[Drilling.UI/Views/CManualInspectionMapControl.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Additive |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Additive` · L17–17

[Drilling.UI/Views/CManualInspectionMapControl.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Additive.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Toggle` · L18–18

[Drilling.UI/Views/CManualInspectionMapControl.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Toggle |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Toggle` · L18–18

[Drilling.UI/Views/CManualInspectionMapControl.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Toggle.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ClearFocus` · L19–19

[Drilling.UI/Views/CManualInspectionMapControl.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.ClearFocus |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ClearFocus` · L19–19

[Drilling.UI/Views/CManualInspectionMapControl.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.ClearFocus.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Action` · L25–25

[Drilling.UI/Views/CManualInspectionMapControl.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Drilling.UI.Views.CManualInspectionOperationEventArgs.Action |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Action` · L25–25

[Drilling.UI/Views/CManualInspectionMapControl.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Drilling.UI.Views.CManualInspectionOperationEventArgs.Action.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Keys` · L26–26

[Drilling.UI/Views/CManualInspectionMapControl.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionOperationEventArgs.Keys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Keys` · L26–26

[Drilling.UI/Views/CManualInspectionMapControl.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionOperationEventArgs.Keys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ExpectedVersion` · L27–27

[Drilling.UI/Views/CManualInspectionMapControl.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionOperationEventArgs.ExpectedVersion |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ExpectedVersion` · L27–27

[Drilling.UI/Views/CManualInspectionMapControl.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionOperationEventArgs.ExpectedVersion.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InspectionCardMinWidth` · L37–37

[Drilling.UI/Views/CManualInspectionMapControl.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L37-L37)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L38-L38)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L39-L39)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L40-L40)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L42-L42)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L43-L43)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L44-L44)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L45-L45)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L46-L46)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L47-L47)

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

### FieldDeclaration `_frames` · L48–48

[Drilling.UI/Views/CManualInspectionMapControl.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L48-L48)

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
| 48 | variable-initializer | 변수의 초기값을 지정합니다: _frames = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellHeaders` · L49–49

[Drilling.UI/Views/CManualInspectionMapControl.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L49-L49)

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
| 49 | variable-initializer | 변수의 초기값을 지정합니다: _cellHeaders = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellLabels` · L51–51

[Drilling.UI/Views/CManualInspectionMapControl.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L51-L51)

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
| 51 | variable-initializer | 변수의 초기값을 지정합니다: _cellLabels = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellLabelLayoutKey` · L52–52

[Drilling.UI/Views/CManualInspectionMapControl.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L52-L52)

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
| 52 | variable-initializer | 변수의 초기값을 지정합니다: _cellLabelLayoutKey = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_overviewPolygons` · L53–53

[Drilling.UI/Views/CManualInspectionMapControl.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L53-L53)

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
| 53 | new | resolved | System.Collections.Generic.Dictionary<string, Point[]>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: _overviewPolygons = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_overviewFrames` · L54–54

[Drilling.UI/Views/CManualInspectionMapControl.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L54-L54)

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
| 54 | variable-initializer | 변수의 초기값을 지정합니다: _overviewFrames = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hitPolygons` · L55–55

[Drilling.UI/Views/CManualInspectionMapControl.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L55-L55)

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
| 55 | variable-initializer | 변수의 초기값을 지정합니다: _hitPolygons = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showCellOverview` · L56–56

[Drilling.UI/Views/CManualInspectionMapControl.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showCellOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_preserveCellPlacement` · L57–57

[Drilling.UI/Views/CManualInspectionMapControl.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._preserveCellPlacement |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_arrangeHeadGroupsHorizontally` · L58–58

[Drilling.UI/Views/CManualInspectionMapControl.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeHeadGroupsHorizontally |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_arrangeCellGroupsByRecipeLayout` · L59–59

[Drilling.UI/Views/CManualInspectionMapControl.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeCellGroupsByRecipeLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fitCellGroupsToViewport` · L60–60

[Drilling.UI/Views/CManualInspectionMapControl.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fitCellGroupsToViewport |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasRecipeLayout` · L61–61

[Drilling.UI/Views/CManualInspectionMapControl.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._hasRecipeLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasCompactCellLayout` · L62–62

[Drilling.UI/Views/CManualInspectionMapControl.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._hasCompactCellLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellLayoutFingerprint` · L63–63

[Drilling.UI/Views/CManualInspectionMapControl.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L63-L63)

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
| 63 | variable-initializer | 변수의 초기값을 지정합니다: _cellLayoutFingerprint = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintedLayouts` · L64–64

[Drilling.UI/Views/CManualInspectionMapControl.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? Drilling.UI.Views.CManualInspectionMapControl._fingerprintedLayouts |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintGlassWidth` · L65–65

[Drilling.UI/Views/CManualInspectionMapControl.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassWidth |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintGlassHeight` · L65–65

[Drilling.UI/Views/CManualInspectionMapControl.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassHeight |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintYDown` · L66–67

[Drilling.UI/Views/CManualInspectionMapControl.cs:66–67](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L66-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintYDown |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintOverview` · L66–67

[Drilling.UI/Views/CManualInspectionMapControl.cs:66–67](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L66-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintPlacement` · L66–67

[Drilling.UI/Views/CManualInspectionMapControl.cs:66–67](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L66-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintPlacement |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintHeadRow` · L66–67

[Drilling.UI/Views/CManualInspectionMapControl.cs:66–67](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L66-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintHeadRow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintCellGroupLayout` · L66–67

[Drilling.UI/Views/CManualInspectionMapControl.cs:66–67](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L66-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintCellGroupLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintFitCellGroups` · L66–67

[Drilling.UI/Views/CManualInspectionMapControl.cs:66–67](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L66-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintFitCellGroups |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_glassBounds` · L68–68

[Drilling.UI/Views/CManualInspectionMapControl.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionMapControl._glassBounds |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_allCellsButton` · L69–69

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionMapControl._allCellsButton |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hitBuckets` · L70–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L70-L70)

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
| 70 | variable-initializer | 변수의 초기값을 지정합니다: _hitBuckets = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pointByKey` · L71–71

[Drilling.UI/Views/CManualInspectionMapControl.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L71-L71)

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
| 71 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: _pointByKey = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_visibleKeys` · L72–72

[Drilling.UI/Views/CManualInspectionMapControl.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L72-L72)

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
| 72 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: _visibleKeys = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_snapshot` · L73–73

[Drilling.UI/Views/CManualInspectionMapControl.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L73-L73)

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
| 73 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: _snapshot = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_representative` · L74–74

[Drilling.UI/Views/CManualInspectionMapControl.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._representative |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_focusKey` · L75–75

[Drilling.UI/Views/CManualInspectionMapControl.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._focusKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_keyboardAnchorKey` · L76–76

[Drilling.UI/Views/CManualInspectionMapControl.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._keyboardAnchorKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_publishingKeyboardSelection` · L77–77

[Drilling.UI/Views/CManualInspectionMapControl.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._publishingKeyboardSelection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_colorMode` · L78–78

[Drilling.UI/Views/CManualInspectionMapControl.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L78-L78)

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
| 78 | variable-initializer | 변수의 초기값을 지정합니다: _colorMode = "level" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_layoutSignature` · L79–79

[Drilling.UI/Views/CManualInspectionMapControl.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L79-L79)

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
| 79 | variable-initializer | 변수의 초기값을 지정합니다: _layoutSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_layoutDirty` · L80–80

[Drilling.UI/Views/CManualInspectionMapControl.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L80-L80)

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
| 80 | variable-initializer | 변수의 초기값을 지정합니다: _layoutDirty = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_gesture` · L81–81

[Drilling.UI/Views/CManualInspectionMapControl.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._gesture |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_panning` · L82–82

[Drilling.UI/Views/CManualInspectionMapControl.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._panning |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_additive` · L83–83

[Drilling.UI/Views/CManualInspectionMapControl.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._additive |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_moved` · L84–84

[Drilling.UI/Views/CManualInspectionMapControl.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._moved |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_overviewClickCell` · L85–85

[Drilling.UI/Views/CManualInspectionMapControl.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionMapControl._overviewClickCell |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectionBeforeClick` · L87–87

[Drilling.UI/Views/CManualInspectionMapControl.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection? Drilling.UI.Views.CManualInspectionMapControl._selectionBeforeClick |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_canRestoreClickSelection` · L88–88

[Drilling.UI/Views/CManualInspectionMapControl.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._canRestoreClickSelection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_previousPressWasOverview` · L89–89

[Drilling.UI/Views/CManualInspectionMapControl.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._previousPressWasOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_start` · L90–90

[Drilling.UI/Views/CManualInspectionMapControl.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Drilling.UI.Views.CManualInspectionMapControl._start |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_last` · L91–91

[Drilling.UI/Views/CManualInspectionMapControl.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Drilling.UI.Views.CManualInspectionMapControl._last |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_startPan` · L92–92

[Drilling.UI/Views/CManualInspectionMapControl.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl._startPan |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pan` · L93–93

[Drilling.UI/Views/CManualInspectionMapControl.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl._pan |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_zoom` · L94–94

[Drilling.UI/Views/CManualInspectionMapControl.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L94-L94)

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
| 94 | variable-initializer | 변수의 초기값을 지정합니다: _zoom = 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hoverKey` · L95–95

[Drilling.UI/Views/CManualInspectionMapControl.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._hoverKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_tip` · L96–96

[Drilling.UI/Views/CManualInspectionMapControl.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L96-L96)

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
| 96 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 96 | assignment | 값을 대상에 대입합니다: Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint } |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: _tip = new() { Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementBlinkTimer` · L97–97

[Drilling.UI/Views/CManualInspectionMapControl.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkTimer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementBlinkKeys` · L98–98

[Drilling.UI/Views/CManualInspectionMapControl.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L98-L98)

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
| 98 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: _measurementBlinkKeys = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementBlinkVisible` · L99–99

[Drilling.UI/Views/CManualInspectionMapControl.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkVisible |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkTimer` · L100–100

[Drilling.UI/Views/CManualInspectionMapControl.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTimer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locatedPointKey` · L101–101

[Drilling.UI/Views/CManualInspectionMapControl.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._locatedPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkVisible` · L102–102

[Drilling.UI/Views/CManualInspectionMapControl.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._locationBlinkVisible |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkTicks` · L103–103

[Drilling.UI/Views/CManualInspectionMapControl.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTicks |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `SelectionRequested` · L105–105

[Drilling.UI/Views/CManualInspectionMapControl.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.SelectionRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `OperationRequested` · L106–106

[Drilling.UI/Views/CManualInspectionMapControl.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L106-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.OperationRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `ValueInputRequested` · L107–107

[Drilling.UI/Views/CManualInspectionMapControl.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.ValueInputRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `ViewChanged` · L108–108

[Drilling.UI/Views/CManualInspectionMapControl.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.ViewChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `CellRequested` · L109–109

[Drilling.UI/Views/CManualInspectionMapControl.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<int>? Drilling.UI.Views.CManualInspectionMapControl.CellRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<int>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `AllCellsRequested` · L110–110

[Drilling.UI/Views/CManualInspectionMapControl.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.AllCellsRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `MessageRequested` · L111–111

[Drilling.UI/Views/CManualInspectionMapControl.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string>? Drilling.UI.Views.CManualInspectionMapControl.MessageRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.Action<string>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OperationMenuFactory` · L112–112

[Drilling.UI/Views/CManualInspectionMapControl.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OperationMenuFactory` · L112–112

[Drilling.UI/Views/CManualInspectionMapControl.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_OperationMenuFactory` · L112–112

[Drilling.UI/Views/CManualInspectionMapControl.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L112-L112)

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

### PropertyDeclaration `Zoom` · L113–113

[Drilling.UI/Views/CManualInspectionMapControl.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L113-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.Zoom |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Pan` · L114–114

[Drilling.UI/Views/CManualInspectionMapControl.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl.Pan |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsPanTool` · L115–115

[Drilling.UI/Views/CManualInspectionMapControl.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsPanTool` · L115–115

[Drilling.UI/Views/CManualInspectionMapControl.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsPanTool` · L115–115

[Drilling.UI/Views/CManualInspectionMapControl.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L115-L115)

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

### PropertyDeclaration `IsReadOnly` · L116–116

[Drilling.UI/Views/CManualInspectionMapControl.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsReadOnly` · L116–116

[Drilling.UI/Views/CManualInspectionMapControl.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsReadOnly` · L116–116

[Drilling.UI/Views/CManualInspectionMapControl.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L116-L116)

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

### PropertyDeclaration `UseCompactShotToolTips` · L117–117

[Drilling.UI/Views/CManualInspectionMapControl.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_UseCompactShotToolTips` · L117–117

[Drilling.UI/Views/CManualInspectionMapControl.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_UseCompactShotToolTips` · L117–117

[Drilling.UI/Views/CManualInspectionMapControl.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L117-L117)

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

### PropertyDeclaration `DisplayValuesInMm` · L118–122

[Drilling.UI/Views/CManualInspectionMapControl.cs:118–122](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L118-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayValuesInMm` · L120–120

[Drilling.UI/Views/CManualInspectionMapControl.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_DisplayValuesInMm` · L121–121

[Drilling.UI/Views/CManualInspectionMapControl.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L121-L121)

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
| 121 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 121 | assignment | 값을 대상에 대입합니다: _displayValuesInMm = value |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 121 | if | 조건에 따라 분기합니다: if (_displayValuesInMm == value) |
| 121 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_DisplayValuesInMm"]
 N0["L121 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowTileValues` · L123–127

[Drilling.UI/Views/CManualInspectionMapControl.cs:123–127](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L123-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowTileValues` · L125–125

[Drilling.UI/Views/CManualInspectionMapControl.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowTileValues` · L126–126

[Drilling.UI/Views/CManualInspectionMapControl.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L126-L126)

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
| 126 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 126 | assignment | 값을 대상에 대입합니다: _showTileValues = value |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 126 | if | 조건에 따라 분기합니다: if (_showTileValues == value) |
| 126 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowTileValues"]
 N0["L126 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showMeasuredTileValues` · L128–128

[Drilling.UI/Views/CManualInspectionMapControl.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L128-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showMeasuredTileValues |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowMeasuredTileValues` · L129–133

[Drilling.UI/Views/CManualInspectionMapControl.cs:129–133](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L129-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowMeasuredTileValues` · L131–131

[Drilling.UI/Views/CManualInspectionMapControl.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L131-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowMeasuredTileValues` · L132–132

[Drilling.UI/Views/CManualInspectionMapControl.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L132-L132)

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
| 132 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 132 | assignment | 값을 대상에 대입합니다: _showMeasuredTileValues = value |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 132 | if | 조건에 따라 분기합니다: if (_showMeasuredTileValues == value) |
| 132 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowMeasuredTileValues"]
 N0["L132 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowMapDescription` · L134–144

[Drilling.UI/Views/CManualInspectionMapControl.cs:134–144](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L134-L144)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowMapDescription` · L136–136

[Drilling.UI/Views/CManualInspectionMapControl.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L136-L136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowMapDescription` · L137–143

[Drilling.UI/Views/CManualInspectionMapControl.cs:137–143](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L137-L143)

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
| 142 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 139 | if | 조건에 따라 분기합니다: if (_showMapDescription == value) |
| 139 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 140 | assignment | 값을 대상에 대입합니다: _showMapDescription = value |
| 141 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowMapDescription"]
 N0["L139 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowAllCellsButton` · L145–155

[Drilling.UI/Views/CManualInspectionMapControl.cs:145–155](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L145-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowAllCellsButton` · L147–147

[Drilling.UI/Views/CManualInspectionMapControl.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L147-L147)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowAllCellsButton` · L148–154

[Drilling.UI/Views/CManualInspectionMapControl.cs:148–154](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L148-L154)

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
| 153 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 150 | if | 조건에 따라 분기합니다: if (_showAllCellsButton == value) |
| 150 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 151 | assignment | 값을 대상에 대입합니다: _showAllCellsButton = value |
| 152 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowAllCellsButton"]
 N0["L150 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showTileValues` · L156–156

[Drilling.UI/Views/CManualInspectionMapControl.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L156-L156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showTileValues |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_displayValuesInMm` · L157–157

[Drilling.UI/Views/CManualInspectionMapControl.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L157-L157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._displayValuesInMm |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showMapDescription` · L158–158

[Drilling.UI/Views/CManualInspectionMapControl.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L158-L158)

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
| 158 | variable-initializer | 변수의 초기값을 지정합니다: _showMapDescription = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showAllCellsButton` · L159–159

[Drilling.UI/Views/CManualInspectionMapControl.cs:159–159](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L159-L159)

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
| 159 | variable-initializer | 변수의 초기값을 지정합니다: _showAllCellsButton = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_maximumTileHeight` · L160–160

[Drilling.UI/Views/CManualInspectionMapControl.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L160-L160)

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
| 160 | variable-initializer | 변수의 초기값을 지정합니다: _maximumTileHeight = double.PositiveInfinity |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_limitShotTileSize` · L161–161

[Drilling.UI/Views/CManualInspectionMapControl.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L161-L161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._limitShotTileSize |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LimitShotTileSize` · L163–173

[Drilling.UI/Views/CManualInspectionMapControl.cs:163–173](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L163-L173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LimitShotTileSize` · L165–165

[Drilling.UI/Views/CManualInspectionMapControl.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L165-L165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LimitShotTileSize` · L166–172

[Drilling.UI/Views/CManualInspectionMapControl.cs:166–172](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L166-L172)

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
| 171 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 168 | if | 조건에 따라 분기합니다: if (_limitShotTileSize == value) |
| 168 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 169 | assignment | 값을 대상에 대입합니다: _limitShotTileSize = value |
| 170 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_LimitShotTileSize"]
 N0["L168 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaximumTileHeight` · L175–186

[Drilling.UI/Views/CManualInspectionMapControl.cs:175–186](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L175-L186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MaximumTileHeight` · L177–177

[Drilling.UI/Views/CManualInspectionMapControl.cs:177–177](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L177-L177)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_MaximumTileHeight` · L178–185

[Drilling.UI/Views/CManualInspectionMapControl.cs:178–185](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L178-L185)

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
| 180 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 181 | _maximumTileHeight.Equals | resolved | bool double.Equals(double) |
| 184 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 180 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity |
| 180 | local-declaration | 지역 변수를 선언합니다: var next = double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity; |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: next = double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _maximumTileHeight.Equals(next) |
| 181 | if | 조건에 따라 분기합니다: if (_maximumTileHeight.Equals(next)) |
| 181 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 182 | assignment | 값을 대상에 대입합니다: _maximumTileHeight = next |
| 183 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_MaximumTileHeight"]
 N0["L181 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L188–220

[Drilling.UI/Views/CManualInspectionMapControl.cs:188–220](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L188-L220)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L246-L246) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L271-L271) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L368-L368) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:406–406](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L406-L406) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:527–527](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L527-L527) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:572–572](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L572-L572) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MapFirstCases.cs#L136-L136) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L171-L171) | new CManualInspectionMapControl | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 190 | new DispatcherTimer | unresolved | None |
| 191 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 192 | AdvanceMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1140 |
| 193 | new DispatcherTimer | unresolved | None |
| 194 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 195 | AdvanceLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1164 |
| 201 | SetResourceReference | unresolved | None |
| 202 | SetResourceReference | unresolved | None |
| 203 | SetResourceReference | unresolved | None |
| 205 | _tip.SetResourceReference | unresolved | None |
| 206 | _tip.SetResourceReference | unresolved | None |
| 207 | ToolTipService.SetInitialShowDelay | unresolved | None |
| 208 | ToolTipService.SetShowDuration | unresolved | None |
| 209 | AutomationProperties.SetName | unresolved | None |
| 210 | AutomationProperties.SetHelpText | unresolved | None |
| 211 | InvalidateVisual | unresolved | None |
| 212 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1117 |
| 213 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1117 |
| 213 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1158 |
| 216 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 217 | _measurementBlinkTimer.Stop | unresolved | None |
| 218 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1158 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 190 | assignment | 값을 대상에 대입합니다: _measurementBlinkTimer = new DispatcherTimer(DispatcherPriority.Render, Dispatcher) { Interval = TimeSpan.FromMilliseconds(500) } |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer(DispatcherPriority.Render, Dispatcher) { Interval = TimeSpan.FromMilliseconds(500) } |
| 191 | assignment | 값을 대상에 대입합니다: Interval = TimeSpan.FromMilliseconds(500) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(500) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AdvanceMeasurementBlink() |
| 192 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _measurementBlinkTimer.Tick += (_, _) => AdvanceMeasurementBlink() |
| 193 | assignment | 값을 대상에 대입합니다: _locationBlinkTimer=new DispatcherTimer(DispatcherPriority.Render,Dispatcher) { Interval=TimeSpan.FromMilliseconds(500) } |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer(DispatcherPriority.Render,Dispatcher) { Interval=TimeSpan.FromMilliseconds(500) } |
| 194 | assignment | 값을 대상에 대입합니다: Interval=TimeSpan.FromMilliseconds(500) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(500) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AdvanceLocationBlink() |
| 195 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _locationBlinkTimer.Tick+=(_,_)=>AdvanceLocationBlink() |
| 196 | assignment | 값을 대상에 대입합니다: Focusable = true |
| 197 | assignment | 값을 대상에 대입합니다: ClipToBounds = true |
| 198 | assignment | 값을 대상에 대입합니다: SnapsToDevicePixels = true |
| 199 | assignment | 값을 대상에 대입합니다: MinHeight = 100 |
| 200 | assignment | 값을 대상에 대입합니다: Cursor = Cursors.Cross |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(BackgroundProperty, "GridBackgroundBrush") |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(BorderBrushProperty, "GridLineBrush") |
| 204 | assignment | 값을 대상에 대입합니다: ToolTip = _tip |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(Control.BackgroundProperty, "PreviewHoverTipBackgroundBrush") |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(Control.ForegroundProperty, "PreviewHoverTipTextBrush") |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetInitialShowDelay(this, 180) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowDuration(this, 15000) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.SetName(this, "리뷰 측정 위치 논리 행렬") |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.SetHelpText(this, "전체 Cell 보기에서는 셀 내부를 클릭하면 해당 Cell을 엽니다. 드래그로 측정점을 선택하고 Ctrl 드래그로 추가합니다. 단일 Cell에서는 Ctrl 클릭으로 복수 선택합니다. 방향키는 한 점, Ctrl 방향키는 행·열 끝, Shift 방향키는 사각 범위, Ctrl Shift 방향키는 끝까지 범위를 선택합니다. Sp… |
| 211 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 211 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: SizeChanged += (_, _) => { _layoutDirty = true; InvalidateVisual(); } |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 212 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Loaded += (_, _) => UpdateMeasurementBlink() |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 213 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: IsVisibleChanged += (_, _) => { UpdateMeasurementBlink(); if (!IsVisible) ClearLocationBlink(); } |
| 213 | if | 조건에 따라 분기합니다: if (!IsVisible) |
| 214 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Unloaded += (_, _) => { CancelGesture(true); _tip.IsOpen = false; if (ContextMenu is not null) ContextMenu.IsOpen = false; _measurementBlinkTimer.Stop(); _measurementBlinkVisible = false; ClearLocationBlink(); } |
| 216 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 216 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 216 | if | 조건에 따라 분기합니다: if (ContextMenu is not null) |
| 217 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = false |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L213 if"]
 M -->|포함| N0
 N1["L216 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnCreateAutomationPeer` · L222–222

[Drilling.UI/Views/CManualInspectionMapControl.cs:222–222](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L222-L222)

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
| 222 | new CManualInspectionSurfacePeer | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSurfacePeer(this) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Configure` · L224–325

[Drilling.UI/Views/CManualInspectionMapControl.cs:224–325](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L224-L325)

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
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L248-L248) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L255-L255) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L279-L279) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L328-L328) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L345-L345) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L373-L373) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L380-L380) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L409-L409) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:576–576](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L576-L576) | map.Configure | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MapFirstCases.cs#L139-L139) | tileMap.Configure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 234 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1158 |
| 237 | _snapshot.LevelBoundsUm.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<double>.SequenceEqual<double>(System.Collections.Generic.IEnumerable<double>) |
| 238 | _snapshot.LevelColors.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 241 | _measurementBlinkTimer.Stop | unresolved | None |
| 241 | _measurementBlinkKeys.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 242 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 243 | _all.Zip(allScopedPoints).All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>.All<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>(System.Func<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second), bool>) |
| 243 | _all.Zip | resolved | System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Zip<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 243 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 244 | _all.Zip(allScopedPoints).All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>.All<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>(System.Func<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second), bool>) |
| 244 | _all.Zip | resolved | System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Zip<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 247 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 248 | visiblePoints.Select(p => p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 248 | visiblePoints.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 249 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 251 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 252 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 253 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 253 | _visibleKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 254 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 255 | _inspectionTargets.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 259 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 272 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 272 | snapshot.CellLayouts.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, string>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, string>) |
| 273 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 273 | cell.BoundaryMm.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Select<Drilling.UI.Views.CManualInspectionUiLayoutVertex, string>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, string>) |
| 273 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 274 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 282 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1397 |
| 285 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1397 |
| 288 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 298 | allScopedPoints.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 300 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 301 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1158 |
| 307 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1117 |
| 308 | oldBlinkKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 316 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 321 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 323 | InvalidateVisual | unresolved | None |
| 324 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 232 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 232 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen == true) |
| 233 | if | 조건에 따라 분기합니다: if (_locatedPointKey is not null && (_snapshot.RecipeId!=snapshot.RecipeId &#124;&#124; _snapshot.RunId!=snapshot.RunId &#124;&#124; _snapshot.CoordinateSignature!=snapshot.CoordinateSignature)) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 235 | local-declaration | 지역 변수를 선언합니다: var hadHover = _hoverKey is not null; |
| 235 | variable-initializer | 변수의 초기값을 지정합니다: hadHover = _hoverKey is not null |
| 236 | local-declaration | 지역 변수를 선언합니다: var colorChanged = _colorMode != colorMode &#124;&#124; _snapshot.LevelMetric != snapshot.LevelMetric &#124;&#124; !_snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) &#124;&#124; !_snapshot.LevelColors.SequenceEqual(snapshot.LevelColors); |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: colorChanged = _colorMode != colorMode &#124;&#124; _snapshot.LevelMetric != snapshot.LevelMetric &#124;&#124; !_snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) &#124;&#124; !_snapshot.LevelColors.SequenceEqual(snapshot.LevelColors) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelColors.SequenceEqual(snapshot.LevelColors) |
| 239 | if | 조건에 따라 분기합니다: if (_snapshot.RecipeId != snapshot.RecipeId &#124;&#124; _snapshot.RunId != snapshot.RunId &#124;&#124; _snapshot.CoordinateSignature != snapshot.CoordinateSignature) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.Clear() |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_all, allScopedPoints) |
| 242 | local-declaration | 지역 변수를 선언합니다: var samePoints = ReferenceEquals(_all, allScopedPoints) &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)); |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: samePoints = ReferenceEquals(_all, allScopedPoints) &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(pair.First, pair.Second) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo == pair.Second.HeadNo && pair.First.Row == pair.Second.Row && pair.First.Column == p… |
| 244 | local-declaration | 지역 변수를 선언합니다: var sameGeometry = samePoints &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo == pair.Second.HeadNo  |
| 244 | variable-initializer | 변수의 초기값을 지정합니다: sameGeometry = samePoints &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo == pair.Second.HeadNo && p |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_visible, visiblePoints) |
| 247 | conditional-expression | 조건에 따라 결과식을 선택합니다: ReferenceEquals(_visible, visiblePoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 247 | local-declaration | 지역 변수를 선언합니다: var nextVisibleKeys = ReferenceEquals(_visible, visiblePoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal); |
| 247 | variable-initializer | 변수의 초기값을 지정합니다: nextVisibleKeys = ReferenceEquals(_visible, visiblePoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visiblePoints.Select(p => p.Key) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(selectedKeys, StringComparer.Ordinal) |
| 249 | local-declaration | 지역 변수를 선언합니다: var nextSelected = new HashSet<string>(selectedKeys, StringComparer.Ordinal); |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: nextSelected = new HashSet<string>(selectedKeys, StringComparer.Ordinal) |
| 250 | conditional-expression | 조건에 따라 결과식을 선택합니다: inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 250 | local-declaration | 지역 변수를 선언합니다: var nextInspectionTargets = inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal); |
| 250 | variable-initializer | 변수의 초기값을 지정합니다: nextInspectionTargets = inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_visibleKeys, nextVisibleKeys) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.SetEquals(nextVisibleKeys) |
| 253 | local-declaration | 지역 변수를 선언합니다: var visibleChanged = !ReferenceEquals(_visibleKeys, nextVisibleKeys) && !_visibleKeys.SetEquals(nextVisibleKeys); |
| 253 | variable-initializer | 변수의 초기값을 지정합니다: visibleChanged = !ReferenceEquals(_visibleKeys, nextVisibleKeys) && !_visibleKeys.SetEquals(nextVisibleKeys) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(nextSelected) |
| 254 | local-declaration | 지역 변수를 선언합니다: var selectionChanged = !_selected.SetEquals(nextSelected); |
| 254 | variable-initializer | 변수의 초기값을 지정합니다: selectionChanged = !_selected.SetEquals(nextSelected) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionTargets.SetEquals(nextInspectionTargets) |
| 255 | local-declaration | 지역 변수를 선언합니다: var inspectionTargetsChanged = !_inspectionTargets.SetEquals(nextInspectionTargets); |
| 255 | variable-initializer | 변수의 초기값을 지정합니다: inspectionTargetsChanged = !_inspectionTargets.SetEquals(nextInspectionTargets) |
| 256 | local-declaration | 지역 변수를 선언합니다: var presentationChanged = selectionChanged &#124;&#124; inspectionTargetsChanged &#124;&#124; _focusKey != focusKey &#124;&#124; _representative != representativeKey &#124;&#124; colorChanged; |
| 256 | variable-initializer | 변수의 초기값을 지정합니다: presentationChanged = selectionChanged &#124;&#124; inspectionTargetsChanged &#124;&#124; _focusKey != focusKey &#124;&#124; _representative != representativeKey &#124;&#124; colorChanged |
| 258 | local-declaration | 지역 변수를 선언합니다: var layoutFingerprint = _cellLayoutFingerprint; |
| 258 | variable-initializer | 변수의 초기값을 지정합니다: layoutFingerprint = _cellLayoutFingerprint |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_fingerprintedLayouts,snapshot.CellLayouts) |
| 259 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_fingerprintedLayouts,snapshot.CellLayouts) &#124;&#124; _fingerprintYDown!=snapshot.CellLayoutYDown &#124;&#124; _fingerprintGlassWidth!=snapshot.GlassWidthMm &#124;&#124; _fingerprintGlassHeight!=snapshot.GlassHeightMm &#124;&#124; _fingerpr…) |
| 266 | assignment | 값을 대상에 대입합니다: _fingerprintedLayouts=snapshot.CellLayouts |
| 266 | assignment | 값을 대상에 대입합니다: _fingerprintYDown=snapshot.CellLayoutYDown |
| 267 | assignment | 값을 대상에 대입합니다: _fingerprintGlassWidth=snapshot.GlassWidthMm |
| 267 | assignment | 값을 대상에 대입합니다: _fingerprintGlassHeight=snapshot.GlassHeightMm |
| 268 | assignment | 값을 대상에 대입합니다: _fingerprintOverview=showCellOverview |
| 268 | assignment | 값을 대상에 대입합니다: _fingerprintPlacement=preserveCellPlacement |
| 269 | assignment | 값을 대상에 대입합니다: _fingerprintHeadRow=arrangeHeadGroupsHorizontally |
| 270 | assignment | 값을 대상에 대입합니다: _fingerprintCellGroupLayout=arrangeCellGroupsByRecipeLayout |
| 271 | assignment | 값을 대상에 대입합니다: _fingerprintFitCellGroups=fitCellGroupsToViewport |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(";", snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}"))))) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")))) |
| 272 | assignment | 값을 대상에 대입합니다: layoutFingerprint = string.Join(";", snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")))))  |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}"))) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}") |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"&#124;{snapshot.CellLayoutYDown}&#124;{snapshot.GlassWidthMm:R}&#124;{snapshot.GlassHeightMm:R}&#124;{showCellOverview}&#124;{preserveCellPlacement}&#124;{arrangeHeadGroupsHorizontally}&#124;{arrangeCellGroupsByRecipeLayout}&#124;… |
| 276 | local-declaration | 지역 변수를 선언합니다: var scopeIdentity = snapshot.RunId + "&#124;" + scopeSignature + "&#124;" + allScopedPoints.Count + "&#124;" + layoutFingerprint; |
| 276 | variable-initializer | 변수의 초기값을 지정합니다: scopeIdentity = snapshot.RunId + "&#124;" + scopeSignature + "&#124;" + allScopedPoints.Count + "&#124;" + layoutFingerprint |
| 277 | local-declaration | 지역 변수를 선언합니다: var scopeChanged = _layoutSignature != scopeIdentity; |
| 277 | variable-initializer | 변수의 초기값을 지정합니다: scopeChanged = _layoutSignature != scopeIdentity |
| 278 | if | 조건에 따라 분기합니다: if (!sameGeometry &#124;&#124; visibleChanged &#124;&#124; _layoutSignature != scopeIdentity &#124;&#124; !_publishingKeyboardSelection && (selectionChanged &#124;&#124; _focusKey != focusKey)) |
| 280 | assignment | 값을 대상에 대입합니다: _keyboardAnchorKey = null |
| 281 | if | 조건에 따라 분기합니다: if (_cellLayoutFingerprint != layoutFingerprint) |
| 282 | assignment | 값을 대상에 대입합니다: _cellLayoutFingerprint = layoutFingerprint |
| 282 | assignment | 값을 대상에 대입합니다: sameGeometry = false |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 283 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; visibleChanged &#124;&#124; _snapshot.Version != snapshot.Version &#124;&#124; _layoutSignature != scopeIdentity) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 286 | if | 조건에 따라 분기합니다: if (_gesture && (!sameGeometry &#124;&#124; visibleChanged &#124;&#124; _snapshot.Version != snapshot.Version &#124;&#124; _layoutSignature != scopeIdentity)) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 289 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 289 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 289 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; _snapshot.Version != snapshot.Version) |
| 290 | assignment | 값을 대상에 대입합니다: _snapshot = snapshot |
| 291 | assignment | 값을 대상에 대입합니다: _showCellOverview = showCellOverview |
| 292 | assignment | 값을 대상에 대입합니다: _preserveCellPlacement = preserveCellPlacement |
| 293 | assignment | 값을 대상에 대입합니다: _arrangeHeadGroupsHorizontally = arrangeHeadGroupsHorizontally |
| 294 | assignment | 값을 대상에 대입합니다: _arrangeCellGroupsByRecipeLayout = arrangeCellGroupsByRecipeLayout |
| 295 | assignment | 값을 대상에 대입합니다: _fitCellGroupsToViewport = fitCellGroupsToViewport |
| 296 | assignment | 값을 대상에 대입합니다: _all = allScopedPoints |
| 297 | assignment | 값을 대상에 대입합니다: _visible = visiblePoints |
| 298 | assignment | 값을 대상에 대입합니다: _pointByKey = allScopedPoints.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: allScopedPoints.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 298 | if | 조건에 따라 분기합니다: if (!samePoints) |
| 299 | assignment | 값을 대상에 대입합니다: _visibleKeys = nextVisibleKeys |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(located) |
| 300 | if | 조건에 따라 분기합니다: if (_locatedPointKey is {} located && (snapshot.CurrentPositionPointKey!=located &#124;&#124; !_visibleKeys.Contains(located))) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 302 | assignment | 값을 대상에 대입합니다: _selected = nextSelected |
| 303 | assignment | 값을 대상에 대입합니다: _inspectionTargets = nextInspectionTargets |
| 304 | assignment | 값을 대상에 대입합니다: _focusKey = focusKey |
| 305 | local-declaration | 지역 변수를 선언합니다: var oldBlinkKeys = _measurementBlinkKeys; |
| 305 | variable-initializer | 변수의 초기값을 지정합니다: oldBlinkKeys = _measurementBlinkKeys |
| 306 | local-declaration | 지역 변수를 선언합니다: var oldBlinkVisible = _measurementBlinkVisible; |
| 306 | variable-initializer | 변수의 초기값을 지정합니다: oldBlinkVisible = _measurementBlinkVisible |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: oldBlinkKeys.SetEquals(_measurementBlinkKeys) |
| 308 | local-declaration | 지역 변수를 선언합니다: var blinkChanged = oldBlinkVisible != _measurementBlinkVisible &#124;&#124; !oldBlinkKeys.SetEquals(_measurementBlinkKeys); |
| 308 | variable-initializer | 변수의 초기값을 지정합니다: blinkChanged = oldBlinkVisible != _measurementBlinkVisible &#124;&#124; !oldBlinkKeys.SetEquals(_measurementBlinkKeys) |
| 309 | assignment | 값을 대상에 대입합니다: _representative = representativeKey |
| 310 | assignment | 값을 대상에 대입합니다: _colorMode = colorMode |
| 311 | local-declaration | 지역 변수를 선언합니다: var nextSignature = scopeIdentity; |
| 311 | variable-initializer | 변수의 초기값을 지정합니다: nextSignature = scopeIdentity |
| 312 | if | 조건에 따라 분기합니다: if (_layoutSignature != nextSignature) |
| 314 | assignment | 값을 대상에 대입합니다: _layoutSignature = nextSignature |
| 315 | assignment | 값을 대상에 대입합니다: _zoom = 1 |
| 315 | assignment | 값을 대상에 대입합니다: _pan = default |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 320 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 320 | if | 조건에 따라 분기합니다: if (!sameGeometry) |
| 321 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 321 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(_hoverKey) |
| 321 | if | 조건에 따라 분기합니다: if (_hoverKey is not null && !_visibleKeys.Contains(_hoverKey)) |
| 322 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; !sameGeometry &#124;&#124; visibleChanged &#124;&#124; presentationChanged &#124;&#124; hadHover &#124;&#124; scopeChanged) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 324 | else | 앞 조건이 거짓인 경로입니다: else |
| 324 | if | 조건에 따라 분기합니다: if (blinkChanged) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Configure"]
 N0["L232 if"]
 M -->|포함| N0
 N1["L233 if"]
 M -->|포함| N1
 N2["L239 if"]
 M -->|포함| N2
 N3["L259 if"]
 M -->|포함| N3
 N4["L278 if"]
 M -->|포함| N4
 N5["L281 if"]
 M -->|포함| N5
 N6["L283 if"]
 M -->|포함| N6
 N7["L286 if"]
 M -->|포함| N7
 N8["L289 if"]
 M -->|포함| N8
 N9["L298 if"]
 M -->|포함| N9
 N10["L300 if"]
 M -->|포함| N10
 N11["L312 if"]
 M -->|포함| N11
 N12["L320 if"]
 M -->|포함| N12
 N13["L321 if"]
 M -->|포함| N13
 N14["L322 if"]
 M -->|포함| N14
 N15["L324 else"]
 N14 -->|포함| N15
 N16["L324 if"]
 N14 -->|포함| N16
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetView` · L327–333

[Drilling.UI/Views/CManualInspectionMapControl.cs:327–333](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L327-L333)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1382–1382](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1382-L1382) | ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L141-L141) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L278-L278) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:417–417](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L417-L417) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:639–639](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L639-L639) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MapFirstCases.cs#L46-L46) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MapFirstCases.cs#L163-L163) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/Program.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L77-L77) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/Program.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L82-L82) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L113-L113) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L138-L138) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L144-L144) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L301-L301) | map.ResetView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 329 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 331 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 332 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 329 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 329 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 330 | assignment | 값을 대상에 대입합니다: _zoom = 1 |
| 330 | assignment | 값을 대상에 대입합니다: _pan = default |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreView` · L335–342

[Drilling.UI/Views/CManualInspectionMapControl.cs:335–342](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L335-L342)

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
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L126-L126) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L132-L132) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L200-L200) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L211-L211) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L342-L342) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L345-L345) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:480–480](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L480-L480) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:541–541](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L541-L541) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:552–552](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L552-L552) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L212-L212) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L214-L214) | map.RestoreView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 337 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 337 | double.IsFinite | candidate | OverloadResolutionFailure |
| 337 | double.IsFinite | candidate | OverloadResolutionFailure |
| 338 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 338 | nameof | unresolved | None |
| 339 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 340 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 341 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 341 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(zoom) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.X) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.Y) |
| 337 | if | 조건에 따라 분기합니다: if (!double.IsFinite(zoom) &#124;&#124; !double.IsFinite(pan.X) &#124;&#124; !double.IsFinite(pan.Y)) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(zoom), "보기 배율과 이동값은 유한한 숫자여야 합니다.") |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(zoom) |
| 338 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(zoom), "보기 배율과 이동값은 유한한 숫자여야 합니다."); |
| 339 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 339 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 340 | assignment | 값을 대상에 대입합니다: _zoom = Math.Clamp(zoom, .4, 12) |
| 340 | assignment | 값을 대상에 대입합니다: _pan = pan |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(zoom, .4, 12) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreView"]
 N0["L337 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PanBy` · L344–349

[Drilling.UI/Views/CManualInspectionMapControl.cs:344–349](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L344-L349)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1643–1643](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1643-L1643) | PanBy | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1730–1730](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1730-L1730) | PanBy | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MapFirstCases.cs#L91-L91) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MapFirstCases.cs#L101-L101) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/Program.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L80-L80) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L101-L101) | map.PanBy | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 346 | double.IsFinite | candidate | OverloadResolutionFailure |
| 346 | double.IsFinite | candidate | OverloadResolutionFailure |
| 347 | double.IsFinite | candidate | OverloadResolutionFailure |
| 347 | double.IsFinite | candidate | OverloadResolutionFailure |
| 348 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(delta.X) |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(delta.Y) |
| 346 | if | 조건에 따라 분기합니다: if (!double.IsFinite(delta.X) &#124;&#124; !double.IsFinite(delta.Y)) |
| 346 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(next.X) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(next.Y) |
| 347 | if | 조건에 따라 분기합니다: if (!double.IsFinite(next.X) &#124;&#124; !double.IsFinite(next.Y)) |
| 347 | local-declaration | 지역 변수를 선언합니다: var next = _pan + delta; |
| 347 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 347 | variable-initializer | 변수의 초기값을 지정합니다: next = _pan + delta |
| 348 | assignment | 값을 대상에 대입합니다: _pan = next |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PanBy"]
 N0["L346 if"]
 M -->|포함| N0
 N1["L347 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryCancelGesture` · L350–355

[Drilling.UI/Views/CManualInspectionMapControl.cs:350–355](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L350-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L332-L332) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:494–494](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L494-L494) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L122-L122) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L137-L137) | map.TryCancelGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 352 | TryCloseOperationMenu | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1654 |
| 354 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryCloseOperationMenu() |
| 352 | if | 조건에 따라 분기합니다: if (TryCloseOperationMenu()) |
| 352 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 353 | if | 조건에 따라 분기합니다: if (!_gesture) |
| 353 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 354 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryCancelGesture"]
 N0["L352 if"]
 M -->|포함| N0
 N1["L353 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ZoomAt` · L357–368

[Drilling.UI/Views/CManualInspectionMapControl.cs:357–368](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L357-L368)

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
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MapFirstCases.cs#L91-L91) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MapFirstCases.cs#L101-L101) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L89-L89) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L72-L72) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L74-L74) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L76-L76) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L101-L101) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L140-L140) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L142-L142) | map.ZoomAt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 359 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 359 | double.IsFinite | candidate | OverloadResolutionFailure |
| 359 | double.IsFinite | candidate | OverloadResolutionFailure |
| 361 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 362 | new Vector | unresolved | None |
| 364 | double.IsFinite | candidate | OverloadResolutionFailure |
| 364 | double.IsFinite | candidate | OverloadResolutionFailure |
| 366 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 367 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(factor) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(origin.X) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(origin.Y) |
| 359 | if | 조건에 따라 분기합니다: if (!double.IsFinite(factor) &#124;&#124; factor <= 0 &#124;&#124; !double.IsFinite(origin.X) &#124;&#124; !double.IsFinite(origin.Y)) |
| 359 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 360 | local-declaration | 지역 변수를 선언합니다: var old = _zoom; |
| 360 | variable-initializer | 변수의 초기값을 지정합니다: old = _zoom |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(old * factor, 0.4, 12) |
| 361 | local-declaration | 지역 변수를 선언합니다: var zoom = Math.Clamp(old * factor, 0.4, 12); |
| 361 | variable-initializer | 변수의 초기값을 지정합니다: zoom = Math.Clamp(old * factor, 0.4, 12) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old) |
| 362 | local-declaration | 지역 변수를 선언합니다: var pan = new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old); |
| 362 | variable-initializer | 변수의 초기값을 지정합니다: pan = new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old) |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.X) |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.Y) |
| 364 | if | 조건에 따라 분기합니다: if (!double.IsFinite(pan.X) &#124;&#124; !double.IsFinite(pan.Y)) |
| 364 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 365 | assignment | 값을 대상에 대입합니다: _zoom = zoom |
| 365 | assignment | 값을 대상에 대입합니다: _pan = pan |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ZoomAt"]
 N0["L359 if"]
 M -->|포함| N0
 N1["L364 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildLayout` · L370–602

[Drilling.UI/Views/CManualInspectionMapControl.cs:370–602](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L370-L602)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:781–781](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L781-L781) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1297–1297](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1297-L1297) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1666–1666](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1666-L1666) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1720–1720](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1720-L1720) | BuildLayout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 374 | _slots.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Clear() |
| 374 | _frames.Clear | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Clear() |
| 374 | _cellHeaders.Clear | resolved | void System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.Clear() |
| 374 | _overviewPolygons.Clear | resolved | void System.Collections.Generic.Dictionary<string, Point[]>.Clear() |
| 374 | _overviewFrames.Clear | resolved | void System.Collections.Generic.List<Point[]>.Clear() |
| 375 | _cellLabels.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Clear() |
| 378 | Math.Max | candidate | OverloadResolutionFailure |
| 379 | Math.Max | candidate | OverloadResolutionFailure |
| 381 | new Rect | unresolved | None |
| 381 | Math.Max | candidate | OverloadResolutionFailure |
| 382 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy(g => g.Key.HeadNo is >= 1 and <= 8 ? g.Key.He… | resolved | System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ToArray<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>() |
| 382 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy(g => g.Key.HeadNo is >= 1 and <= 8 ? g.Key.He… | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 382 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 382 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.OrderBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 382 | _all.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 390 | BuildRecipeOverview | candidate | OverloadResolutionFailure |
| 395 | groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray | resolved | (int Columns, int Rows)[] System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.ToArray<(int Columns, int Rows)>() |
| 395 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int Columns, int Rows)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int Columns, int Rows)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int Columns, int Rows)>) |
| 395 | g.Select(p => p.Column).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 395 | g.Select(p => p.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 395 | g.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 395 | g.Select(p => p.Row).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 395 | g.Select(p => p.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 395 | g.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 396 | new Dictionary<int, (int Column, int Row)> | resolved | System.Collections.Generic.Dictionary<int, (int Column, int Row)>.Dictionary() |
| 399 | new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)> | resolved | System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>.Dictionary() |
| 403 | TryGetPhysicalCellGroupGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:639 |
| 403 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int CellNo, int HeadNo)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int CellNo, int HeadNo)>) |
| 406 | TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:604 |
| 406 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 408 | groups.Select(group => group.Key.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 408 | groups.Select(group => group.Key.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 408 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 415 | Math.Max | resolved | double System.Math.Max(double, double) |
| 415 | shapes.Min | resolved | double System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.Min<(int Columns, int Rows)>(System.Func<(int Columns, int Rows), double>) |
| 415 | Math.Max | resolved | int System.Math.Max(int, int) |
| 416 | Math.Min | candidate | OverloadResolutionFailure |
| 416 | Math.Max | candidate | OverloadResolutionFailure |
| 417 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 417 | Math.Sqrt | candidate | OverloadResolutionFailure |
| 420 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 421 | Math.Min | candidate | OverloadResolutionFailure |
| 421 | Math.Max | candidate | OverloadResolutionFailure |
| 422 | Math.Max | candidate | OverloadResolutionFailure |
| 423 | Math.Max | candidate | OverloadResolutionFailure |
| 424 | Math.Min | candidate | OverloadResolutionFailure |
| 425 | shapes.Min | resolved | ? System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.Min<(int Columns, int Rows), >(System.Func<(int Columns, int Rows), >) |
| 425 | Math.Min | candidate | OverloadResolutionFailure |
| 425 | Math.Max | resolved | int System.Math.Max(int, int) |
| 426 | Math.Max | resolved | int System.Math.Max(int, int) |
| 429 | Math.Max | resolved | int System.Math.Max(int, int) |
| 429 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 436 | Math.Min | candidate | OverloadResolutionFailure |
| 436 | Math.Max | candidate | OverloadResolutionFailure |
| 436 | Math.Max | resolved | int System.Math.Max(int, int) |
| 437 | groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToArray | resolved | (int, int)[] System.Collections.Generic.IEnumerable<(int, int)>.ToArray<(int, int)>() |
| 437 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int, int)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int, int)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int, (int, int)>) |
| 449 | placements.Select(placement => placement.Item2).Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 449 | placements.Select(placement => placement.Item2).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 449 | placements.Select(placement => placement.Item2).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 449 | placements.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<(int, int)>.Select<(int, int), int>(System.Func<(int, int), int>) |
| 450 | Math.Min | candidate | OverloadResolutionFailure |
| 450 | Math.Max | candidate | OverloadResolutionFailure |
| 451 | Math.Max | resolved | int System.Math.Max(int, int) |
| 451 | Math.Max | resolved | int System.Math.Max(int, int) |
| 452 | rowNumbers.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int[]> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, int[]>(System.Func<int, int>, System.Func<int, int[]>) |
| 453 | Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 453 | Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 453 | Enumerable.Range(0, groups.Length).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 453 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 463 | indexes.Max | resolved | double System.Collections.Generic.IEnumerable<int>.Max<int>(System.Func<int, double>) |
| 463 | Math.Max | resolved | double System.Math.Max(double, double) |
| 464 | Math.Max | resolved | int System.Math.Max(int, int) |
| 468 | Math.Max | resolved | double System.Math.Max(double, double) |
| 469 | Math.Max | resolved | int System.Math.Max(int, int) |
| 474 | Math.Min | resolved | double System.Math.Min(double, double) |
| 485 | Math.Max | candidate | OverloadResolutionFailure |
| 486 | Math.Max | resolved | int System.Math.Max(int, int) |
| 487 | Math.Max | resolved | int System.Math.Max(int, int) |
| 492 | Math.Max | candidate | OverloadResolutionFailure |
| 493 | Math.Max | resolved | int System.Math.Max(int, int) |
| 494 | Math.Max | resolved | int System.Math.Max(int, int) |
| 502 | Math.Min | candidate | OverloadResolutionFailure |
| 510 | rowIndexes.Values.Min | resolved | ? System.Collections.Generic.IEnumerable<int[]>.Min<int[], >(System.Func<int[], >) |
| 511 | Math.Max | candidate | OverloadResolutionFailure |
| 511 | Math.Max | resolved | int System.Math.Max(int, int) |
| 512 | Math.Max | resolved | int System.Math.Max(int, int) |
| 512 | indexes.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum<int>(System.Func<int, int>) |
| 512 | Math.Max | resolved | int System.Math.Max(int, int) |
| 513 | rowNumbers.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, int>(System.Func<int, int>, System.Func<int, int>) |
| 514 | rowIndexes[row].Max | resolved | int System.Collections.Generic.IEnumerable<int>.Max<int>(System.Func<int, int>) |
| 514 | Math.Max | resolved | int System.Math.Max(int, int) |
| 515 | Math.Max | resolved | int System.Math.Max(int, int) |
| 517 | Math.Min | candidate | OverloadResolutionFailure |
| 517 | Math.Max | candidate | OverloadResolutionFailure |
| 518 | Math.Max | resolved | int System.Math.Max(int, int) |
| 518 | maximumRows.Values.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum() |
| 523 | indexes.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum<int>(System.Func<int, int>) |
| 523 | Math.Max | resolved | int System.Math.Max(int, int) |
| 524 | Math.Max | resolved | int System.Math.Max(int, int) |
| 525 | Math.Max | candidate | OverloadResolutionFailure |
| 530 | Math.Max | candidate | OverloadResolutionFailure |
| 530 | Math.Max | resolved | int System.Math.Max(int, int) |
| 531 | Math.Max | candidate | OverloadResolutionFailure |
| 531 | Math.Max | resolved | int System.Math.Max(int, int) |
| 541 | Math.Max | candidate | OverloadResolutionFailure |
| 542 | Math.Max | candidate | OverloadResolutionFailure |
| 543 | Math.Min | candidate | OverloadResolutionFailure |
| 562 | Math.Max | resolved | double System.Math.Max(double, double) |
| 565 | group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 565 | group.Select(p => p.Column).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 565 | group.Select(p => p.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 565 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 566 | group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 566 | group.Select(p => p.Row).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 566 | group.Select(p => p.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 566 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 572 | Math.Min | resolved | double System.Math.Min(double, double) |
| 573 | Math.Min | resolved | double System.Math.Min(double, double) |
| 578 | _frames.Add | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Add((Rect Bounds, Rect Grid, string Title, string Extents)) |
| 578 | new Rect | unresolved | None |
| 578 | new Rect | unresolved | None |
| 583 | new Rect | unresolved | None |
| 583 | Math.Min | resolved | double System.Math.Min(double, double) |
| 584 | _cellHeaders.Add | resolved | void System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.Add((int CellNo, Rect Header, Rect AllCells)) |
| 584 | new Rect | unresolved | None |
| 584 | Math.Min | resolved | double System.Math.Min(double, double) |
| 586 | columnKeys.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 586 | columnKeys.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 587 | rowKeys.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 587 | rowKeys.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 588 | group.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int Row, int Column), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>) |
| 590 | bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 590 | bucket.OrderBy(p => p.BeamNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IComparer<string>?) |
| 590 | bucket.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 591 | Math.Max | resolved | int System.Math.Max(int, int) |
| 591 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 591 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 592 | Math.Max | resolved | int System.Math.Max(int, int) |
| 592 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 596 | _slots.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Add(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| 596 | new Slot | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot.Slot(Drilling.UI.Views.CManualInspectionUiPoint, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:41 |
| 596 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 372 | if | 조건에 따라 분기합니다: if (!_layoutDirty) |
| 372 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 373 | assignment | 값을 대상에 대입합니다: _layoutDirty = false |
| 374 | assignment | 값을 대상에 대입합니다: _glassBounds = Rect.Empty |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Clear() |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Clear() |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Clear() |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.Clear() |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames.Clear() |
| 375 | assignment | 값을 대상에 대입합니다: _cellLabelLayoutKey = "" |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Clear() |
| 376 | assignment | 값을 대상에 대입합니다: _hasRecipeLayout = false |
| 377 | assignment | 값을 대상에 대입합니다: _hasCompactCellLayout = false |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, ActualWidth) |
| 378 | local-declaration | 지역 변수를 선언합니다: var width = Math.Max(80, ActualWidth); |
| 378 | variable-initializer | 변수의 초기값을 지정합니다: width = Math.Max(80, ActualWidth) |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, ActualHeight) |
| 379 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(80, ActualHeight); |
| 379 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(80, ActualHeight) |
| 380 | assignment | 값을 대상에 대입합니다: _allCellsButton = ShowAllCellsButton && !_showCellOverview && (_snapshot.Points.Count > 0 &#124;&#124; _snapshot.CellLayouts.Count > 0) ? new Rect(Math.Max(8, width - 93), 1, 82, 18) : Rect.Empty |
| 380 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowAllCellsButton && !_showCellOverview && (_snapshot.Points.Count > 0 &#124;&#124; _snapshot.CellLayouts.Count > 0) ? new Rect(Math.Max(8, width - 93), 1, 82, 18) : Rect.Empty |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(Math.Max(8, width - 93), 1, 82, 18) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(8, width - 93) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 382 | local-declaration | 지역 변수를 선언합니다: var groups = _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigne |
| 382 | variable-initializer | 변수의 초기값을 지정합니다: groups = _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/in |
| 387 | conditional-expression | 조건에 따라 결과식을 선택합니다: g.Key.HeadNo is >= 1 and <= 8 ? g.Key.HeadNo : int.MaxValue |
| 390 | assignment | 값을 대상에 대입합니다: _hasRecipeLayout = true |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildRecipeOverview(width, height) |
| 390 | if | 조건에 따라 분기합니다: if (_showCellOverview && BuildRecipeOverview(width, height)) |
| 390 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 391 | if | 조건에 따라 분기합니다: if (groups.Length == 0) |
| 391 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray() |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column).Distinct().Count() |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column).Distinct() |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row).Distinct().Count() |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row).Distinct() |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row) |
| 395 | local-declaration | 지역 변수를 선언합니다: var shapes = groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray(); |
| 395 | variable-initializer | 변수의 초기값을 지정합니다: shapes = groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray() |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, (int Column, int Row)>() |
| 396 | local-declaration | 지역 변수를 선언합니다: var compactPlacement = new Dictionary<int, (int Column, int Row)>(); |
| 396 | variable-initializer | 변수의 초기값을 지정합니다: compactPlacement = new Dictionary<int, (int Column, int Row)>() |
| 397 | local-declaration | 지역 변수를 선언합니다: var compactColumns = 0; |
| 397 | variable-initializer | 변수의 초기값을 지정합니다: compactColumns = 0 |
| 398 | local-declaration | 지역 변수를 선언합니다: var compactRows = 0; |
| 398 | variable-initializer | 변수의 초기값을 지정합니다: compactRows = 0 |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>() |
| 399 | local-declaration | 지역 변수를 선언합니다: var groupPlacement = new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>(); |
| 399 | variable-initializer | 변수의 초기값을 지정합니다: groupPlacement = new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>() |
| 400 | local-declaration | 지역 변수를 선언합니다: var groupColumns = 0; |
| 400 | variable-initializer | 변수의 초기값을 지정합니다: groupColumns = 0 |
| 401 | local-declaration | 지역 변수를 선언합니다: var groupRows = 0; |
| 401 | variable-initializer | 변수의 초기값을 지정합니다: groupRows = 0 |
| 402 | local-declaration | 지역 변수를 선언합니다: var hasRecipeGroupPlacement = _arrangeCellGroupsByRecipeLayout && TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows); |
| 402 | variable-initializer | 변수의 초기값을 지정합니다: hasRecipeGroupPlacement = _arrangeCellGroupsByRecipeLayout && TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows) |
| 405 | local-declaration | 지역 변수를 선언합니다: var hasCompactPlacement = !hasRecipeGroupPlacement && _preserveCellPlacement && TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows); |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: hasCompactPlacement = !hasRecipeGroupPlacement && _preserveCellPlacement && TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows) |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows) |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo) |
| 407 | local-declaration | 지역 변수를 선언합니다: var horizontalHeadRow = _arrangeHeadGroupsHorizontally && groups.Select(group => group.Key.CellNo).Distinct().Count() == 1; |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: horizontalHeadRow = _arrangeHeadGroupsHorizontally && groups.Select(group => group.Key.CellNo).Distinct().Count() == 1 |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo).Distinct().Count() |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo).Distinct() |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo) |
| 409 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 409 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 409 | conditional-expression | 조건에 따라 결과식을 선택합니다: horizontalHeadRow ? groups.Length : 1 |
| 409 | local-declaration | 지역 변수를 선언합니다: var columns = hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1; |
| 409 | variable-initializer | 변수의 초기값을 지정합니다: columns = hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 410 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1 |
| 410 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactRows : 1 |
| 410 | local-declaration | 지역 변수를 선언합니다: var rows = hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1; |
| 410 | variable-initializer | 변수의 초기값을 지정합니다: rows = hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1 |
| 411 | assignment | 값을 대상에 대입합니다: _hasCompactCellLayout = true |
| 411 | if | 조건에 따라 분기합니다: if (hasCompactPlacement &#124;&#124; hasRecipeGroupPlacement) |
| 412 | if | 조건에 따라 분기합니다: if (!hasRecipeGroupPlacement && !hasCompactPlacement && !horizontalHeadRow) |
| 414 | local-declaration | 지역 변수를 선언합니다: var bestPitch = 0d; |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: bestPitch = 0d |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))) |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows)) |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Rows) |
| 415 | local-declaration | 지역 변수를 선언합니다: var narrowestAspect = Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))); |
| 415 | variable-initializer | 변수의 초기값을 지정합니다: narrowestAspect = Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8) |
| 416 | local-declaration | 지역 변수를 선언합니다: var maximumColumns = Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)); |
| 416 | variable-initializer | 변수의 초기값을 지정합니다: maximumColumns = Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)) |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(groups.Length * width / height / narrowestAspect) |
| 418 | variable-initializer | 변수의 초기값을 지정합니다: candidate = 1 |
| 418 | for | 초기화·조건·증감이 있는 반복입니다: for (var candidate = 1; candidate <= maximumColumns; candidate++) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)groups.Length / candidate) |
| 420 | local-declaration | 지역 변수를 선언합니다: var lines = (int)Math.Ceiling((double)groups.Length / candidate); |
| 420 | variable-initializer | 변수의 초기값을 지정합니다: lines = (int)Math.Ceiling((double)groups.Length / candidate) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(17, Math.Max(.1, height / lines / 8)) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, height / lines / 8) |
| 421 | local-declaration | 지역 변수를 선언합니다: var candidateGap = Math.Min(17, Math.Max(.1, height / lines / 8)); |
| 421 | variable-initializer | 변수의 초기값을 지정합니다: candidateGap = Math.Min(17, Math.Max(.1, height / lines / 8)) |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate) |
| 422 | local-declaration | 지역 변수를 선언합니다: var candidateWidth = Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate); |
| 422 | variable-initializer | 변수의 초기값을 지정합니다: candidateWidth = Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate) |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines) |
| 423 | local-declaration | 지역 변수를 선언합니다: var candidateHeight = Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines); |
| 423 | variable-initializer | 변수의 초기값을 지정합니다: candidateHeight = Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, candidateHeight * .2) |
| 424 | local-declaration | 지역 변수를 선언합니다: var candidateTitle = Math.Min(22, candidateHeight * .2); |
| 424 | variable-initializer | 변수의 초기값을 지정합니다: candidateTitle = Math.Min(22, candidateHeight * .2) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Columns) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows)) |
| 425 | local-declaration | 지역 변수를 선언합니다: var pitch = shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))); |
| 425 | variable-initializer | 변수의 초기값을 지정합니다: pitch = shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Rows) |
| 427 | assignment | 값을 대상에 대입합니다: bestPitch = pitch |
| 427 | assignment | 값을 대상에 대입합니다: columns = candidate |
| 427 | if | 조건에 따라 분기합니다: if (pitch > bestPitch) |
| 429 | assignment | 값을 대상에 대입합니다: rows = Math.Max(1, (int)Math.Ceiling((double)groups.Length / columns)) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)groups.Length / columns)) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)groups.Length / columns) |
| 431 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d |
| 431 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowMapDescription ? 20d : 8d |
| 431 | local-declaration | 지역 변수를 선언합니다: var margin = hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d; |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: margin = hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d |
| 434 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 434 | local-declaration | 지역 변수를 선언합니다: var gap = hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)); |
| 434 | variable-initializer | 변수의 초기값을 지정합니다: gap = hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0.1, height / Math.Max(1, rows) / 8) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rows) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToArra… |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)) |
| 437 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 437 | local-declaration | 지역 변수를 선언합니다: var placements = groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)) |
| 437 | variable-initializer | 변수의 초기값을 지정합니다: placements = groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToA |
| 439 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 440 | conditional-expression | 조건에 따라 결과식을 선택합니다: horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 441 | local-declaration | 지역 변수를 선언합니다: var frameX = new double[groups.Length]; |
| 441 | variable-initializer | 변수의 초기값을 지정합니다: frameX = new double[groups.Length] |
| 442 | local-declaration | 지역 변수를 선언합니다: var frameY = new double[groups.Length]; |
| 442 | variable-initializer | 변수의 초기값을 지정합니다: frameY = new double[groups.Length] |
| 443 | local-declaration | 지역 변수를 선언합니다: var frameWidth = new double[groups.Length]; |
| 443 | variable-initializer | 변수의 초기값을 지정합니다: frameWidth = new double[groups.Length] |
| 444 | local-declaration | 지역 변수를 선언합니다: var frameHeight = new double[groups.Length]; |
| 444 | variable-initializer | 변수의 초기값을 지정합니다: frameHeight = new double[groups.Length] |
| 445 | local-declaration | 지역 변수를 선언합니다: var frameTitle = new double[groups.Length]; |
| 445 | variable-initializer | 변수의 초기값을 지정합니다: frameTitle = new double[groups.Length] |
| 446 | local-declaration | 지역 변수를 선언합니다: var equalizeShotSize = hasRecipeGroupPlacement &#124;&#124; hasCompactPlacement &#124;&#124; horizontalHeadRow; |
| 446 | variable-initializer | 변수의 초기값을 지정합니다: equalizeShotSize = hasRecipeGroupPlacement &#124;&#124; hasCompactPlacement &#124;&#124; horizontalHeadRow |
| 447 | if | 조건에 따라 분기합니다: if (equalizeShotSize) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct().Order().ToArray() |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct().Order() |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct() |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2) |
| 449 | local-declaration | 지역 변수를 선언합니다: var rowNumbers = placements.Select(placement => placement.Item2).Distinct().Order().ToArray(); |
| 449 | variable-initializer | 변수의 초기값을 지정합니다: rowNumbers = placements.Select(placement => placement.Item2).Distinct().Order().ToArray() |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)) |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2) |
| 450 | local-declaration | 지역 변수를 선언합니다: var title = Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)); |
| 450 | variable-initializer | 변수의 초기값을 지정합니다: title = Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)) |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rowNumbers.Length) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()) |
| 452 | local-declaration | 지역 변수를 선언합니다: var rowIndexes = rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()); |
| 452 | variable-initializer | 변수의 초기값을 지정합니다: rowIndexes = rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray() |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1) |
| 455 | if | 조건에 따라 분기합니다: if (hasRecipeGroupPlacement && !_fitCellGroupsToViewport) |
| 459 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 459 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 460 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 462 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 462 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight) |
| 463 | local-declaration | 지역 변수를 선언합니다: var rowHeight = indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)); |
| 463 | variable-initializer | 변수의 초기값을 지정합니다: rowHeight = indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 465 | local-declaration | 지역 변수를 선언합니다: var x = margin; |
| 465 | variable-initializer | 변수의 초기값을 지정합니다: x = margin |
| 466 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth) |
| 468 | local-declaration | 지역 변수를 선언합니다: var cardWidth = Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth); |
| 468 | variable-initializer | 변수의 초기값을 지정합니다: cardWidth = Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 470 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 471 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 472 | assignment | 값을 대상에 대입합니다: frameWidth[index] = cardWidth |
| 473 | assignment | 값을 대상에 대입합니다: frameHeight[index] = rowHeight |
| 474 | assignment | 값을 대상에 대입합니다: frameTitle[index] = Math.Min(InspectionCardTitleHeight, rowHeight * .35) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(InspectionCardTitleHeight, rowHeight * .35) |
| 475 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += cardWidth + gap |
| 477 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += rowHeight + gap |
| 480 | else | 앞 조건이 거짓인 경로입니다: else |
| 480 | if | 조건에 따라 분기합니다: if (hasRecipeGroupPlacement) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)) |
| 485 | local-declaration | 지역 변수를 선언합니다: var rowHeight = Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)); |
| 485 | variable-initializer | 변수의 초기값을 지정합니다: rowHeight = Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)) |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rowNumbers.Length) |
| 488 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 488 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 489 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 491 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 491 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)) |
| 492 | local-declaration | 지역 변수를 선언합니다: var groupWidth = Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)); |
| 492 | variable-initializer | 변수의 초기값을 지정합니다: groupWidth = Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)) |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, indexes.Length) |
| 495 | local-declaration | 지역 변수를 선언합니다: var x = margin; |
| 495 | variable-initializer | 변수의 초기값을 지정합니다: x = margin |
| 496 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 498 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 499 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 500 | assignment | 값을 대상에 대입합니다: frameWidth[index] = groupWidth |
| 501 | assignment | 값을 대상에 대입합니다: frameHeight[index] = rowHeight |
| 502 | assignment | 값을 대상에 대입합니다: frameTitle[index] = Math.Min(title, rowHeight * .35) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(title, rowHeight * .35) |
| 503 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += groupWidth + gap |
| 505 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += rowHeight + gap |
| 508 | else | 앞 조건이 거짓인 경로입니다: else |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))) |
| 510 | local-declaration | 지역 변수를 선언합니다: var tileWidth = rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))); |
| 510 | variable-initializer | 변수의 초기값을 지정합니다: tileWidth = rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))) |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns)))) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Sum(index => Math.Max(1, shapes[index].Columns)) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))) |
| 513 | local-declaration | 지역 변수를 선언합니다: var maximumRows = rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))); |
| 513 | variable-initializer | 변수의 초기값을 지정합니다: maximumRows = rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))) |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows)) |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 515 | local-declaration | 지역 변수를 선언합니다: var availableGridHeight = height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1) - title * rowNumbers.Length; |
| 515 | variable-initializer | 변수의 초기값을 지정합니다: availableGridHeight = height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1) - title * rowNumbers.Length |
| 517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))) |
| 517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum())) |
| 517 | local-declaration | 지역 변수를 선언합니다: var tileHeight = Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))); |
| 517 | variable-initializer | 변수의 초기값을 지정합니다: tileHeight = Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))) |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, maximumRows.Values.Sum()) |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maximumRows.Values.Sum() |
| 519 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 519 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 520 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 522 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 522 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 523 | local-declaration | 지역 변수를 선언합니다: var rowWidth = indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) + gap * Math.Max(0, indexes.Length - 1); |
| 523 | variable-initializer | 변수의 초기값을 지정합니다: rowWidth = indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) + gap * Math.Max(0, indexes.Length - 1) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, (width - margin * 2 - rowWidth) / 2) |
| 525 | local-declaration | 지역 변수를 선언합니다: var x = margin + Math.Max(0, (width - margin * 2 - rowWidth) / 2); |
| 525 | variable-initializer | 변수의 초기값을 지정합니다: x = margin + Math.Max(0, (width - margin * 2 - rowWidth) / 2) |
| 526 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 528 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 529 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 530 | assignment | 값을 대상에 대입합니다: frameWidth[index] = Math.Max(2, Math.Max(1, shapes[index].Columns) * tileWidth) |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, Math.Max(1, shapes[index].Columns) * tileWidth) |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 531 | assignment | 값을 대상에 대입합니다: frameHeight[index] = Math.Max(.1, title + Math.Max(1, shapes[index].Rows) * tileHeight) |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, title + Math.Max(1, shapes[index].Rows) * tileHeight) |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 532 | assignment | 값을 대상에 대입합니다: frameTitle[index] = title |
| 533 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += frameWidth[index] + gap |
| 535 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += title + maximumRows[row] * tileHeight + gap |
| 539 | else | 앞 조건이 거짓인 경로입니다: else |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns) |
| 541 | local-declaration | 지역 변수를 선언합니다: var groupWidth = Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns); |
| 541 | variable-initializer | 변수의 초기값을 지정합니다: groupWidth = Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows) |
| 542 | local-declaration | 지역 변수를 선언합니다: var groupHeight = Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows); |
| 542 | variable-initializer | 변수의 초기값을 지정합니다: groupHeight = Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, groupHeight * 0.2) |
| 543 | local-declaration | 지역 변수를 선언합니다: var title = Math.Min(22, groupHeight * 0.2); |
| 543 | variable-initializer | 변수의 초기값을 지정합니다: title = Math.Min(22, groupHeight * 0.2) |
| 544 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 544 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < groups.Length; index++) |
| 546 | assignment | 값을 대상에 대입합니다: frameX[index] = margin + placements[index].Item1 * (groupWidth + gap) |
| 547 | assignment | 값을 대상에 대입합니다: frameY[index] = margin + placements[index].Item2 * (groupHeight + gap) |
| 548 | assignment | 값을 대상에 대입합니다: frameWidth[index] = groupWidth |
| 549 | assignment | 값을 대상에 대입합니다: frameHeight[index] = groupHeight |
| 550 | assignment | 값을 대상에 대입합니다: frameTitle[index] = title |
| 553 | local-declaration | 지역 변수를 선언합니다: var allCellsPlaced = false; |
| 553 | variable-initializer | 변수의 초기값을 지정합니다: allCellsPlaced = false |
| 554 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 554 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < groups.Length; i++) |
| 556 | local-declaration | 지역 변수를 선언합니다: var group = groups[i]; |
| 556 | variable-initializer | 변수의 초기값을 지정합니다: group = groups[i] |
| 557 | local-declaration | 지역 변수를 선언합니다: var currentWidth = frameWidth[i]; |
| 557 | variable-initializer | 변수의 초기값을 지정합니다: currentWidth = frameWidth[i] |
| 558 | local-declaration | 지역 변수를 선언합니다: var currentHeight = frameHeight[i]; |
| 558 | variable-initializer | 변수의 초기값을 지정합니다: currentHeight = frameHeight[i] |
| 559 | local-declaration | 지역 변수를 선언합니다: var title = frameTitle[i]; |
| 559 | variable-initializer | 변수의 초기값을 지정합니다: title = frameTitle[i] |
| 560 | local-declaration | 지역 변수를 선언합니다: var gx = frameX[i]; |
| 560 | variable-initializer | 변수의 초기값을 지정합니다: gx = frameX[i] |
| 561 | local-declaration | 지역 변수를 선언합니다: var gy = frameY[i]; |
| 561 | variable-initializer | 변수의 초기값을 지정합니다: gy = frameY[i] |
| 562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, currentHeight - title) |
| 562 | local-declaration | 지역 변수를 선언합니다: var gridHeight = Math.Max(.01, currentHeight - title); |
| 562 | variable-initializer | 변수의 초기값을 지정합니다: gridHeight = Math.Max(.01, currentHeight - title) |
| 563 | local-declaration | 지역 변수를 선언합니다: var gridX = gx; |
| 563 | variable-initializer | 변수의 초기값을 지정합니다: gridX = gx |
| 564 | local-declaration | 지역 변수를 선언합니다: var gridY = gy + title; |
| 564 | variable-initializer | 변수의 초기값을 지정합니다: gridY = gy + title |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray() |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct().OrderBy(x => x) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct() |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column) |
| 565 | local-declaration | 지역 변수를 선언합니다: var columnKeys = group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray(); |
| 565 | variable-initializer | 변수의 초기값을 지정합니다: columnKeys = group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray() |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray() |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct().OrderBy(x => x) |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct() |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row) |
| 566 | local-declaration | 지역 변수를 선언합니다: var rowKeys = group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray(); |
| 566 | variable-initializer | 변수의 초기값을 지정합니다: rowKeys = group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray() |
| 567 | local-declaration | 지역 변수를 선언합니다: var tileWidth = currentWidth / columnKeys.Length; |
| 567 | variable-initializer | 변수의 초기값을 지정합니다: tileWidth = currentWidth / columnKeys.Length |
| 568 | local-declaration | 지역 변수를 선언합니다: var tileHeight = gridHeight / rowKeys.Length; |
| 568 | variable-initializer | 변수의 초기값을 지정합니다: tileHeight = gridHeight / rowKeys.Length |
| 569 | if | 조건에 따라 분기합니다: if (_limitShotTileSize) |
| 572 | assignment | 값을 대상에 대입합니다: tileWidth = Math.Min(tileWidth, 104) |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(tileWidth, 104) |
| 573 | assignment | 값을 대상에 대입합니다: tileHeight = Math.Min(tileHeight, _maximumTileHeight) |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(tileHeight, _maximumTileHeight) |
| 574 | assignment | 값을 대상에 대입합니다: currentWidth = columnKeys.Length * tileWidth |
| 575 | assignment | 값을 대상에 대입합니다: gridHeight = rowKeys.Length * tileHeight |
| 576 | assignment | 값을 대상에 대입합니다: currentHeight = title + gridHeight |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx, gy, currentWidth, currentHeight) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gridX, gridY, currentWidth, gridHeight) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Add((new Rect(gx, gy, currentWidth, currentHeight), new Rect(gridX, gridY, currentWidth, gridHeight), $"CELL {group.Key.CellNo} · " + (group.Key.HeadNo > 0 ? $"H{group.Key.HeadNo:00}" : "미배정"), $"{rowKeys.Length}… |
| 579 | conditional-expression | 조건에 따라 결과식을 선택합니다: group.Key.HeadNo > 0 ? $"H{group.Key.HeadNo:00}" : "미배정" |
| 582 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty |
| 582 | local-declaration | 지역 변수를 선언합니다: var allCells = ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty; |
| 582 | variable-initializer | 변수의 초기값을 지정합니다: allCells = ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(18, title - 2) |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Add((group.Key.CellNo, new Rect(gx, gy, Math.Min(currentWidth, 160), title), allCells)) |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx, gy, Math.Min(currentWidth, 160), title) |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(currentWidth, 160) |
| 585 | assignment | 값을 대상에 대입합니다: allCellsPlaced = true |
| 585 | assignment | 값을 대상에 대입합니다: _allCellsButton = Rect.Empty |
| 585 | if | 조건에 따라 분기합니다: if (!allCells.IsEmpty) |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columnKeys.Select((key, index) => (key, index)) |
| 586 | local-declaration | 지역 변수를 선언합니다: var columnMap = columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index); |
| 586 | variable-initializer | 변수의 초기값을 지정합니다: columnMap = columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowKeys.Select((key, index) => (key, index)) |
| 587 | local-declaration | 지역 변수를 선언합니다: var rowMap = rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index); |
| 587 | variable-initializer | 변수의 초기값을 지정합니다: rowMap = rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.GroupBy(p => (p.Row, p.Column)) |
| 588 | foreach | 컬렉션 요소를 순회합니다: foreach (var bucket in group.GroupBy(p => (p.Row, p.Column))) |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray() |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal) |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo) |
| 590 | local-declaration | 지역 변수를 선언합니다: var points = bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray(); |
| 590 | variable-initializer | 변수의 초기값을 지정합니다: points = bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray() |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(points.Length)) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(points.Length) |
| 591 | local-declaration | 지역 변수를 선언합니다: var subColumns = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))); |
| 591 | variable-initializer | 변수의 초기값을 지정합니다: subColumns = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)points.Length / subColumns) |
| 592 | local-declaration | 지역 변수를 선언합니다: var subRows = Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)); |
| 592 | variable-initializer | 변수의 초기값을 지정합니다: subRows = Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)) |
| 593 | variable-initializer | 변수의 초기값을 지정합니다: j = 0 |
| 593 | for | 초기화·조건·증감이 있는 반복입니다: for (var j = 0; j < points.Length; j++) |
| 595 | local-declaration | 지역 변수를 선언합니다: var p = points[j]; |
| 595 | variable-initializer | 변수의 초기값을 지정합니다: p = points[j] |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Add(new Slot(p, new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileH… |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Slot(p, new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileHeight / sub… |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileHeight / subRows) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildLayout"]
 N0["L372 if"]
 M -->|포함| N0
 N1["L390 if"]
 M -->|포함| N1
 N2["L391 if"]
 M -->|포함| N2
 N3["L411 if"]
 M -->|포함| N3
 N4["L412 if"]
 M -->|포함| N4
 N5["L418 for"]
 N4 -->|포함| N5
 N6["L427 if"]
 N5 -->|포함| N6
 N7["L447 if"]
 M -->|포함| N7
 N8["L455 if"]
 N7 -->|포함| N8
 N9["L460 foreach"]
 N8 -->|포함| N9
 N10["L466 foreach"]
 N9 -->|포함| N10
 N11["L480 else"]
 N8 -->|포함| N11
 N12["L480 if"]
 N8 -->|포함| N12
 N13["L489 foreach"]
 N11 -->|포함| N13
 N14["L496 foreach"]
 N13 -->|포함| N14
 N15["L508 else"]
 N11 -->|포함| N15
 N16["L520 foreach"]
 N15 -->|포함| N16
 N17["L526 foreach"]
 N16 -->|포함| N17
 N18["L539 else"]
 N7 -->|포함| N18
 N19["L544 for"]
 N18 -->|포함| N19
 N20["L554 for"]
 M -->|포함| N20
 N21["L569 if"]
 N20 -->|포함| N21
 N22["L585 if"]
 N20 -->|포함| N22
 N23["L588 foreach"]
 N20 -->|포함| N23
 N24["L593 for"]
 N23 -->|포함| N24
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetCompactCellGrid` · L604–637

[Drilling.UI/Views/CManualInspectionMapControl.cs:604–637](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L604-L637)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:406–406](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L406-L406) | TryGetCompactCellGrid | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:648–649](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L648-L649) | TryGetCompactCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1514–1514](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1514-L1514) | CManualInspectionMapControl.TryGetCompactCellGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 609 | cellNumbers.Where(cell => cell > 0).Distinct().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 609 | cellNumbers.Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 609 | cellNumbers.Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 611 | requested.ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 612 | snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 612 | snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 612 | requestedSet.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 613 | layouts.Select(layout => layout.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 613 | layouts.Select(layout => layout.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 613 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 614 | layouts.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Any<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 614 | ValidCompactLayout | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ValidCompactLayout(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:700 |
| 622 | Math.Max | resolved | double System.Math.Max(double, double) |
| 622 | layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average | resolved | double System.Collections.Generic.IEnumerable<double>.Average() |
| 622 | layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 622 | layouts.Select(SpanX).Where | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Where<double>(System.Func<double, bool>) |
| 622 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 623 | Math.Max | resolved | double System.Math.Max(double, double) |
| 623 | layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average | resolved | double System.Collections.Generic.IEnumerable<double>.Average() |
| 623 | layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 623 | layouts.Select(SpanY).Where | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Where<double>(System.Func<double, bool>) |
| 623 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 624 | AxisBands | resolved | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:672 |
| 624 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 625 | AxisBands | resolved | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:672 |
| 625 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 630 | ClosestBand | resolved | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:692 |
| 630 | CenterX | resolved | double CenterX(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:616 |
| 630 | ClosestBand | resolved | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:692 |
| 630 | CenterY | resolved | double CenterY(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:617 |
| 631 | placement.Values.Contains | resolved | bool System.Collections.Generic.IEnumerable<(int, int)>.Contains<(int, int)>((int, int)) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 607 | assignment | 값을 대상에 대입합니다: placement = [] |
| 608 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 608 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0).Distinct().ToArray() |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0).Distinct() |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0) |
| 609 | local-declaration | 지역 변수를 선언합니다: var requested = cellNumbers.Where(cell => cell > 0).Distinct().ToArray(); |
| 609 | variable-initializer | 변수의 초기값을 지정합니다: requested = cellNumbers.Where(cell => cell > 0).Distinct().ToArray() |
| 610 | if | 조건에 따라 분기합니다: if (requested.Length == 0 &#124;&#124; snapshot.CellLayouts.Count == 0) |
| 610 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.ToHashSet() |
| 611 | local-declaration | 지역 변수를 선언합니다: var requestedSet = requested.ToHashSet(); |
| 611 | variable-initializer | 변수의 초기값을 지정합니다: requestedSet = requested.ToHashSet() |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray() |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)) |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedSet.Contains(layout.CellNo) |
| 612 | local-declaration | 지역 변수를 선언합니다: var layouts = snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray(); |
| 612 | variable-initializer | 변수의 초기값을 지정합니다: layouts = snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray() |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo).Distinct().Count() |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo).Distinct() |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo) |
| 613 | if | 조건에 따라 분기합니다: if (layouts.Length != requested.Length &#124;&#124; layouts.Select(layout => layout.CellNo).Distinct().Count() != requested.Length &#124;&#124; layouts.Any(layout => !ValidCompactLayout(layout))) |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Any(layout => !ValidCompactLayout(layout)) |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidCompactLayout(layout) |
| 614 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX) |
| 622 | local-declaration | 지역 변수를 선언합니다: var xTolerance = Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2); |
| 622 | variable-initializer | 변수의 초기값을 지정합니다: xTolerance = Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY) |
| 623 | local-declaration | 지역 변수를 선언합니다: var yTolerance = Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2); |
| 623 | variable-initializer | 변수의 초기값을 지정합니다: yTolerance = Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisBands(layouts.Select(CenterX), xTolerance, ascending: true) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(CenterX) |
| 624 | local-declaration | 지역 변수를 선언합니다: var xBands = AxisBands(layouts.Select(CenterX), xTolerance, ascending: true); |
| 624 | variable-initializer | 변수의 초기값을 지정합니다: xBands = AxisBands(layouts.Select(CenterX), xTolerance, ascending: true) |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown) |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(CenterY) |
| 625 | local-declaration | 지역 변수를 선언합니다: var yBands = AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown); |
| 625 | variable-initializer | 변수의 초기값을 지정합니다: yBands = AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown) |
| 626 | if | 조건에 따라 분기합니다: if (xBands.Count == 0 &#124;&#124; yBands.Count == 0) |
| 626 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 628 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in layouts) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClosestBand(xBands, CenterX(layout)) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CenterX(layout) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClosestBand(yBands, CenterY(layout)) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CenterY(layout) |
| 630 | local-declaration | 지역 변수를 선언합니다: var slot = (ClosestBand(xBands, CenterX(layout)), ClosestBand(yBands, CenterY(layout))); |
| 630 | variable-initializer | 변수의 초기값을 지정합니다: slot = (ClosestBand(xBands, CenterX(layout)), ClosestBand(yBands, CenterY(layout))) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placement.Values.Contains(slot) |
| 631 | if | 조건에 따라 분기합니다: if (placement.Values.Contains(slot)) |
| 631 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 632 | assignment | 값을 대상에 대입합니다: placement[layout.CellNo] = slot |
| 634 | assignment | 값을 대상에 대입합니다: columns = xBands.Count |
| 635 | assignment | 값을 대상에 대입합니다: rows = yBands.Count |
| 636 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetCompactCellGrid"]
 N0["L610 if"]
 M -->|포함| N0
 N1["L613 if"]
 M -->|포함| N1
 N2["L626 if"]
 M -->|포함| N2
 N3["L628 foreach"]
 M -->|포함| N3
 N4["L631 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CenterX` · L616–616

[Drilling.UI/Views/CManualInspectionMapControl.cs:616–616](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L616-L616)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:630–630](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L630-L630) | CenterX | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 616 | layout.BoundaryMm.Average | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Average<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Average(vertex => vertex.Xmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CenterY` · L617–617

[Drilling.UI/Views/CManualInspectionMapControl.cs:617–617](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L617-L617)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:630–630](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L630-L630) | CenterY | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 617 | layout.BoundaryMm.Average | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Average<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Average(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SpanX` · L618–619

[Drilling.UI/Views/CManualInspectionMapControl.cs:618–619](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L618-L619)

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
| 619 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 619 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Xmm) |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Xmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SpanY` · L620–621

[Drilling.UI/Views/CManualInspectionMapControl.cs:620–621](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L620-L621)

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
| 621 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 621 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Ymm) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetPhysicalCellGroupGrid` · L639–670

[Drilling.UI/Views/CManualInspectionMapControl.cs:639–670](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L639-L670)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:403–404](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L403-L404) | TryGetPhysicalCellGroupGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1523–1523](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1523-L1523) | CManualInspectionMapControl.TryGetPhysicalCellGroupGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 647 | groupKeys.Distinct().ToArray | resolved | (int CellNo, int HeadNo)[] System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.ToArray<(int CellNo, int HeadNo)>() |
| 647 | groupKeys.Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Distinct<(int CellNo, int HeadNo)>() |
| 648 | TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:604 |
| 648 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Select<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 654 | groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>>.OrderBy<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>, int>(System.Func<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>, int>) |
| 654 | groups.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.GroupBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 656 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray | resolved | (int CellNo, int HeadNo)[] System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.ToArray<(int CellNo, int HeadNo)>() |
| 656 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 656 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 656 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 656 | row .OrderBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.OrderBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 666 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 645 | assignment | 값을 대상에 대입합니다: placement = [] |
| 646 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 646 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groupKeys.Distinct().ToArray() |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groupKeys.Distinct() |
| 647 | local-declaration | 지역 변수를 선언합니다: var groups = groupKeys.Distinct().ToArray(); |
| 647 | variable-initializer | 변수의 초기값을 지정합니다: groups = groupKeys.Distinct().ToArray() |
| 648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.CellNo) |
| 648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetCompactCellGrid(snapshot, groups.Select(group => group.CellNo), out var cellPlacement, out _, out var cellRows) |
| 648 | if | 조건에 따라 분기합니다: if (groups.Length == 0 &#124;&#124; !TryGetCompactCellGrid(snapshot, groups.Select(group => group.CellNo), out var cellPlacement, out _, out var cellRows)) |
| 651 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy(group => group.Key) |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.GroupBy(group => cellPlacement[group.CellNo].Row) |
| 654 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy(group => group.Key)) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray() |
| 656 | local-declaration | 지역 변수를 선언합니다: var ordered = row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray(); |
| 656 | variable-initializer | 변수의 초기값을 지정합니다: ordered = row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray() |
| 659 | conditional-expression | 조건에 따라 결과식을 선택합니다: group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue |
| 662 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 662 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < ordered.Length; column++) |
| 664 | assignment | 값을 대상에 대입합니다: placement[ordered[column]] = (column, row.Key) |
| 666 | assignment | 값을 대상에 대입합니다: columns = Math.Max(columns, ordered.Length) |
| 666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(columns, ordered.Length) |
| 668 | assignment | 값을 대상에 대입합니다: rows = cellRows |
| 669 | return | 호출자에게 값 또는 제어를 반환합니다: return placement.Count == groups.Length && columns > 0 && rows > 0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetPhysicalCellGroupGrid"]
 N0["L648 if"]
 M -->|포함| N0
 N1["L654 foreach"]
 M -->|포함| N1
 N2["L662 for"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisBands` · L672–690

[Drilling.UI/Views/CManualInspectionMapControl.cs:672–690](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L672-L690)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:624–624](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L624-L624) | AxisBands | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:625–625](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L625-L625) | AxisBands | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 674 | values.Order().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 674 | values.Order | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.Order<double>() |
| 674 | values.OrderDescending().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 674 | values.OrderDescending | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.OrderDescending<double>() |
| 675 | new List<double> | resolved | System.Collections.Generic.List<double>.List() |
| 676 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 679 | Math.Abs | resolved | double System.Math.Abs(double) |
| 681 | bands.Add | resolved | void System.Collections.Generic.List<double>.Add(double) |
| 682 | counts.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Order().ToArray() |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Order() |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.OrderDescending().ToArray() |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.OrderDescending() |
| 674 | conditional-expression | 조건에 따라 결과식을 선택합니다: ascending ? values.Order().ToArray() : values.OrderDescending().ToArray() |
| 674 | local-declaration | 지역 변수를 선언합니다: var ordered = ascending ? values.Order().ToArray() : values.OrderDescending().ToArray(); |
| 674 | variable-initializer | 변수의 초기값을 지정합니다: ordered = ascending ? values.Order().ToArray() : values.OrderDescending().ToArray() |
| 675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<double>() |
| 675 | local-declaration | 지역 변수를 선언합니다: var bands = new List<double>(); |
| 675 | variable-initializer | 변수의 초기값을 지정합니다: bands = new List<double>() |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 676 | local-declaration | 지역 변수를 선언합니다: var counts = new List<int>(); |
| 676 | variable-initializer | 변수의 초기값을 지정합니다: counts = new List<int>() |
| 677 | foreach | 컬렉션 요소를 순회합니다: foreach (var value in ordered) |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value - bands[^1]) |
| 679 | if | 조건에 따라 분기합니다: if (bands.Count == 0 &#124;&#124; Math.Abs(value - bands[^1]) > tolerance) |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bands.Add(value) |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: counts.Add(1) |
| 683 | continue | 다음 반복으로 진행합니다: continue; |
| 685 | local-declaration | 지역 변수를 선언합니다: var count = counts[^1] + 1; |
| 685 | variable-initializer | 변수의 초기값을 지정합니다: count = counts[^1] + 1 |
| 686 | assignment | 값을 대상에 대입합니다: bands[^1] = (bands[^1] * counts[^1] + value) / count |
| 687 | assignment | 값을 대상에 대입합니다: counts[^1] = count |
| 689 | return | 호출자에게 값 또는 제어를 반환합니다: return bands; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AxisBands"]
 N0["L677 foreach"]
 M -->|포함| N0
 N1["L679 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClosestBand` · L692–698

[Drilling.UI/Views/CManualInspectionMapControl.cs:692–698](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L692-L698)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:630–630](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L630-L630) | ClosestBand | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:630–630](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L630-L630) | ClosestBand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 696 | Math.Abs | resolved | double System.Math.Abs(double) |
| 696 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 694 | local-declaration | 지역 변수를 선언합니다: var best = 0; |
| 694 | variable-initializer | 변수의 초기값을 지정합니다: best = 0 |
| 695 | variable-initializer | 변수의 초기값을 지정합니다: index = 1 |
| 695 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 1; index < bands.Count; index++) |
| 696 | assignment | 값을 대상에 대입합니다: best = index |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(bands[index] - value) |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(bands[best] - value) |
| 696 | if | 조건에 따라 분기합니다: if (Math.Abs(bands[index] - value) < Math.Abs(bands[best] - value)) |
| 697 | return | 호출자에게 값 또는 제어를 반환합니다: return best; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ClosestBand"]
 N0["L695 for"]
 M -->|포함| N0
 N1["L696 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidCompactLayout` · L700–704

[Drilling.UI/Views/CManualInspectionMapControl.cs:700–704](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L700-L704)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:614–614](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L614-L614) | ValidCompactLayout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 702 | layout.BoundaryMm.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.All<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, bool>) |
| 702 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 702 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 703 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 703 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 704 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 704 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.All(vertex => double.IsFinite(vertex.Xmm) && double.IsFinite(vertex.Ymm)) |
| 702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Xmm) |
| 702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Ymm) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Xmm) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Xmm) |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Ymm) |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildRecipeOverview` · L706–773

[Drilling.UI/Views/CManualInspectionMapControl.cs:706–773](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L706-L773)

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
| 708 | _all.GroupBy(point => point.CellNo).ToArray | resolved | System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToArray<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>() |
| 708 | _all.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 709 | grouped.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>) |
| 709 | group.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 710 | _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiPoint[]> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int, Drilling.UI.Views.CManualInspectionUiPoint[]>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CManualInspectionUiPoint[]>) |
| 710 | _snapshot.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 710 | group.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 711 | new Dictionary<int, CManualInspectionUiCellLayout> | resolved | System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.Dictionary() |
| 715 | layout.BoundaryMm.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Any<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, bool>) |
| 715 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 715 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 716 | cells.TryAdd | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.TryAdd(int, Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 718 | Math.Abs | resolved | double System.Math.Abs(double) |
| 720 | Math.Abs | resolved | double System.Math.Abs(double) |
| 720 | Math.Abs | resolved | double System.Math.Abs(double) |
| 722 | grouped.Any | resolved | bool System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.Any<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, bool>) |
| 722 | cells.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.ContainsKey(int) |
| 723 | cells.Values.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 724 | layouts.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Min<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 724 | cell.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 725 | layouts.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Max<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 725 | cell.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 726 | layouts.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Min<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 726 | cell.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 727 | layouts.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Max<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 727 | cell.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 728 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 729 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 730 | Math.Min | resolved | double System.Math.Min(double, double) |
| 730 | Math.Min | resolved | double System.Math.Min(double, double) |
| 730 | Math.Max | resolved | double System.Math.Max(double, double) |
| 730 | Math.Max | resolved | double System.Math.Max(double, double) |
| 731 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 731 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 732 | Math.Min | resolved | double System.Math.Min(double, double) |
| 732 | Math.Max | resolved | double System.Math.Max(double, double) |
| 732 | Math.Max | resolved | double System.Math.Max(double, double) |
| 738 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:734 |
| 738 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:734 |
| 739 | new Rect | unresolved | None |
| 743 | layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 743 | layout.BoundaryMm.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Select<Drilling.UI.Views.CManualInspectionUiLayoutVertex, Point>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, Point>) |
| 743 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:734 |
| 744 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:775 |
| 745 | completeByCell.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint[]? System.Collections.Generic.IReadOnlyDictionary<int, Drilling.UI.Views.CManualInspectionUiPoint[]>.GetValueOrDefault<int, Drilling.UI.Views.CManualInspectionUiPoint[]>(int) |
| 746 | wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 746 | wholeCell.Select(point => point.Row).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 746 | wholeCell.Select(point => point.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 746 | wholeCell.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 747 | wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 747 | wholeCell.Select(point => point.Column).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 747 | wholeCell.Select(point => point.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 747 | wholeCell.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 748 | _frames.Add | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Add((Rect Bounds, Rect Grid, string Title, string Extents)) |
| 749 | _overviewFrames.Add | resolved | void System.Collections.Generic.List<Point[]>.Add(Point[]) |
| 750 | _cellHeaders.Add | candidate | OverloadResolutionFailure |
| 750 | new Rect | unresolved | None |
| 750 | Math.Min | candidate | OverloadResolutionFailure |
| 750 | Math.Min | candidate | OverloadResolutionFailure |
| 750 | Math.Max | candidate | OverloadResolutionFailure |
| 752 | rows.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 752 | rows.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 753 | columns.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 753 | columns.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 754 | scopedByCell.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>.TryGetValue(int, out System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 756 | wholeCell.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int Row, int Column), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>) |
| 758 | bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 758 | bucket.OrderBy(point => point.BeamNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IComparer<string>?) |
| 758 | bucket.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 759 | Math.Max | resolved | int System.Math.Max(int, int) |
| 759 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 759 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 759 | Math.Max | resolved | int System.Math.Max(int, int) |
| 759 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 762 | cellPoints.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 767 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:755 |
| 767 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:755 |
| 767 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:755 |
| 767 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:755 |
| 768 | _slots.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Add(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| 768 | new | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot.Slot(Drilling.UI.Views.CManualInspectionUiPoint, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:41 |
| 768 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:775 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(point => point.CellNo).ToArray() |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(point => point.CellNo) |
| 708 | local-declaration | 지역 변수를 선언합니다: var grouped = _all.GroupBy(point => point.CellNo).ToArray(); |
| 708 | variable-initializer | 변수의 초기값을 지정합니다: grouped = _all.GroupBy(point => point.CellNo).ToArray() |
| 709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)) |
| 709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToDictionary(point => point.Key, StringComparer.Ordinal) |
| 709 | local-declaration | 지역 변수를 선언합니다: var scopedByCell = grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)); |
| 709 | variable-initializer | 변수의 초기값을 지정합니다: scopedByCell = grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)) |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()) |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.GroupBy(point => point.CellNo) |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToArray() |
| 710 | local-declaration | 지역 변수를 선언합니다: var completeByCell = _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()); |
| 710 | variable-initializer | 변수의 초기값을 지정합니다: completeByCell = _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, CManualInspectionUiCellLayout>() |
| 711 | local-declaration | 지역 변수를 선언합니다: var cells = new Dictionary<int, CManualInspectionUiCellLayout>(); |
| 711 | variable-initializer | 변수의 초기값을 지정합니다: cells = new Dictionary<int, CManualInspectionUiCellLayout>() |
| 712 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in _snapshot.CellLayouts) |
| 714 | if | 조건에 따라 분기합니다: if (layout.CellNo <= 0 &#124;&#124; layout.BoundaryMm.Count != 4 &#124;&#124; layout.BoundaryMm.Any(vertex => !double.IsFinite(vertex.Xmm) &#124;&#124; !double.IsFinite(vertex.Ymm)) &#124;&#124; !cells.TryAdd(layout.CellNo, layout)) |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Any(vertex => !double.IsFinite(vertex.Xmm) &#124;&#124; !double.IsFinite(vertex.Ymm)) |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Xmm) |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Ymm) |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.TryAdd(layout.CellNo, layout) |
| 716 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 717 | local-declaration | 지역 변수를 선언합니다: var a = layout.BoundaryMm[0]; |
| 717 | local-declaration | 지역 변수를 선언합니다: var b = layout.BoundaryMm[1]; |
| 717 | local-declaration | 지역 변수를 선언합니다: var d = layout.BoundaryMm[3]; |
| 717 | variable-initializer | 변수의 초기값을 지정합니다: a = layout.BoundaryMm[0] |
| 717 | variable-initializer | 변수의 초기값을 지정합니다: b = layout.BoundaryMm[1] |
| 717 | variable-initializer | 변수의 초기값을 지정합니다: d = layout.BoundaryMm[3] |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs((b.Xmm - a.Xmm) * (d.Ymm - a.Ymm) - (b.Ymm - a.Ymm) * (d.Xmm - a.Xmm)) |
| 718 | if | 조건에 따라 분기합니다: if (Math.Abs((b.Xmm - a.Xmm) * (d.Ymm - a.Ymm) - (b.Ymm - a.Ymm) * (d.Xmm - a.Xmm)) < 1e-12) |
| 718 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 719 | local-declaration | 지역 변수를 선언합니다: var c = layout.BoundaryMm[2]; |
| 719 | variable-initializer | 변수의 초기값을 지정합니다: c = layout.BoundaryMm[2] |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(c.Xmm - (b.Xmm + d.Xmm - a.Xmm)) |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(c.Ymm - (b.Ymm + d.Ymm - a.Ymm)) |
| 720 | if | 조건에 따라 분기합니다: if (Math.Abs(c.Xmm - (b.Xmm + d.Xmm - a.Xmm)) > .000001 &#124;&#124; Math.Abs(c.Ymm - (b.Ymm + d.Ymm - a.Ymm)) > .000001) |
| 720 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grouped.Any(group => !cells.ContainsKey(group.Key)) |
| 722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.ContainsKey(group.Key) |
| 722 | if | 조건에 따라 분기합니다: if (grouped.Any(group => !cells.ContainsKey(group.Key))) |
| 722 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.ToArray() |
| 723 | if | 조건에 따라 분기합니다: if (layouts.Length == 0) |
| 723 | local-declaration | 지역 변수를 선언합니다: var layouts = cells.Values.ToArray(); |
| 723 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 723 | variable-initializer | 변수의 초기값을 지정합니다: layouts = cells.Values.ToArray() |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)) |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Min(vertex => vertex.Xmm) |
| 724 | local-declaration | 지역 변수를 선언합니다: var xmin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)); |
| 724 | variable-initializer | 변수의 초기값을 지정합니다: xmin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)) |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)) |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Max(vertex => vertex.Xmm) |
| 725 | local-declaration | 지역 변수를 선언합니다: var xmax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)); |
| 725 | variable-initializer | 변수의 초기값을 지정합니다: xmax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)) |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)) |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Min(vertex => vertex.Ymm) |
| 726 | local-declaration | 지역 변수를 선언합니다: var ymin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)); |
| 726 | variable-initializer | 변수의 초기값을 지정합니다: ymin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)) |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)) |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Max(vertex => vertex.Ymm) |
| 727 | local-declaration | 지역 변수를 선언합니다: var ymax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)); |
| 727 | variable-initializer | 변수의 초기값을 지정합니다: ymax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)) |
| 728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_snapshot.GlassWidthMm) |
| 728 | local-declaration | 지역 변수를 선언합니다: var hasGlass = double.IsFinite(_snapshot.GlassWidthMm) && _snapshot.GlassWidthMm > 0 && double.IsFinite(_snapshot.GlassHeightMm) && _snapshot.GlassHeightMm > 0; |
| 728 | variable-initializer | 변수의 초기값을 지정합니다: hasGlass = double.IsFinite(_snapshot.GlassWidthMm) && _snapshot.GlassWidthMm > 0 && double.IsFinite(_snapshot.GlassHeightMm) && _snapshot.GlassHeightMm > 0 |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_snapshot.GlassHeightMm) |
| 730 | assignment | 값을 대상에 대입합니다: xmin = Math.Min(xmin, 0) |
| 730 | assignment | 값을 대상에 대입합니다: ymin = Math.Min(ymin, 0) |
| 730 | assignment | 값을 대상에 대입합니다: xmax = Math.Max(xmax, _snapshot.GlassWidthMm) |
| 730 | assignment | 값을 대상에 대입합니다: ymax = Math.Max(ymax, _snapshot.GlassHeightMm) |
| 730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(xmin, 0) |
| 730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(ymin, 0) |
| 730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(xmax, _snapshot.GlassWidthMm) |
| 730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(ymax, _snapshot.GlassHeightMm) |
| 730 | if | 조건에 따라 분기합니다: if (hasGlass) |
| 731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(xmax - xmin) |
| 731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(ymax - ymin) |
| 731 | if | 조건에 따라 분기합니다: if (!double.IsFinite(xmax - xmin) &#124;&#124; !double.IsFinite(ymax - ymin) &#124;&#124; xmax <= xmin &#124;&#124; ymax <= ymin) |
| 731 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)) |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, width - 48) |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, height - 56) |
| 732 | local-declaration | 지역 변수를 선언합니다: var scale = Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)); |
| 732 | variable-initializer | 변수의 초기값을 지정합니다: scale = Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)) |
| 733 | local-declaration | 지역 변수를 선언합니다: var ox = (width - (xmax - xmin) * scale) / 2; |
| 733 | local-declaration | 지역 변수를 선언합니다: var oy = 32 + (height - 48 - (ymax - ymin) * scale) / 2; |
| 733 | variable-initializer | 변수의 초기값을 지정합니다: ox = (width - (xmax - xmin) * scale) / 2 |
| 733 | variable-initializer | 변수의 초기값을 지정합니다: oy = 32 + (height - 48 - (ymax - ymin) * scale) / 2 |
| 736 | if | 조건에 따라 분기합니다: if (hasGlass) |
| 738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(0, 0) |
| 738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm) |
| 738 | local-declaration | 지역 변수를 선언합니다: var a = Display(0, 0); |
| 738 | local-declaration | 지역 변수를 선언합니다: var b = Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm); |
| 738 | variable-initializer | 변수의 초기값을 지정합니다: a = Display(0, 0) |
| 738 | variable-initializer | 변수의 초기값을 지정합니다: b = Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm) |
| 739 | assignment | 값을 대상에 대입합니다: _glassBounds = new Rect(a, b) |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(a, b) |
| 741 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in layouts) |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray() |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)) |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(vertex.Xmm, vertex.Ymm) |
| 743 | local-declaration | 지역 변수를 선언합니다: var corners = layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray(); |
| 743 | variable-initializer | 변수의 초기값을 지정합니다: corners = layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray() |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(corners) |
| 744 | local-declaration | 지역 변수를 선언합니다: var bounds = Bounds(corners); |
| 744 | variable-initializer | 변수의 초기값을 지정합니다: bounds = Bounds(corners) |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: completeByCell.GetValueOrDefault(layout.CellNo) |
| 745 | local-declaration | 지역 변수를 선언합니다: var wholeCell = completeByCell.GetValueOrDefault(layout.CellNo) ?? []; |
| 745 | variable-initializer | 변수의 초기값을 지정합니다: wholeCell = completeByCell.GetValueOrDefault(layout.CellNo) ?? [] |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray() |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row) |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct() |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row) |
| 746 | local-declaration | 지역 변수를 선언합니다: var rows = wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray(); |
| 746 | variable-initializer | 변수의 초기값을 지정합니다: rows = wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray() |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray() |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column) |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct() |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column) |
| 747 | local-declaration | 지역 변수를 선언합니다: var columns = wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray(); |
| 747 | variable-initializer | 변수의 초기값을 지정합니다: columns = wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray() |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Add((bounds, bounds, $"CELL {layout.CellNo}" + (layout.Enabled ? "" : " · 미사용"), $"{rows.Length}행 × {columns.Length}열")) |
| 748 | conditional-expression | 조건에 따라 결과식을 선택합니다: layout.Enabled ? "" : " · 미사용" |
| 749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames.Add(corners) |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Add((layout.CellNo, new Rect(bounds.Left, bounds.Top, Math.Min(bounds.Width, 170), Math.Min(19, Math.Max(4, bounds.Height * .2))), Rect.Empty)) |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(bounds.Left, bounds.Top, Math.Min(bounds.Width, 170), Math.Min(19, Math.Max(4, bounds.Height * .2))) |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(bounds.Width, 170) |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(19, Math.Max(4, bounds.Height * .2)) |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(4, bounds.Height * .2) |
| 751 | continue | 다음 반복으로 진행합니다: continue; |
| 751 | if | 조건에 따라 분기합니다: if (rows.Length == 0 &#124;&#124; columns.Length == 0) |
| 752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select((key, index) => (key, index)) |
| 752 | local-declaration | 지역 변수를 선언합니다: var rowIndices = rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index); |
| 752 | variable-initializer | 변수의 초기값을 지정합니다: rowIndices = rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columns.Select((key, index) => (key, index)) |
| 753 | local-declaration | 지역 변수를 선언합니다: var columnIndices = columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index); |
| 753 | variable-initializer | 변수의 초기값을 지정합니다: columnIndices = columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scopedByCell.TryGetValue(layout.CellNo, out var cellPoints) |
| 754 | continue | 다음 반복으로 진행합니다: continue; |
| 754 | if | 조건에 따라 분기합니다: if (!scopedByCell.TryGetValue(layout.CellNo, out var cellPoints)) |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.GroupBy(point => (point.Row, point.Column)) |
| 756 | foreach | 컬렉션 요소를 순회합니다: foreach (var bucket in wholeCell.GroupBy(point => (point.Row, point.Column))) |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray() |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal) |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo) |
| 758 | local-declaration | 지역 변수를 선언합니다: var points = bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray(); |
| 758 | variable-initializer | 변수의 초기값을 지정합니다: points = bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray() |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(points.Length)) |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(points.Length) |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)) |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)points.Length / nc) |
| 759 | local-declaration | 지역 변수를 선언합니다: var nc = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))); |
| 759 | local-declaration | 지역 변수를 선언합니다: var nr = Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)); |
| 759 | variable-initializer | 변수의 초기값을 지정합니다: nc = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 759 | variable-initializer | 변수의 초기값을 지정합니다: nr = Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)) |
| 760 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 760 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < points.Length; index++) |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellPoints.TryGetValue(points[index].Key, out var point) |
| 762 | continue | 다음 반복으로 진행합니다: continue; |
| 762 | if | 조건에 따라 분기합니다: if (!cellPoints.TryGetValue(points[index].Key, out var point)) |
| 763 | local-declaration | 지역 변수를 선언합니다: var u0 = (columnIndices[point.Column] + (double)(index % nc) / nc) / columns.Length; |
| 763 | variable-initializer | 변수의 초기값을 지정합니다: u0 = (columnIndices[point.Column] + (double)(index % nc) / nc) / columns.Length |
| 764 | local-declaration | 지역 변수를 선언합니다: var u1 = (columnIndices[point.Column] + (double)(index % nc + 1) / nc) / columns.Length; |
| 764 | variable-initializer | 변수의 초기값을 지정합니다: u1 = (columnIndices[point.Column] + (double)(index % nc + 1) / nc) / columns.Length |
| 765 | local-declaration | 지역 변수를 선언합니다: var v0 = (rowIndices[point.Row] + (double)(index / nc) / nr) / rows.Length; |
| 765 | variable-initializer | 변수의 초기값을 지정합니다: v0 = (rowIndices[point.Row] + (double)(index / nc) / nr) / rows.Length |
| 766 | local-declaration | 지역 변수를 선언합니다: var v1 = (rowIndices[point.Row] + (double)(index / nc + 1) / nr) / rows.Length; |
| 766 | variable-initializer | 변수의 초기값을 지정합니다: v1 = (rowIndices[point.Row] + (double)(index / nc + 1) / nr) / rows.Length |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u0, v0) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u1, v0) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u1, v1) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u0, v1) |
| 767 | local-declaration | 지역 변수를 선언합니다: var polygon = new[] { Affine(u0, v0), Affine(u1, v0), Affine(u1, v1), Affine(u0, v1) }; |
| 767 | variable-initializer | 변수의 초기값을 지정합니다: polygon = new[] { Affine(u0, v0), Affine(u1, v0), Affine(u1, v1), Affine(u0, v1) } |
| 768 | assignment | 값을 대상에 대입합니다: _overviewPolygons[point.Key] = polygon |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Add(new(point, Bounds(polygon))) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point, Bounds(polygon)) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(polygon) |
| 772 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildRecipeOverview"]
 N0["L712 foreach"]
 M -->|포함| N0
 N1["L714 if"]
 N0 -->|포함| N1
 N2["L718 if"]
 N0 -->|포함| N2
 N3["L720 if"]
 N0 -->|포함| N3
 N4["L722 if"]
 M -->|포함| N4
 N5["L723 if"]
 M -->|포함| N5
 N6["L730 if"]
 M -->|포함| N6
 N7["L731 if"]
 M -->|포함| N7
 N8["L736 if"]
 M -->|포함| N8
 N9["L741 foreach"]
 M -->|포함| N9
 N10["L751 if"]
 N9 -->|포함| N10
 N11["L754 if"]
 N9 -->|포함| N11
 N12["L756 foreach"]
 N9 -->|포함| N12
 N13["L760 for"]
 N12 -->|포함| N13
 N14["L762 if"]
 N13 -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Display` · L734–735

[Drilling.UI/Views/CManualInspectionMapControl.cs:734–735](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L734-L735)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:738–738](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L738-L738) | Display | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:738–738](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L738-L738) | Display | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:743–743](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L743-L743) | Display | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 734 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ox + (x - xmin) * scale, oy + (_snapshot.CellLayoutYDown ? y - ymin : ymax - y) * scale) |
| 735 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.CellLayoutYDown ? y - ymin : ymax - y |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Affine` · L755–755

[Drilling.UI/Views/CManualInspectionMapControl.cs:755–755](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L755-L755)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:767–767](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L767-L767) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:767–767](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L767-L767) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:767–767](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L767-L767) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:767–767](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L767-L767) | Affine | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Bounds` · L775–776

[Drilling.UI/Views/CManualInspectionMapControl.cs:775–776](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L775-L776)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:744–744](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L744-L744) | Bounds | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:768–768](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L768-L768) | Bounds | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1235–1235](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1235-L1235) | Bounds | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 776 | points.ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 776 | new Rect | unresolved | None |
| 776 | new Point | unresolved | None |
| 776 | values.Min | resolved | ? System.Collections.Generic.IEnumerable<Point>.Min<Point, >(System.Func<Point, >) |
| 776 | values.Min | resolved | ? System.Collections.Generic.IEnumerable<Point>.Min<Point, >(System.Func<Point, >) |
| 776 | new Point | unresolved | None |
| 776 | values.Max | resolved | ? System.Collections.Generic.IEnumerable<Point>.Max<Point, >(System.Func<Point, >) |
| 776 | values.Max | resolved | ? System.Collections.Generic.IEnumerable<Point>.Max<Point, >(System.Func<Point, >) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToArray() |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(new Point(values.Min(point => point.X), values.Min(point => point.Y)), new Point(values.Max(point => point.X), values.Max(point => point.Y))) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(values.Min(point => point.X), values.Min(point => point.Y)) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Min(point => point.X) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Min(point => point.Y) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(values.Max(point => point.X), values.Max(point => point.Y)) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Max(point => point.X) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Max(point => point.Y) |
| 776 | local-declaration | 지역 변수를 선언합니다: var values = points.ToArray(); |
| 776 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(new Point(values.Min(point => point.X), values.Min(point => point.Y)), new Point(values.Max(point => point.X), values.Max(point => point.Y))); |
| 776 | variable-initializer | 변수의 초기값을 지정합니다: values = points.ToArray() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnRender` · L778–972

[Drilling.UI/Views/CManualInspectionMapControl.cs:778–972](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L778-L972)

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
| 780 | base.OnRender | unresolved | None |
| 781 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:370 |
| 781 | _hits.Clear | resolved | void System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)>.Clear() |
| 781 | _hitBuckets.Clear | resolved | void System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.Clear() |
| 781 | _hitPolygons.Clear | resolved | void System.Collections.Generic.List<Point[]?>.Clear() |
| 782 | context.DrawRectangle | unresolved | None |
| 782 | new Rect | unresolved | None |
| 783 | context.PushClip | unresolved | None |
| 783 | new RectangleGeometry | unresolved | None |
| 783 | new Rect | unresolved | None |
| 784 | new Rect | unresolved | None |
| 786 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 787 | new Pen | unresolved | None |
| 788 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 791 | new Point | unresolved | None |
| 792 | Math.Max | candidate | OverloadResolutionFailure |
| 793 | context.DrawRectangle | unresolved | None |
| 793 | new Pen | unresolved | None |
| 793 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1198 |
| 797 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1198 |
| 798 | r.IntersectsWith | unresolved | None |
| 801 | DrawPolygon | candidate | OverloadResolutionFailure |
| 801 | _overviewFrames[frameIndex].Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 801 | _overviewFrames[frameIndex].Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 801 | new Pen | unresolved | None |
| 802 | context.DrawRoundedRectangle | unresolved | None |
| 802 | new Pen | unresolved | None |
| 811 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 811 | new Point | unresolved | None |
| 812 | Math.Max | candidate | OverloadResolutionFailure |
| 813 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 814 | new Point | unresolved | None |
| 817 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1198 |
| 818 | context.DrawRoundedRectangle | unresolved | None |
| 818 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 818 | new Pen | unresolved | None |
| 819 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 819 | new Point | unresolved | None |
| 824 | CompactFrameTitle | resolved | string Drilling.UI.Views.CManualInspectionMapControl.CompactFrameTitle(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:974 |
| 825 | compactTitle.Sum | resolved | double System.Collections.Generic.IEnumerable<char>.Sum<char>(System.Func<char, double>) |
| 826 | Math.Clamp | candidate | OverloadResolutionFailure |
| 826 | Math.Max | resolved | double System.Math.Max(double, double) |
| 827 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 828 | new Point | unresolved | None |
| 829 | Math.Max | candidate | OverloadResolutionFailure |
| 835 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 836 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1198 |
| 837 | r.IntersectsWith | unresolved | None |
| 838 | _pointByKey.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.GetValueOrDefault<string, Drilling.UI.Views.CManualInspectionUiPoint>(string) |
| 841 | _overviewPolygons.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Point[]>.TryGetValue(string, out Point[]) |
| 841 | AxisAligned | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1238 |
| 842 | sourcePolygon.Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 842 | sourcePolygon.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 843 | Math.Min | candidate | OverloadResolutionFailure |
| 844 | Math.Min | candidate | OverloadResolutionFailure |
| 845 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 845 | _inspectionTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 847 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 850 | Math.Min | candidate | OverloadResolutionFailure |
| 851 | new Rect | unresolved | None |
| 851 | Math.Max | candidate | OverloadResolutionFailure |
| 851 | Math.Max | candidate | OverloadResolutionFailure |
| 852 | TileTextBrush | resolved | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) · Drilling.UI/Views/CManualInspectionMapControl.cs:1251 |
| 853 | InsetPolygon | candidate | OverloadResolutionFailure |
| 855 | DrawPolygon | candidate | OverloadResolutionFailure |
| 855 | context.PushClip | unresolved | None |
| 855 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1225 |
| 856 | context.DrawRectangle | unresolved | None |
| 861 | Math.Min | candidate | OverloadResolutionFailure |
| 861 | new Pen | unresolved | None |
| 862 | context.DrawLine | unresolved | None |
| 862 | new | unresolved | None |
| 862 | new | unresolved | None |
| 863 | context.DrawLine | unresolved | None |
| 863 | new | unresolved | None |
| 863 | new | unresolved | None |
| 872 | SelectionOutlineMetrics | candidate | OverloadResolutionFailure |
| 873 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1199 |
| 879 | DrawPolygon | candidate | OverloadResolutionFailure |
| 879 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1217 |
| 881 | context.DrawRectangle | unresolved | None |
| 885 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1217 |
| 886 | DrawPolygon | candidate | OverloadResolutionFailure |
| 886 | new Pen | unresolved | None |
| 887 | DrawPolygon | candidate | OverloadResolutionFailure |
| 887 | new Pen | unresolved | None |
| 891 | context.DrawRectangle | unresolved | None |
| 891 | new Pen | unresolved | None |
| 892 | context.DrawRectangle | unresolved | None |
| 892 | new Pen | unresolved | None |
| 897 | new Pen | unresolved | None |
| 898 | DrawPolygon | candidate | OverloadResolutionFailure |
| 898 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1217 |
| 899 | context.DrawRectangle | unresolved | None |
| 899 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1199 |
| 905 | DrawPolygon | candidate | OverloadResolutionFailure |
| 905 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1217 |
| 905 | new Pen | unresolved | None |
| 906 | DrawPolygon | candidate | OverloadResolutionFailure |
| 906 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1217 |
| 906 | new Pen | unresolved | None |
| 906 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 908 | context.DrawRectangle | unresolved | None |
| 908 | new Pen | unresolved | None |
| 908 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1199 |
| 908 | context.DrawRectangle | unresolved | None |
| 908 | new Pen | unresolved | None |
| 908 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 908 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1199 |
| 913 | DrawTileValues | resolved | void Drilling.UI.Views.CManualInspectionMapControl.DrawTileValues(DrawingContext, Drilling.UI.Views.CManualInspectionUiPoint, Rect, Brush, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:978 |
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
| 933 | AddHit | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AddHit(Drilling.UI.Views.CManualInspectionUiPoint, Rect, Rect, Point[]?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1258 |
| 937 | BuildCellLabels | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildCellLabels(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1049 |
| 942 | context.PushClip | unresolved | None |
| 942 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1225 |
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
| 961 | DrawMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.DrawMeasurementBlink(DrawingContext, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1171 |
| 964 | new Rect | unresolved | None |
| 965 | context.DrawRectangle | unresolved | None |
| 965 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 966 | new Pen | unresolved | None |
| 966 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 968 | context.Pop | unresolved | None |
| 970 | context.DrawRectangle | unresolved | None |
| 970 | new Pen | unresolved | None |
| 970 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 971 | new Rect | unresolved | None |
| 971 | Math.Max | candidate | OverloadResolutionFailure |
| 971 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnRender(context) |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Clear() |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.Clear() |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitPolygons.Clear() |
| 782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(Background ?? Brushes.Transparent, null, new Rect(0, 0, ActualWidth, ActualHeight)) |
| 782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(new RectangleGeometry(new Rect(0, 0, ActualWidth, ActualHeight))) |
| 783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RectangleGeometry(new Rect(0, 0, ActualWidth, ActualHeight)) |
| 783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 784 | local-declaration | 지역 변수를 선언합니다: var viewport = new Rect(0, 0, ActualWidth, ActualHeight); |
| 784 | variable-initializer | 변수의 초기값을 지정합니다: viewport = new Rect(0, 0, ActualWidth, ActualHeight) |
| 785 | local-declaration | 지역 변수를 선언합니다: var line = BorderBrush ?? Brushes.Gray; |
| 785 | variable-initializer | 변수의 초기값을 지정합니다: line = BorderBrush ?? Brushes.Gray |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 786 | local-declaration | 지역 변수를 선언합니다: var accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue); |
| 786 | variable-initializer | 변수의 초기값을 지정합니다: accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, .8) |
| 787 | local-declaration | 지역 변수를 선언합니다: var compactInspectionPen = new Pen(accent, .8); |
| 787 | variable-initializer | 변수의 초기값을 지정합니다: compactInspectionPen = new Pen(accent, .8) |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, _hasRecipeLayout ? "전체 CELL · 레시피 실제 배치 / 타일은 논리 측정 격자 / 이동은 원래 계획 좌표 사용" : _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정… |
| 788 | if | 조건에 따라 분기합니다: if (ShowMapDescription && _frames.Count > 0) |
| 789 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasRecipeLayout ? "전체 CELL · 레시피 실제 배치 / 타일은 논리 측정 격자 / 이동은 원래 계획 좌표 사용" : _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 790 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(12, 2) |
| 791 | conditional-expression | 조건에 따라 결과식을 선택합니다: _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualWidth - (_allCellsButton.IsEmpty ? 24 : 112)) |
| 792 | conditional-expression | 조건에 따라 결과식을 선택합니다: _allCellsButton.IsEmpty ? 24 : 112 |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(line, 1), Screen(_glassBounds)) |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, 1) |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_glassBounds) |
| 793 | if | 조건에 따라 분기합니다: if (!_glassBounds.IsEmpty) |
| 794 | variable-initializer | 변수의 초기값을 지정합니다: frameIndex = 0 |
| 794 | for | 초기화·조건·증감이 있는 반복입니다: for (var frameIndex = 0; frameIndex < _frames.Count; frameIndex++) |
| 796 | local-declaration | 지역 변수를 선언합니다: var frame = _frames[frameIndex]; |
| 796 | variable-initializer | 변수의 초기값을 지정합니다: frame = _frames[frameIndex] |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(frame.Bounds) |
| 797 | local-declaration | 지역 변수를 선언합니다: var r = Screen(frame.Bounds); |
| 797 | variable-initializer | 변수의 초기값을 지정합니다: r = Screen(frame.Bounds) |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.IntersectsWith(viewport) |
| 798 | continue | 다음 반복으로 진행합니다: continue; |
| 798 | if | 조건에 따라 분기합니다: if (!r.IntersectsWith(viewport)) |
| 799 | if | 조건에 따라 분기합니다: if (r.Width > 25 && r.Height > 22) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, _overviewFrames[frameIndex].Select(Screen).ToArray(), null, new Pen(line, 1)) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[frameIndex].Select(Screen).ToArray() |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[frameIndex].Select(Screen) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, 1) |
| 801 | if | 조건에 따라 분기합니다: if (_hasRecipeLayout) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRoundedRectangle(null, new Pen(line, .7), r, 5, 5) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, .7) |
| 802 | else | 앞 조건이 거짓인 경로입니다: else |
| 804 | if | 조건에 따라 분기합니다: if (!_hasRecipeLayout && r.Height > 28 && r.Width > 32) |
| 806 | local-declaration | 지역 변수를 선언합니다: var all = _cellHeaders[frameIndex].AllCells; |
| 806 | variable-initializer | 변수의 초기값을 지정합니다: all = _cellHeaders[frameIndex].AllCells |
| 807 | local-declaration | 지역 변수를 선언합니다: var fullTitle = r.Width > 95 && r.Height > 48; |
| 807 | variable-initializer | 변수의 초기값을 지정합니다: fullTitle = r.Width > 95 && r.Height > 48 |
| 808 | if | 조건에 따라 분기합니다: if (fullTitle) |
| 810 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 195 : 245 |
| 810 | local-declaration | 지역 변수를 선언합니다: var extents = r.Width > (all.IsEmpty ? 195 : 245); |
| 810 | variable-initializer | 변수의 초기값을 지정합니다: extents = r.Width > (all.IsEmpty ? 195 : 245) |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Left + 6, r.Top + 2) |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, frame.Title, new Point(r.Left + 6, r.Top + 2), 11, Foreground, true, Math.Max(1, r.Width - (all.IsEmpty ? 12 : extents ? 164 : 88)), singleLine: true) |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, r.Width - (all.IsEmpty ? 12 : extents ? 164 : 88)) |
| 812 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 12 : extents ? 164 : 88 |
| 812 | conditional-expression | 조건에 따라 결과식을 선택합니다: extents ? 164 : 88 |
| 813 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, frame.Extents, new Point(r.Right - (all.IsEmpty ? 94 : 154), r.Top + 3), 9, Foreground, false, all.IsEmpty ? 88 : 68, singleLine: true) |
| 813 | if | 조건에 따라 분기합니다: if (extents) |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Right - (all.IsEmpty ? 94 : 154), r.Top + 3) |
| 814 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 94 : 154 |
| 814 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 88 : 68 |
| 815 | if | 조건에 따라 분기합니다: if (!all.IsEmpty) |
| 817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(all) |
| 817 | local-declaration | 지역 변수를 선언합니다: var button = Screen(all); |
| 817 | variable-initializer | 변수의 초기값을 지정합니다: button = Screen(all) |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRoundedRectangle(CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent), new Pen(accent, .8), button, 3, 3) |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent) |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, .8) |
| 819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "전체 Cell", new Point(button.Left + 6, button.Top + 1), 10, Foreground, true, button.Width - 8, singleLine: true) |
| 819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(button.Left + 6, button.Top + 1) |
| 822 | else | 앞 조건이 거짓인 경로입니다: else |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompactFrameTitle(frame.Title) |
| 824 | local-declaration | 지역 변수를 선언합니다: var compactTitle = CompactFrameTitle(frame.Title); |
| 824 | variable-initializer | 변수의 초기값을 지정합니다: compactTitle = CompactFrameTitle(frame.Title) |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: compactTitle.Sum(character => character > 127 ? 1d : .58d) |
| 825 | conditional-expression | 조건에 따라 결과식을 선택합니다: character > 127 ? 1d : .58d |
| 825 | local-declaration | 지역 변수를 선언합니다: var textUnits = compactTitle.Sum(character => character > 127 ? 1d : .58d); |
| 825 | variable-initializer | 변수의 초기값을 지정합니다: textUnits = compactTitle.Sum(character => character > 127 ? 1d : .58d) |
| 826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5) |
| 826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, textUnits) |
| 826 | local-declaration | 지역 변수를 선언합니다: var fontSize = Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5); |
| 826 | variable-initializer | 변수의 초기값을 지정합니다: fontSize = Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5) |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, compactTitle, new Point(r.Left + 3, r.Top + 1), fontSize, Foreground, true, Math.Max(1, r.Width - 6), singleLine: true) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Left + 3, r.Top + 1) |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, r.Width - 6) |
| 833 | foreach | 컬렉션 요소를 순회합니다: foreach (var slot in _slots) |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(slot.Point.Key) |
| 835 | continue | 다음 반복으로 진행합니다: continue; |
| 835 | if | 조건에 따라 분기합니다: if (!_visibleKeys.Contains(slot.Point.Key)) |
| 836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 836 | local-declaration | 지역 변수를 선언합니다: var r = Screen(slot.Bounds); |
| 836 | variable-initializer | 변수의 초기값을 지정합니다: r = Screen(slot.Bounds) |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.IntersectsWith(viewport) |
| 837 | continue | 다음 반복으로 진행합니다: continue; |
| 837 | if | 조건에 따라 분기합니다: if (!r.IntersectsWith(viewport)) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.GetValueOrDefault(slot.Point.Key) |
| 838 | local-declaration | 지역 변수를 선언합니다: var p = _pointByKey.GetValueOrDefault(slot.Point.Key) ?? slot.Point; |
| 838 | variable-initializer | 변수의 초기값을 지정합니다: p = _pointByKey.GetValueOrDefault(slot.Point.Key) ?? slot.Point |
| 841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) |
| 841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisAligned(sourcePolygon) |
| 841 | conditional-expression | 조건에 따라 결과식을 선택합니다: _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null |
| 841 | local-declaration | 지역 변수를 선언합니다: var polygon = _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null; |
| 841 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null |
| 842 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourcePolygon.Select(Screen).ToArray() |
| 842 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourcePolygon.Select(Screen) |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(r.Width, r.Height) |
| 843 | local-declaration | 지역 변수를 선언합니다: var minimum = Math.Min(r.Width, r.Height); |
| 843 | variable-initializer | 변수의 초기값을 지정합니다: minimum = Math.Min(r.Width, r.Height) |
| 844 | assignment | 값을 대상에 대입합니다: minimum = Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 844 | if | 조건에 따라 분기합니다: if (polygon is not null) |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(p.Key) |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionTargets.Contains(p.Key) |
| 845 | local-declaration | 지역 변수를 선언합니다: var selected = _selected.Contains(p.Key); |
| 845 | local-declaration | 지역 변수를 선언합니다: var inspectionTarget = _inspectionTargets.Contains(p.Key); |
| 845 | variable-initializer | 변수의 초기값을 지정합니다: selected = _selected.Contains(p.Key) |
| 845 | variable-initializer | 변수의 초기값을 지정합니다: inspectionTarget = _inspectionTargets.Contains(p.Key) |
| 846 | local-declaration | 지역 변수를 선언합니다: var hover = p.Key == _hoverKey; |
| 846 | local-declaration | 지역 변수를 선언합니다: var focused = p.Key == _focusKey; |
| 846 | variable-initializer | 변수의 초기값을 지정합니다: hover = p.Key == _hoverKey |
| 846 | variable-initializer | 변수의 초기값을 지정합니다: focused = p.Key == _focusKey |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot) |
| 847 | local-declaration | 지역 변수를 선언합니다: var brush = CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot); |
| 847 | variable-initializer | 변수의 초기값을 지정합니다: brush = CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot) |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.5, minimum * .04) |
| 850 | local-declaration | 지역 변수를 선언합니다: var gap = Math.Min(1.5, minimum * .04); |
| 850 | variable-initializer | 변수의 초기값을 지정합니다: gap = Math.Min(1.5, minimum * .04) |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)) |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.001, r.Width - gap) |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.001, r.Height - gap) |
| 851 | local-declaration | 지역 변수를 선언합니다: var tile = new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)); |
| 851 | variable-initializer | 변수의 초기값을 지정합니다: tile = new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)) |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TileTextBrush(brush) |
| 852 | local-declaration | 지역 변수를 선언합니다: var textBrush = TileTextBrush(brush); |
| 852 | variable-initializer | 변수의 초기값을 지정합니다: textBrush = TileTextBrush(brush) |
| 853 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(polygon, gap / 2) |
| 853 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? null : InsetPolygon(polygon, gap / 2) |
| 853 | local-declaration | 지역 변수를 선언합니다: Point[]? filledPolygon = polygon is null ? null : InsetPolygon(polygon, gap / 2); |
| 853 | variable-initializer | 변수의 초기값을 지정합니다: filledPolygon = polygon is null ? null : InsetPolygon(polygon, gap / 2) |
| 854 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, filledPolygon, brush, null) |
| 855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(PolygonGeometry(filledPolygon)) |
| 855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PolygonGeometry(filledPolygon) |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(brush, null, tile) |
| 856 | else | 앞 조건이 거짓인 경로입니다: else |
| 857 | if | 조건에 따라 분기합니다: if (p.IsMasked) |
| 859 | if | 조건에 따라 분기합니다: if (minimum > 4) |
| 861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(5, minimum * .2) |
| 861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, minimum > 12 ? 1.1 : .6) |
| 861 | conditional-expression | 조건에 따라 결과식을 선택합니다: minimum > 12 ? 1.1 : .6 |
| 861 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(5, minimum * .2); |
| 861 | local-declaration | 지역 변수를 선언합니다: var pen = new Pen(textBrush, minimum > 12 ? 1.1 : .6); |
| 861 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(5, minimum * .2) |
| 861 | variable-initializer | 변수의 초기값을 지정합니다: pen = new Pen(textBrush, minimum > 12 ? 1.1 : .6) |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new(tile.Left + inset, tile.Top + inset), new(tile.Right - inset, tile.Bottom - inset)) |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Left + inset, tile.Top + inset) |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Right - inset, tile.Bottom - inset) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new(tile.Right - inset, tile.Top + inset), new(tile.Left + inset, tile.Bottom - inset)) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Right - inset, tile.Top + inset) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Left + inset, tile.Bottom - inset) |
| 866 | if | 조건에 따라 분기합니다: if (selected &#124;&#124; inspectionTarget &#124;&#124; hover) |
| 868 | local-declaration | 지역 변수를 선언합니다: var strongOutline = selected &#124;&#124; inspectionTarget; |
| 868 | variable-initializer | 변수의 초기값을 지정합니다: strongOutline = selected &#124;&#124; inspectionTarget |
| 872 | assignment | 값을 대상에 대입합니다: var (outlineInset, outerThickness, accentThickness) = SelectionOutlineMetrics(minimum, strongOutline) |
| 872 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectionOutlineMetrics(minimum, strongOutline) |
| 873 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(tile, outlineInset) |
| 873 | local-declaration | 지역 변수를 선언합니다: var outline = Inset(tile, outlineInset); |
| 873 | variable-initializer | 변수의 초기값을 지정합니다: outline = Inset(tile, outlineInset) |
| 876 | if | 조건에 따라 분기합니다: if (minimum <= 5 && inspectionTarget && !selected && !hover) |
| 878 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, InsetPolygon(filledPolygon, outlineInset), null, compactInspectionPen) |
| 879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, outlineInset) |
| 880 | else | 앞 조건이 거짓인 경로입니다: else |
| 881 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, compactInspectionPen, outline) |
| 883 | else | 앞 조건이 거짓인 경로입니다: else |
| 883 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, outlineInset) |
| 885 | local-declaration | 지역 변수를 선언합니다: var outlinePolygon = InsetPolygon(filledPolygon, outlineInset); |
| 885 | variable-initializer | 변수의 초기값을 지정합니다: outlinePolygon = InsetPolygon(filledPolygon, outlineInset) |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outlinePolygon, null, new Pen(textBrush, outerThickness)) |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, outerThickness) |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outlinePolygon, null, new Pen(accent, accentThickness)) |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, accentThickness) |
| 889 | else | 앞 조건이 거짓인 경로입니다: else |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(textBrush, outerThickness), outline) |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, outerThickness) |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(accent, accentThickness), outline) |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, accentThickness) |
| 895 | if | 조건에 따라 분기합니다: if (focused && minimum > 12) |
| 897 | assignment | 값을 대상에 대입합니다: DashStyle = DashStyles.Dot |
| 897 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, 1.2) { DashStyle = DashStyles.Dot } |
| 897 | local-declaration | 지역 변수를 선언합니다: var focusPen = new Pen(textBrush, 1.2) { DashStyle = DashStyles.Dot }; |
| 897 | variable-initializer | 변수의 초기값을 지정합니다: focusPen = new Pen(textBrush, 1.2) { DashStyle = DashStyles.Dot } |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, InsetPolygon(filledPolygon, 4.5), null, focusPen) |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, 4.5) |
| 898 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, focusPen, Inset(tile, 4.5)) |
| 899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(tile, 4.5) |
| 899 | else | 앞 조건이 거짓인 경로입니다: else |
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
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawTileValues(context, p, tile, textBrush, selected &#124;&#124; focused) |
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
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, label, new Point(textX, tile.Top + Math.Max(2, tile.Height / 2 - 7)), Math.Clamp(tile.Height / 3.3, 9, 12), textBrush, selected &#124;&#124; focused, textWidth, singleLine: true) |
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
| 962 | if | 조건에 따라 분기합니다: if (_gesture && !_panning && _moved) |
| 964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(_start, _last) |
| 964 | local-declaration | 지역 변수를 선언합니다: var selection = new Rect(_start, _last); |
| 964 | variable-initializer | 변수의 초기값을 지정합니다: selection = new Rect(_start, _last) |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#223F83B5") |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(CManualInspectionDrawing.Color("#223F83B5"), new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), 1), selection) |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), 1) |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 968 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 969 | if | 조건에 따라 분기합니다: if (IsKeyboardFocusWithin) |
| 970 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), 2) |
| 970 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 970 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), 2), new Rect(1, 1, Math.Max(1, ActualWidth - 2), Math.Max(1, ActualHeight - 2))) |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(1, 1, Math.Max(1, ActualWidth - 2), Math.Max(1, ActualHeight - 2)) |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualWidth - 2) |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualHeight - 2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnRender"]
 N0["L788 if"]
 M -->|포함| N0
 N1["L793 if"]
 M -->|포함| N1
 N2["L794 for"]
 M -->|포함| N2
 N3["L798 if"]
 N2 -->|포함| N3
 N4["L799 if"]
 N2 -->|포함| N4
 N5["L801 if"]
 N4 -->|포함| N5
 N6["L802 else"]
 N5 -->|포함| N6
 N7["L804 if"]
 N2 -->|포함| N7
 N8["L808 if"]
 N7 -->|포함| N8
 N9["L813 if"]
 N8 -->|포함| N9
 N10["L815 if"]
 N8 -->|포함| N10
 N11["L822 else"]
 N8 -->|포함| N11
 N12["L833 foreach"]
 M -->|포함| N12
 N13["L835 if"]
 N12 -->|포함| N13
 N14["L837 if"]
 N12 -->|포함| N14
 N15["L844 if"]
 N12 -->|포함| N15
 N16["L854 if"]
 N12 -->|포함| N16
 N17["L856 else"]
 N16 -->|포함| N17
 N18["L857 if"]
 N12 -->|포함| N18
 N19["L859 if"]
 N18 -->|포함| N19
 N20["L866 if"]
 N12 -->|포함| N20
 N21["L876 if"]
 N20 -->|포함| N21
 N22["L878 if"]
 N21 -->|포함| N22
 N23["L880 else"]
 N22 -->|포함| N23
 N24["L883 else"]
 N21 -->|포함| N24
 N25["L883 if"]
 N21 -->|포함| N25
 N26["L889 else"]
 N24 -->|포함| N26
 N27["L895 if"]
 N12 -->|포함| N27
 N28["L898 if"]
 N27 -->|포함| N28
 N29["L899 else"]
 N28 -->|포함| N29
 N30["L901 if"]
 N12 -->|포함| N30
 N31["L903 if"]
 N30 -->|포함| N31
 N32["L908 else"]
 N31 -->|포함| N32
 N33["L911 if"]
 N12 -->|포함| N33
 N34["L915 else"]
 N33 -->|포함| N34
 N35["L915 if"]
 N33 -->|포함| N35
 N36["L930 else"]
 N34 -->|포함| N36
 N37["L930 if"]
 N34 -->|포함| N37
 N38["L932 if"]
 N12 -->|포함| N38
 N39["L935 if"]
 M -->|포함| N39
 N40["L938 foreach"]
 N39 -->|포함| N40
 N41["L942 if"]
 N40 -->|포함| N41
 N42["L951 if"]
 N40 -->|포함| N42
 N43["L954 if"]
 M -->|포함| N43
 N44["L959 if"]
 M -->|포함| N44
 N45["L962 if"]
 M -->|포함| N45
 N46["L969 if"]
 M -->|포함| N46
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompactFrameTitle` · L974–976

[Drilling.UI/Views/CManualInspectionMapControl.cs:974–976](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L974-L976)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:824–824](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L824-L824) | CompactFrameTitle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 974 | title .Replace("CELL ", "C", StringComparison.Ordinal) .Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 974 | title .Replace | resolved | string string.Replace(string, string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: title .Replace("CELL ", "C", StringComparison.Ordinal) |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: title .Replace("CELL ", "C", StringComparison.Ordinal) .Replace(" · ", "-", StringComparison.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawTileValues` · L978–1009

[Drilling.UI/Views/CManualInspectionMapControl.cs:978–1009](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L978-L1009)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:913–913](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L913-L913) | DrawTileValues | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 980 | MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1029 |
| 995 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1016 |
| 996 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1016 |
| 998 | Math.Max | resolved | int System.Math.Max(int, int) |
| 998 | Math.Max | resolved | int System.Math.Max(int, int) |
| 999 | TileValueFontSize | candidate | OverloadResolutionFailure |
| 1001 | Math.Max | candidate | OverloadResolutionFailure |
| 1002 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1003 | Math.Max | candidate | OverloadResolutionFailure |
| 1003 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1004 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1004 | new Point | unresolved | None |
| 1005 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1006 | new Point | unresolved | None |
| 1007 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1008 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatrixShotName(point) |
| 980 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.ShotNo > 0 ? MatrixShotName(point) : "" |
| 980 | local-declaration | 지역 변수를 선언합니다: var shot = point.ShotNo > 0 ? MatrixShotName(point) : ""; |
| 980 | variable-initializer | 변수의 초기값을 지정합니다: shot = point.ShotNo > 0 ? MatrixShotName(point) : "" |
| 981 | local-declaration | 지역 변수를 선언합니다: double? x; |
| 982 | local-declaration | 지역 변수를 선언합니다: double? y; |
| 983 | if | 조건에 따라 분기합니다: if (IsOffsetMode) |
| 985 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 985 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 986 | assignment | 값을 대상에 대입합니다: x = hasValue ? point.BaseXUm : null |
| 986 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 987 | assignment | 값을 대상에 대입합니다: y = hasValue ? point.BaseYUm : null |
| 987 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 989 | else | 앞 조건이 거짓인 경로입니다: else |
| 991 | assignment | 값을 대상에 대입합니다: x = point.MeasurementXUm |
| 992 | assignment | 값을 대상에 대입합니다: y = point.MeasurementYUm |
| 995 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(x, true) |
| 995 | local-declaration | 지역 변수를 선언합니다: var xText = "X " + DisplayNumber(x, true); |
| 995 | variable-initializer | 변수의 초기값을 지정합니다: xText = "X " + DisplayNumber(x, true) |
| 996 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(y, true) |
| 996 | local-declaration | 지역 변수를 선언합니다: var yText = "Y " + DisplayNumber(y, true); |
| 996 | variable-initializer | 변수의 초기값을 지정합니다: yText = "Y " + DisplayNumber(y, true) |
| 998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)) |
| 998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(xText.Length, yText.Length) |
| 998 | local-declaration | 지역 변수를 선언합니다: var textLength = Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)); |
| 998 | variable-initializer | 변수의 초기값을 지정합니다: textLength = Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)) |
| 999 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TileValueFontSize(tile.Size, textLength) |
| 999 | local-declaration | 지역 변수를 선언합니다: var font = TileValueFontSize(tile.Size, textLength); |
| 999 | variable-initializer | 변수의 초기값을 지정합니다: font = TileValueFontSize(tile.Size, textLength) |
| 1000 | local-declaration | 지역 변수를 선언합니다: var lineHeight = font * 1.10; |
| 1000 | variable-initializer | 변수의 초기값을 지정합니다: lineHeight = font * 1.10 |
| 1001 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (tile.Height - lineHeight * 3) / 2) |
| 1001 | local-declaration | 지역 변수를 선언합니다: var top = tile.Top + Math.Max(1, (tile.Height - lineHeight * 3) / 2); |
| 1001 | variable-initializer | 변수의 초기값을 지정합니다: top = tile.Top + Math.Max(1, (tile.Height - lineHeight * 3) / 2) |
| 1002 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1.5, font * .25) |
| 1002 | local-declaration | 지역 변수를 선언합니다: var left = tile.Left + Math.Max(1.5, font * .25); |
| 1002 | variable-initializer | 변수의 초기값을 지정합니다: left = tile.Left + Math.Max(1.5, font * .25) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, tile.Width - Math.Max(3, font * .5)) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(3, font * .5) |
| 1003 | local-declaration | 지역 변수를 선언합니다: var width = Math.Max(1, tile.Width - Math.Max(3, font * .5)); |
| 1003 | variable-initializer | 변수의 초기값을 지정합니다: width = Math.Max(1, tile.Width - Math.Max(3, font * .5)) |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, shot, new Point(left, top), font, brush, true, width, singleLine: true) |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top) |
| 1005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, xText, new Point(left, top + lineHeight), font, brush, emphasized, width, singleLine: true) |
| 1006 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top + lineHeight) |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, yText, new Point(left, top + lineHeight * 2), font, brush, emphasized, width, singleLine: true) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top + lineHeight * 2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawTileValues"]
 N0["L983 if"]
 M -->|포함| N0
 N1["L989 else"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TileValueFontSize` · L1011–1012

[Drilling.UI/Views/CManualInspectionMapControl.cs:1011–1012](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1011-L1012)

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
| 1012 | Math.Clamp | candidate | OverloadResolutionFailure |
| 1012 | Math.Min | candidate | OverloadResolutionFailure |
| 1012 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(Math.Min((tile.Height - 2) / 3.6, (tile.Width - 3) / (Math.Max(9, textLength) * .55)), 5.5, 13) |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((tile.Height - 2) / 3.6, (tile.Width - 3) / (Math.Max(9, textLength) * .55)) |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(9, textLength) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOffsetMode` · L1014–1014

[Drilling.UI/Views/CManualInspectionMapControl.cs:1014–1014](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1014-L1014)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsOffsetMode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayNumber` · L1016–1024

[Drilling.UI/Views/CManualInspectionMapControl.cs:1016–1024](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1016-L1024)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:995–995](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L995-L995) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:996–996](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L996-L996) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1026–1026](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1026-L1026) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1026–1026](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1026-L1026) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1440–1440](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1440-L1440) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1440–1440](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1440-L1440) | DisplayNumber | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1018 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 1023 | displayed.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(value) |
| 1018 | if | 조건에 따라 분기합니다: if (!CManualInspectionUiPoint.Finite(value)) |
| 1018 | return | 호출자에게 값 또는 제어를 반환합니다: return "—"; |
| 1019 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? value!.Value / 1000.0 : value!.Value |
| 1019 | local-declaration | 지역 변수를 선언합니다: var displayed = _displayValuesInMm ? value!.Value / 1000.0 : value!.Value; |
| 1019 | variable-initializer | 변수의 초기값을 지정합니다: displayed = _displayValuesInMm ? value!.Value / 1000.0 : value!.Value |
| 1020 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1020 | local-declaration | 지역 변수를 선언합니다: var format = _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000"; |
| 1020 | variable-initializer | 변수의 초기값을 지정합니다: format = _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1021 | conditional-expression | 조건에 따라 결과식을 선택합니다: sign ? "+0.0000;-0.0000;0.0000" : "0.0000" |
| 1022 | conditional-expression | 조건에 따라 결과식을 선택합니다: sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1023 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayed.ToString(format, CultureInfo.InvariantCulture) |
| 1023 | return | 호출자에게 값 또는 제어를 반환합니다: return displayed.ToString(format, CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DisplayNumber"]
 N0["L1018 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayPair` · L1026–1026

[Drilling.UI/Views/CManualInspectionMapControl.cs:1026–1026](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1026-L1026)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1434–1434](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1434-L1434) | DisplayPair | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1436–1436](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1436-L1436) | DisplayPair | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1026 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1016 |
| 1026 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1016 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(x, true) |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(y, true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayUnit` · L1027–1027

[Drilling.UI/Views/CManualInspectionMapControl.cs:1027–1027](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1027-L1027)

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
| 1027 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? "mm" : "µm" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MatrixShotName` · L1029–1041

[Drilling.UI/Views/CManualInspectionMapControl.cs:1029–1041](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1029-L1041)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:980–980](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L980-L980) | MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1045–1045](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1045-L1045) | MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L102-L102) | CManualInspectionMapControl.MatrixShotName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1031 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1032 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1040 | row.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1031 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.Column) |
| 1031 | local-declaration | 지역 변수를 선언합니다: var column = Math.Max(0, point.Column) + 1; |
| 1031 | variable-initializer | 변수의 초기값을 지정합니다: column = Math.Max(0, point.Column) + 1 |
| 1032 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.Row) |
| 1032 | local-declaration | 지역 변수를 선언합니다: var row = Math.Max(0, point.Row) + 1; |
| 1032 | variable-initializer | 변수의 초기값을 지정합니다: row = Math.Max(0, point.Row) + 1 |
| 1033 | local-declaration | 지역 변수를 선언합니다: var letters = ""; |
| 1033 | variable-initializer | 변수의 초기값을 지정합니다: letters = "" |
| 1034 | while | 조건을 먼저 확인하며 반복합니다: while (column > 0) |
| 1037 | assignment | 값을 대상에 대입합니다: letters = (char)('A' + column % 26) + letters |
| 1038 | assignment | 값을 대상에 대입합니다: column /= 26 |
| 1040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ToString(CultureInfo.InvariantCulture) |
| 1040 | return | 호출자에게 값 또는 제어를 반환합니다: return letters + row.ToString(CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MatrixShotName"]
 N0["L1034 while"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PointDisplayIdentity` · L1043–1047

[Drilling.UI/Views/CManualInspectionMapControl.cs:1043–1047](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1043-L1047)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1431–1431](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1431-L1431) | PointDisplayIdentity | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1045 | MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1029 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1045 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatrixShotName(point) |
| 1045 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.ShotNo > 0 ? MatrixShotName(point) : "-" |
| 1045 | local-declaration | 지역 변수를 선언합니다: var shot = point.ShotNo > 0 ? MatrixShotName(point) : "-"; |
| 1045 | variable-initializer | 변수의 초기값을 지정합니다: shot = point.ShotNo > 0 ? MatrixShotName(point) : "-" |
| 1046 | return | 호출자에게 값 또는 제어를 반환합니다: return $"CELL {point.CellNo:00} / H{point.HeadNo:00} / {shot} / B{point.BeamNo}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCellLabels` · L1049–1091

[Drilling.UI/Views/CManualInspectionMapControl.cs:1049–1091](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1049-L1091)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:937–937](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L937-L937) | BuildCellLabels | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1051 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 1054 | _cellLabels.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Clear() |
| 1056 | _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>> System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>.GroupBy<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), int>(System.Func<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), int>) |
| 1056 | _cellHeaders.Select | resolved | System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)> System.Collections.Generic.IEnumerable<(int CellNo, Rect Header, Rect AllCells)>.Select<(int CellNo, Rect Header, Rect AllCells), ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>(System.Func<(int CellNo, Rect Header, Rect AllCells), int, ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>) |
| 1058 | group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray | resolved | Rect[] System.Collections.Generic.IEnumerable<Rect>.ToArray<Rect>() |
| 1058 | group.Select(item => Screen(item.Frame.Bounds)).Where | resolved | System.Collections.Generic.IEnumerable<Rect> System.Collections.Generic.IEnumerable<Rect>.Where<Rect>(System.Func<Rect, bool>) |
| 1058 | group.Select | resolved | System.Collections.Generic.IEnumerable<Rect> System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>.Select<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), Rect>(System.Func<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), Rect>) |
| 1058 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1198 |
| 1058 | rect.IntersectsWith | unresolved | None |
| 1060 | displayed.Aggregate | candidate | OverloadResolutionFailure |
| 1061 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1063 | _cellHeaders.FindIndex | resolved | int System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.FindIndex(System.Predicate<(int CellNo, Rect Header, Rect AllCells)>) |
| 1064 | _overviewFrames[index].Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 1064 | _overviewFrames[index].Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 1067 | new Point | unresolved | None |
| 1071 | Math.Max | candidate | OverloadResolutionFailure |
| 1071 | Math.Min | candidate | OverloadResolutionFailure |
| 1071 | Math.Min | candidate | OverloadResolutionFailure |
| 1072 | Math.Min | candidate | OverloadResolutionFailure |
| 1072 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1075 | At | candidate | OverloadResolutionFailure |
| 1076 | viewport.Contains | unresolved | None |
| 1078 | ClipToViewport | candidate | OverloadResolutionFailure |
| 1080 | new | unresolved | None |
| 1080 | visibleShape.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 1080 | visibleShape.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 1081 | At | candidate | OverloadResolutionFailure |
| 1085 | InsideCell | resolved | bool InsideCell(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1083 |
| 1087 | At | candidate | OverloadResolutionFailure |
| 1089 | _cellLabels.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Add(Drilling.UI.Views.CManualInspectionMapControl.CellLabel) |
| 1089 | new | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}") |
| 1051 | local-declaration | 지역 변수를 선언합니다: var key = FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}"); |
| 1051 | variable-initializer | 변수의 초기값을 지정합니다: key = FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}") |
| 1052 | if | 조건에 따라 분기합니다: if (_cellLabelLayoutKey == key) |
| 1052 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1053 | assignment | 값을 대상에 대입합니다: _cellLabelLayoutKey = key |
| 1054 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Clear() |
| 1055 | if | 조건에 따라 분기합니다: if (ActualWidth < 45 &#124;&#124; ActualHeight < 48) |
| 1055 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy(item => item.Header.CellNo) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])) |
| 1056 | foreach | 컬렉션 요소를 순회합니다: foreach (var group in _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy(item => item.Header.CellNo)) |
| 1058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray() |
| 1058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)) |
| 1058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)) |
| 1058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(item.Frame.Bounds) |
| 1058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rect.IntersectsWith(viewport) |
| 1058 | local-declaration | 지역 변수를 선언합니다: var displayed = group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray(); |
| 1058 | variable-initializer | 변수의 초기값을 지정합니다: displayed = group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray() |
| 1059 | continue | 다음 반복으로 진행합니다: continue; |
| 1059 | if | 조건에 따라 분기합니다: if (displayed.Length == 0) |
| 1060 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayed.Aggregate(Rect.Union) |
| 1060 | local-declaration | 지역 변수를 선언합니다: var frame = displayed.Aggregate(Rect.Union); |
| 1060 | variable-initializer | 변수의 초기값을 지정합니다: frame = displayed.Aggregate(Rect.Union) |
| 1061 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key) |
| 1061 | local-declaration | 지역 변수를 선언합니다: var enabled = _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key)?.Enabled != false; |
| 1061 | variable-initializer | 변수의 초기값을 지정합니다: enabled = _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key)?.Enabled != false |
| 1062 | conditional-expression | 조건에 따라 결과식을 선택합니다: enabled ? "" : " · 미사용" |
| 1062 | local-declaration | 지역 변수를 선언합니다: var text = $"CELL {group.Key}" + (enabled ? "" : " · 미사용"); |
| 1062 | variable-initializer | 변수의 초기값을 지정합니다: text = $"CELL {group.Key}" + (enabled ? "" : " · 미사용") |
| 1063 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.FindIndex(header => header.CellNo == group.Key) |
| 1063 | local-declaration | 지역 변수를 선언합니다: var index = _cellHeaders.FindIndex(header => header.CellNo == group.Key); |
| 1063 | variable-initializer | 변수의 초기값을 지정합니다: index = _cellHeaders.FindIndex(header => header.CellNo == group.Key) |
| 1064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[index].Select(Screen).ToArray() |
| 1064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[index].Select(Screen) |
| 1064 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null |
| 1064 | local-declaration | 지역 변수를 선언합니다: var polygon = _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null; |
| 1064 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null |
| 1065 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length |
| 1065 | local-declaration | 지역 변수를 선언합니다: var edgeWidth = polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length; |
| 1065 | variable-initializer | 변수의 초기값을 지정합니다: edgeWidth = polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length |
| 1066 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length |
| 1066 | local-declaration | 지역 변수를 선언합니다: var edgeHeight = polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length; |
| 1066 | variable-initializer | 변수의 초기값을 지정합니다: edgeHeight = polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length |
| 1067 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) |
| 1067 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16 |
| 1067 | local-declaration | 지역 변수를 선언합니다: var center = polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16; |
| 1067 | variable-initializer | 변수의 초기값을 지정합니다: center = polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16 |
| 1071 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))) |
| 1071 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18))) |
| 1071 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)) |
| 1071 | local-declaration | 지역 변수를 선언합니다: var font = Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))); |
| 1071 | variable-initializer | 변수의 초기값을 지정합니다: font = Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))) |
| 1072 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18) |
| 1072 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, text.Length * .7) |
| 1075 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1075 | local-declaration | 지역 변수를 선언합니다: var bounds = At(font); |
| 1075 | variable-initializer | 변수의 초기값을 지정합니다: bounds = At(font) |
| 1076 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewport.Contains(bounds) |
| 1076 | if | 조건에 따라 분기합니다: if (!viewport.Contains(bounds)) |
| 1078 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport) |
| 1078 | local-declaration | 지역 변수를 선언합니다: var visibleShape = ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport); |
| 1078 | variable-initializer | 변수의 초기값을 지정합니다: visibleShape = ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport) |
| 1079 | continue | 다음 반복으로 진행합니다: continue; |
| 1079 | if | 조건에 따라 분기합니다: if (visibleShape.Count < 3) |
| 1080 | assignment | 값을 대상에 대입합니다: center = new(visibleShape.Average(at => at.X), visibleShape.Average(at => at.Y)) |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(visibleShape.Average(at => at.X), visibleShape.Average(at => at.Y)) |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visibleShape.Average(at => at.X) |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visibleShape.Average(at => at.Y) |
| 1081 | assignment | 값을 대상에 대입합니다: bounds = At(font) |
| 1081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1085 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsideCell(bounds) |
| 1085 | variable-initializer | 변수의 초기값을 지정합니다: attempt = 0 |
| 1085 | for | 초기화·조건·증감이 있는 반복입니다: for (var attempt = 0; attempt < 24 && !InsideCell(bounds); attempt++) |
| 1087 | assignment | 값을 대상에 대입합니다: font *= .8 |
| 1087 | assignment | 값을 대상에 대입합니다: bounds = At(font) |
| 1087 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1089 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Add(new(group.Key, bounds, text, enabled, font, polygon)) |
| 1089 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(group.Key, bounds, text, enabled, font, polygon) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCellLabels"]
 N0["L1052 if"]
 M -->|포함| N0
 N1["L1055 if"]
 M -->|포함| N1
 N2["L1056 foreach"]
 M -->|포함| N2
 N3["L1059 if"]
 N2 -->|포함| N3
 N4["L1076 if"]
 N2 -->|포함| N4
 N5["L1079 if"]
 N4 -->|포함| N5
 N6["L1085 for"]
 N2 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `At` · L1073–1074

[Drilling.UI/Views/CManualInspectionMapControl.cs:1073–1074](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1073-L1074)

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
| 1073 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1073 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(center.X - size * (text.Length * .7 + .32) / 2, center.Y - size * .72, size * (text.Length * .7 + .32), size * 1.44) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `InsideCell` · L1083–1084

[Drilling.UI/Views/CManualInspectionMapControl.cs:1083–1084](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1083-L1084)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1085–1085](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1085-L1085) | InsideCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1083 | viewport.Contains | unresolved | None |
| 1083 | frame.Contains | unresolved | None |
| 1084 | new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All | resolved | bool System.Collections.Generic.IEnumerable<>.All<>(System.Func<, bool>) |
| 1084 | ContainsPolygon | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1083 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewport.Contains(rect) |
| 1083 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Contains(rect) |
| 1083 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Contains(rect) : new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All(at => ContainsPolygon(polygon, at)) |
| 1084 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All(at => ContainsPolygon(polygon, at)) |
| 1084 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, at) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClipToViewport` · L1093–1115

[Drilling.UI/Views/CManualInspectionMapControl.cs:1093–1115](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1093-L1115)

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
| 1111 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1095 |
| 1111 | AtX | candidate | OverloadResolutionFailure |
| 1112 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1095 |
| 1112 | AtX | candidate | OverloadResolutionFailure |
| 1113 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1095 |
| 1113 | AtY | candidate | OverloadResolutionFailure |
| 1114 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1095 |
| 1114 | AtY | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)) |
| 1111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtX(a, b, viewport.Left) |
| 1111 | local-declaration | 지역 변수를 선언합니다: var clipped = Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)); |
| 1111 | variable-initializer | 변수의 초기값을 지정합니다: clipped = Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)) |
| 1112 | assignment | 값을 대상에 대입합니다: clipped = Clip(clipped, p => p.X <= viewport.Right, (a, b) => AtX(a, b, viewport.Right)) |
| 1112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.X <= viewport.Right, (a, b) => AtX(a, b, viewport.Right)) |
| 1112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtX(a, b, viewport.Right) |
| 1113 | assignment | 값을 대상에 대입합니다: clipped = Clip(clipped, p => p.Y >= viewport.Top, (a, b) => AtY(a, b, viewport.Top)) |
| 1113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.Y >= viewport.Top, (a, b) => AtY(a, b, viewport.Top)) |
| 1113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtY(a, b, viewport.Top) |
| 1114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.Y <= viewport.Bottom, (a, b) => AtY(a, b, viewport.Bottom)) |
| 1114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtY(a, b, viewport.Bottom) |
| 1114 | return | 호출자에게 값 또는 제어를 반환합니다: return Clip(clipped, p => p.Y <= viewport.Bottom, (a, b) => AtY(a, b, viewport.Bottom)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Clip` · L1095–1108

[Drilling.UI/Views/CManualInspectionMapControl.cs:1095–1108](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1095-L1108)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1111–1111](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1111-L1111) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1112–1112](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1112-L1112) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1113–1113](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1113-L1113) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1114–1114](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1114-L1114) | Clip | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1097 | new List<Point> | resolved | System.Collections.Generic.List<Point>.List() |
| 1102 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1103 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1103 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1103 | crossing | resolved · 동적 구현 선택 가능 | Point System.Func<Point, Point, Point>.Invoke(Point, Point) |
| 1103 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1104 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1104 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1104 | crossing | resolved · 동적 구현 선택 가능 | Point System.Func<Point, Point, Point>.Invoke(Point, Point) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1097 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Point>() |
| 1097 | local-declaration | 지역 변수를 선언합니다: var output = new List<Point>(); |
| 1097 | variable-initializer | 변수의 초기값을 지정합니다: output = new List<Point>() |
| 1098 | if | 조건에 따라 분기합니다: if (input.Count == 0) |
| 1098 | return | 호출자에게 값 또는 제어를 반환합니다: return output; |
| 1099 | local-declaration | 지역 변수를 선언합니다: var previous = input[^1]; |
| 1099 | variable-initializer | 변수의 초기값을 지정합니다: previous = input[^1] |
| 1100 | foreach | 컬렉션 요소를 순회합니다: foreach (var current in input) |
| 1102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(current) |
| 1102 | if | 조건에 따라 분기합니다: if (inside(current)) |
| 1103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(previous) |
| 1103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(crossing(previous, current)) |
| 1103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: crossing(previous, current) |
| 1103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(current) |
| 1103 | if | 조건에 따라 분기합니다: if (!inside(previous)) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(previous) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(crossing(previous, current)) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: crossing(previous, current) |
| 1104 | else | 앞 조건이 거짓인 경로입니다: else |
| 1104 | if | 조건에 따라 분기합니다: if (inside(previous)) |
| 1105 | assignment | 값을 대상에 대입합니다: previous = current |
| 1107 | return | 호출자에게 값 또는 제어를 반환합니다: return output; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Clip"]
 N0["L1098 if"]
 M -->|포함| N0
 N1["L1100 foreach"]
 M -->|포함| N1
 N2["L1102 if"]
 N1 -->|포함| N2
 N3["L1103 if"]
 N2 -->|포함| N3
 N4["L1104 else"]
 N2 -->|포함| N4
 N5["L1104 if"]
 N2 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AtX` · L1109–1109

[Drilling.UI/Views/CManualInspectionMapControl.cs:1109–1109](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1109-L1109)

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
| 1109 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(x, a.Y + (b.Y - a.Y) * (x - a.X) / (b.X - a.X)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AtY` · L1110–1110

[Drilling.UI/Views/CManualInspectionMapControl.cs:1110–1110](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1110-L1110)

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
| 1110 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(a.X + (b.X - a.X) * (y - a.Y) / (b.Y - a.Y), y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateMeasurementBlink` · L1117–1138

[Drilling.UI/Views/CManualInspectionMapControl.cs:1117–1138](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1117-L1138)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L212-L212) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L213-L213) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:307–307](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L307-L307) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1143–1143](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1143-L1143) | UpdateMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1121 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1121 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 1121 | _snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1123 | keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1123 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1123 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1123 | _pointByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1124 | disabledCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1125 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 1126 | _measurementBlinkKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1130 | _measurementBlinkTimer.Stop | unresolved | None |
| 1136 | _measurementBlinkTimer.Start | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1119 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1119 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<string> keys = _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : []; |
| 1119 | variable-initializer | 변수의 초기값을 지정합니다: keys = _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1120 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo) |
| 1121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled) |
| 1121 | local-declaration | 지역 변수를 선언합니다: var disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet(); |
| 1121 | variable-initializer | 변수의 초기값을 지정합니다: disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1122 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(StringComp |
| 1122 | local-declaration | 지역 변수를 선언합니다: var next = _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet |
| 1122 | variable-initializer | 변수의 초기값을 지정합니다: next = _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(Str |
| 1123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.TryGetValue(key, out var point) |
| 1123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) |
| 1123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(StringComparer.Ordinal) |
| 1124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: disabledCells.Contains(point.CellNo) |
| 1125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 1126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.SetEquals(next) |
| 1126 | local-declaration | 지역 변수를 선언합니다: var changed = !_measurementBlinkKeys.SetEquals(next); |
| 1126 | variable-initializer | 변수의 초기값을 지정합니다: changed = !_measurementBlinkKeys.SetEquals(next) |
| 1127 | assignment | 값을 대상에 대입합니다: _measurementBlinkKeys = next |
| 1128 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; next.Count == 0) |
| 1130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 1131 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = false |
| 1133 | else | 앞 조건이 거짓인 경로입니다: else |
| 1135 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = true |
| 1135 | if | 조건에 따라 분기합니다: if (changed &#124;&#124; !_measurementBlinkTimer.IsEnabled) |
| 1136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Start() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateMeasurementBlink"]
 N0["L1128 if"]
 M -->|포함| N0
 N1["L1133 else"]
 N0 -->|포함| N1
 N2["L1135 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AdvanceMeasurementBlink` · L1140–1146

[Drilling.UI/Views/CManualInspectionMapControl.cs:1140–1146](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1140-L1146)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:192–192](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L192-L192) | AdvanceMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1143 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1117 |
| 1145 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1142 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; !_snapshot.IsBusy &#124;&#124; !_snapshot.IsMeasurementInProgress &#124;&#124; _measurementBlinkKeys.Count == 0) |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 1143 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1144 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = !_measurementBlinkVisible |
| 1145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AdvanceMeasurementBlink"]
 N0["L1142 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LocatePoint` · L1149–1156

[Drilling.UI/Views/CManualInspectionMapControl.cs:1149–1156](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1149-L1156)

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
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L77-L77) | map.LocatePoint | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L80-L80) | map.LocatePoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1151 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1151 | _pointByKey.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.ContainsKey(string) |
| 1152 | RevealPoint | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1718 |
| 1152 | Focus | unresolved | None |
| 1154 | _locationBlinkTimer.Start | unresolved | None |
| 1155 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.ContainsKey(key) |
| 1151 | if | 조건에 따라 분기합니다: if (!_visibleKeys.Contains(key) &#124;&#124; !_pointByKey.ContainsKey(key) &#124;&#124; _snapshot.CurrentPositionPointKey!=key) |
| 1151 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RevealPoint(key) |
| 1152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1153 | assignment | 값을 대상에 대입합니다: _locatedPointKey=key |
| 1153 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=true |
| 1153 | assignment | 값을 대상에 대입합니다: _locationBlinkTicks=8 |
| 1154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _locationBlinkTimer.Start() |
| 1154 | if | 조건에 따라 분기합니다: if (IsLoaded && IsVisible) |
| 1155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1155 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LocatePoint"]
 N0["L1151 if"]
 M -->|포함| N0
 N1["L1154 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearLocationBlink` · L1158–1162

[Drilling.UI/Views/CManualInspectionMapControl.cs:1158–1162](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1158-L1162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L213-L213) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L218-L218) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L234-L234) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L301-L301) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1167–1167](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1167-L1167) | ClearLocationBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1160 | _locationBlinkTimer.Stop | unresolved | None |
| 1161 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1160 | assignment | 값을 대상에 대입합니다: _locatedPointKey=null |
| 1160 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=false |
| 1160 | assignment | 값을 대상에 대입합니다: _locationBlinkTicks=0 |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _locationBlinkTimer.Stop() |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AdvanceLocationBlink` · L1164–1169

[Drilling.UI/Views/CManualInspectionMapControl.cs:1164–1169](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1164-L1169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L195-L195) | AdvanceLocationBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1167 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1158 |
| 1168 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1166 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; _locatedPointKey is null &#124;&#124; --_locationBlinkTicks<=0) |
| 1167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 1167 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1168 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=!_locationBlinkVisible |
| 1168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AdvanceLocationBlink"]
 N0["L1166 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawMeasurementBlink` · L1171–1195

[Drilling.UI/Views/CManualInspectionMapControl.cs:1171–1195](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1171-L1195)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:961–961](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L961-L961) | DrawMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1176 | _measurementBlinkKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1178 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1198 |
| 1179 | bounds.IntersectsWith | unresolved | None |
| 1180 | _overviewPolygons.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Point[]>.TryGetValue(string, out Point[]) |
| 1180 | shape.Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 1180 | shape.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 1182 | Math.Min | candidate | OverloadResolutionFailure |
| 1183 | Math.Min | candidate | OverloadResolutionFailure |
| 1184 | new Pen | unresolved | None |
| 1184 | Math.Min | candidate | OverloadResolutionFailure |
| 1185 | new Pen | unresolved | None |
| 1185 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1185 | Math.Min | candidate | OverloadResolutionFailure |
| 1187 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1187 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1189 | context.DrawRectangle | unresolved | None |
| 1189 | context.DrawRectangle | unresolved | None |
| 1190 | new Point | unresolved | None |
| 1191 | Math.Min | candidate | OverloadResolutionFailure |
| 1192 | context.DrawLine | unresolved | None |
| 1192 | new Vector | unresolved | None |
| 1192 | new Vector | unresolved | None |
| 1193 | context.DrawLine | unresolved | None |
| 1193 | new Vector | unresolved | None |
| 1193 | new Vector | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1173 | if | 조건에 따라 분기합니다: if (!_measurementBlinkVisible && !_locationBlinkVisible) |
| 1173 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1174 | foreach | 컬렉션 요소를 순회합니다: foreach (var slot in _slots) |
| 1176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.Contains(slot.Point.Key) |
| 1176 | local-declaration | 지역 변수를 선언합니다: var measuring=_measurementBlinkVisible && _measurementBlinkKeys.Contains(slot.Point.Key); |
| 1176 | variable-initializer | 변수의 초기값을 지정합니다: measuring=_measurementBlinkVisible && _measurementBlinkKeys.Contains(slot.Point.Key) |
| 1177 | continue | 다음 반복으로 진행합니다: continue; |
| 1177 | if | 조건에 따라 분기합니다: if (!measuring && !(_locationBlinkVisible && slot.Point.Key==_locatedPointKey)) |
| 1178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 1178 | local-declaration | 지역 변수를 선언합니다: var bounds = Screen(slot.Bounds); |
| 1178 | variable-initializer | 변수의 초기값을 지정합니다: bounds = Screen(slot.Bounds) |
| 1179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.IntersectsWith(viewport) |
| 1179 | continue | 다음 반복으로 진행합니다: continue; |
| 1179 | if | 조건에 따라 분기합니다: if (!bounds.IntersectsWith(viewport)) |
| 1180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) |
| 1180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shape.Select(Screen).ToArray() |
| 1180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shape.Select(Screen) |
| 1180 | conditional-expression | 조건에 따라 결과식을 선택합니다: _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null |
| 1180 | local-declaration | 지역 변수를 선언합니다: var polygon = _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null; |
| 1180 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null |
| 1182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(bounds.Width, bounds.Height) |
| 1182 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1182 | local-declaration | 지역 변수를 선언합니다: var extent = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length); |
| 1182 | variable-initializer | 변수의 초기값을 지정합니다: extent = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(Brushes.Black, Math.Min(4, extent * .12)) |
| 1184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(4, extent * .12) |
| 1184 | local-declaration | 지역 변수를 선언합니다: var dark = new Pen(Brushes.Black, Math.Min(4, extent * .12)); |
| 1184 | variable-initializer | 변수의 초기값을 지정합니다: dark = new Pen(Brushes.Black, Math.Min(4, extent * .12)) |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)) |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5") |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(2, extent * .06) |
| 1185 | conditional-expression | 조건에 따라 결과식을 선택합니다: measuring?"#FFFFD54F":"#FF27C9D5" |
| 1185 | local-declaration | 지역 변수를 선언합니다: var bright = new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)); |
| 1185 | variable-initializer | 변수의 초기값을 지정합니다: bright = new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)) |
| 1186 | if | 조건에 따라 분기합니다: if (polygon is not null) |
| 1187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, polygon, null, dark) |
| 1187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, polygon, null, bright) |
| 1188 | else | 앞 조건이 거짓인 경로입니다: else |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, dark, bounds) |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, bright, bounds) |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2) |
| 1190 | local-declaration | 지역 변수를 선언합니다: var centre = new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2); |
| 1190 | variable-initializer | 변수의 초기값을 지정합니다: centre = new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2) |
| 1191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(12, extent * .15) |
| 1191 | local-declaration | 지역 변수를 선언합니다: var length = Math.Min(12, extent * .15); |
| 1191 | variable-initializer | 변수의 초기값을 지정합니다: length = Math.Min(12, extent * .15) |
| 1192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(bright, centre - new Vector(length, 0), centre + new Vector(length, 0)) |
| 1192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(length, 0) |
| 1192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(length, 0) |
| 1193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(bright, centre - new Vector(0, length), centre + new Vector(0, length)) |
| 1193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, length) |
| 1193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, length) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawMeasurementBlink"]
 N0["L1173 if"]
 M -->|포함| N0
 N1["L1174 foreach"]
 M -->|포함| N1
 N2["L1177 if"]
 N1 -->|포함| N2
 N3["L1179 if"]
 N1 -->|포함| N3
 N4["L1186 if"]
 N1 -->|포함| N4
 N5["L1188 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Screen` · L1197–1197

[Drilling.UI/Views/CManualInspectionMapControl.cs:1197–1197](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1197-L1197)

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
| 1197 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.X * _zoom + _pan.X, point.Y * _zoom + _pan.Y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Screen` · L1198–1198

[Drilling.UI/Views/CManualInspectionMapControl.cs:1198–1198](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1198-L1198)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:793–793](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L793-L793) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:797–797](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L797-L797) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:817–817](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L817-L817) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:836–836](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L836-L836) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1058–1058](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1058-L1058) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1178–1178](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1178-L1178) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1290–1290](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1290-L1290) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1313–1313](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1313-L1313) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1723–1723](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1723-L1723) | Screen | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1198 | new | unresolved | None |
| 1198 | Screen | candidate | OverloadResolutionFailure |
| 1198 | new Size | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Screen(rect.TopLeft), new Size(rect.Width * _zoom, rect.Height * _zoom)) |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(rect.TopLeft) |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(rect.Width * _zoom, rect.Height * _zoom) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Inset` · L1199–1203

[Drilling.UI/Views/CManualInspectionMapControl.cs:1199–1203](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1199-L1203)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:873–873](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L873-L873) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:899–899](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L899-L899) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:908–908](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L908-L908) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:908–908](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L908-L908) | Inset | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1201 | Math.Min | candidate | OverloadResolutionFailure |
| 1201 | Math.Max | candidate | OverloadResolutionFailure |
| 1201 | Math.Min | candidate | OverloadResolutionFailure |
| 1202 | new Rect | unresolved | None |
| 1202 | Math.Max | candidate | OverloadResolutionFailure |
| 1202 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)) |
| 1201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1) |
| 1201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(rect.Width, rect.Height) |
| 1201 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)); |
| 1201 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)) |
| 1202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(rect.Left + inset, rect.Top + inset, Math.Max(.1, rect.Width - inset * 2), Math.Max(.1, rect.Height - inset * 2)) |
| 1202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, rect.Width - inset * 2) |
| 1202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, rect.Height - inset * 2) |
| 1202 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(rect.Left + inset, rect.Top + inset, Math.Max(.1, rect.Width - inset * 2), Math.Max(.1, rect.Height - inset * 2)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectionOutlineMetrics` · L1205–1216

[Drilling.UI/Views/CManualInspectionMapControl.cs:1205–1216](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1205-L1216)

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
| 1208 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1208 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1210 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1210 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1211 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1211 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1213 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1213 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1214 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1214 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.4, Math.Max(.05, minimum * .18)) |
| 1208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, minimum * .18) |
| 1208 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(1.4, Math.Max(.05, minimum * .18)); |
| 1208 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(1.4, Math.Max(.05, minimum * .18)) |
| 1209 | conditional-expression | 조건에 따라 결과식을 선택합니다: strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1209 | local-declaration | 지역 변수를 선언합니다: var outer = strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)); |
| 1209 | variable-initializer | 변수의 초기값을 지정합니다: outer = strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(3.8, Math.Max(.7, minimum * .62)) |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.7, minimum * .62) |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.6, minimum * .42) |
| 1212 | conditional-expression | 조건에 따라 결과식을 선택합니다: strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1212 | local-declaration | 지역 변수를 선언합니다: var accent = strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)); |
| 1212 | variable-initializer | 변수의 초기값을 지정합니다: accent = strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.8, Math.Max(.55, minimum * .3)) |
| 1213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.55, minimum * .3) |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.45, minimum * .22) |
| 1215 | return | 호출자에게 값 또는 제어를 반환합니다: return (inset, outer, accent); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InsetPolygon` · L1217–1224

[Drilling.UI/Views/CManualInspectionMapControl.cs:1217–1224](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1217-L1224)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:879–879](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L879-L879) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:885–885](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L885-L885) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:898–898](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L898-L898) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:905–905](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L905-L905) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:906–906](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L906-L906) | InsetPolygon | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1220 | Math.Min | candidate | OverloadResolutionFailure |
| 1220 | Math.Max | candidate | OverloadResolutionFailure |
| 1220 | Math.Max | candidate | OverloadResolutionFailure |
| 1221 | Math.Min | candidate | OverloadResolutionFailure |
| 1221 | Math.Max | candidate | OverloadResolutionFailure |
| 1221 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1219 | local-declaration | 지역 변수를 선언합니다: var a = polygon[0]; |
| 1219 | local-declaration | 지역 변수를 선언합니다: var u = polygon[1] - a; |
| 1219 | local-declaration | 지역 변수를 선언합니다: var v = polygon[3] - a; |
| 1219 | variable-initializer | 변수의 초기값을 지정합니다: a = polygon[0] |
| 1219 | variable-initializer | 변수의 초기값을 지정합니다: u = polygon[1] - a |
| 1219 | variable-initializer | 변수의 초기값을 지정합니다: v = polygon[3] - a |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))) |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, inset / Math.Max(.000001, u.Length)) |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, u.Length) |
| 1220 | local-declaration | 지역 변수를 선언합니다: var du = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))); |
| 1220 | variable-initializer | 변수의 초기값을 지정합니다: du = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))) |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))) |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, inset / Math.Max(.000001, v.Length)) |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, v.Length) |
| 1221 | local-declaration | 지역 변수를 선언합니다: var dv = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))); |
| 1221 | variable-initializer | 변수의 초기값을 지정합니다: dv = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))) |
| 1222 | return | 호출자에게 값 또는 제어를 반환합니다: return [a + u * du + v * dv, a + u * (1 - du) + v * dv, a + u * (1 - du) + v * (1 - dv), a + u * du + v * (1 - dv)]; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PolygonGeometry` · L1225–1231

[Drilling.UI/Views/CManualInspectionMapControl.cs:1225–1231](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1225-L1231)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:855–855](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L855-L855) | PolygonGeometry | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:942–942](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L942-L942) | PolygonGeometry | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1236–1236](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1236-L1236) | PolygonGeometry | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1227 | new StreamGeometry | unresolved | None |
| 1228 | geometry.Open | unresolved | None |
| 1229 | drawing.BeginFigure | unresolved | None |
| 1229 | drawing.LineTo | unresolved | None |
| 1230 | geometry.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 1227 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 1227 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 1228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 1228 | variable-initializer | 변수의 초기값을 지정합니다: drawing = geometry.Open() |
| 1228 | using | 자원 사용과 정리 범위를 지정합니다: using (var drawing = geometry.Open()) |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.BeginFigure(polygon[0], true, true) |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(polygon[i], true, false) |
| 1229 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 1; i < polygon.Length; i++) |
| 1229 | variable-initializer | 변수의 초기값을 지정합니다: i = 1 |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 1230 | return | 호출자에게 값 또는 제어를 반환합니다: return geometry; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PolygonGeometry"]
 N0["L1228 using"]
 M -->|포함| N0
 N1["L1229 for"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawPolygon` · L1232–1237

[Drilling.UI/Views/CManualInspectionMapControl.cs:1232–1237](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1232-L1237)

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
| 1234 | AxisAligned | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1238 |
| 1235 | context.DrawRectangle | unresolved | None |
| 1235 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:775 |
| 1236 | context.DrawGeometry | unresolved | None |
| 1236 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1225 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisAligned(polygon) |
| 1234 | if | 조건에 따라 분기합니다: if (AxisAligned(polygon)) |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(fill, outline, Bounds(polygon)) |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(polygon) |
| 1236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(fill, outline, PolygonGeometry(polygon)) |
| 1236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PolygonGeometry(polygon) |
| 1236 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawPolygon"]
 N0["L1234 if"]
 M -->|포함| N0
 N1["L1236 else"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisAligned` · L1238–1239

[Drilling.UI/Views/CManualInspectionMapControl.cs:1238–1239](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1238-L1239)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:841–841](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L841-L841) | AxisAligned | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1234–1234](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1234-L1234) | AxisAligned | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1238 | Math.Abs | candidate | OverloadResolutionFailure |
| 1238 | Math.Abs | candidate | OverloadResolutionFailure |
| 1239 | Math.Abs | candidate | OverloadResolutionFailure |
| 1239 | Math.Abs | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].Y - polygon[1].Y) |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].X - polygon[3].X) |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].X - polygon[1].X) |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].Y - polygon[3].Y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ContainsPolygon` · L1240–1250

[Drilling.UI/Views/CManualInspectionMapControl.cs:1240–1250](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1240-L1250)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1279–1279](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1279-L1279) | ContainsPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1289–1289](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1289-L1289) | ContainsPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1305–1305](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1305-L1305) | ContainsPolygon | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1242 | local-declaration | 지역 변수를 선언합니다: var positive = false; |
| 1242 | local-declaration | 지역 변수를 선언합니다: var negative = false; |
| 1242 | variable-initializer | 변수의 초기값을 지정합니다: positive = false |
| 1242 | variable-initializer | 변수의 초기값을 지정합니다: negative = false |
| 1243 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 1243 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < polygon.Length; i++) |
| 1245 | local-declaration | 지역 변수를 선언합니다: var a = polygon[i]; |
| 1245 | local-declaration | 지역 변수를 선언합니다: var b = polygon[(i + 1) % polygon.Length]; |
| 1245 | variable-initializer | 변수의 초기값을 지정합니다: a = polygon[i] |
| 1245 | variable-initializer | 변수의 초기값을 지정합니다: b = polygon[(i + 1) % polygon.Length] |
| 1246 | local-declaration | 지역 변수를 선언합니다: var cross = (b.X - a.X) * (at.Y - a.Y) - (b.Y - a.Y) * (at.X - a.X); |
| 1246 | variable-initializer | 변수의 초기값을 지정합니다: cross = (b.X - a.X) * (at.Y - a.Y) - (b.Y - a.Y) * (at.X - a.X) |
| 1247 | assignment | 값을 대상에 대입합니다: positive &#124;= cross > .000001 |
| 1247 | assignment | 값을 대상에 대입합니다: negative &#124;= cross < -.000001 |
| 1249 | return | 호출자에게 값 또는 제어를 반환합니다: return !(positive && negative); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ContainsPolygon"]
 N0["L1243 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TileTextBrush` · L1251–1257

[Drilling.UI/Views/CManualInspectionMapControl.cs:1251–1257](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1251-L1257)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:852–852](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L852-L852) | TileTextBrush | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1255 | Linear | candidate | OverloadResolutionFailure |
| 1255 | Linear | candidate | OverloadResolutionFailure |
| 1255 | Linear | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1253 | if | 조건에 따라 분기합니다: if (fill is not SolidColorBrush solid) |
| 1253 | return | 호출자에게 값 또는 제어를 반환합니다: return Brushes.Black; |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.R) |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.G) |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.B) |
| 1255 | local-declaration | 지역 변수를 선언합니다: var luminance = .2126 * Linear(solid.Color.R) + .7152 * Linear(solid.Color.G) + .0722 * Linear(solid.Color.B); |
| 1255 | variable-initializer | 변수의 초기값을 지정합니다: luminance = .2126 * Linear(solid.Color.R) + .7152 * Linear(solid.Color.G) + .0722 * Linear(solid.Color.B) |
| 1256 | conditional-expression | 조건에 따라 결과식을 선택합니다: (luminance + .05) / .05 >= 1.05 / (luminance + .05) ? Brushes.Black : Brushes.White |
| 1256 | return | 호출자에게 값 또는 제어를 반환합니다: return (luminance + .05) / .05 >= 1.05 / (luminance + .05) ? Brushes.Black : Brushes.White; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TileTextBrush"]
 N0["L1253 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Linear` · L1254–1254

[Drilling.UI/Views/CManualInspectionMapControl.cs:1254–1254](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1254-L1254)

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
| 1254 | Math.Pow | resolved | double System.Math.Pow(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Pow((value + .055) / 1.055, 2.4) |
| 1254 | conditional-expression | 조건에 따라 결과식을 선택합니다: value <= .04045 ? value / 12.92 : Math.Pow((value + .055) / 1.055, 2.4) |
| 1254 | local-declaration | 지역 변수를 선언합니다: var value = channel / 255d; |
| 1254 | return | 호출자에게 값 또는 제어를 반환합니다: return value <= .04045 ? value / 12.92 : Math.Pow((value + .055) / 1.055, 2.4); |
| 1254 | variable-initializer | 변수의 초기값을 지정합니다: value = channel / 255d |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddHit` · L1258–1270

[Drilling.UI/Views/CManualInspectionMapControl.cs:1258–1270](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1258-L1270)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:933–933](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L933-L933) | AddHit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1260 | _hits.Add | resolved | void System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)>.Add((Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)) |
| 1261 | _hitPolygons.Add | resolved | void System.Collections.Generic.List<Point[]?>.Add(Point[]?) |
| 1262 | Rect.Intersect | unresolved | None |
| 1267 | _hitBuckets.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.TryGetValue((int X, int Y), out System.Collections.Generic.List<int>) |
| 1268 | bucket.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Add((point, rect)) |
| 1260 | local-declaration | 지역 변수를 선언합니다: var index = _hits.Count; |
| 1260 | variable-initializer | 변수의 초기값을 지정합니다: index = _hits.Count |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitPolygons.Add(polygon) |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rect.Intersect(rect, viewport) |
| 1262 | local-declaration | 지역 변수를 선언합니다: var clipped = Rect.Intersect(rect, viewport); |
| 1262 | variable-initializer | 변수의 초기값을 지정합니다: clipped = Rect.Intersect(rect, viewport) |
| 1263 | if | 조건에 따라 분기합니다: if (clipped.IsEmpty) |
| 1263 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1264 | variable-initializer | 변수의 초기값을 지정합니다: y = (int)(clipped.Top / 32) |
| 1264 | for | 초기화·조건·증감이 있는 반복입니다: for (var y = (int)(clipped.Top / 32); y <= (int)(clipped.Bottom / 32); y++) |
| 1265 | variable-initializer | 변수의 초기값을 지정합니다: x = (int)(clipped.Left / 32) |
| 1265 | for | 초기화·조건·증감이 있는 반복입니다: for (var x = (int)(clipped.Left / 32); x <= (int)(clipped.Right / 32); x++) |
| 1267 | assignment | 값을 대상에 대입합니다: _hitBuckets[(x, y)] = bucket = [] |
| 1267 | assignment | 값을 대상에 대입합니다: bucket = [] |
| 1267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.TryGetValue((x, y), out var bucket) |
| 1267 | if | 조건에 따라 분기합니다: if (!_hitBuckets.TryGetValue((x, y), out var bucket)) |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.Add(index) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddHit"]
 N0["L1263 if"]
 M -->|포함| N0
 N1["L1264 for"]
 M -->|포함| N1
 N2["L1265 for"]
 N1 -->|포함| N2
 N3["L1267 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Hit` · L1271–1282

[Drilling.UI/Views/CManualInspectionMapControl.cs:1271–1282](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1271-L1282)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1349–1349](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1349-L1349) | Hit | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1491–1491](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1491-L1491) | Hit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1273 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1273 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1274 | HitAllCells | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1311 |
| 1275 | _hitBuckets.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.TryGetValue((int X, int Y), out System.Collections.Generic.List<int>) |
| 1279 | _hits[index].Bounds.Contains | unresolved | None |
| 1279 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1240 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.X) |
| 1273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.Y) |
| 1273 | if | 조건에 따라 분기합니다: if (!double.IsFinite(point.X) &#124;&#124; !double.IsFinite(point.Y) &#124;&#124; point.X < 0 &#124;&#124; point.Y < 0 &#124;&#124; point.X > ActualWidth &#124;&#124; point.Y > ActualHeight) |
| 1273 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(point) |
| 1274 | if | 조건에 따라 분기합니다: if (HitAllCells(point)) |
| 1274 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.TryGetValue(((int)(point.X / 32), (int)(point.Y / 32)), out var bucket) |
| 1275 | if | 조건에 따라 분기합니다: if (!_hitBuckets.TryGetValue(((int)(point.X / 32), (int)(point.Y / 32)), out var bucket)) |
| 1275 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1276 | variable-initializer | 변수의 초기값을 지정합니다: i = bucket.Count - 1 |
| 1276 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = bucket.Count - 1; i >= 0; i--) |
| 1278 | local-declaration | 지역 변수를 선언합니다: var index = bucket[i]; |
| 1278 | variable-initializer | 변수의 초기값을 지정합니다: index = bucket[i] |
| 1279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits[index].Bounds.Contains(point) |
| 1279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, point) |
| 1279 | if | 조건에 따라 분기합니다: if (_hits[index].Bounds.Contains(point) && (_hitPolygons[index] is not { } polygon &#124;&#124; ContainsPolygon(polygon, point))) |
| 1279 | return | 호출자에게 값 또는 제어를 반환합니다: return _hits[index].Point; |
| 1281 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Hit"]
 N0["L1273 if"]
 M -->|포함| N0
 N1["L1274 if"]
 M -->|포함| N1
 N2["L1275 if"]
 M -->|포함| N2
 N3["L1276 for"]
 M -->|포함| N3
 N4["L1279 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitCell` · L1284–1292

[Drilling.UI/Views/CManualInspectionMapControl.cs:1284–1292](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1284-L1292)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1300–1300](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1300-L1300) | HitCell | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1318–1318](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1318-L1318) | HitCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1288 | _cellLabels[i].Bounds.Contains | unresolved | None |
| 1289 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1240 |
| 1290 | Screen(_cellHeaders[i].Header).Contains | unresolved | None |
| 1290 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1198 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1286 | if | 조건에 따라 분기합니다: if (_showCellOverview) |
| 1287 | variable-initializer | 변수의 초기값을 지정합니다: i = _cellLabels.Count - 1 |
| 1287 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = _cellLabels.Count - 1; i >= 0; i--) |
| 1288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels[i].Bounds.Contains(at) |
| 1288 | if | 조건에 따라 분기합니다: if (_cellLabels[i].Bounds.Contains(at) && (_cellLabels[i].CellPolygon is not { } polygon &#124;&#124; ContainsPolygon(polygon, at))) |
| 1289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, at) |
| 1289 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellLabels[i].CellNo; |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_cellHeaders[i].Header).Contains(at) |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_cellHeaders[i].Header) |
| 1290 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = _cellHeaders.Count - 1; i >= 0; i--) |
| 1290 | if | 조건에 따라 분기합니다: if (Screen(_cellHeaders[i].Header).Contains(at)) |
| 1290 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellHeaders[i].CellNo; |
| 1290 | variable-initializer | 변수의 초기값을 지정합니다: i = _cellHeaders.Count - 1 |
| 1291 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HitCell"]
 N0["L1286 if"]
 M -->|포함| N0
 N1["L1287 for"]
 N0 -->|포함| N1
 N2["L1288 if"]
 N1 -->|포함| N2
 N3["L1290 for"]
 M -->|포함| N3
 N4["L1290 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitOverviewCell` · L1293–1310

[Drilling.UI/Views/CManualInspectionMapControl.cs:1293–1310](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1293-L1310)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1369–1369](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1369-L1369) | HitOverviewCell | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1487–1487](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1487-L1487) | HitOverviewCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1295 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1295 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1297 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:370 |
| 1300 | HitCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1284 |
| 1301 | new Point | unresolved | None |
| 1305 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1240 |
| 1306 | _frames[i].Bounds.Contains | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1295 | if | 조건에 따라 분기합니다: if (!_showCellOverview &#124;&#124; !double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y) &#124;&#124; at.X<0 &#124;&#124; at.Y<0 &#124;&#124; at.X>ActualWidth &#124;&#124; at.Y>ActualHeight) |
| 1296 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1300 | if | 조건에 따라 분기합니다: if (HitCell(at) is int headerCell) |
| 1300 | return | 호출자에게 값 또는 제어를 반환합니다: return headerCell; |
| 1301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom) |
| 1301 | local-declaration | 지역 변수를 선언합니다: var modelAt=new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom); |
| 1301 | variable-initializer | 변수의 초기값을 지정합니다: modelAt=new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom) |
| 1302 | variable-initializer | 변수의 초기값을 지정합니다: i=_frames.Count-1 |
| 1302 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=_frames.Count-1; i>=0; i--) |
| 1304 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt) |
| 1304 | local-declaration | 지역 변수를 선언합니다: var inside=_hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt); |
| 1304 | variable-initializer | 변수의 초기값을 지정합니다: inside=_hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt) |
| 1305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(_overviewFrames[i],modelAt) |
| 1306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames[i].Bounds.Contains(modelAt) |
| 1307 | if | 조건에 따라 분기합니다: if (inside) |
| 1307 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellHeaders[i].CellNo; |
| 1309 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HitOverviewCell"]
 N0["L1295 if"]
 M -->|포함| N0
 N1["L1300 if"]
 M -->|포함| N1
 N2["L1302 for"]
 M -->|포함| N2
 N3["L1307 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitAllCells` · L1311–1313

[Drilling.UI/Views/CManualInspectionMapControl.cs:1311–1313](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1311-L1313)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1274–1274](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1274-L1274) | HitAllCells | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1316–1316](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1316-L1316) | HitAllCells | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1312 | _allCellsButton.Contains | unresolved | None |
| 1313 | _cellHeaders.Any | resolved | bool System.Collections.Generic.IEnumerable<(int CellNo, Rect Header, Rect AllCells)>.Any<(int CellNo, Rect Header, Rect AllCells)>(System.Func<(int CellNo, Rect Header, Rect AllCells), bool>) |
| 1313 | Screen(header.AllCells).Contains | unresolved | None |
| 1313 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1198 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _allCellsButton.Contains(at) |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Any(header => !header.AllCells.IsEmpty && Screen(header.AllCells).Contains(at)) |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(header.AllCells).Contains(at) |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(header.AllCells) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ActivateCellHeader` · L1314–1330

[Drilling.UI/Views/CManualInspectionMapControl.cs:1314–1330](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1314-L1330)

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
| 1316 | HitAllCells | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1311 |
| 1317 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1317 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 1318 | HitCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1284 |
| 1319 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1320 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<int>.Invoke(object?, int) |
| 1323 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1324 | _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1324 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1325 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1325 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1325 | points.Select(point => point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1325 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1326 | points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1326 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1327 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(at) |
| 1316 | if | 조건에 따라 분기합니다: if (HitAllCells(at)) |
| 1317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 1317 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1318 | if | 조건에 따라 분기합니다: if (cell is null) |
| 1318 | local-declaration | 지역 변수를 선언합니다: var cell = HitCell(at); |
| 1318 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1318 | variable-initializer | 변수의 초기값을 지정합니다: cell = HitCell(at) |
| 1319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, cell.Value) |
| 1320 | if | 조건에 따라 분기합니다: if (_showCellOverview &#124;&#124; !control) |
| 1321 | else | 앞 조건이 거짓인 경로입니다: else |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value) |
| 1323 | local-declaration | 지역 변수를 선언합니다: var enabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value)?.Enabled != false; |
| 1323 | variable-initializer | 변수의 초기값을 지정합니다: enabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value)?.Enabled != false |
| 1324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray() |
| 1324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled) |
| 1324 | local-declaration | 지역 변수를 선언합니다: var points = _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray(); |
| 1324 | variable-initializer | 변수의 초기값을 지정합니다: points = _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray() |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToArray() |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(points.Select(point => point.Key).ToArray(), points[0].Key, additive: true, toggle: points.All(point => _selected.Contains(point.Key)))) |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points.Select(point => point.Key).ToArray(), points[0].Key, additive: true, toggle: points.All(point => _selected.Contains(point.Key))) |
| 1325 | if | 조건에 따라 분기합니다: if (points.Length > 0) |
| 1326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.All(point => _selected.Contains(point.Key)) |
| 1326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke($"셀 {cell.Value}에는 선택할 측정 대상이 없습니다.") |
| 1327 | else | 앞 조건이 거짓인 경로입니다: else |
| 1329 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ActivateCellHeader"]
 N0["L1316 if"]
 M -->|포함| N0
 N1["L1318 if"]
 M -->|포함| N1
 N2["L1320 if"]
 M -->|포함| N2
 N3["L1321 else"]
 N2 -->|포함| N3
 N4["L1325 if"]
 N3 -->|포함| N4
 N5["L1327 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeftButtonDown` · L1332–1340

[Drilling.UI/Views/CManualInspectionMapControl.cs:1332–1340](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1332-L1340)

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
| 1334 | base.OnMouseLeftButtonDown | unresolved | None |
| 1336 | Focus | unresolved | None |
| 1337 | BeginPointerGesture | candidate | OverloadResolutionFailure |
| 1337 | e.GetPosition | unresolved | None |
| 1338 | CaptureMouse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeftButtonDown(e) |
| 1335 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1335 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1335 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1336 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginPointerGesture(e.GetPosition(this),Keyboard.Modifiers,e.ClickCount) |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CaptureMouse() |
| 1338 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1339 | assignment | 값을 대상에 대입합니다: e.Handled=true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeftButtonDown"]
 N0["L1335 if"]
 M -->|포함| N0
 N1["L1338 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginPointerGesture` · L1342–1372

[Drilling.UI/Views/CManualInspectionMapControl.cs:1342–1372](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1342-L1372)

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
| 1344 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1344 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1345 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1349 | Hit | resolved | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1271 |
| 1351 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1397 |
| 1354 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1354 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1355 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1355 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1359 | TryResetOnDoubleClick | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryResetOnDoubleClick(int) · Drilling.UI/Views/CManualInspectionMapControl.cs:1374 |
| 1360 | modifiers.HasFlag | unresolved | None |
| 1363 | ActivateCellHeader | candidate | OverloadResolutionFailure |
| 1363 | modifiers.HasFlag | unresolved | None |
| 1364 | RememberSelectionBeforeClick | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() · Drilling.UI/Views/CManualInspectionMapControl.cs:1385 |
| 1367 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1397 |
| 1368 | modifiers.HasFlag | unresolved | None |
| 1369 | HitOverviewCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1293 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1344 | if | 조건에 따라 분기합니다: if (!double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y)) |
| 1344 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1345 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1346 | local-declaration | 지역 변수를 선언합니다: var followedOverviewClick = clickCount >= 2 && _previousPressWasOverview; |
| 1346 | variable-initializer | 변수의 초기값을 지정합니다: followedOverviewClick = clickCount >= 2 && _previousPressWasOverview |
| 1347 | assignment | 값을 대상에 대입합니다: _previousPressWasOverview = _showCellOverview |
| 1348 | if | 조건에 따라 분기합니다: if (clickCount == 2 && !followedOverviewClick && !_showCellOverview && !IsPanTool && modifiers == ModifierKeys.None && Hit(at) is { IsMasked: false } inputPoint) |
| 1349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(at) |
| 1351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1352 | if | 조건에 따라 분기합니다: if (!_snapshot.IsBusy && !_snapshot.IsOffsetEditPending) |
| 1354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([inputPoint.Key], inputPoint.Key)) |
| 1354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([inputPoint.Key], inputPoint.Key) |
| 1355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [inputPoint.Key], _snapshot.Version)) |
| 1355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [inputPoint.Key], _snapshot.Version) |
| 1357 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryResetOnDoubleClick(clickCount) |
| 1359 | if | 조건에 따라 분기합니다: if (TryResetOnDoubleClick(clickCount)) |
| 1359 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Alt) |
| 1360 | local-declaration | 지역 변수를 선언합니다: var pan=IsPanTool &#124;&#124; modifiers.HasFlag(ModifierKeys.Alt); |
| 1360 | variable-initializer | 변수의 초기값을 지정합니다: pan=IsPanTool &#124;&#124; modifiers.HasFlag(ModifierKeys.Alt) |
| 1363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActivateCellHeader(at,modifiers.HasFlag(ModifierKeys.Control)) |
| 1363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1363 | if | 조건에 따라 분기합니다: if (!pan && !_showCellOverview && ActivateCellHeader(at,modifiers.HasFlag(ModifierKeys.Control))) |
| 1363 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RememberSelectionBeforeClick() |
| 1365 | assignment | 값을 대상에 대입합니다: _gesture = true |
| 1365 | assignment | 값을 대상에 대입합니다: _moved = false |
| 1366 | assignment | 값을 대상에 대입합니다: _panning = pan |
| 1367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1367 | if | 조건에 따라 분기합니다: if (_panning) |
| 1368 | assignment | 값을 대상에 대입합니다: _additive = modifiers.HasFlag(ModifierKeys.Control) |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1369 | assignment | 값을 대상에 대입합니다: _overviewClickCell=!pan?HitOverviewCell(at):null |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(at) |
| 1369 | conditional-expression | 조건에 따라 결과식을 선택합니다: !pan?HitOverviewCell(at):null |
| 1370 | assignment | 값을 대상에 대입합니다: _start = _last = at |
| 1370 | assignment | 값을 대상에 대입합니다: _last = at |
| 1370 | assignment | 값을 대상에 대입합니다: _startPan = _pan |
| 1371 | assignment | 값을 대상에 대입합니다: Cursor = _panning ? Cursors.ScrollAll : Cursors.Cross |
| 1371 | conditional-expression | 조건에 따라 결과식을 선택합니다: _panning ? Cursors.ScrollAll : Cursors.Cross |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BeginPointerGesture"]
 N0["L1344 if"]
 M -->|포함| N0
 N1["L1345 if"]
 M -->|포함| N1
 N2["L1348 if"]
 M -->|포함| N2
 N3["L1352 if"]
 N2 -->|포함| N3
 N4["L1359 if"]
 M -->|포함| N4
 N5["L1363 if"]
 M -->|포함| N5
 N6["L1367 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryResetOnDoubleClick` · L1374–1383

[Drilling.UI/Views/CManualInspectionMapControl.cs:1374–1383](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1374-L1383)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1359–1359](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1359-L1359) | TryResetOnDoubleClick | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1379 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1397 |
| 1380 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1381 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1381 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1382 | ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:327 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1376 | if | 조건에 따라 분기합니다: if (clickCount < 2) |
| 1376 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1377 | conditional-expression | 조건에 따라 결과식을 선택합니다: _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null |
| 1377 | local-declaration | 지역 변수를 선언합니다: var before = _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null; |
| 1377 | variable-initializer | 변수의 초기값을 지정합니다: before = _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(before.Keys) |
| 1380 | if | 조건에 따라 분기합니다: if (before is not null && (!_selected.SetEquals(before.Keys) &#124;&#124; _focusKey != before.FocusKey)) |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(before.Keys, before.FocusKey, clearFocus: before.FocusKey is null)) |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(before.Keys, before.FocusKey, clearFocus: before.FocusKey is null) |
| 1382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetView() |
| 1382 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryResetOnDoubleClick"]
 N0["L1376 if"]
 M -->|포함| N0
 N1["L1380 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RememberSelectionBeforeClick` · L1385–1389

[Drilling.UI/Views/CManualInspectionMapControl.cs:1385–1389](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1385-L1389)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1364–1364](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1364-L1364) | RememberSelectionBeforeClick | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1387 | new | resolved | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection.ClickSelection(string[], string?, long, string) · Drilling.UI/Views/CManualInspectionMapControl.cs:86 |
| 1387 | _selected.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1387 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = new(_selected.ToArray(), _focusKey, _snapshot.Version, _layoutSignature) |
| 1387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_selected.ToArray(), _focusKey, _snapshot.Version, _layoutSignature) |
| 1387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.ToArray() |
| 1388 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompleteClickSelectionTracking` · L1391–1395

[Drilling.UI/Views/CManualInspectionMapControl.cs:1391–1395](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1391-L1395)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1478–1478](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1478-L1478) | CompleteClickSelectionTracking | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1393 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1397 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1393 | if | 조건에 따라 분기합니다: if (panning &#124;&#124; moved) |
| 1393 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1394 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = _selectionBeforeClick is not null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompleteClickSelectionTracking"]
 N0["L1393 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InvalidateClickSelection` · L1397–1397

[Drilling.UI/Views/CManualInspectionMapControl.cs:1397–1397](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1397-L1397)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:282–282](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L282-L282) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:285–285](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L285-L285) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1351–1351](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1351-L1351) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1367–1367](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1367-L1367) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1379–1379](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1379-L1379) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1393–1393](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1393-L1393) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1465–1465](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1465-L1465) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1665–1665](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1665-L1665) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1736–1736](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1736-L1736) | InvalidateClickSelection | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1397 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = null |
| 1397 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseMove` · L1399–1427

[Drilling.UI/Views/CManualInspectionMapControl.cs:1399–1427](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1399-L1427)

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
| 1401 | base.OnMouseMove | unresolved | None |
| 1402 | e.GetPosition | unresolved | None |
| 1405 | UpdatePointerGesture | candidate | OverloadResolutionFailure |
| 1407 | HitOverviewCell | candidate | OverloadResolutionFailure |
| 1408 | HitCell | candidate | OverloadResolutionFailure |
| 1408 | HitAllCells | candidate | OverloadResolutionFailure |
| 1410 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1411 | HitCell | candidate | OverloadResolutionFailure |
| 1412 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1415 | HitAllCells | candidate | OverloadResolutionFailure |
| 1416 | InvalidateVisual | unresolved | None |
| 1419 | Hit | candidate | OverloadResolutionFailure |
| 1422 | InvalidateVisual | unresolved | None |
| 1423 | _tip.SetResourceReference | unresolved | None |
| 1424 | _tip.SetResourceReference | unresolved | None |
| 1425 | BuildShotToolTip | resolved | string Drilling.UI.Views.CManualInspectionMapControl.BuildShotToolTip(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1429 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseMove(e) |
| 1402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1402 | local-declaration | 지역 변수를 선언합니다: var at = e.GetPosition(this); |
| 1402 | variable-initializer | 변수의 초기값을 지정합니다: at = e.GetPosition(this) |
| 1403 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1405 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdatePointerGesture(at) |
| 1405 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(at) |
| 1407 | local-declaration | 지역 변수를 선언합니다: var overviewCell=HitOverviewCell(at); |
| 1407 | variable-initializer | 변수의 초기값을 지정합니다: overviewCell=HitOverviewCell(at) |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(at) |
| 1408 | if | 조건에 따라 분기합니다: if (overviewCell.HasValue &#124;&#124; HitCell(at).HasValue &#124;&#124; HitAllCells(at)) |
| 1410 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 1410 | assignment | 값을 대상에 대입합니다: Cursor = IsReadOnly ? Cursors.Arrow : IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Alt) |
| 1410 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? Cursors.Arrow : IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1410 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1411 | local-declaration | 지역 변수를 선언합니다: var cell = overviewCell ?? HitCell(at); |
| 1411 | variable-initializer | 변수의 초기값을 지정합니다: cell = overviewCell ?? HitCell(at) |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell) |
| 1412 | local-declaration | 지역 변수를 선언합니다: var disabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell)?.Enabled == false; |
| 1412 | variable-initializer | 변수의 초기값을 지정합니다: disabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell)?.Enabled == false |
| 1413 | assignment | 값을 대상에 대입합니다: _tip.Content = IsReadOnly ? $"셀 {cell}" + (disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset") : HitAllCells(at) ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview?" |
| 1413 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? $"셀 {cell}" + (disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset") : HitAllCells(at) ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview?" 열기 · 드래그: 측정점  |
| 1414 | conditional-expression | 조건에 따라 결과식을 선택합니다: disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset" |
| 1414 | conditional-expression | 조건에 따라 결과식을 선택합니다: UseCompactShotToolTips ? "" : " · 현재 Review Offset" |
| 1415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(at) |
| 1415 | conditional-expression | 조건에 따라 결과식을 선택합니다: HitAllCells(at) ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview?" 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택":" 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제") |
| 1415 | conditional-expression | 조건에 따라 결과식을 선택합니다: disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview?" 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택":" 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제" |
| 1415 | conditional-expression | 조건에 따라 결과식을 선택합니다: _showCellOverview?" 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택":" 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제" |
| 1416 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = true |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1416 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1418 | assignment | 값을 대상에 대입합니다: Cursor = IsReadOnly ? Cursors.Arrow : IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1418 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? Cursors.Arrow : IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1418 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(at) |
| 1419 | local-declaration | 지역 변수를 선언합니다: var point = Hit(at); |
| 1419 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(at) |
| 1420 | if | 조건에 따라 분기합니다: if (_hoverKey == point?.Key) |
| 1420 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1421 | assignment | 값을 대상에 대입합니다: _hoverKey = point?.Key |
| 1422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(Control.BackgroundProperty, "PreviewHoverTipBackgroundBrush") |
| 1424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(Control.ForegroundProperty, "PreviewHoverTipTextBrush") |
| 1425 | assignment | 값을 대상에 대입합니다: _tip.Content = point is null ? null : BuildShotToolTip(point) |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildShotToolTip(point) |
| 1425 | conditional-expression | 조건에 따라 결과식을 선택합니다: point is null ? null : BuildShotToolTip(point) |
| 1426 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = point is not null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseMove"]
 N0["L1403 if"]
 M -->|포함| N0
 N1["L1408 if"]
 M -->|포함| N1
 N2["L1420 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildShotToolTip` · L1429–1453

[Drilling.UI/Views/CManualInspectionMapControl.cs:1429–1453](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1429-L1453)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1425–1425](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1425-L1425) | BuildShotToolTip | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1431 | PointDisplayIdentity | resolved | string Drilling.UI.Views.CManualInspectionMapControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1043 |
| 1434 | DisplayPair | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1026 |
| 1436 | DisplayPair | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1026 |
| 1436 | CManualInspectionDrawing.MeasurementOrigin | resolved | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1856 |
| 1442 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1439 |
| 1442 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1439 |
| 1446 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1439 |
| 1446 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1439 |
| 1452 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1439 |
| 1452 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1439 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PointDisplayIdentity(point) |
| 1431 | local-declaration | 지역 변수를 선언합니다: var identity = PointDisplayIdentity(point); |
| 1431 | variable-initializer | 변수의 초기값을 지정합니다: identity = PointDisplayIdentity(point) |
| 1432 | if | 조건에 따라 분기합니다: if (!UseCompactShotToolTips) |
| 1433 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetMode ? $"{identity}\n현재 Review Offset X/Y {DisplayPair(point.BaseXUm, point.BaseYUm)} {DisplayUnit}\n" + (point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음") : $"{ide |
| 1433 | return | 호출자에게 값 또는 제어를 반환합니다: return IsOffsetMode ? $"{identity}\n현재 Review Offset X/Y {DisplayPair(point.BaseXUm, point.BaseYUm)} {DisplayUnit}\n" + (point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음") : |
| 1434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayPair(point.BaseXUm, point.BaseYUm) |
| 1435 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음" |
| 1435 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음" |
| 1436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayPair(point.MeasurementXUm, point.MeasurementYUm) |
| 1436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.MeasurementOrigin(point) |
| 1437 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "\nMasking · 측정 제외" : point.Key == _representative ? "\n대표값으로 선택됨" : "" |
| 1437 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Key == _representative ? "\n대표값으로 선택됨" : "" |
| 1441 | if | 조건에 따라 분기합니다: if (_colorMode == "offsetpreview") |
| 1442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementXUm) |
| 1442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementYUm) |
| 1442 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(point.MeasurementXUm)}\nY: {Axis(point.MeasurementYUm)}"; |
| 1443 | if | 조건에 따라 분기합니다: if (IsOffsetMode) |
| 1445 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1445 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(hasValue ? point.BaseXUm : null) |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(hasValue ? point.BaseYUm : null) |
| 1446 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 1446 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 1446 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(hasValue ? point.BaseXUm : null)}\nY: {Axis(hasValue ? point.BaseYUm : null)}"; |
| 1449 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1449 | local-declaration | 지역 변수를 선언합니다: var result = point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정"; |
| 1449 | variable-initializer | 변수의 초기값을 지정합니다: result = point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1450 | conditional-expression | 조건에 따라 결과식을 선택합니다: !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementXUm) |
| 1452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementYUm) |
| 1452 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(point.MeasurementXUm)}\nY: {Axis(point.MeasurementYUm)}\nRESULT: {result}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildShotToolTip"]
 N0["L1432 if"]
 M -->|포함| N0
 N1["L1441 if"]
 M -->|포함| N1
 N2["L1443 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Axis` · L1439–1440

[Drilling.UI/Views/CManualInspectionMapControl.cs:1439–1440](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1439-L1440)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1442–1442](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1442-L1442) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1442–1442](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1442-L1442) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1446–1446](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1446-L1446) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1446–1446](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1446-L1446) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1452–1452](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1452-L1452) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1452–1452](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1452-L1452) | Axis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1439 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 1440 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1016 |
| 1440 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1016 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(value) |
| 1439 | conditional-expression | 조건에 따라 결과식을 선택합니다: CManualInspectionUiPoint.Finite(value) ? $"{DisplayNumber(value, true)} {DisplayUnit}" : DisplayNumber(null) |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(value, true) |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeftButtonUp` · L1455–1459

[Drilling.UI/Views/CManualInspectionMapControl.cs:1455–1459](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1455-L1459)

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
| 1457 | base.OnMouseLeftButtonUp | unresolved | None |
| 1458 | CompletePointerGesture | candidate | OverloadResolutionFailure |
| 1458 | e.GetPosition | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeftButtonUp(e) |
| 1458 | assignment | 값을 대상에 대입합니다: e.Handled=true |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompletePointerGesture(e.GetPosition(this)) |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1458 | if | 조건에 따라 분기합니다: if (CompletePointerGesture(e.GetPosition(this))) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeftButtonUp"]
 N0["L1458 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdatePointerGesture` · L1461–1468

[Drilling.UI/Views/CManualInspectionMapControl.cs:1461–1468](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1461-L1468)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1474–1474](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1474-L1474) | UpdatePointerGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1463 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1463 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1465 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1397 |
| 1467 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1463 | if | 조건에 따라 분기합니다: if (!_gesture &#124;&#124; !double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y)) |
| 1463 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1464 | assignment | 값을 대상에 대입합니다: _last=at |
| 1464 | assignment | 값을 대상에 대입합니다: _moved&#124;=(at-_start).Length>4 |
| 1465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1465 | if | 조건에 따라 분기합니다: if (_moved) |
| 1466 | assignment | 값을 대상에 대입합니다: _pan=_startPan+at-_start |
| 1466 | if | 조건에 따라 분기합니다: if (_panning) |
| 1467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdatePointerGesture"]
 N0["L1463 if"]
 M -->|포함| N0
 N1["L1465 if"]
 M -->|포함| N1
 N2["L1466 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompletePointerGesture` · L1470–1502

[Drilling.UI/Views/CManualInspectionMapControl.cs:1470–1502](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1470-L1502)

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
| 1473 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1473 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1473 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1474 | UpdatePointerGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdatePointerGesture(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1461 |
| 1477 | ReleaseMouseCapture | unresolved | None |
| 1478 | CompleteClickSelectionTracking | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CompleteClickSelectionTracking(bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1391 |
| 1483 | SelectRectangle | resolved | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1504 |
| 1483 | new Rect | unresolved | None |
| 1487 | HitOverviewCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1293 |
| 1487 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<int>.Invoke(object?, int) |
| 1491 | Hit | resolved | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1271 |
| 1494 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1494 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1495 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1497 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1497 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1498 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1498 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1501 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1472 | if | 조건에 따라 분기합니다: if (!_gesture) |
| 1472 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(end.X) |
| 1473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(end.Y) |
| 1473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1473 | if | 조건에 따라 분기합니다: if (!double.IsFinite(end.X) &#124;&#124; !double.IsFinite(end.Y)) |
| 1473 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdatePointerGesture(end) |
| 1475 | local-declaration | 지역 변수를 선언합니다: var panning = _panning; |
| 1475 | local-declaration | 지역 변수를 선언합니다: var moved = _moved; |
| 1475 | local-declaration | 지역 변수를 선언합니다: var additive = _additive; |
| 1475 | variable-initializer | 변수의 초기값을 지정합니다: panning = _panning |
| 1475 | variable-initializer | 변수의 초기값을 지정합니다: moved = _moved |
| 1475 | variable-initializer | 변수의 초기값을 지정합니다: additive = _additive |
| 1476 | assignment | 값을 대상에 대입합니다: _overviewClickCell=null |
| 1476 | assignment | 값을 대상에 대입합니다: _gesture = false |
| 1476 | local-declaration | 지역 변수를 선언합니다: var overviewCell=_overviewClickCell; |
| 1476 | variable-initializer | 변수의 초기값을 지정합니다: overviewCell=_overviewClickCell |
| 1477 | assignment | 값을 대상에 대입합니다: Cursor = IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseMouseCapture() |
| 1477 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompleteClickSelectionTracking(panning, moved) |
| 1479 | if | 조건에 따라 분기합니다: if (!panning) |
| 1481 | if | 조건에 따라 분기합니다: if (moved) |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectRectangle(new Rect(_start, end), additive) |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(_start, end) |
| 1485 | else | 앞 조건이 거짓인 경로입니다: else |
| 1485 | if | 조건에 따라 분기합니다: if (overviewCell is int cell) |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(end) |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this,cell) |
| 1487 | if | 조건에 따라 분기합니다: if (HitOverviewCell(end)==cell) |
| 1489 | else | 앞 조건이 거짓인 경로입니다: else |
| 1489 | if | 조건에 따라 분기합니다: if (!_showCellOverview) |
| 1491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(end) |
| 1491 | local-declaration | 지역 변수를 선언합니다: var point = Hit(end); |
| 1491 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(end) |
| 1492 | if | 조건에 따라 분기합니다: if (point?.IsMasked == true) |
| 1494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("Masking 위치는 대표점으로 지정할 수 있으며 이동·측정 대상에서는 제외됩니다.") |
| 1497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([point.Key], point.Key, additive, additive)) |
| 1497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([point.Key], point.Key, additive, additive) |
| 1497 | else | 앞 조건이 거짓인 경로입니다: else |
| 1497 | if | 조건에 따라 분기합니다: if (point is not null) |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], null)) |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], null) |
| 1498 | else | 앞 조건이 거짓인 경로입니다: else |
| 1498 | if | 조건에 따라 분기합니다: if (!additive) |
| 1501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1501 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompletePointerGesture"]
 N0["L1472 if"]
 M -->|포함| N0
 N1["L1473 if"]
 M -->|포함| N1
 N2["L1479 if"]
 M -->|포함| N2
 N3["L1481 if"]
 N2 -->|포함| N3
 N4["L1485 else"]
 N3 -->|포함| N4
 N5["L1485 if"]
 N3 -->|포함| N5
 N6["L1487 if"]
 N4 -->|포함| N6
 N7["L1489 else"]
 N4 -->|포함| N7
 N8["L1489 if"]
 N4 -->|포함| N8
 N9["L1492 if"]
 N7 -->|포함| N9
 N10["L1497 else"]
 N9 -->|포함| N10
 N11["L1497 if"]
 N9 -->|포함| N11
 N12["L1498 else"]
 N10 -->|포함| N12
 N13["L1498 if"]
 N10 -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectRectangle` · L1504–1509

[Drilling.UI/Views/CManualInspectionMapControl.cs:1504–1509](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1504-L1509)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1483–1483](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1483-L1483) | SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L89-L89) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L91-L91) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L127-L127) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L117-L117) | map.SelectRectangle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1506 | _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray | unresolved | None |
| 1506 | _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select | unresolved | None |
| 1506 | _hits.Where | candidate | OverloadResolutionFailure |
| 1506 | rectangle.Contains | unresolved | None |
| 1507 | new Point | unresolved | None |
| 1508 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1508 | new | candidate | OverloadResolutionFailure |
| 1508 | points.Select(x => x.Key).ToArray | unresolved | None |
| 1508 | points.Select | unresolved | None |
| 1508 | points.LastOrDefault | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray() |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point) |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))) |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2)) |
| 1506 | local-declaration | 지역 변수를 선언합니다: var points = _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray(); |
| 1506 | variable-initializer | 변수의 초기값을 지정합니다: points = _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray() |
| 1507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2) |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(points.Select(x => x.Key).ToArray(), points.LastOrDefault()?.Key, additive)) |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points.Select(x => x.Key).ToArray(), points.LastOrDefault()?.Key, additive) |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(x => x.Key).ToArray() |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(x => x.Key) |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.LastOrDefault() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnLostMouseCapture` · L1511–1515

[Drilling.UI/Views/CManualInspectionMapControl.cs:1511–1515](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1511-L1515)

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
| 1513 | base.OnLostMouseCapture | unresolved | None |
| 1514 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnLostMouseCapture(e) |
| 1514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1514 | if | 조건에 따라 분기합니다: if (_gesture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnLostMouseCapture"]
 N0["L1514 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeave` · L1517–1521

[Drilling.UI/Views/CManualInspectionMapControl.cs:1517–1521](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1517-L1521)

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
| 1519 | base.OnMouseLeave | unresolved | None |
| 1520 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeave(e) |
| 1520 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1520 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 1520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1520 | if | 조건에 따라 분기합니다: if (!_gesture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeave"]
 N0["L1520 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseWheel` · L1523–1529

[Drilling.UI/Views/CManualInspectionMapControl.cs:1523–1529](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1523-L1529)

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
| 1525 | base.OnMouseWheel | unresolved | None |
| 1526 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1526 | base.OnMouseWheel | unresolved | None |
| 1527 | ZoomAt | candidate | OverloadResolutionFailure |
| 1527 | Math.Exp | candidate | OverloadResolutionFailure |
| 1527 | Math.Sign | candidate | OverloadResolutionFailure |
| 1527 | e.GetPosition | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseWheel(e) |
| 1525 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1525 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Control) |
| 1526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseWheel(e) |
| 1526 | if | 조건에 따라 분기합니다: if (!Keyboard.Modifiers.HasFlag(ModifierKeys.Control)) |
| 1526 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ZoomAt(Math.Exp(Math.Sign(e.Delta) * 0.14), e.GetPosition(this)) |
| 1527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Exp(Math.Sign(e.Delta) * 0.14) |
| 1527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(e.Delta) |
| 1527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1528 | assignment | 값을 대상에 대입합니다: e.Handled = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseWheel"]
 N0["L1525 if"]
 M -->|포함| N0
 N1["L1526 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseRightButtonDown` · L1531–1551

[Drilling.UI/Views/CManualInspectionMapControl.cs:1531–1551](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1531-L1551)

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
| 1533 | base.OnMouseRightButtonDown | unresolved | None |
| 1535 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1536 | Hit | candidate | OverloadResolutionFailure |
| 1536 | e.GetPosition | unresolved | None |
| 1538 | Focus | unresolved | None |
| 1541 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1541 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1542 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1546 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1546 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1546 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1547 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1547 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1548 | ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1553 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseRightButtonDown(e) |
| 1534 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1534 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1534 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(e.GetPosition(this)) |
| 1536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1536 | local-declaration | 지역 변수를 선언합니다: var point = Hit(e.GetPosition(this)); |
| 1536 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(e.GetPosition(this)) |
| 1537 | if | 조건에 따라 분기합니다: if (point is null) |
| 1537 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1539 | if | 조건에 따라 분기합니다: if (point.IsMasked) |
| 1541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("Masking 위치는 대표점으로 지정할 수 있으며 이동·측정·보정 대상에서는 제외됩니다.") |
| 1544 | else | 앞 조건이 거짓인 경로입니다: else |
| 1546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([point.Key], point.Key)) |
| 1546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([point.Key], point.Key) |
| 1546 | if | 조건에 따라 분기합니다: if (!_selected.Contains(point.Key)) |
| 1547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1547 | else | 앞 조건이 거짓인 경로입니다: else |
| 1548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowOperationMenu() |
| 1550 | assignment | 값을 대상에 대입합니다: e.Handled = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseRightButtonDown"]
 N0["L1534 if"]
 M -->|포함| N0
 N1["L1537 if"]
 M -->|포함| N1
 N2["L1539 if"]
 M -->|포함| N2
 N3["L1544 else"]
 N2 -->|포함| N3
 N4["L1546 if"]
 N3 -->|포함| N4
 N5["L1547 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowOperationMenu` · L1553–1623

[Drilling.UI/Views/CManualInspectionMapControl.cs:1553–1623](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1553-L1623)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1548–1548](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1548-L1548) | ShowOperationMenu | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1649–1649](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1649-L1649) | ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L24-L24) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L373-L373) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:393–393](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L393-L393) | initialMap.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L157-L157) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L167-L167) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L171-L171) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L175-L175) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L94-L94) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L97-L97) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L99-L99) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L193-L193) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L198-L198) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L289-L289) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L161-L161) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L207-L207) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L46-L46) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L53-L53) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L63-L63) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L85-L85) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L287-L287) | map.ShowOperationMenu | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1556 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1558 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1558 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1559 | _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1559 | _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1559 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1559 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1560 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1563 | createMenu | resolved · 동적 구현 선택 가능 | ContextMenu? System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>.Invoke(System.Collections.Generic.IReadOnlyList<string>, string?) |
| 1571 | CManualInspectionDrawing.CreateContextMenu | candidate | OverloadResolutionFailure |
| 1572 | keys.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 1572 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1573 | menu.Items.Add | unresolved | None |
| 1573 | new MenuItem | unresolved | None |
| 1576 | menu.Items.Add | unresolved | None |
| 1576 | new Separator | unresolved | None |
| 1583 | new MenuItem | unresolved | None |
| 1585 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1586 | item.SetResourceReference | unresolved | None |
| 1587 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1587 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1588 | menu.Items.Add | unresolved | None |
| 1590 | menu.Items.Add | unresolved | None |
| 1590 | new Separator | unresolved | None |
| 1591 | new MenuItem | unresolved | None |
| 1594 | force.SetResourceReference | unresolved | None |
| 1595 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1596 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1596 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1597 | menu.Items.Add | unresolved | None |
| 1598 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1599 | _snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1600 | new MenuItem | unresolved | None |
| 1603 | edit.SetResourceReference | unresolved | None |
| 1604 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1605 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1605 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1606 | menu.Items.Add | unresolved | None |
| 1613 | new MenuItem | unresolved | None |
| 1617 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1618 | item.SetResourceReference | unresolved | None |
| 1619 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1619 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1620 | menu.Items.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1555 | if | 조건에 따라 분기합니다: if (IsReadOnly &#124;&#124; ContextMenu?.IsOpen == true) |
| 1555 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1556 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1557 | if | 조건에 따라 분기합니다: if (_selected.Count == 0 && _focusKey is not null) |
| 1558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([_focusKey], _focusKey)) |
| 1558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([_focusKey], _focusKey) |
| 1559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray() |
| 1559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key) |
| 1559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked) |
| 1559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(p.Key) |
| 1559 | local-declaration | 지역 변수를 선언합니다: var keys = _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray(); |
| 1559 | variable-initializer | 변수의 초기값을 지정합니다: keys = _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray() |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("먼저 작업할 위치를 선택하세요.") |
| 1560 | if | 조건에 따라 분기합니다: if (keys.Length == 0) |
| 1560 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1561 | if | 조건에 따라 분기합니다: if (OperationMenuFactory is { } createMenu) |
| 1563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: createMenu(keys, _focusKey) |
| 1563 | if | 조건에 따라 분기합니다: if (createMenu(keys, _focusKey) is { } custom) |
| 1565 | assignment | 값을 대상에 대입합니다: ContextMenu = custom |
| 1566 | assignment | 값을 대상에 대입합니다: custom.IsOpen = true |
| 1568 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1570 | local-declaration | 지역 변수를 선언합니다: var version = _snapshot.Version; |
| 1570 | variable-initializer | 변수의 초기값을 지정합니다: version = _snapshot.Version |
| 1571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.CreateContextMenu(this) |
| 1571 | local-declaration | 지역 변수를 선언합니다: var menu = CManualInspectionDrawing.CreateContextMenu(this); |
| 1571 | variable-initializer | 변수의 초기값을 지정합니다: menu = CManualInspectionDrawing.CreateContextMenu(this) |
| 1572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Count(key => !_visibleKeys.Contains(key)) |
| 1572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1572 | local-declaration | 지역 변수를 선언합니다: var hidden = keys.Count(key => !_visibleKeys.Contains(key)); |
| 1572 | variable-initializer | 변수의 초기값을 지정합니다: hidden = keys.Count(key => !_visibleKeys.Contains(key)) |
| 1573 | conditional-expression | 조건에 따라 결과식을 선택합니다: hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "" |
| 1573 | assignment | 값을 대상에 대입합니다: Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}" |
| 1573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new MenuItem { Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}", IsEnabled = false }) |
| 1573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}", IsEnabled = false } |
| 1574 | assignment | 값을 대상에 대입합니다: IsEnabled = false |
| 1575 | assignment | 값을 대상에 대입합니다: menu.ToolTip = "숨김 선택도 대상에 포함됩니다. 이동 동작은 대상 확인 후 실행합니다." |
| 1576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 1576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 1577 | foreach | 컬렉션 요소를 순회합니다: foreach (var (title, action) in new[] { ("이동만", EN_MANUAL_INSPECTION_UI_ACTION.Move), ("이동 후 측정", EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure) }) { var item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapsh |
| 1583 | assignment | 값을 대상에 대입합니다: Header = title |
| 1583 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title } |
| 1583 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title }; |
| 1583 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title } |
| 1584 | assignment | 값을 대상에 대입합니다: ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title |
| 1584 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title |
| 1585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(item, true) |
| 1586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(action, keys, version)) |
| 1587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(action, keys, version) |
| 1587 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += (_, _) => OperationRequested?.Invoke(this, new(action, keys, version)) |
| 1588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |
| 1590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 1590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 1591 | assignment | 값을 대상에 대입합니다: Header = $"측정 완료 · OK로 변경 · {keys.Length}점" |
| 1591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." } |
| 1591 | local-declaration | 지역 변수를 선언합니다: var force = new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." }; |
| 1591 | variable-initializer | 변수의 초기값을 지정합니다: force = new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." } |
| 1592 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1593 | assignment | 값을 대상에 대입합니다: ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." |
| 1594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: force.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(force, true) |
| 1596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version)) |
| 1596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version) |
| 1596 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: force.Click += (_, _) => OperationRequested?.Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version)) |
| 1597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(force) |
| 1598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) |
| 1598 | local-declaration | 지역 변수를 선언합니다: var focus = _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) ?? _snapshot.Points.First(p => p.Key == keys[0]); |
| 1598 | variable-initializer | 변수의 초기값을 지정합니다: focus = _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) ?? _snapshot.Points.First(p => p.Key == keys[0]) |
| 1599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.First(p => p.Key == keys[0]) |
| 1600 | assignment | 값을 대상에 대입합니다: Header = "편차 직접 입력 · " + focus.Key |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." } |
| 1600 | local-declaration | 지역 변수를 선언합니다: var edit = new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." }; |
| 1600 | variable-initializer | 변수의 초기값을 지정합니다: edit = new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." } |
| 1601 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1602 | assignment | 값을 대상에 대입합니다: ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." |
| 1603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edit.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(edit, true) |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version)) |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version) |
| 1605 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: edit.Click += (_, _) => ValueInputRequested?.Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version)) |
| 1606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(edit) |
| 1607 | foreach | 컬렉션 요소를 순회합니다: foreach (var (title, action) in new[] { ("현재 위치 한 점 측정", EN_MANUAL_INSPECTION_UI_ACTION.Measure), ("측정 · 출처 상세", EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint) }) { var item = new MenuItem { Header = title + " · " + focus.Key, IsEnable |
| 1613 | assignment | 값을 대상에 대입합니다: Header = title + " · " + focus.Key |
| 1613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTI… |
| 1613 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACT |
| 1613 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTION. |
| 1614 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending) |
| 1615 | assignment | 값을 대상에 대입합니다: ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 측정하세요." : title |
| 1615 | conditional-expression | 조건에 따라 결과식을 선택합니다: action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 측정하세요." : title |
| 1617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(item, true) |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(action, [focus.Key], version)) |
| 1619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(action, [focus.Key], version) |
| 1619 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += (_, _) => OperationRequested?.Invoke(this, new(action, [focus.Key], version)) |
| 1620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |
| 1622 | assignment | 값을 대상에 대입합니다: ContextMenu = menu |
| 1622 | assignment | 값을 대상에 대입합니다: menu.IsOpen = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowOperationMenu"]
 N0["L1555 if"]
 M -->|포함| N0
 N1["L1557 if"]
 M -->|포함| N1
 N2["L1560 if"]
 M -->|포함| N2
 N3["L1561 if"]
 M -->|포함| N3
 N4["L1563 if"]
 N3 -->|포함| N4
 N5["L1577 foreach"]
 M -->|포함| N5
 N6["L1607 foreach"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnPreviewKeyDown` · L1625–1632

[Drilling.UI/Views/CManualInspectionMapControl.cs:1625–1632](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1625-L1632)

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
| 1627 | base.OnPreviewKeyDown | unresolved | None |
| 1629 | HandleMapKey | candidate | OverloadResolutionFailure |
| 1631 | base.OnPreviewKeyDown | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnPreviewKeyDown(e) |
| 1627 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1627 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1628 | conditional-expression | 조건에 따라 결과식을 선택합니다: e.Key == Key.System ? e.SystemKey : e.Key |
| 1628 | local-declaration | 지역 변수를 선언합니다: var key = e.Key == Key.System ? e.SystemKey : e.Key; |
| 1628 | variable-initializer | 변수의 초기값을 지정합니다: key = e.Key == Key.System ? e.SystemKey : e.Key |
| 1629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HandleMapKey(key, Keyboard.Modifiers, e.IsRepeat) |
| 1629 | if | 조건에 따라 분기합니다: if (HandleMapKey(key, Keyboard.Modifiers, e.IsRepeat)) |
| 1630 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1630 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnPreviewKeyDown(e) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnPreviewKeyDown"]
 N0["L1627 if"]
 M -->|포함| N0
 N1["L1629 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HandleMapKey` · L1634–1652

[Drilling.UI/Views/CManualInspectionMapControl.cs:1634–1652](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1634-L1652)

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
| 1639 | TryCloseOperationMenu | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1654 |
| 1640 | modifiers.HasFlag | unresolved | None |
| 1642 | modifiers.HasFlag | unresolved | None |
| 1643 | PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 1643 | new Vector | unresolved | None |
| 1643 | new Vector | unresolved | None |
| 1643 | new Vector | unresolved | None |
| 1643 | new Vector | unresolved | None |
| 1647 | SelectDirectionalPoint | candidate | OverloadResolutionFailure |
| 1647 | modifiers.HasFlag | unresolved | None |
| 1647 | modifiers.HasFlag | unresolved | None |
| 1648 | modifiers.HasFlag | unresolved | None |
| 1649 | ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1553 |
| 1650 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1638 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen == true) |
| 1639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryCloseOperationMenu() |
| 1639 | return | 호출자에게 값 또는 제어를 반환합니다: return key == Key.Escape && TryCloseOperationMenu(); |
| 1640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Alt) |
| 1640 | if | 조건에 따라 분기합니다: if (modifiers.HasFlag(ModifierKeys.Alt) && key is Key.Left or Key.Right or Key.Up or Key.Down) |
| 1642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1642 | conditional-expression | 조건에 따라 결과식을 선택합니다: modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40 |
| 1642 | local-declaration | 지역 변수를 선언합니다: var step = modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40; |
| 1642 | variable-initializer | 변수의 초기값을 지정합니다: step = modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40 |
| 1643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PanBy(key switch { Key.Left => new Vector(-step, 0), Key.Right => new Vector(step, 0), Key.Up => new Vector(0, -step), _ => new Vector(0, step) }) |
| 1643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-step, 0) |
| 1643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(step, 0) |
| 1643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, -step) |
| 1643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, step) |
| 1643 | switch-expression | 값별 결과식을 선택합니다: key switch { Key.Left => new Vector(-step, 0), Key.Right => new Vector(step, 0), Key.Up => new Vector(0, -step), _ => new Vector(0, step) } |
| 1644 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1646 | if | 조건에 따라 분기합니다: if (key is Key.Left or Key.Right or Key.Up or Key.Down) |
| 1647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectDirectionalPoint(key, modifiers.HasFlag(ModifierKeys.Control), modifiers.HasFlag(ModifierKeys.Shift)) |
| 1647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1647 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1648 | if | 조건에 따라 분기합니다: if (key == Key.Space &#124;&#124; key == Key.Apps &#124;&#124; key == Key.F10 && modifiers.HasFlag(ModifierKeys.Shift)) |
| 1649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowOperationMenu() |
| 1649 | if | 조건에 따라 분기합니다: if (!isRepeat) |
| 1649 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1650 | if | 조건에 따라 분기합니다: if (key == Key.Escape && _gesture) |
| 1650 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1651 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HandleMapKey"]
 N0["L1638 if"]
 M -->|포함| N0
 N1["L1640 if"]
 M -->|포함| N1
 N2["L1643 switch-expression"]
 N1 -->|포함| N2
 N3["L1646 if"]
 M -->|포함| N3
 N4["L1648 if"]
 M -->|포함| N4
 N5["L1649 if"]
 N4 -->|포함| N5
 N6["L1650 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryCloseOperationMenu` · L1654–1660

[Drilling.UI/Views/CManualInspectionMapControl.cs:1654–1660](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1654-L1660)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:352–352](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L352-L352) | TryCloseOperationMenu | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1639–1639](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1639-L1639) | TryCloseOperationMenu | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1658 | Focus | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1656 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen != true) |
| 1656 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1657 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 1658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1659 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryCloseOperationMenu"]
 N0["L1656 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectDirectionalPoint` · L1662–1716

[Drilling.UI/Views/CManualInspectionMapControl.cs:1662–1716](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1662-L1716)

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
| 1664 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1665 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1397 |
| 1666 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:370 |
| 1667 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1667 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 1667 | _snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1670 | _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ToArray<Drilling.UI.Views.CManualInspectionMapControl.Slot>() |
| 1670 | _slots.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1670 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1671 | _pointByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1672 | disabledCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1675 | eligible.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1678 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.First<Drilling.UI.Views.CManualInspectionMapControl.Slot>() |
| 1678 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ThenBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>, System.Collections.Generic.IComparer<string>?) |
| 1678 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ThenBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, >(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, >) |
| 1678 | eligible.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.OrderBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, >(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, >) |
| 1678 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1674 |
| 1678 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1674 |
| 1682 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1674 |
| 1683 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); return (Slot: slot, Forward: forward, Cross: cr… | unresolved | None |
| 1683 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); return (Slot: slot, Forward: forward, Cross: cr… | unresolved | None |
| 1683 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select | candidate | OverloadResolutionFailure |
| 1683 | eligible.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1685 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1674 |
| 1687 | Math.Abs | candidate | OverloadResolutionFailure |
| 1693 | candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray | unresolved | None |
| 1693 | candidates.Where | unresolved | None |
| 1695 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault | unresolved | None |
| 1695 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select | unresolved | None |
| 1695 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy | unresolved | None |
| 1695 | line.OrderByDescending(candidate => candidate.Forward).ThenBy | unresolved | None |
| 1695 | line.OrderByDescending | unresolved | None |
| 1697 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidat… | unresolved | None |
| 1697 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select | unresolved | None |
| 1697 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy | unresolved | None |
| 1697 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy | unresolved | None |
| 1697 | candidates.Where | unresolved | None |
| 1698 | Math.Sqrt | candidate | OverloadResolutionFailure |
| 1704 | eligible.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1706 | new Rect | unresolved | None |
| 1706 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1674 |
| 1706 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1674 |
| 1707 | range.Inflate | unresolved | None |
| 1708 | eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1708 | eligible.Where(slot => range.Contains(Centre(slot))).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Select<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>) |
| 1708 | eligible.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1708 | range.Contains | unresolved | None |
| 1708 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1674 |
| 1709 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1712 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1712 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1715 | RevealPoint | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1718 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1664 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1665 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo) |
| 1667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled) |
| 1667 | local-declaration | 지역 변수를 선언합니다: var disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet(); |
| 1667 | variable-initializer | 변수의 초기값을 지정합니다: disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(slot.Point.Key) |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray() |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) |
| 1670 | local-declaration | 지역 변수를 선언합니다: var eligible = _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray(); |
| 1670 | variable-initializer | 변수의 초기값을 지정합니다: eligible = _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray() |
| 1671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.TryGetValue(slot.Point.Key, out var point) |
| 1672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: disabledCells.Contains(point.CellNo) |
| 1673 | if | 조건에 따라 분기합니다: if (eligible.Length == 0) |
| 1673 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey) |
| 1675 | local-declaration | 지역 변수를 선언합니다: var current = eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey); |
| 1675 | variable-initializer | 변수의 초기값을 지정합니다: current = eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey) |
| 1676 | local-declaration | 지역 변수를 선언합니다: Slot? next; |
| 1677 | if | 조건에 따라 분기합니다: if (current is null) |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y) |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1678 | assignment | 값을 대상에 대입합니다: next = eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First() |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First() |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal) |
| 1680 | else | 앞 조건이 거짓인 경로입니다: else |
| 1682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(current) |
| 1682 | local-declaration | 지역 변수를 선언합니다: var origin = Centre(current); |
| 1682 | variable-initializer | 변수의 초기값을 지정합니다: origin = Centre(current) |
| 1683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key) |
| 1683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1683 | local-declaration | 지역 변수를 선언합니다: var candidates = eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => |
| 1683 | variable-initializer | 변수의 초기값을 지정합니다: candidates = eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => del |
| 1685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1685 | local-declaration | 지역 변수를 선언합니다: var delta = Centre(slot) - origin; |
| 1685 | variable-initializer | 변수의 초기값을 지정합니다: delta = Centre(slot) - origin |
| 1686 | local-declaration | 지역 변수를 선언합니다: var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; |
| 1686 | switch-expression | 값별 결과식을 선택합니다: direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y } |
| 1686 | variable-initializer | 변수의 초기값을 지정합니다: forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y } |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X) |
| 1687 | conditional-expression | 조건에 따라 결과식을 선택합니다: direction is Key.Left or Key.Right ? delta.Y : delta.X |
| 1687 | local-declaration | 지역 변수를 선언합니다: var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); |
| 1687 | variable-initializer | 변수의 초기값을 지정합니다: cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X) |
| 1688 | return | 호출자에게 값 또는 제어를 반환합니다: return (Slot: slot, Forward: forward, Cross: cross); |
| 1692 | conditional-expression | 조건에 따라 결과식을 선택합니다: direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width |
| 1692 | local-declaration | 지역 변수를 선언합니다: var halfBand = (direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width) / 2; |
| 1692 | variable-initializer | 변수의 초기값을 지정합니다: halfBand = (direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width) / 2 |
| 1693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray() |
| 1693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7) |
| 1693 | local-declaration | 지역 변수를 선언합니다: var line = candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray(); |
| 1693 | variable-initializer | 변수의 초기값을 지정합니다: line = candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray() |
| 1694 | if | 조건에 따라 분기합니다: if (toEnd) |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward) |
| 1695 | assignment | 값을 대상에 대입합니다: next = line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault() |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault() |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot) |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal) |
| 1697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross <= candidate.Forward) |
| 1697 | conditional-expression | 조건에 따라 결과식을 선택합니다: line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward) |
| 1697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1697 | assignment | 값을 대상에 대입합니다: next = (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate. |
| 1697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1697 | else | 앞 조건이 거짓인 경로입니다: else |
| 1698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) |
| 1702 | assignment | 값을 대상에 대입합니다: next ??= current |
| 1703 | if | 조건에 따라 분기합니다: if (next is null) |
| 1703 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) |
| 1704 | conditional-expression | 조건에 따라 결과식을 선택합니다: extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next |
| 1704 | local-declaration | 지역 변수를 선언합니다: var anchor = extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next; |
| 1704 | variable-initializer | 변수의 초기값을 지정합니다: anchor = extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next |
| 1705 | assignment | 값을 대상에 대입합니다: _keyboardAnchorKey = anchor.Point.Key |
| 1706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(Centre(anchor), Centre(next)) |
| 1706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(anchor) |
| 1706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(next) |
| 1706 | local-declaration | 지역 변수를 선언합니다: var range = new Rect(Centre(anchor), Centre(next)); |
| 1706 | variable-initializer | 변수의 초기값을 지정합니다: range = new Rect(Centre(anchor), Centre(next)) |
| 1707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.Inflate(1e-7, 1e-7) |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key) |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))) |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.Contains(Centre(slot)) |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1708 | conditional-expression | 조건에 따라 결과식을 선택합니다: extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key] |
| 1708 | local-declaration | 지역 변수를 선언합니다: var keys = extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key]; |
| 1708 | variable-initializer | 변수의 초기값을 지정합니다: keys = extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key] |
| 1709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(keys) |
| 1709 | if | 조건에 따라 분기합니다: if (!_selected.SetEquals(keys) &#124;&#124; _focusKey != next.Point.Key) |
| 1711 | assignment | 값을 대상에 대입합니다: _publishingKeyboardSelection = true |
| 1712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(keys, next.Point.Key)) |
| 1712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(keys, next.Point.Key) |
| 1712 | try | 예외 처리 범위입니다: try |
| 1713 | assignment | 값을 대상에 대입합니다: _publishingKeyboardSelection = false |
| 1713 | finally | 종료 정리 구간입니다: finally |
| 1715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RevealPoint(next.Point.Key) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectDirectionalPoint"]
 N0["L1664 if"]
 M -->|포함| N0
 N1["L1673 if"]
 M -->|포함| N1
 N2["L1677 if"]
 M -->|포함| N2
 N3["L1680 else"]
 N2 -->|포함| N3
 N4["L1686 switch-expression"]
 N3 -->|포함| N4
 N5["L1694 if"]
 N3 -->|포함| N5
 N6["L1697 else"]
 N5 -->|포함| N6
 N7["L1703 if"]
 M -->|포함| N7
 N8["L1709 if"]
 M -->|포함| N8
 N9["L1712 try"]
 N8 -->|포함| N9
 N10["L1713 finally"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Centre` · L1674–1674

[Drilling.UI/Views/CManualInspectionMapControl.cs:1674–1674](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1674-L1674)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1678–1678](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1678-L1678) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1678–1678](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1678-L1678) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1682–1682](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1682-L1682) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1685–1685](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1685-L1685) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1706–1706](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1706-L1706) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1706–1706](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1706-L1706) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1708–1708](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1708-L1708) | Centre | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1674 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(slot.Bounds.Left + slot.Bounds.Width / 2, slot.Bounds.Top + slot.Bounds.Height / 2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RevealPoint` · L1718–1732

[Drilling.UI/Views/CManualInspectionMapControl.cs:1718–1732](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1718-L1732)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1152–1152](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1152-L1152) | RevealPoint | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1715–1715](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1715-L1715) | RevealPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1720 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:370 |
| 1721 | _slots.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1723 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1198 |
| 1730 | PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 1730 | new | unresolved | None |
| 1731 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.FirstOrDefault(item => item.Point.Key == key) |
| 1721 | local-declaration | 지역 변수를 선언합니다: var slot = _slots.FirstOrDefault(item => item.Point.Key == key); |
| 1721 | variable-initializer | 변수의 초기값을 지정합니다: slot = _slots.FirstOrDefault(item => item.Point.Key == key) |
| 1722 | if | 조건에 따라 분기합니다: if (slot is null &#124;&#124; ActualWidth <= 0 &#124;&#124; ActualHeight <= 0) |
| 1722 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 1723 | local-declaration | 지역 변수를 선언합니다: var rect = Screen(slot.Bounds); |
| 1723 | variable-initializer | 변수의 초기값을 지정합니다: rect = Screen(slot.Bounds) |
| 1724 | local-declaration | 지역 변수를 선언합니다: const double margin = 12; |
| 1724 | variable-initializer | 변수의 초기값을 지정합니다: margin = 12 |
| 1725 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1725 | local-declaration | 지역 변수를 선언합니다: var dx = rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0; |
| 1725 | variable-initializer | 변수의 초기값을 지정합니다: dx = rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1726 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1726 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1727 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1727 | local-declaration | 지역 변수를 선언합니다: var dy = rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0; |
| 1727 | variable-initializer | 변수의 초기값을 지정합니다: dy = rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1728 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1728 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1729 | if | 조건에 따라 분기합니다: if (dx == 0 && dy == 0) |
| 1729 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PanBy(new(dx, dy)) |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(dx, dy) |
| 1731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RevealPoint"]
 N0["L1722 if"]
 M -->|포함| N0
 N1["L1729 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelGesture` · L1734–1743

[Drilling.UI/Views/CManualInspectionMapControl.cs:1734–1743](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1734-L1743)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L216-L216) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:288–288](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L288-L288) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:329–329](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L329-L329) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:339–339](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L339-L339) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L354-L354) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1317–1317](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1317-L1317) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1319–1319](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1319-L1319) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1345–1345](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1345-L1345) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1473–1473](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1473-L1473) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1514–1514](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1514-L1514) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1535–1535](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1535-L1535) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1556–1556](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1556-L1556) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1650–1650](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1650-L1650) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1664–1664](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1664-L1664) | CancelGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1736 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1397 |
| 1740 | ReleaseMouseCapture | unresolved | None |
| 1742 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1737 | assignment | 값을 대상에 대입합니다: _pan = _startPan |
| 1737 | if | 조건에 따라 분기합니다: if (restorePan && _gesture && _panning) |
| 1738 | assignment | 값을 대상에 대입합니다: _gesture = false |
| 1739 | assignment | 값을 대상에 대입합니다: _panning = false |
| 1739 | assignment | 값을 대상에 대입합니다: _moved = false |
| 1739 | assignment | 값을 대상에 대입합니다: _overviewClickCell=null |
| 1740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseMouseCapture() |
| 1740 | if | 조건에 따라 분기합니다: if (IsMouseCaptured) |
| 1741 | assignment | 값을 대상에 대입합니다: Cursor = IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1741 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CancelGesture"]
 N0["L1737 if"]
 M -->|포함| N0
 N1["L1740 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `BrushesByColor` · L1748–1748

[Drilling.UI/Views/CManualInspectionMapControl.cs:1748–1748](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1748-L1748)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Brush> Drilling.UI.Views.CManualInspectionDrawing.BrushesByColor |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Brush> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1748 | new | resolved | System.Collections.Generic.Dictionary<string, Brush>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 1748 | variable-initializer | 변수의 초기값을 지정합니다: BrushesByColor = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FlatMenuStyles` · L1751–1810

[Drilling.UI/Views/CManualInspectionMapControl.cs:1751–1810](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1751-L1810)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ResourceDictionary Drilling.UI.Views.CManualInspectionDrawing.FlatMenuStyles |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | ResourceDictionary |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1751 | System.Windows.Markup.XamlReader.Parse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Windows.Markup.XamlReader.Parse(""" <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"> <Style TargetType="ContextMenu"> <Setter Property="OverridesDefaultStyle" Value="True" /> … |
| 1751 | variable-initializer | 변수의 초기값을 지정합니다: FlatMenuStyles = (ResourceDictionary)System.Windows.Markup.XamlReader.Parse(""" <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"> <Style TargetType="ContextMenu"> <Setter Property="OverridesDef |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateContextMenu` · L1812–1818

[Drilling.UI/Views/CManualInspectionMapControl.cs:1812–1818](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1812-L1818)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ContextMenu Drilling.UI.Views.CManualInspectionDrawing.CreateContextMenu(UIElement) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | ContextMenu |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | UIElement | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1814 | new ContextMenu | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1814 | assignment | 값을 대상에 대입합니다: PlacementTarget = owner |
| 1814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ContextMenu { PlacementTarget = owner } |
| 1814 | local-declaration | 지역 변수를 선언합니다: var menu = new ContextMenu { PlacementTarget = owner }; |
| 1814 | variable-initializer | 변수의 초기값을 지정합니다: menu = new ContextMenu { PlacementTarget = owner } |
| 1815 | assignment | 값을 대상에 대입합니다: menu.Resources[key] = FlatMenuStyles[key] |
| 1815 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in FlatMenuStyles.Keys) |
| 1816 | assignment | 값을 대상에 대입합니다: menu.Style = (Style)FlatMenuStyles[typeof(ContextMenu)] |
| 1817 | return | 호출자에게 값 또는 제어를 반환합니다: return menu; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateContextMenu"]
 N0["L1815 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `HeadColors` · L1819–1819

[Drilling.UI/Views/CManualInspectionMapControl.cs:1819–1819](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1819-L1819)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Views.CManualInspectionDrawing.HeadColors |
| 접근/수식자 | Internal / internal, static, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1819 | variable-initializer | 변수의 초기값을 지정합니다: HeadColors = ["#2B7AA7", "#5A9A76", "#A36A9D", "#B38649", "#697DB5", "#B66575", "#5A9BA2", "#8C9454"] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Color` · L1820–1825

[Drilling.UI/Views/CManualInspectionMapControl.cs:1820–1825](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1820-L1825)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:906–906](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L906-L906) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:908–908](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L908-L908) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:965–965](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L965-L965) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1185–1185](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1185-L1185) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1836–1836](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1836-L1836) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1837–1837](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1837-L1837) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1840–1840](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1840-L1840) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1841–1841](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1841-L1841) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1842–1842](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1842-L1842) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1847–1847](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1847-L1847) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1848–1848](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1848-L1848) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1848–1848](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1848-L1848) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1850–1850](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1850-L1850) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1852–1852](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1852-L1852) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1852–1852](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1852-L1852) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1852–1852](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1852-L1852) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1852–1852](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1852-L1852) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1852–1852](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1852-L1852) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1853–1853](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1853-L1853) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1854–1854](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1854-L1854) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1854–1854](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1854-L1854) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1854–1854](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1854-L1854) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1854–1854](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1854-L1854) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1865–1865](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1865-L1865) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1866–1866](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1866-L1866) | Color | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1578–1578](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1578-L1578) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L308-L308) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L317-L317) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L343-L343) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:344–344](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L344-L344) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L345-L345) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L385-L385) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionView.xaml.cs#L638-L638) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:640–640](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionView.xaml.cs#L640-L640) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:641–641](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionView.xaml.cs#L641-L641) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:690–690](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionView.xaml.cs#L690-L690) | CManualInspectionDrawing.Color | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1822 | BrushesByColor.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Brush>.TryGetValue(string, out Brush) |
| 1823 | new BrushConverter().ConvertFromString | unresolved | None |
| 1823 | new BrushConverter | unresolved | None |
| 1823 | brush.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BrushesByColor.TryGetValue(value, out var existing) |
| 1822 | if | 조건에 따라 분기합니다: if (BrushesByColor.TryGetValue(value, out var existing)) |
| 1822 | return | 호출자에게 값 또는 제어를 반환합니다: return existing; |
| 1823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new BrushConverter().ConvertFromString(value) |
| 1823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new BrushConverter() |
| 1823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: brush.Freeze() |
| 1823 | local-declaration | 지역 변수를 선언합니다: var brush = (SolidColorBrush)new BrushConverter().ConvertFromString(value)!; |
| 1823 | variable-initializer | 변수의 초기값을 지정합니다: brush = (SolidColorBrush)new BrushConverter().ConvertFromString(value)! |
| 1824 | assignment | 값을 대상에 대입합니다: BrushesByColor[value] = brush |
| 1824 | return | 호출자에게 값 또는 제어를 반환합니다: return brush; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Color"]
 N0["L1822 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Resource` · L1826–1826

[Drilling.UI/Views/CManualInspectionMapControl.cs:1826–1826](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1826-L1826)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | FrameworkElement | None | False /  |
| key | string | None | False /  |
| fallback | Brush | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1837–1837](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1837-L1837) | Resource | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1826 | owner.TryFindResource | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.TryFindResource(key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Level` · L1827–1831

[Drilling.UI/Views/CManualInspectionMapControl.cs:1827–1831](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1827-L1831)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1851–1851](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1851-L1851) | Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:459–459](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionView.xaml.cs#L459-L459) | CManualInspectionDrawing.Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:533–533](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionView.xaml.cs#L533-L533) | CManualInspectionDrawing.Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:550–550](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionView.xaml.cs#L550-L550) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L94-L94) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L61-L61) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L63-L63) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L66-L66) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L69-L69) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L71-L71) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L75-L75) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L76-L76) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L146-L146) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L35-L35) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L36-L36) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/OffsetInitCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L24-L24) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L59-L59) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L48-L48) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L58-L58) | CManualInspectionDrawing.Level | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1830 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1829 | if | 조건에 따라 분기합니다: if (point.IsMeasurementOffsetInitialized &#124;&#124; !point.HasMeasurementHistory) |
| 1829 | return | 호출자에게 값 또는 제어를 반환합니다: return -1; |
| 1830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(point.MeasurementXUm, point.MeasurementYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) |
| 1830 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionLevels.Evaluate(point.MeasurementXUm, point.MeasurementYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) ?? -1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Level"]
 N0["L1829 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppliedLevel` · L1832–1833

[Drilling.UI/Views/CManualInspectionMapControl.cs:1832–1833](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1832-L1833)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1838–1838](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1838-L1838) | AppliedLevel | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L66-L66) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L264-L264) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L302-L302) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/Program.cs#L303-L303) | CManualInspectionDrawing.AppliedLevel | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1833 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1832 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked &#124;&#124; point.IsMeasurementOffsetInitialized &#124;&#124; !point.HasAppliedOffset ? -1 : CManualInspectionLevels.Evaluate(point.BaseXUm, point.BaseYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) ?? -1 |
| 1833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(point.BaseXUm, point.BaseYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PointBrush` · L1834–1855

[Drilling.UI/Views/CManualInspectionMapControl.cs:1834–1855](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1834-L1855)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.PointBrush(FrameworkElement, Drilling.UI.Views.CManualInspectionUiPoint, string, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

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
| 1836 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1837 | Resource | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) · Drilling.UI/Views/CManualInspectionMapControl.cs:1826 |
| 1837 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1838 | LevelBrush | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1863 |
| 1838 | AppliedLevel | resolved | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1832 |
| 1840 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1841 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1842 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1845 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1845 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1846 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1846 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1846 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1846 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1847 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1848 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1848 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1850 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1850 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1851 | LevelBrush | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1863 |
| 1851 | Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1827 |
| 1852 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1852 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1852 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1852 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1852 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1853 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1854 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1854 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1854 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1854 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1836 | if | 조건에 따라 분기합니다: if (mode == "offsetplain") |
| 1836 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#DBE4EA"); |
| 1837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Resource(owner, "ReviewMaskBackgroundBrush", Color("#EFF2F5")) |
| 1837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#EFF2F5") |
| 1837 | if | 조건에 따라 분기합니다: if (point.IsMasked) |
| 1837 | return | 호출자에게 값 또는 제어를 반환합니다: return Resource(owner, "ReviewMaskBackgroundBrush", Color("#EFF2F5")); |
| 1838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelBrush(AppliedLevel(point, snapshot), snapshot) |
| 1838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppliedLevel(point, snapshot) |
| 1838 | if | 조건에 따라 분기합니다: if (mode == "applied") |
| 1838 | return | 호출자에게 값 또는 제어를 반환합니다: return LevelBrush(AppliedLevel(point, snapshot), snapshot); |
| 1840 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1840 | if | 조건에 따라 분기합니다: if (point.WorkingJudge == "NG") |
| 1840 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D16776"); |
| 1841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D39A45") |
| 1841 | if | 조건에 따라 분기합니다: if (point.WorkingJudge == "ERROR") |
| 1841 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D39A45"); |
| 1842 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1842 | if | 조건에 따라 분기합니다: if (point.IsMeasurementOffsetInitialized) |
| 1842 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#DBE4EA"); |
| 1843 | if | 조건에 따라 분기합니다: if (mode == "offsetdiff") |
| 1845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateDeltaXUm ?? 0) |
| 1845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateDeltaYUm ?? 0) |
| 1845 | local-declaration | 지역 변수를 선언합니다: var dx=Math.Abs(point.CandidateDeltaXUm ?? 0); |
| 1845 | local-declaration | 지역 변수를 선언합니다: var dy=Math.Abs(point.CandidateDeltaYUm ?? 0); |
| 1845 | variable-initializer | 변수의 초기값을 지정합니다: dx=Math.Abs(point.CandidateDeltaXUm ?? 0) |
| 1845 | variable-initializer | 변수의 초기값을 지정합니다: dy=Math.Abs(point.CandidateDeltaYUm ?? 0) |
| 1846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(dx,dy) |
| 1846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)) |
| 1846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateXUm ?? point.BaseXUm) |
| 1846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateYUm ?? point.BaseYUm) |
| 1846 | local-declaration | 지역 변수를 선언합니다: var change=Math.Max(dx,dy); |
| 1846 | local-declaration | 지역 변수를 선언합니다: var total=Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)); |
| 1846 | variable-initializer | 변수의 초기값을 지정합니다: change=Math.Max(dx,dy) |
| 1846 | variable-initializer | 변수의 초기값을 지정합니다: total=Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)) |
| 1847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1847 | if | 조건에 따라 분기합니다: if (change>snapshot.DeltaLimitUm+1e-9&#124;&#124;total>snapshot.TotalLimitUm+1e-9) |
| 1847 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D16776"); |
| 1848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#4A8FD8") |
| 1848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#AAB7C4") |
| 1848 | conditional-expression | 조건에 따라 결과식을 선택합니다: change>5e-4?Color("#4A8FD8"):Color("#AAB7C4") |
| 1848 | return | 호출자에게 값 또는 제어를 반환합니다: return change>5e-4?Color("#4A8FD8"):Color("#AAB7C4"); |
| 1850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(HeadColors[Math.Max(0, point.HeadNo - 1) % HeadColors.Length]) |
| 1850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.HeadNo - 1) |
| 1850 | if | 조건에 따라 분기합니다: if (mode == "head") |
| 1850 | return | 호출자에게 값 또는 제어를 반환합니다: return Color(HeadColors[Math.Max(0, point.HeadNo - 1) % HeadColors.Length]); |
| 1851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelBrush(Level(point, snapshot), snapshot) |
| 1851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Level(point, snapshot) |
| 1851 | if | 조건에 따라 분기합니다: if (mode is "level" or "offsetpreview") |
| 1851 | return | 호출자에게 값 또는 제어를 반환합니다: return LevelBrush(Level(point, snapshot), snapshot); |
| 1852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#3B9870") |
| 1852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#7899A8") |
| 1852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#77A6CD") |
| 1852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#A482BE") |
| 1852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1852 | if | 조건에 따라 분기합니다: if (mode == "source") |
| 1852 | return | 호출자에게 값 또는 제어를 반환합니다: return point.Source switch { "MEASURED" => Color("#3B9870"), "IMPORTED" => Color("#7899A8"), "INTERPOLATED" => Color("#77A6CD"), "MANUAL" => Color("#A482BE"), _ => Color("#DBE4EA") }; |
| 1852 | switch-expression | 값별 결과식을 선택합니다: point.Source switch { "MEASURED" => Color("#3B9870"), "IMPORTED" => Color("#7899A8"), "INTERPOLATED" => Color("#77A6CD"), "MANUAL" => Color("#A482BE"), _ => Color("#DBE4EA") } |
| 1853 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#638CA8") |
| 1853 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.UsesAppliedMeasurement ? Color("#638CA8") : point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") } |
| 1853 | return | 호출자에게 값 또는 제어를 반환합니다: return point.UsesAppliedMeasurement ? Color("#638CA8") : point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") }; |
| 1854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#3B9870") |
| 1854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D39A45") |
| 1854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1854 | switch-expression | 값별 결과식을 선택합니다: point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PointBrush"]
 N0["L1836 if"]
 M -->|포함| N0
 N1["L1837 if"]
 M -->|포함| N1
 N2["L1838 if"]
 M -->|포함| N2
 N3["L1840 if"]
 M -->|포함| N3
 N4["L1841 if"]
 M -->|포함| N4
 N5["L1842 if"]
 M -->|포함| N5
 N6["L1843 if"]
 M -->|포함| N6
 N7["L1847 if"]
 N6 -->|포함| N7
 N8["L1850 if"]
 M -->|포함| N8
 N9["L1851 if"]
 M -->|포함| N9
 N10["L1852 if"]
 M -->|포함| N10
 N11["L1852 switch-expression"]
 M -->|포함| N11
 N12["L1854 switch-expression"]
 M -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MeasurementOrigin` · L1856–1862

[Drilling.UI/Views/CManualInspectionMapControl.cs:1856–1862](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1856-L1862)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1436–1436](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1436-L1436) | CManualInspectionDrawing.MeasurementOrigin | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:498–498](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L498-L498) | CManualInspectionDrawing.MeasurementOrigin | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1856 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "사용 제외" : point.IsMeasurementOffsetInitialized ? "측정 보정 초기화 · 새 측정 전" : point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" :  |
| 1857 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMeasurementOffsetInitialized ? "측정 보정 초기화 · 새 측정 전" : point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED"  |
| 1858 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1859 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1860 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1861 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Source == "MEASURED" ? "실측" : "측정 전" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LevelBrush` · L1863–1866

[Drilling.UI/Views/CManualInspectionMapControl.cs:1863–1866](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1863-L1866)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| level | int | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1838–1838](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1838-L1838) | LevelBrush | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1851–1851](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1851-L1851) | LevelBrush | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1865 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1866 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1864 | conditional-expression | 조건에 따라 결과식을 선택합니다: level >= 0 && level < snapshot.LevelColors.Count ? Color(snapshot.LevelColors[level]) : Color("#DBE4EA") |
| 1865 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(snapshot.LevelColors[level]) |
| 1866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Marker` · L1867–1885

[Drilling.UI/Views/CManualInspectionMapControl.cs:1867–1885](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1867-L1885)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionDrawing.Marker(DrawingContext, Point, double, Brush, string, bool) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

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
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:347–348](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L347-L348) | CManualInspectionDrawing.Marker | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L386-L386) | CManualInspectionDrawing.Marker | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1869 | new Pen | unresolved | None |
| 1871 | dc.DrawRectangle | unresolved | None |
| 1871 | new Rect | unresolved | None |
| 1874 | new StreamGeometry | unresolved | None |
| 1875 | geometry.Open | unresolved | None |
| 1877 | drawing.BeginFigure | unresolved | None |
| 1877 | new Point | unresolved | None |
| 1878 | drawing.LineTo | unresolved | None |
| 1878 | new Point | unresolved | None |
| 1879 | drawing.LineTo | unresolved | None |
| 1879 | new Point | unresolved | None |
| 1880 | drawing.LineTo | unresolved | None |
| 1880 | new Point | unresolved | None |
| 1882 | geometry.Freeze | unresolved | None |
| 1882 | dc.DrawGeometry | unresolved | None |
| 1884 | dc.DrawEllipse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(color, 1.5) |
| 1869 | conditional-expression | 조건에 따라 결과식을 선택합니다: hollow ? new Pen(color, 1.5) : null |
| 1869 | local-declaration | 지역 변수를 선언합니다: var pen = hollow ? new Pen(color, 1.5) : null; |
| 1869 | variable-initializer | 변수의 초기값을 지정합니다: pen = hollow ? new Pen(color, 1.5) : null |
| 1870 | conditional-expression | 조건에 따라 결과식을 선택합니다: hollow ? null : color |
| 1870 | local-declaration | 지역 변수를 선언합니다: var fill = hollow ? null : color; |
| 1870 | variable-initializer | 변수의 초기값을 지정합니다: fill = hollow ? null : color |
| 1871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawRectangle(fill, pen, new Rect(at.X - radius, at.Y - radius, radius * 2, radius * 2)) |
| 1871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(at.X - radius, at.Y - radius, radius * 2, radius * 2) |
| 1871 | if | 조건에 따라 분기합니다: if (shape == "square") |
| 1872 | else | 앞 조건이 거짓인 경로입니다: else |
| 1872 | if | 조건에 따라 분기합니다: if (shape == "diamond") |
| 1874 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 1874 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 1874 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 1875 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 1875 | variable-initializer | 변수의 초기값을 지정합니다: drawing = geometry.Open() |
| 1875 | using | 자원 사용과 정리 범위를 지정합니다: using (var drawing = geometry.Open()) |
| 1877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.BeginFigure(new Point(at.X, at.Y - radius), !hollow, true) |
| 1877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X, at.Y - radius) |
| 1878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X + radius, at.Y), true, false) |
| 1878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X + radius, at.Y) |
| 1879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X, at.Y + radius), true, false) |
| 1879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X, at.Y + radius) |
| 1880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X - radius, at.Y), true, false) |
| 1880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X - radius, at.Y) |
| 1882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 1882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawGeometry(fill, pen, geometry) |
| 1884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawEllipse(fill, pen, at, radius, radius) |
| 1884 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Marker"]
 N0["L1871 if"]
 M -->|포함| N0
 N1["L1872 else"]
 N0 -->|포함| N1
 N2["L1872 if"]
 N0 -->|포함| N2
 N3["L1875 using"]
 N1 -->|포함| N3
 N4["L1884 else"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Text` · L1886–1895

[Drilling.UI/Views/CManualInspectionMapControl.cs:1886–1895](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1886-L1895)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionDrawing.Text(DrawingContext, FrameworkElement, string, Point, double, Brush?, bool, double, bool) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:99963:ClassDeclaration |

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
| 1889 | new FormattedText | unresolved | None |
| 1890 | new Typeface | unresolved | None |
| 1890 | new FontFamily | unresolved | None |
| 1891 | VisualTreeHelper.GetDpi | unresolved | None |
| 1892 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1892 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1894 | drawing.DrawText | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, … |
| 1889 | local-declaration | 지역 변수를 선언합니다: var ft = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, c |
| 1889 | variable-initializer | 변수의 초기값을 지정합니다: ft = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, color |
| 1890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal) |
| 1890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FontFamily("Segoe UI") |
| 1890 | conditional-expression | 조건에 따라 결과식을 선택합니다: bold ? FontWeights.SemiBold : FontWeights.Normal |
| 1891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualTreeHelper.GetDpi(owner) |
| 1892 | assignment | 값을 대상에 대입합니다: ft.MaxTextWidth = Math.Max(1, maxWidth) |
| 1892 | assignment | 값을 대상에 대입합니다: ft.Trimming = TextTrimming.CharacterEllipsis |
| 1892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(maxWidth) |
| 1892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, maxWidth) |
| 1892 | if | 조건에 따라 분기합니다: if (double.IsFinite(maxWidth)) |
| 1893 | assignment | 값을 대상에 대입합니다: ft.MaxLineCount = 1 |
| 1893 | if | 조건에 따라 분기합니다: if (singleLine) |
| 1894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.DrawText(ft, origin) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Text"]
 N0["L1892 if"]
 M -->|포함| N0
 N1["L1893 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetClassNameCore` · L1901–1901

[Drilling.UI/Views/CManualInspectionMapControl.cs:1901–1901](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1901-L1901)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSurfacePeer.GetClassNameCore() |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:110774:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1901 | Owner.GetType | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Owner.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAutomationControlTypeCore` · L1902–1902

[Drilling.UI/Views/CManualInspectionMapControl.cs:1902–1902](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionMapControl.cs#L1902-L1902)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | AutomationControlType Drilling.UI.Views.CManualInspectionSurfacePeer.GetAutomationControlTypeCore() |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | AutomationControlType |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:110774:ClassDeclaration |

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
