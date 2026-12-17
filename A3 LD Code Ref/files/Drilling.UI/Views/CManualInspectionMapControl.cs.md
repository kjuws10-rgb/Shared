# Drilling.UI/Views/CManualInspectionMapControl.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | f9584850090e798223c57532df2ea817247c9df63a8c40529e020608756945ab |
| 파일 분류 | code |
| 원본 크기/행 | 118,597 bytes / 2,016 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/717db3c6a3d9813f8e17.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSelectionEventArgs | ClassDeclaration | 12–20 | CManualInspectionSelectionEventArgs: EventArgs |
| CManualInspectionOperationEventArgs | ClassDeclaration | 22–28 | CManualInspectionOperationEventArgs: EventArgs |
| CManualInspectionMapControl | ClassDeclaration | 35–1857 | CManualInspectionMapControl: Control |
| Slot | RecordDeclaration | 41–41 | Slot |
| CellLabel | RecordDeclaration | 53–53 | CellLabel |
| ClickSelection | RecordDeclaration | 90–90 | ClickSelection |
| CManualInspectionDrawing | ClassDeclaration | 1859–2009 | CManualInspectionDrawing |
| CManualInspectionSurfacePeer | ClassDeclaration | 2012–2016 | CManualInspectionSurfacePeer: FrameworkElementAutomationPeer(owner) |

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
| _slotsMatchPoints | FieldDeclaration | L84–84 | bool Drilling.UI.Views.CManualInspectionMapControl._slotsMatchPoints |
| _gesture | FieldDeclaration | L85–85 | bool Drilling.UI.Views.CManualInspectionMapControl._gesture |
| _panning | FieldDeclaration | L86–86 | bool Drilling.UI.Views.CManualInspectionMapControl._panning |
| _additive | FieldDeclaration | L87–87 | bool Drilling.UI.Views.CManualInspectionMapControl._additive |
| _moved | FieldDeclaration | L88–88 | bool Drilling.UI.Views.CManualInspectionMapControl._moved |
| _overviewClickCell | FieldDeclaration | L89–89 | int? Drilling.UI.Views.CManualInspectionMapControl._overviewClickCell |
| _selectionBeforeClick | FieldDeclaration | L91–91 | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection? Drilling.UI.Views.CManualInspectionMapControl._selectionBeforeClick |
| _canRestoreClickSelection | FieldDeclaration | L92–92 | bool Drilling.UI.Views.CManualInspectionMapControl._canRestoreClickSelection |
| _previousPressWasOverview | FieldDeclaration | L93–93 | bool Drilling.UI.Views.CManualInspectionMapControl._previousPressWasOverview |
| _start | FieldDeclaration | L94–94 | Point Drilling.UI.Views.CManualInspectionMapControl._start |
| _last | FieldDeclaration | L95–95 | Point Drilling.UI.Views.CManualInspectionMapControl._last |
| _startPan | FieldDeclaration | L96–96 | Vector Drilling.UI.Views.CManualInspectionMapControl._startPan |
| _pan | FieldDeclaration | L97–97 | Vector Drilling.UI.Views.CManualInspectionMapControl._pan |
| _zoom | FieldDeclaration | L98–98 | double Drilling.UI.Views.CManualInspectionMapControl._zoom |
| _hoverKey | FieldDeclaration | L99–99 | string? Drilling.UI.Views.CManualInspectionMapControl._hoverKey |
| _tip | FieldDeclaration | L100–100 | ToolTip Drilling.UI.Views.CManualInspectionMapControl._tip |
| _measurementBlinkTimer | FieldDeclaration | L101–101 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkTimer |
| _measurementBlinkKeys | FieldDeclaration | L102–102 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkKeys |
| _measurementBlinkVisible | FieldDeclaration | L103–103 | bool Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkVisible |
| _locationBlinkTimer | FieldDeclaration | L104–104 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTimer |
| _locatedPointKey | FieldDeclaration | L105–105 | string? Drilling.UI.Views.CManualInspectionMapControl._locatedPointKey |
| _locationBlinkVisible | FieldDeclaration | L106–106 | bool Drilling.UI.Views.CManualInspectionMapControl._locationBlinkVisible |
| _locationBlinkTicks | FieldDeclaration | L107–107 | int Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTicks |
| SelectionRequested | EventFieldDeclaration | L109–109 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.SelectionRequested |
| OperationRequested | EventFieldDeclaration | L110–110 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.OperationRequested |
| ValueInputRequested | EventFieldDeclaration | L111–111 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.ValueInputRequested |
| ViewChanged | EventFieldDeclaration | L112–112 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.ViewChanged |
| CellRequested | EventFieldDeclaration | L113–113 | System.EventHandler<int>? Drilling.UI.Views.CManualInspectionMapControl.CellRequested |
| AllCellsRequested | EventFieldDeclaration | L114–114 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.AllCellsRequested |
| MessageRequested | EventFieldDeclaration | L115–115 | System.Action<string>? Drilling.UI.Views.CManualInspectionMapControl.MessageRequested |
| OperationMenuFactory | PropertyDeclaration | L116–116 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory |
| get_OperationMenuFactory | GetAccessorDeclaration | L116–116 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory.get |
| set_OperationMenuFactory | SetAccessorDeclaration | L116–116 | void Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory.set |
| Zoom | PropertyDeclaration | L117–117 | double Drilling.UI.Views.CManualInspectionMapControl.Zoom |
| Pan | PropertyDeclaration | L118–118 | Vector Drilling.UI.Views.CManualInspectionMapControl.Pan |
| IsPanTool | PropertyDeclaration | L119–119 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool |
| get_IsPanTool | GetAccessorDeclaration | L119–119 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool.get |
| set_IsPanTool | SetAccessorDeclaration | L119–119 | void Drilling.UI.Views.CManualInspectionMapControl.IsPanTool.set |
| NavigateCellHeadersOnClick | PropertyDeclaration | L120–120 | bool Drilling.UI.Views.CManualInspectionMapControl.NavigateCellHeadersOnClick |
| get_NavigateCellHeadersOnClick | GetAccessorDeclaration | L120–120 | bool Drilling.UI.Views.CManualInspectionMapControl.NavigateCellHeadersOnClick.get |
| set_NavigateCellHeadersOnClick | SetAccessorDeclaration | L120–120 | void Drilling.UI.Views.CManualInspectionMapControl.NavigateCellHeadersOnClick.set |
| IsReadOnly | PropertyDeclaration | L121–121 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly |
| get_IsReadOnly | GetAccessorDeclaration | L121–121 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.get |
| set_IsReadOnly | SetAccessorDeclaration | L121–121 | void Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.set |
| UseCompactShotToolTips | PropertyDeclaration | L122–122 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips |
| get_UseCompactShotToolTips | GetAccessorDeclaration | L122–122 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.get |
| set_UseCompactShotToolTips | SetAccessorDeclaration | L122–122 | void Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.set |
| DisplayValuesInMm | PropertyDeclaration | L123–127 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm |
| get_DisplayValuesInMm | GetAccessorDeclaration | L125–125 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.get |
| set_DisplayValuesInMm | SetAccessorDeclaration | L126–126 | void Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.set |
| ShowTileValues | PropertyDeclaration | L128–132 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues |
| get_ShowTileValues | GetAccessorDeclaration | L130–130 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.get |
| set_ShowTileValues | SetAccessorDeclaration | L131–131 | void Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.set |
| _showMeasuredTileValues | FieldDeclaration | L133–133 | bool Drilling.UI.Views.CManualInspectionMapControl._showMeasuredTileValues |
| ShowMeasuredTileValues | PropertyDeclaration | L134–138 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues |
| get_ShowMeasuredTileValues | GetAccessorDeclaration | L136–136 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.get |
| set_ShowMeasuredTileValues | SetAccessorDeclaration | L137–137 | void Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.set |
| ShowMapDescription | PropertyDeclaration | L139–149 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription |
| get_ShowMapDescription | GetAccessorDeclaration | L141–141 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.get |
| set_ShowMapDescription | SetAccessorDeclaration | L142–148 | void Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.set |
| ShowAllCellsButton | PropertyDeclaration | L150–160 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton |
| get_ShowAllCellsButton | GetAccessorDeclaration | L152–152 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.get |
| set_ShowAllCellsButton | SetAccessorDeclaration | L153–159 | void Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.set |
| _showTileValues | FieldDeclaration | L161–161 | bool Drilling.UI.Views.CManualInspectionMapControl._showTileValues |
| _displayValuesInMm | FieldDeclaration | L162–162 | bool Drilling.UI.Views.CManualInspectionMapControl._displayValuesInMm |
| _showMapDescription | FieldDeclaration | L163–163 | bool Drilling.UI.Views.CManualInspectionMapControl._showMapDescription |
| _showAllCellsButton | FieldDeclaration | L164–164 | bool Drilling.UI.Views.CManualInspectionMapControl._showAllCellsButton |
| _maximumTileHeight | FieldDeclaration | L165–165 | double Drilling.UI.Views.CManualInspectionMapControl._maximumTileHeight |
| _limitShotTileSize | FieldDeclaration | L166–166 | bool Drilling.UI.Views.CManualInspectionMapControl._limitShotTileSize |
| LimitShotTileSize | PropertyDeclaration | L168–178 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize |
| get_LimitShotTileSize | GetAccessorDeclaration | L170–170 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.get |
| set_LimitShotTileSize | SetAccessorDeclaration | L171–177 | void Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.set |
| MaximumTileHeight | PropertyDeclaration | L180–191 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight |
| get_MaximumTileHeight | GetAccessorDeclaration | L182–182 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.get |
| set_MaximumTileHeight | SetAccessorDeclaration | L183–190 | void Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.set |
| .ctor | ConstructorDeclaration | L193–225 | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() |
| OnCreateAutomationPeer | MethodDeclaration | L228–228 | AutomationPeer Drilling.UI.Views.CManualInspectionMapControl.OnCreateAutomationPeer() |
| Configure | MethodDeclaration | L230–342 | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) |
| ResetView | MethodDeclaration | L344–350 | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() |
| RestoreView | MethodDeclaration | L352–359 | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) |
| PanBy | MethodDeclaration | L361–366 | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) |
| TryCancelGesture | MethodDeclaration | L367–372 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() |
| ZoomAt | MethodDeclaration | L374–385 | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) |
| BuildLayout | MethodDeclaration | L387–642 | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() |
| TryGetCompactCellGrid | MethodDeclaration | L644–677 | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) |
| CenterX | LocalFunctionStatement | L656–656 | double CenterX(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| CenterY | LocalFunctionStatement | L657–657 | double CenterY(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| SpanX | LocalFunctionStatement | L658–659 | double SpanX(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| SpanY | LocalFunctionStatement | L660–661 | double SpanY(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| TryGetPhysicalCellGroupGrid | MethodDeclaration | L679–710 | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) |
| AxisBands | MethodDeclaration | L712–730 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) |
| ClosestBand | MethodDeclaration | L732–738 | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) |
| ValidCompactLayout | MethodDeclaration | L740–744 | bool Drilling.UI.Views.CManualInspectionMapControl.ValidCompactLayout(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| BuildRecipeOverview | MethodDeclaration | L746–813 | bool Drilling.UI.Views.CManualInspectionMapControl.BuildRecipeOverview(double, double) |
| Display | LocalFunctionStatement | L774–775 | Point Display(double, double) |
| Affine | LocalFunctionStatement | L795–795 | Point Affine(double, double) |
| Bounds | MethodDeclaration | L815–816 | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) |
| OnRender | MethodDeclaration | L818–1022 | void Drilling.UI.Views.CManualInspectionMapControl.OnRender(DrawingContext) |
| OutlinePen | LocalFunctionStatement | L830–839 | Pen OutlinePen(Brush, double) |
| RedrawPointerOverlay | MethodDeclaration | L1024–1033 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() |
| RedrawSelectionOverlay | MethodDeclaration | L1035–1044 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() |
| DrawHitOutline | MethodDeclaration | L1046–1072 | void Drilling.UI.Views.CManualInspectionMapControl.DrawHitOutline(DrawingContext, int, Brush, bool, bool) |
| CompactFrameTitle | MethodDeclaration | L1074–1076 | string Drilling.UI.Views.CManualInspectionMapControl.CompactFrameTitle(string) |
| DrawTileValues | MethodDeclaration | L1078–1109 | void Drilling.UI.Views.CManualInspectionMapControl.DrawTileValues(DrawingContext, Drilling.UI.Views.CManualInspectionUiPoint, Rect, Brush, bool) |
| TileValueFontSize | MethodDeclaration | L1111–1112 | double Drilling.UI.Views.CManualInspectionMapControl.TileValueFontSize(Size, int) |
| IsOffsetMode | PropertyDeclaration | L1114–1114 | bool Drilling.UI.Views.CManualInspectionMapControl.IsOffsetMode |
| DisplayNumber | MethodDeclaration | L1116–1124 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) |
| DisplayPair | MethodDeclaration | L1126–1126 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) |
| DisplayUnit | PropertyDeclaration | L1127–1127 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayUnit |
| MatrixShotName | MethodDeclaration | L1129–1141 | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) |
| PointDisplayIdentity | MethodDeclaration | L1143–1147 | string Drilling.UI.Views.CManualInspectionMapControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) |
| BuildCellLabels | MethodDeclaration | L1149–1191 | void Drilling.UI.Views.CManualInspectionMapControl.BuildCellLabels(Rect) |
| At | LocalFunctionStatement | L1173–1174 | Rect At(double) |
| InsideCell | LocalFunctionStatement | L1183–1184 | bool InsideCell(Rect) |
| ClipToViewport | MethodDeclaration | L1193–1215 | System.Collections.Generic.IReadOnlyList<Point> Drilling.UI.Views.CManualInspectionMapControl.ClipToViewport(System.Collections.Generic.IReadOnlyList<Point>, Rect) |
| Clip | LocalFunctionStatement | L1195–1208 | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) |
| AtX | LocalFunctionStatement | L1209–1209 | Point AtX(Point, Point, double) |
| AtY | LocalFunctionStatement | L1210–1210 | Point AtY(Point, Point, double) |
| UpdateMeasurementBlink | MethodDeclaration | L1217–1238 | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() |
| AdvanceMeasurementBlink | MethodDeclaration | L1240–1246 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() |
| LocatePoint | MethodDeclaration | L1249–1256 | bool Drilling.UI.Views.CManualInspectionMapControl.LocatePoint(string) |
| ClearLocationBlink | MethodDeclaration | L1258–1262 | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() |
| AdvanceLocationBlink | MethodDeclaration | L1264–1269 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() |
| DrawMeasurementBlink | MethodDeclaration | L1271–1295 | void Drilling.UI.Views.CManualInspectionMapControl.DrawMeasurementBlink(DrawingContext, Rect) |
| Screen | MethodDeclaration | L1297–1297 | Point Drilling.UI.Views.CManualInspectionMapControl.Screen(Point) |
| Screen | MethodDeclaration | L1298–1298 | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) |
| Inset | MethodDeclaration | L1299–1303 | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) |
| SelectionOutlineMetrics | MethodDeclaration | L1305–1316 | (double Inset, double OuterThickness, double AccentThickness) Drilling.UI.Views.CManualInspectionMapControl.SelectionOutlineMetrics(double, bool) |
| InsetPolygon | MethodDeclaration | L1317–1324 | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) |
| PolygonGeometry | MethodDeclaration | L1325–1331 | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) |
| DrawPolygon | MethodDeclaration | L1332–1337 | void Drilling.UI.Views.CManualInspectionMapControl.DrawPolygon(DrawingContext, Point[], Brush?, Pen?) |
| AxisAligned | MethodDeclaration | L1338–1339 | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) |
| ContainsPolygon | MethodDeclaration | L1340–1350 | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) |
| TileTextBrush | MethodDeclaration | L1351–1357 | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) |
| Linear | LocalFunctionStatement | L1354–1354 | double Linear(byte) |
| AddHit | MethodDeclaration | L1358–1371 | void Drilling.UI.Views.CManualInspectionMapControl.AddHit(Drilling.UI.Views.CManualInspectionUiPoint, Rect, Rect, Point[]?) |
| Hit | MethodDeclaration | L1372–1383 | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) |
| HitCell | MethodDeclaration | L1385–1393 | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) |
| HitOverviewCell | MethodDeclaration | L1394–1413 | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) |
| HitAllCells | MethodDeclaration | L1414–1416 | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) |
| ActivateCellHeader | MethodDeclaration | L1417–1433 | bool Drilling.UI.Views.CManualInspectionMapControl.ActivateCellHeader(Point, bool) |
| OnMouseLeftButtonDown | MethodDeclaration | L1435–1443 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeftButtonDown(MouseButtonEventArgs) |
| BeginPointerGesture | MethodDeclaration | L1445–1476 | void Drilling.UI.Views.CManualInspectionMapControl.BeginPointerGesture(Point, ModifierKeys, int) |
| TryResetOnDoubleClick | MethodDeclaration | L1478–1487 | bool Drilling.UI.Views.CManualInspectionMapControl.TryResetOnDoubleClick(int) |
| RememberSelectionBeforeClick | MethodDeclaration | L1489–1493 | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() |
| CompleteClickSelectionTracking | MethodDeclaration | L1495–1499 | void Drilling.UI.Views.CManualInspectionMapControl.CompleteClickSelectionTracking(bool, bool) |
| InvalidateClickSelection | MethodDeclaration | L1501–1501 | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() |
| OnMouseMove | MethodDeclaration | L1503–1534 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseMove(MouseEventArgs) |
| BuildShotToolTip | MethodDeclaration | L1536–1560 | string Drilling.UI.Views.CManualInspectionMapControl.BuildShotToolTip(Drilling.UI.Views.CManualInspectionUiPoint) |
| Axis | LocalFunctionStatement | L1546–1547 | string Axis(double?) |
| OnMouseLeftButtonUp | MethodDeclaration | L1562–1566 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeftButtonUp(MouseButtonEventArgs) |
| UpdatePointerGesture | MethodDeclaration | L1568–1575 | void Drilling.UI.Views.CManualInspectionMapControl.UpdatePointerGesture(Point) |
| CompletePointerGesture | MethodDeclaration | L1577–1609 | bool Drilling.UI.Views.CManualInspectionMapControl.CompletePointerGesture(Point) |
| SelectRectangle | MethodDeclaration | L1611–1616 | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) |
| OnLostMouseCapture | MethodDeclaration | L1618–1622 | void Drilling.UI.Views.CManualInspectionMapControl.OnLostMouseCapture(MouseEventArgs) |
| OnMouseLeave | MethodDeclaration | L1624–1628 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeave(MouseEventArgs) |
| OnMouseWheel | MethodDeclaration | L1630–1636 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseWheel(MouseWheelEventArgs) |
| OnMouseRightButtonDown | MethodDeclaration | L1638–1661 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseRightButtonDown(MouseButtonEventArgs) |
| ShowOperationMenu | MethodDeclaration | L1663–1734 | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() |
| OnPreviewKeyDown | MethodDeclaration | L1736–1743 | void Drilling.UI.Views.CManualInspectionMapControl.OnPreviewKeyDown(KeyEventArgs) |
| HandleMapKey | MethodDeclaration | L1745–1763 | bool Drilling.UI.Views.CManualInspectionMapControl.HandleMapKey(Key, ModifierKeys, bool) |
| TryCloseOperationMenu | MethodDeclaration | L1765–1771 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() |
| SelectDirectionalPoint | MethodDeclaration | L1773–1827 | void Drilling.UI.Views.CManualInspectionMapControl.SelectDirectionalPoint(Key, bool, bool) |
| Centre | LocalFunctionStatement | L1785–1785 | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| RevealPoint | MethodDeclaration | L1829–1843 | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) |
| CancelGesture | MethodDeclaration | L1845–1856 | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) |
| BrushesByColor | FieldDeclaration | L1861–1861 | System.Collections.Generic.Dictionary<string, Brush> Drilling.UI.Views.CManualInspectionDrawing.BrushesByColor |
| FlatMenuStyles | FieldDeclaration | L1864–1923 | ResourceDictionary Drilling.UI.Views.CManualInspectionDrawing.FlatMenuStyles |
| CreateContextMenu | MethodDeclaration | L1925–1931 | ContextMenu Drilling.UI.Views.CManualInspectionDrawing.CreateContextMenu(UIElement) |
| HeadColors | FieldDeclaration | L1932–1932 | string[] Drilling.UI.Views.CManualInspectionDrawing.HeadColors |
| Color | MethodDeclaration | L1933–1938 | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) |
| Resource | MethodDeclaration | L1939–1939 | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) |
| Level | MethodDeclaration | L1940–1944 | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| AppliedLevel | MethodDeclaration | L1945–1946 | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| PointBrush | MethodDeclaration | L1947–1968 | Brush Drilling.UI.Views.CManualInspectionDrawing.PointBrush(FrameworkElement, Drilling.UI.Views.CManualInspectionUiPoint, string, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| MeasurementOrigin | MethodDeclaration | L1969–1975 | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) |
| LevelBrush | MethodDeclaration | L1976–1979 | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| Marker | MethodDeclaration | L1980–1998 | void Drilling.UI.Views.CManualInspectionDrawing.Marker(DrawingContext, Point, double, Brush, string, bool) |
| Text | MethodDeclaration | L1999–2008 | void Drilling.UI.Views.CManualInspectionDrawing.Text(DrawingContext, FrameworkElement, string, Point, double, Brush?, bool, double, bool) |
| GetClassNameCore | MethodDeclaration | L2014–2014 | string Drilling.UI.Views.CManualInspectionSurfacePeer.GetClassNameCore() |
| GetAutomationControlTypeCore | MethodDeclaration | L2015–2015 | AutomationControlType Drilling.UI.Views.CManualInspectionSurfacePeer.GetAutomationControlTypeCore() |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Keys` · L15–15

[Drilling.UI/Views/CManualInspectionMapControl.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionSelectionEventArgs.Keys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Keys` · L15–15

[Drilling.UI/Views/CManualInspectionMapControl.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionSelectionEventArgs.Keys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FocusKey` · L16–16

[Drilling.UI/Views/CManualInspectionMapControl.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSelectionEventArgs.FocusKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FocusKey` · L16–16

[Drilling.UI/Views/CManualInspectionMapControl.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSelectionEventArgs.FocusKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Additive` · L17–17

[Drilling.UI/Views/CManualInspectionMapControl.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Additive |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Additive` · L17–17

[Drilling.UI/Views/CManualInspectionMapControl.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Additive.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Toggle` · L18–18

[Drilling.UI/Views/CManualInspectionMapControl.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Toggle |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Toggle` · L18–18

[Drilling.UI/Views/CManualInspectionMapControl.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Toggle.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ClearFocus` · L19–19

[Drilling.UI/Views/CManualInspectionMapControl.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.ClearFocus |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ClearFocus` · L19–19

[Drilling.UI/Views/CManualInspectionMapControl.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.ClearFocus.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Action` · L25–25

[Drilling.UI/Views/CManualInspectionMapControl.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Drilling.UI.Views.CManualInspectionOperationEventArgs.Action |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Action` · L25–25

[Drilling.UI/Views/CManualInspectionMapControl.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Drilling.UI.Views.CManualInspectionOperationEventArgs.Action.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Keys` · L26–26

[Drilling.UI/Views/CManualInspectionMapControl.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionOperationEventArgs.Keys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Keys` · L26–26

[Drilling.UI/Views/CManualInspectionMapControl.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionOperationEventArgs.Keys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ExpectedVersion` · L27–27

[Drilling.UI/Views/CManualInspectionMapControl.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionOperationEventArgs.ExpectedVersion |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ExpectedVersion` · L27–27

[Drilling.UI/Views/CManualInspectionMapControl.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionOperationEventArgs.ExpectedVersion.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InspectionCardMinWidth` · L37–37

[Drilling.UI/Views/CManualInspectionMapControl.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L37-L37)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L38-L38)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L39-L39)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L40-L40)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L42-L42)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L43-L43)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L44-L44)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L45-L45)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L46-L46)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L47-L47)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L48-L48)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L49-L49)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L50-L50)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L51-L51)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L52-L52)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L54-L54)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L55-L55)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L56-L56)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L57-L57)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L58-L58)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showCellOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_preserveCellPlacement` · L60–60

[Drilling.UI/Views/CManualInspectionMapControl.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._preserveCellPlacement |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_arrangeHeadGroupsHorizontally` · L61–61

[Drilling.UI/Views/CManualInspectionMapControl.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeHeadGroupsHorizontally |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_arrangeCellGroupsByRecipeLayout` · L62–62

[Drilling.UI/Views/CManualInspectionMapControl.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeCellGroupsByRecipeLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fitCellGroupsToViewport` · L63–63

[Drilling.UI/Views/CManualInspectionMapControl.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fitCellGroupsToViewport |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasRecipeLayout` · L64–64

[Drilling.UI/Views/CManualInspectionMapControl.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._hasRecipeLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasCompactCellLayout` · L65–65

[Drilling.UI/Views/CManualInspectionMapControl.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._hasCompactCellLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellLayoutFingerprint` · L66–66

[Drilling.UI/Views/CManualInspectionMapControl.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L66-L66)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? Drilling.UI.Views.CManualInspectionMapControl._fingerprintedLayouts |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintGlassWidth` · L68–68

[Drilling.UI/Views/CManualInspectionMapControl.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassWidth |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintGlassHeight` · L68–68

[Drilling.UI/Views/CManualInspectionMapControl.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassHeight |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintYDown` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintYDown |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintOverview` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintPlacement` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintPlacement |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintHeadRow` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintHeadRow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintCellGroupLayout` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintCellGroupLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintFitCellGroups` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintFitCellGroups |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_glassBounds` · L71–71

[Drilling.UI/Views/CManualInspectionMapControl.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionMapControl._glassBounds |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_allCellsButton` · L72–72

[Drilling.UI/Views/CManualInspectionMapControl.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionMapControl._allCellsButton |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hitBuckets` · L73–73

[Drilling.UI/Views/CManualInspectionMapControl.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L73-L73)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L74-L74)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L75-L75)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L76-L76)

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
| 76 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:186 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: _snapshot = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_representative` · L77–77

[Drilling.UI/Views/CManualInspectionMapControl.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._representative |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_focusKey` · L78–78

[Drilling.UI/Views/CManualInspectionMapControl.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._focusKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_keyboardAnchorKey` · L79–79

[Drilling.UI/Views/CManualInspectionMapControl.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._keyboardAnchorKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_publishingKeyboardSelection` · L80–80

[Drilling.UI/Views/CManualInspectionMapControl.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._publishingKeyboardSelection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_colorMode` · L81–81

[Drilling.UI/Views/CManualInspectionMapControl.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L81-L81)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L82-L82)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L83-L83)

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

### FieldDeclaration `_slotsMatchPoints` · L84–84

[Drilling.UI/Views/CManualInspectionMapControl.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._slotsMatchPoints |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_gesture` · L85–85

[Drilling.UI/Views/CManualInspectionMapControl.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._gesture |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_panning` · L86–86

[Drilling.UI/Views/CManualInspectionMapControl.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._panning |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_additive` · L87–87

[Drilling.UI/Views/CManualInspectionMapControl.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._additive |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_moved` · L88–88

[Drilling.UI/Views/CManualInspectionMapControl.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._moved |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_overviewClickCell` · L89–89

[Drilling.UI/Views/CManualInspectionMapControl.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionMapControl._overviewClickCell |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectionBeforeClick` · L91–91

[Drilling.UI/Views/CManualInspectionMapControl.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection? Drilling.UI.Views.CManualInspectionMapControl._selectionBeforeClick |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_canRestoreClickSelection` · L92–92

[Drilling.UI/Views/CManualInspectionMapControl.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._canRestoreClickSelection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_previousPressWasOverview` · L93–93

[Drilling.UI/Views/CManualInspectionMapControl.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._previousPressWasOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_start` · L94–94

[Drilling.UI/Views/CManualInspectionMapControl.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Drilling.UI.Views.CManualInspectionMapControl._start |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_last` · L95–95

[Drilling.UI/Views/CManualInspectionMapControl.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Drilling.UI.Views.CManualInspectionMapControl._last |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_startPan` · L96–96

[Drilling.UI/Views/CManualInspectionMapControl.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl._startPan |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pan` · L97–97

[Drilling.UI/Views/CManualInspectionMapControl.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl._pan |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_zoom` · L98–98

[Drilling.UI/Views/CManualInspectionMapControl.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L98-L98)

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
| 98 | variable-initializer | 변수의 초기값을 지정합니다: _zoom = 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hoverKey` · L99–99

[Drilling.UI/Views/CManualInspectionMapControl.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._hoverKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_tip` · L100–100

[Drilling.UI/Views/CManualInspectionMapControl.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L100-L100)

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
| 100 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 100 | assignment | 값을 대상에 대입합니다: Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint } |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: _tip = new() { Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementBlinkTimer` · L101–101

[Drilling.UI/Views/CManualInspectionMapControl.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkTimer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementBlinkKeys` · L102–102

[Drilling.UI/Views/CManualInspectionMapControl.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L102-L102)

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
| 102 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: _measurementBlinkKeys = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementBlinkVisible` · L103–103

[Drilling.UI/Views/CManualInspectionMapControl.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkVisible |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkTimer` · L104–104

[Drilling.UI/Views/CManualInspectionMapControl.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTimer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locatedPointKey` · L105–105

[Drilling.UI/Views/CManualInspectionMapControl.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._locatedPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkVisible` · L106–106

[Drilling.UI/Views/CManualInspectionMapControl.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L106-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._locationBlinkVisible |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkTicks` · L107–107

[Drilling.UI/Views/CManualInspectionMapControl.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTicks |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `SelectionRequested` · L109–109

[Drilling.UI/Views/CManualInspectionMapControl.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.SelectionRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `OperationRequested` · L110–110

[Drilling.UI/Views/CManualInspectionMapControl.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.OperationRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `ValueInputRequested` · L111–111

[Drilling.UI/Views/CManualInspectionMapControl.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.ValueInputRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `ViewChanged` · L112–112

[Drilling.UI/Views/CManualInspectionMapControl.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.ViewChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `CellRequested` · L113–113

[Drilling.UI/Views/CManualInspectionMapControl.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L113-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<int>? Drilling.UI.Views.CManualInspectionMapControl.CellRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<int>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `AllCellsRequested` · L114–114

[Drilling.UI/Views/CManualInspectionMapControl.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.AllCellsRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `MessageRequested` · L115–115

[Drilling.UI/Views/CManualInspectionMapControl.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string>? Drilling.UI.Views.CManualInspectionMapControl.MessageRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.Action<string>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OperationMenuFactory` · L116–116

[Drilling.UI/Views/CManualInspectionMapControl.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OperationMenuFactory` · L116–116

[Drilling.UI/Views/CManualInspectionMapControl.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_OperationMenuFactory` · L116–116

[Drilling.UI/Views/CManualInspectionMapControl.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L116-L116)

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

### PropertyDeclaration `Zoom` · L117–117

[Drilling.UI/Views/CManualInspectionMapControl.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.Zoom |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Pan` · L118–118

[Drilling.UI/Views/CManualInspectionMapControl.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl.Pan |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsPanTool` · L119–119

[Drilling.UI/Views/CManualInspectionMapControl.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsPanTool` · L119–119

[Drilling.UI/Views/CManualInspectionMapControl.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsPanTool` · L119–119

[Drilling.UI/Views/CManualInspectionMapControl.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L119-L119)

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

### PropertyDeclaration `NavigateCellHeadersOnClick` · L120–120

[Drilling.UI/Views/CManualInspectionMapControl.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.NavigateCellHeadersOnClick |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_NavigateCellHeadersOnClick` · L120–120

[Drilling.UI/Views/CManualInspectionMapControl.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.NavigateCellHeadersOnClick.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_NavigateCellHeadersOnClick` · L120–120

[Drilling.UI/Views/CManualInspectionMapControl.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.NavigateCellHeadersOnClick.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsReadOnly` · L121–121

[Drilling.UI/Views/CManualInspectionMapControl.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L121-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsReadOnly` · L121–121

[Drilling.UI/Views/CManualInspectionMapControl.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L121-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsReadOnly` · L121–121

[Drilling.UI/Views/CManualInspectionMapControl.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L121-L121)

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

### PropertyDeclaration `UseCompactShotToolTips` · L122–122

[Drilling.UI/Views/CManualInspectionMapControl.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L122-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_UseCompactShotToolTips` · L122–122

[Drilling.UI/Views/CManualInspectionMapControl.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L122-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_UseCompactShotToolTips` · L122–122

[Drilling.UI/Views/CManualInspectionMapControl.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L122-L122)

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

### PropertyDeclaration `DisplayValuesInMm` · L123–127

[Drilling.UI/Views/CManualInspectionMapControl.cs:123–127](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L123-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayValuesInMm` · L125–125

[Drilling.UI/Views/CManualInspectionMapControl.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_DisplayValuesInMm` · L126–126

[Drilling.UI/Views/CManualInspectionMapControl.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L126-L126)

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
| 126 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 126 | assignment | 값을 대상에 대입합니다: _displayValuesInMm = value |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 126 | if | 조건에 따라 분기합니다: if (_displayValuesInMm == value) |
| 126 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_DisplayValuesInMm"]
 N0["L126 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowTileValues` · L128–132

[Drilling.UI/Views/CManualInspectionMapControl.cs:128–132](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L128-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowTileValues` · L130–130

[Drilling.UI/Views/CManualInspectionMapControl.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L130-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowTileValues` · L131–131

[Drilling.UI/Views/CManualInspectionMapControl.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L131-L131)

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
| 131 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 131 | assignment | 값을 대상에 대입합니다: _showTileValues = value |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 131 | if | 조건에 따라 분기합니다: if (_showTileValues == value) |
| 131 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowTileValues"]
 N0["L131 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showMeasuredTileValues` · L133–133

[Drilling.UI/Views/CManualInspectionMapControl.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L133-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showMeasuredTileValues |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowMeasuredTileValues` · L134–138

[Drilling.UI/Views/CManualInspectionMapControl.cs:134–138](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L134-L138)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowMeasuredTileValues` · L136–136

[Drilling.UI/Views/CManualInspectionMapControl.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L136-L136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowMeasuredTileValues` · L137–137

[Drilling.UI/Views/CManualInspectionMapControl.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L137-L137)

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
| 137 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 137 | assignment | 값을 대상에 대입합니다: _showMeasuredTileValues = value |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 137 | if | 조건에 따라 분기합니다: if (_showMeasuredTileValues == value) |
| 137 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowMeasuredTileValues"]
 N0["L137 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowMapDescription` · L139–149

[Drilling.UI/Views/CManualInspectionMapControl.cs:139–149](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L139-L149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowMapDescription` · L141–141

[Drilling.UI/Views/CManualInspectionMapControl.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L141-L141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowMapDescription` · L142–148

[Drilling.UI/Views/CManualInspectionMapControl.cs:142–148](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L142-L148)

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
| 147 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 144 | if | 조건에 따라 분기합니다: if (_showMapDescription == value) |
| 144 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 145 | assignment | 값을 대상에 대입합니다: _showMapDescription = value |
| 146 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowMapDescription"]
 N0["L144 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowAllCellsButton` · L150–160

[Drilling.UI/Views/CManualInspectionMapControl.cs:150–160](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L150-L160)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowAllCellsButton` · L152–152

[Drilling.UI/Views/CManualInspectionMapControl.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L152-L152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowAllCellsButton` · L153–159

[Drilling.UI/Views/CManualInspectionMapControl.cs:153–159](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L153-L159)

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
| 158 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 155 | if | 조건에 따라 분기합니다: if (_showAllCellsButton == value) |
| 155 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 156 | assignment | 값을 대상에 대입합니다: _showAllCellsButton = value |
| 157 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowAllCellsButton"]
 N0["L155 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showTileValues` · L161–161

[Drilling.UI/Views/CManualInspectionMapControl.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L161-L161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showTileValues |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_displayValuesInMm` · L162–162

[Drilling.UI/Views/CManualInspectionMapControl.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L162-L162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._displayValuesInMm |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showMapDescription` · L163–163

[Drilling.UI/Views/CManualInspectionMapControl.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L163-L163)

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
| 163 | variable-initializer | 변수의 초기값을 지정합니다: _showMapDescription = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showAllCellsButton` · L164–164

[Drilling.UI/Views/CManualInspectionMapControl.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L164-L164)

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
| 164 | variable-initializer | 변수의 초기값을 지정합니다: _showAllCellsButton = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_maximumTileHeight` · L165–165

[Drilling.UI/Views/CManualInspectionMapControl.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L165-L165)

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
| 165 | variable-initializer | 변수의 초기값을 지정합니다: _maximumTileHeight = double.PositiveInfinity |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_limitShotTileSize` · L166–166

[Drilling.UI/Views/CManualInspectionMapControl.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L166-L166)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._limitShotTileSize |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LimitShotTileSize` · L168–178

[Drilling.UI/Views/CManualInspectionMapControl.cs:168–178](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L168-L178)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LimitShotTileSize` · L170–170

[Drilling.UI/Views/CManualInspectionMapControl.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L170-L170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LimitShotTileSize` · L171–177

[Drilling.UI/Views/CManualInspectionMapControl.cs:171–177](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L171-L177)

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
| 176 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 173 | if | 조건에 따라 분기합니다: if (_limitShotTileSize == value) |
| 173 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 174 | assignment | 값을 대상에 대입합니다: _limitShotTileSize = value |
| 175 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_LimitShotTileSize"]
 N0["L173 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaximumTileHeight` · L180–191

[Drilling.UI/Views/CManualInspectionMapControl.cs:180–191](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L180-L191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MaximumTileHeight` · L182–182

[Drilling.UI/Views/CManualInspectionMapControl.cs:182–182](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L182-L182)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_MaximumTileHeight` · L183–190

[Drilling.UI/Views/CManualInspectionMapControl.cs:183–190](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L183-L190)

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
| 185 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 186 | _maximumTileHeight.Equals | resolved | bool double.Equals(double) |
| 189 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 185 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity |
| 185 | local-declaration | 지역 변수를 선언합니다: var next = double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity; |
| 185 | variable-initializer | 변수의 초기값을 지정합니다: next = double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _maximumTileHeight.Equals(next) |
| 186 | if | 조건에 따라 분기합니다: if (_maximumTileHeight.Equals(next)) |
| 186 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 187 | assignment | 값을 대상에 대입합니다: _maximumTileHeight = next |
| 188 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_MaximumTileHeight"]
 N0["L186 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L193–225

[Drilling.UI/Views/CManualInspectionMapControl.cs:193–225](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L193-L225)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L246-L246) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L271-L271) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L368-L368) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:406–406](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L406-L406) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:527–527](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L527-L527) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:572–572](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L572-L572) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/MapFirstCases.cs#L136-L136) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L171-L171) | new CManualInspectionMapControl | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 195 | new DispatcherTimer | unresolved | None |
| 196 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 197 | AdvanceMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1240 |
| 198 | new DispatcherTimer | unresolved | None |
| 199 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 200 | AdvanceLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1264 |
| 206 | SetResourceReference | unresolved | None |
| 207 | SetResourceReference | unresolved | None |
| 208 | SetResourceReference | unresolved | None |
| 210 | _tip.SetResourceReference | unresolved | None |
| 211 | _tip.SetResourceReference | unresolved | None |
| 212 | ToolTipService.SetInitialShowDelay | unresolved | None |
| 213 | ToolTipService.SetShowDuration | unresolved | None |
| 214 | AutomationProperties.SetName | unresolved | None |
| 215 | AutomationProperties.SetHelpText | unresolved | None |
| 216 | InvalidateVisual | unresolved | None |
| 217 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1217 |
| 218 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1217 |
| 218 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1258 |
| 221 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |
| 222 | _measurementBlinkTimer.Stop | unresolved | None |
| 223 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1258 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 195 | assignment | 값을 대상에 대입합니다: _measurementBlinkTimer = new DispatcherTimer(DispatcherPriority.Render, Dispatcher) { Interval = TimeSpan.FromMilliseconds(500) } |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer(DispatcherPriority.Render, Dispatcher) { Interval = TimeSpan.FromMilliseconds(500) } |
| 196 | assignment | 값을 대상에 대입합니다: Interval = TimeSpan.FromMilliseconds(500) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(500) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AdvanceMeasurementBlink() |
| 197 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _measurementBlinkTimer.Tick += (_, _) => AdvanceMeasurementBlink() |
| 198 | assignment | 값을 대상에 대입합니다: _locationBlinkTimer=new DispatcherTimer(DispatcherPriority.Render,Dispatcher) { Interval=TimeSpan.FromMilliseconds(500) } |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer(DispatcherPriority.Render,Dispatcher) { Interval=TimeSpan.FromMilliseconds(500) } |
| 199 | assignment | 값을 대상에 대입합니다: Interval=TimeSpan.FromMilliseconds(500) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(500) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AdvanceLocationBlink() |
| 200 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _locationBlinkTimer.Tick+=(_,_)=>AdvanceLocationBlink() |
| 201 | assignment | 값을 대상에 대입합니다: Focusable = true |
| 202 | assignment | 값을 대상에 대입합니다: ClipToBounds = true |
| 203 | assignment | 값을 대상에 대입합니다: SnapsToDevicePixels = true |
| 204 | assignment | 값을 대상에 대입합니다: MinHeight = 100 |
| 205 | assignment | 값을 대상에 대입합니다: Cursor = Cursors.Cross |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(BackgroundProperty, "GridBackgroundBrush") |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(BorderBrushProperty, "GridLineBrush") |
| 209 | assignment | 값을 대상에 대입합니다: ToolTip = _tip |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(Control.BackgroundProperty, "PreviewHoverTipBackgroundBrush") |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(Control.ForegroundProperty, "PreviewHoverTipTextBrush") |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetInitialShowDelay(this, 180) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowDuration(this, 15000) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.SetName(this, "리뷰 측정 위치 논리 행렬") |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.SetHelpText(this, "전체 Cell 보기에서는 셀 내부를 클릭하면 해당 Cell을 엽니다. 드래그로 측정점을 선택하고 Ctrl 드래그로 추가합니다. 단일 Cell에서는 Ctrl 클릭으로 복수 선택합니다. 방향키는 한 점, Ctrl 방향키는 행·열 끝, Shift 방향키는 사각 범위, Ctrl Shift 방향키는 끝까지 범위를 선택합니다. Sp… |
| 216 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 216 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: SizeChanged += (_, _) => { _layoutDirty = true; InvalidateVisual(); } |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 217 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Loaded += (_, _) => UpdateMeasurementBlink() |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 218 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: IsVisibleChanged += (_, _) => { UpdateMeasurementBlink(); if (!IsVisible) ClearLocationBlink(); } |
| 218 | if | 조건에 따라 분기합니다: if (!IsVisible) |
| 219 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Unloaded += (_, _) => { CancelGesture(true); _tip.IsOpen = false; if (ContextMenu is not null) ContextMenu.IsOpen = false; _measurementBlinkTimer.Stop(); _measurementBlinkVisible = false; ClearLocationBlink(); } |
| 221 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 221 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 221 | if | 조건에 따라 분기합니다: if (ContextMenu is not null) |
| 222 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = false |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L218 if"]
 M -->|포함| N0
 N1["L221 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnCreateAutomationPeer` · L228–228

[Drilling.UI/Views/CManualInspectionMapControl.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L228-L228)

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
| 228 | new CManualInspectionSurfacePeer | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSurfacePeer(this) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Configure` · L230–342

[Drilling.UI/Views/CManualInspectionMapControl.cs:230–342](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L230-L342)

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
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L248-L248) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L255-L255) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L279-L279) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L328-L328) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L345-L345) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L373-L373) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L380-L380) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L409-L409) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:576–576](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L576-L576) | map.Configure | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/MapFirstCases.cs#L139-L139) | tileMap.Configure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 241 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1258 |
| 244 | _snapshot.LevelBoundsUm.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<double>.SequenceEqual<double>(System.Collections.Generic.IEnumerable<double>) |
| 245 | _snapshot.LevelColors.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 247 | _measurementBlinkTimer.Stop | unresolved | None |
| 247 | _measurementBlinkKeys.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 248 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 249 | _all.Zip(allScopedPoints).All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>.All<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>(System.Func<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second), bool>) |
| 249 | _all.Zip | resolved | System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Zip<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 249 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 250 | _all.Zip(allScopedPoints).All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>.All<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>(System.Func<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second), bool>) |
| 250 | _all.Zip | resolved | System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Zip<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 253 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 254 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 254 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 256 | visiblePoints.Select(p => p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 256 | visiblePoints.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 257 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 259 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 260 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 261 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 261 | _visibleKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 262 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 263 | _inspectionTargets.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 267 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 280 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 280 | snapshot.CellLayouts.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, string>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, string>) |
| 281 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 281 | cell.BoundaryMm.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Select<Drilling.UI.Views.CManualInspectionUiLayoutVertex, string>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, string>) |
| 281 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 282 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 291 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1501 |
| 294 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1501 |
| 297 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |
| 309 | allScopedPoints.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 313 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 314 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1258 |
| 320 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1217 |
| 321 | oldBlinkKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 329 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 333 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 335 | InvalidateVisual | unresolved | None |
| 336 | InvalidateVisual | unresolved | None |
| 339 | RedrawSelectionOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:1035 |
| 340 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:1024 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 238 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 238 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen == true) |
| 239 | local-declaration | 지역 변수를 선언합니다: var workspaceChanged = _snapshot.RecipeId != snapshot.RecipeId &#124;&#124; _snapshot.RunId != snapshot.RunId &#124;&#124; _snapshot.CoordinateSignature != snapshot.CoordinateSignature; |
| 239 | variable-initializer | 변수의 초기값을 지정합니다: workspaceChanged = _snapshot.RecipeId != snapshot.RecipeId &#124;&#124; _snapshot.RunId != snapshot.RunId &#124;&#124; _snapshot.CoordinateSignature != snapshot.CoordinateSignature |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 241 | if | 조건에 따라 분기합니다: if (_locatedPointKey is not null && workspaceChanged) |
| 242 | local-declaration | 지역 변수를 선언합니다: var hadHover = _hoverKey is not null; |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: hadHover = _hoverKey is not null |
| 243 | local-declaration | 지역 변수를 선언합니다: var colorChanged = _colorMode != colorMode &#124;&#124; _snapshot.LevelMetric != snapshot.LevelMetric &#124;&#124; !_snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) &#124;&#124; !_snapshot.LevelColors.SequenceEqual(snapshot.LevelColors); |
| 243 | variable-initializer | 변수의 초기값을 지정합니다: colorChanged = _colorMode != colorMode &#124;&#124; _snapshot.LevelMetric != snapshot.LevelMetric &#124;&#124; !_snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) &#124;&#124; !_snapshot.LevelColors.SequenceEqual(snapshot.LevelColors) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelColors.SequenceEqual(snapshot.LevelColors) |
| 246 | if | 조건에 따라 분기합니다: if (workspaceChanged) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.Clear() |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_all, allScopedPoints) |
| 248 | local-declaration | 지역 변수를 선언합니다: var samePoints = ReferenceEquals(_all, allScopedPoints) &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)); |
| 248 | variable-initializer | 변수의 초기값을 지정합니다: samePoints = ReferenceEquals(_all, allScopedPoints) &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(pair.First, pair.Second) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo == pair.Second.HeadNo && pair.First.Row == pair.Second.Row && pair.First.Column == p… |
| 250 | local-declaration | 지역 변수를 선언합니다: var sameGeometry = !workspaceChanged && (samePoints &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo  |
| 250 | variable-initializer | 변수의 초기값을 지정합니다: sameGeometry = !workspaceChanged && (samePoints &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo == p |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_visible, visiblePoints) |
| 253 | conditional-expression | 조건에 따라 결과식을 선택합니다: ReferenceEquals(_visible, visiblePoints) &#124;&#124; samePoints && ReferenceEquals(_visible, _all) && ReferenceEquals(visiblePoints, allScopedPoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 253 | local-declaration | 지역 변수를 선언합니다: var nextVisibleKeys = ReferenceEquals(_visible, visiblePoints) &#124;&#124; samePoints && ReferenceEquals(_visible, _all) && ReferenceEquals(visiblePoints, allScopedPoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringC |
| 253 | variable-initializer | 변수의 초기값을 지정합니다: nextVisibleKeys = ReferenceEquals(_visible, visiblePoints) &#124;&#124; samePoints && ReferenceEquals(_visible, _all) && ReferenceEquals(visiblePoints, allScopedPoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringCompa |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_visible, _all) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(visiblePoints, allScopedPoints) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visiblePoints.Select(p => p.Key) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(selectedKeys, StringComparer.Ordinal) |
| 257 | local-declaration | 지역 변수를 선언합니다: var nextSelected = new HashSet<string>(selectedKeys, StringComparer.Ordinal); |
| 257 | variable-initializer | 변수의 초기값을 지정합니다: nextSelected = new HashSet<string>(selectedKeys, StringComparer.Ordinal) |
| 258 | conditional-expression | 조건에 따라 결과식을 선택합니다: inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 258 | local-declaration | 지역 변수를 선언합니다: var nextInspectionTargets = inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal); |
| 258 | variable-initializer | 변수의 초기값을 지정합니다: nextInspectionTargets = inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_visibleKeys, nextVisibleKeys) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.SetEquals(nextVisibleKeys) |
| 261 | local-declaration | 지역 변수를 선언합니다: var visibleChanged = !ReferenceEquals(_visibleKeys, nextVisibleKeys) && !_visibleKeys.SetEquals(nextVisibleKeys); |
| 261 | variable-initializer | 변수의 초기값을 지정합니다: visibleChanged = !ReferenceEquals(_visibleKeys, nextVisibleKeys) && !_visibleKeys.SetEquals(nextVisibleKeys) |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(nextSelected) |
| 262 | local-declaration | 지역 변수를 선언합니다: var selectionChanged = !_selected.SetEquals(nextSelected); |
| 262 | variable-initializer | 변수의 초기값을 지정합니다: selectionChanged = !_selected.SetEquals(nextSelected) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionTargets.SetEquals(nextInspectionTargets) |
| 263 | local-declaration | 지역 변수를 선언합니다: var inspectionTargetsChanged = !_inspectionTargets.SetEquals(nextInspectionTargets); |
| 263 | variable-initializer | 변수의 초기값을 지정합니다: inspectionTargetsChanged = !_inspectionTargets.SetEquals(nextInspectionTargets) |
| 264 | local-declaration | 지역 변수를 선언합니다: var selectionPresentationChanged = selectionChanged &#124;&#124; _focusKey != focusKey; |
| 264 | variable-initializer | 변수의 초기값을 지정합니다: selectionPresentationChanged = selectionChanged &#124;&#124; _focusKey != focusKey |
| 265 | local-declaration | 지역 변수를 선언합니다: var presentationChanged = inspectionTargetsChanged &#124;&#124; _representative != representativeKey &#124;&#124; colorChanged; |
| 265 | variable-initializer | 변수의 초기값을 지정합니다: presentationChanged = inspectionTargetsChanged &#124;&#124; _representative != representativeKey &#124;&#124; colorChanged |
| 266 | local-declaration | 지역 변수를 선언합니다: var layoutFingerprint = _cellLayoutFingerprint; |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: layoutFingerprint = _cellLayoutFingerprint |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_fingerprintedLayouts,snapshot.CellLayouts) |
| 267 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_fingerprintedLayouts,snapshot.CellLayouts) &#124;&#124; _fingerprintYDown!=snapshot.CellLayoutYDown &#124;&#124; _fingerprintGlassWidth!=snapshot.GlassWidthMm &#124;&#124; _fingerprintGlassHeight!=snapshot.GlassHeightMm &#124;&#124; _fingerpr…) |
| 274 | assignment | 값을 대상에 대입합니다: _fingerprintedLayouts=snapshot.CellLayouts |
| 274 | assignment | 값을 대상에 대입합니다: _fingerprintYDown=snapshot.CellLayoutYDown |
| 275 | assignment | 값을 대상에 대입합니다: _fingerprintGlassWidth=snapshot.GlassWidthMm |
| 275 | assignment | 값을 대상에 대입합니다: _fingerprintGlassHeight=snapshot.GlassHeightMm |
| 276 | assignment | 값을 대상에 대입합니다: _fingerprintOverview=showCellOverview |
| 276 | assignment | 값을 대상에 대입합니다: _fingerprintPlacement=preserveCellPlacement |
| 277 | assignment | 값을 대상에 대입합니다: _fingerprintHeadRow=arrangeHeadGroupsHorizontally |
| 278 | assignment | 값을 대상에 대입합니다: _fingerprintCellGroupLayout=arrangeCellGroupsByRecipeLayout |
| 279 | assignment | 값을 대상에 대입합니다: _fingerprintFitCellGroups=fitCellGroupsToViewport |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(";", snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}"))))) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")))) |
| 280 | assignment | 값을 대상에 대입합니다: layoutFingerprint = string.Join(";", snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")))))  |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}"))) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}") |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"&#124;{snapshot.CellLayoutYDown}&#124;{snapshot.GlassWidthMm:R}&#124;{snapshot.GlassHeightMm:R}&#124;{showCellOverview}&#124;{preserveCellPlacement}&#124;{arrangeHeadGroupsHorizontally}&#124;{arrangeCellGroupsByRecipeLayout}&#124;… |
| 284 | local-declaration | 지역 변수를 선언합니다: var scopeIdentity = snapshot.RecipeId + "&#124;" + snapshot.RunId + "&#124;" + snapshot.CoordinateSignature + "&#124;" + scopeSignature + "&#124;" + allScopedPoints.Count + "&#124;" + layoutFingerprint; |
| 284 | variable-initializer | 변수의 초기값을 지정합니다: scopeIdentity = snapshot.RecipeId + "&#124;" + snapshot.RunId + "&#124;" + snapshot.CoordinateSignature + "&#124;" + scopeSignature + "&#124;" + allScopedPoints.Count + "&#124;" + layoutFingerprint |
| 286 | local-declaration | 지역 변수를 선언합니다: var scopeChanged = _layoutSignature != scopeIdentity; |
| 286 | variable-initializer | 변수의 초기값을 지정합니다: scopeChanged = _layoutSignature != scopeIdentity |
| 287 | if | 조건에 따라 분기합니다: if (!sameGeometry &#124;&#124; visibleChanged &#124;&#124; _layoutSignature != scopeIdentity &#124;&#124; !_publishingKeyboardSelection && (selectionChanged &#124;&#124; _focusKey != focusKey)) |
| 289 | assignment | 값을 대상에 대입합니다: _keyboardAnchorKey = null |
| 290 | if | 조건에 따라 분기합니다: if (_cellLayoutFingerprint != layoutFingerprint) |
| 291 | assignment | 값을 대상에 대입합니다: _cellLayoutFingerprint = layoutFingerprint |
| 291 | assignment | 값을 대상에 대입합니다: sameGeometry = false |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 292 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; visibleChanged &#124;&#124; _snapshot.Version != snapshot.Version &#124;&#124; _layoutSignature != scopeIdentity) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 295 | if | 조건에 따라 분기합니다: if (_gesture && (!sameGeometry &#124;&#124; visibleChanged &#124;&#124; _snapshot.Version != snapshot.Version &#124;&#124; _layoutSignature != scopeIdentity)) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 298 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 298 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 298 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; _snapshot.Version != snapshot.Version) |
| 299 | assignment | 값을 대상에 대입합니다: _snapshot = snapshot |
| 300 | assignment | 값을 대상에 대입합니다: _showCellOverview = showCellOverview |
| 301 | assignment | 값을 대상에 대입합니다: _preserveCellPlacement = preserveCellPlacement |
| 302 | assignment | 값을 대상에 대입합니다: _arrangeHeadGroupsHorizontally = arrangeHeadGroupsHorizontally |
| 303 | assignment | 값을 대상에 대입합니다: _arrangeCellGroupsByRecipeLayout = arrangeCellGroupsByRecipeLayout |
| 304 | assignment | 값을 대상에 대입합니다: _fitCellGroupsToViewport = fitCellGroupsToViewport |
| 305 | assignment | 값을 대상에 대입합니다: _all = allScopedPoints |
| 306 | assignment | 값을 대상에 대입합니다: _visible = visiblePoints |
| 307 | if | 조건에 따라 분기합니다: if (!samePoints) |
| 309 | assignment | 값을 대상에 대입합니다: _pointByKey = allScopedPoints.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: allScopedPoints.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 310 | assignment | 값을 대상에 대입합니다: _slotsMatchPoints = false |
| 312 | assignment | 값을 대상에 대입합니다: _visibleKeys = nextVisibleKeys |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(located) |
| 313 | if | 조건에 따라 분기합니다: if (_locatedPointKey is {} located && (snapshot.CurrentPositionPointKey!=located &#124;&#124; !_visibleKeys.Contains(located))) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 315 | assignment | 값을 대상에 대입합니다: _selected = nextSelected |
| 316 | assignment | 값을 대상에 대입합니다: _inspectionTargets = nextInspectionTargets |
| 317 | assignment | 값을 대상에 대입합니다: _focusKey = focusKey |
| 318 | local-declaration | 지역 변수를 선언합니다: var oldBlinkKeys = _measurementBlinkKeys; |
| 318 | variable-initializer | 변수의 초기값을 지정합니다: oldBlinkKeys = _measurementBlinkKeys |
| 319 | local-declaration | 지역 변수를 선언합니다: var oldBlinkVisible = _measurementBlinkVisible; |
| 319 | variable-initializer | 변수의 초기값을 지정합니다: oldBlinkVisible = _measurementBlinkVisible |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: oldBlinkKeys.SetEquals(_measurementBlinkKeys) |
| 321 | local-declaration | 지역 변수를 선언합니다: var blinkChanged = oldBlinkVisible != _measurementBlinkVisible &#124;&#124; !oldBlinkKeys.SetEquals(_measurementBlinkKeys); |
| 321 | variable-initializer | 변수의 초기값을 지정합니다: blinkChanged = oldBlinkVisible != _measurementBlinkVisible &#124;&#124; !oldBlinkKeys.SetEquals(_measurementBlinkKeys) |
| 322 | assignment | 값을 대상에 대입합니다: _representative = representativeKey |
| 323 | assignment | 값을 대상에 대입합니다: _colorMode = colorMode |
| 324 | local-declaration | 지역 변수를 선언합니다: var nextSignature = scopeIdentity; |
| 324 | variable-initializer | 변수의 초기값을 지정합니다: nextSignature = scopeIdentity |
| 325 | if | 조건에 따라 분기합니다: if (_layoutSignature != nextSignature) |
| 327 | assignment | 값을 대상에 대입합니다: _layoutSignature = nextSignature |
| 328 | assignment | 값을 대상에 대입합니다: _zoom = 1 |
| 328 | assignment | 값을 대상에 대입합니다: _pan = default |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 332 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 332 | if | 조건에 따라 분기합니다: if (!sameGeometry) |
| 333 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 333 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(_hoverKey) |
| 333 | if | 조건에 따라 분기합니다: if (_hoverKey is not null && !_visibleKeys.Contains(_hoverKey)) |
| 334 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; !sameGeometry &#124;&#124; visibleChanged &#124;&#124; presentationChanged &#124;&#124; scopeChanged) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 336 | else | 앞 조건이 거짓인 경로입니다: else |
| 336 | if | 조건에 따라 분기합니다: if (blinkChanged) |
| 337 | else | 앞 조건이 거짓인 경로입니다: else |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawSelectionOverlay() |
| 339 | if | 조건에 따라 분기합니다: if (selectionPresentationChanged) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 340 | if | 조건에 따라 분기합니다: if (selectionPresentationChanged &#124;&#124; hadHover && _hoverKey is null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Configure"]
 N0["L238 if"]
 M -->|포함| N0
 N1["L241 if"]
 M -->|포함| N1
 N2["L246 if"]
 M -->|포함| N2
 N3["L267 if"]
 M -->|포함| N3
 N4["L287 if"]
 M -->|포함| N4
 N5["L290 if"]
 M -->|포함| N5
 N6["L292 if"]
 M -->|포함| N6
 N7["L295 if"]
 M -->|포함| N7
 N8["L298 if"]
 M -->|포함| N8
 N9["L307 if"]
 M -->|포함| N9
 N10["L313 if"]
 M -->|포함| N10
 N11["L325 if"]
 M -->|포함| N11
 N12["L332 if"]
 M -->|포함| N12
 N13["L333 if"]
 M -->|포함| N13
 N14["L334 if"]
 M -->|포함| N14
 N15["L336 else"]
 N14 -->|포함| N15
 N16["L336 if"]
 N14 -->|포함| N16
 N17["L337 else"]
 N15 -->|포함| N17
 N18["L339 if"]
 N17 -->|포함| N18
 N19["L340 if"]
 N17 -->|포함| N19
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetView` · L344–350

[Drilling.UI/Views/CManualInspectionMapControl.cs:344–350](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L344-L350)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1486–1486](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1486-L1486) | ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L141-L141) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L278-L278) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:417–417](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L417-L417) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:639–639](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L639-L639) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/MapFirstCases.cs#L46-L46) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/MapFirstCases.cs#L163-L163) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/Program.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L77-L77) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/Program.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L82-L82) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L113-L113) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L138-L138) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L144-L144) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L301-L301) | map.ResetView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 346 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |
| 348 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 349 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 346 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 346 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 347 | assignment | 값을 대상에 대입합니다: _zoom = 1 |
| 347 | assignment | 값을 대상에 대입합니다: _pan = default |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreView` · L352–359

[Drilling.UI/Views/CManualInspectionMapControl.cs:352–359](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L352-L359)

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
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L126-L126) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L132-L132) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L200-L200) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L211-L211) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L342-L342) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L345-L345) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:480–480](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L480-L480) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:541–541](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L541-L541) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:552–552](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L552-L552) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L212-L212) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L214-L214) | map.RestoreView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 354 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 354 | double.IsFinite | candidate | OverloadResolutionFailure |
| 354 | double.IsFinite | candidate | OverloadResolutionFailure |
| 355 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 355 | nameof | unresolved | None |
| 356 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |
| 357 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 358 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 358 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(zoom) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.X) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.Y) |
| 354 | if | 조건에 따라 분기합니다: if (!double.IsFinite(zoom) &#124;&#124; !double.IsFinite(pan.X) &#124;&#124; !double.IsFinite(pan.Y)) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(zoom), "보기 배율과 이동값은 유한한 숫자여야 합니다.") |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(zoom) |
| 355 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(zoom), "보기 배율과 이동값은 유한한 숫자여야 합니다."); |
| 356 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 356 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 357 | assignment | 값을 대상에 대입합니다: _zoom = Math.Clamp(zoom, .4, 12) |
| 357 | assignment | 값을 대상에 대입합니다: _pan = pan |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(zoom, .4, 12) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreView"]
 N0["L354 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PanBy` · L361–366

[Drilling.UI/Views/CManualInspectionMapControl.cs:361–366](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L361-L366)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1754–1754](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1754-L1754) | PanBy | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1841–1841](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1841-L1841) | PanBy | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/MapFirstCases.cs#L91-L91) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/MapFirstCases.cs#L101-L101) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/Program.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L80-L80) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L101-L101) | map.PanBy | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 363 | double.IsFinite | candidate | OverloadResolutionFailure |
| 363 | double.IsFinite | candidate | OverloadResolutionFailure |
| 364 | double.IsFinite | candidate | OverloadResolutionFailure |
| 364 | double.IsFinite | candidate | OverloadResolutionFailure |
| 365 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(delta.X) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(delta.Y) |
| 363 | if | 조건에 따라 분기합니다: if (!double.IsFinite(delta.X) &#124;&#124; !double.IsFinite(delta.Y)) |
| 363 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(next.X) |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(next.Y) |
| 364 | if | 조건에 따라 분기합니다: if (!double.IsFinite(next.X) &#124;&#124; !double.IsFinite(next.Y)) |
| 364 | local-declaration | 지역 변수를 선언합니다: var next = _pan + delta; |
| 364 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 364 | variable-initializer | 변수의 초기값을 지정합니다: next = _pan + delta |
| 365 | assignment | 값을 대상에 대입합니다: _pan = next |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PanBy"]
 N0["L363 if"]
 M -->|포함| N0
 N1["L364 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryCancelGesture` · L367–372

[Drilling.UI/Views/CManualInspectionMapControl.cs:367–372](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L367-L372)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L332-L332) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:494–494](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L494-L494) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L122-L122) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L137-L137) | map.TryCancelGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 369 | TryCloseOperationMenu | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1765 |
| 371 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryCloseOperationMenu() |
| 369 | if | 조건에 따라 분기합니다: if (TryCloseOperationMenu()) |
| 369 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 370 | if | 조건에 따라 분기합니다: if (!_gesture) |
| 370 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 371 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryCancelGesture"]
 N0["L369 if"]
 M -->|포함| N0
 N1["L370 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ZoomAt` · L374–385

[Drilling.UI/Views/CManualInspectionMapControl.cs:374–385](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L374-L385)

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
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/MapFirstCases.cs#L91-L91) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/MapFirstCases.cs#L101-L101) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L89-L89) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L72-L72) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L74-L74) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L76-L76) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L101-L101) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L140-L140) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L142-L142) | map.ZoomAt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 376 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 376 | double.IsFinite | candidate | OverloadResolutionFailure |
| 376 | double.IsFinite | candidate | OverloadResolutionFailure |
| 378 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 379 | new Vector | unresolved | None |
| 381 | double.IsFinite | candidate | OverloadResolutionFailure |
| 381 | double.IsFinite | candidate | OverloadResolutionFailure |
| 383 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 384 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(factor) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(origin.X) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(origin.Y) |
| 376 | if | 조건에 따라 분기합니다: if (!double.IsFinite(factor) &#124;&#124; factor <= 0 &#124;&#124; !double.IsFinite(origin.X) &#124;&#124; !double.IsFinite(origin.Y)) |
| 376 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 377 | local-declaration | 지역 변수를 선언합니다: var old = _zoom; |
| 377 | variable-initializer | 변수의 초기값을 지정합니다: old = _zoom |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(old * factor, 0.4, 12) |
| 378 | local-declaration | 지역 변수를 선언합니다: var zoom = Math.Clamp(old * factor, 0.4, 12); |
| 378 | variable-initializer | 변수의 초기값을 지정합니다: zoom = Math.Clamp(old * factor, 0.4, 12) |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old) |
| 379 | local-declaration | 지역 변수를 선언합니다: var pan = new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old); |
| 379 | variable-initializer | 변수의 초기값을 지정합니다: pan = new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.X) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.Y) |
| 381 | if | 조건에 따라 분기합니다: if (!double.IsFinite(pan.X) &#124;&#124; !double.IsFinite(pan.Y)) |
| 381 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 382 | assignment | 값을 대상에 대입합니다: _zoom = zoom |
| 382 | assignment | 값을 대상에 대입합니다: _pan = pan |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ZoomAt"]
 N0["L376 if"]
 M -->|포함| N0
 N1["L381 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildLayout` · L387–642

[Drilling.UI/Views/CManualInspectionMapControl.cs:387–642](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L387-L642)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:821–821](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L821-L821) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1398–1398](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1398-L1398) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1777–1777](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1777-L1777) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1831–1831](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1831-L1831) | BuildLayout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 392 | _slots.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Clear() |
| 392 | _frames.Clear | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Clear() |
| 392 | _cellHeaders.Clear | resolved | void System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.Clear() |
| 392 | _overviewPolygons.Clear | resolved | void System.Collections.Generic.Dictionary<string, Point[]>.Clear() |
| 392 | _overviewFrames.Clear | resolved | void System.Collections.Generic.List<Point[]>.Clear() |
| 393 | _cellLabels.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Clear() |
| 396 | Math.Max | candidate | OverloadResolutionFailure |
| 397 | Math.Max | candidate | OverloadResolutionFailure |
| 399 | new Rect | unresolved | None |
| 399 | Math.Max | candidate | OverloadResolutionFailure |
| 400 | _slots.EnsureCapacity | resolved | int System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.EnsureCapacity(int) |
| 401 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy(g => g.Key.HeadNo is >= 1 and <= 8 ? g.Key.He… | resolved | System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ToArray<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>() |
| 401 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy(g => g.Key.HeadNo is >= 1 and <= 8 ? g.Key.He… | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 401 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 401 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.OrderBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 401 | _all.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 409 | BuildRecipeOverview | candidate | OverloadResolutionFailure |
| 414 | groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray | resolved | (int Columns, int Rows)[] System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.ToArray<(int Columns, int Rows)>() |
| 414 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int Columns, int Rows)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int Columns, int Rows)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int Columns, int Rows)>) |
| 414 | g.Select(p => p.Column).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 414 | g.Select(p => p.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 414 | g.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 414 | g.Select(p => p.Row).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 414 | g.Select(p => p.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 414 | g.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 415 | new Dictionary<int, (int Column, int Row)> | resolved | System.Collections.Generic.Dictionary<int, (int Column, int Row)>.Dictionary() |
| 418 | new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)> | resolved | System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>.Dictionary() |
| 422 | TryGetPhysicalCellGroupGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:679 |
| 422 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int CellNo, int HeadNo)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int CellNo, int HeadNo)>) |
| 425 | TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:644 |
| 425 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 427 | groups.Select(group => group.Key.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 427 | groups.Select(group => group.Key.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 427 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 434 | Math.Max | resolved | double System.Math.Max(double, double) |
| 434 | shapes.Min | resolved | double System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.Min<(int Columns, int Rows)>(System.Func<(int Columns, int Rows), double>) |
| 434 | Math.Max | resolved | int System.Math.Max(int, int) |
| 435 | Math.Min | candidate | OverloadResolutionFailure |
| 435 | Math.Max | candidate | OverloadResolutionFailure |
| 436 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 436 | Math.Sqrt | candidate | OverloadResolutionFailure |
| 439 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 440 | Math.Min | candidate | OverloadResolutionFailure |
| 440 | Math.Max | candidate | OverloadResolutionFailure |
| 441 | Math.Max | candidate | OverloadResolutionFailure |
| 442 | Math.Max | candidate | OverloadResolutionFailure |
| 443 | Math.Min | candidate | OverloadResolutionFailure |
| 444 | shapes.Min | resolved | ? System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.Min<(int Columns, int Rows), >(System.Func<(int Columns, int Rows), >) |
| 444 | Math.Min | candidate | OverloadResolutionFailure |
| 444 | Math.Max | resolved | int System.Math.Max(int, int) |
| 445 | Math.Max | resolved | int System.Math.Max(int, int) |
| 448 | Math.Max | resolved | int System.Math.Max(int, int) |
| 448 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 455 | Math.Min | candidate | OverloadResolutionFailure |
| 455 | Math.Max | candidate | OverloadResolutionFailure |
| 455 | Math.Max | resolved | int System.Math.Max(int, int) |
| 456 | groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToArray | resolved | (int, int)[] System.Collections.Generic.IEnumerable<(int, int)>.ToArray<(int, int)>() |
| 456 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int, int)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int, int)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int, (int, int)>) |
| 468 | placements.Select(placement => placement.Item2).Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 468 | placements.Select(placement => placement.Item2).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 468 | placements.Select(placement => placement.Item2).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 468 | placements.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<(int, int)>.Select<(int, int), int>(System.Func<(int, int), int>) |
| 469 | Math.Min | candidate | OverloadResolutionFailure |
| 469 | Math.Max | candidate | OverloadResolutionFailure |
| 470 | Math.Max | resolved | int System.Math.Max(int, int) |
| 470 | Math.Max | resolved | int System.Math.Max(int, int) |
| 471 | rowNumbers.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int[]> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, int[]>(System.Func<int, int>, System.Func<int, int[]>) |
| 472 | Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 472 | Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 472 | Enumerable.Range(0, groups.Length).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 472 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 482 | indexes.Max | resolved | double System.Collections.Generic.IEnumerable<int>.Max<int>(System.Func<int, double>) |
| 482 | Math.Max | resolved | double System.Math.Max(double, double) |
| 483 | Math.Max | resolved | int System.Math.Max(int, int) |
| 487 | Math.Max | resolved | double System.Math.Max(double, double) |
| 488 | Math.Max | resolved | int System.Math.Max(int, int) |
| 493 | Math.Min | resolved | double System.Math.Min(double, double) |
| 504 | Math.Max | candidate | OverloadResolutionFailure |
| 505 | Math.Max | resolved | int System.Math.Max(int, int) |
| 506 | Math.Max | resolved | int System.Math.Max(int, int) |
| 511 | Math.Max | candidate | OverloadResolutionFailure |
| 512 | Math.Max | resolved | int System.Math.Max(int, int) |
| 513 | Math.Max | resolved | int System.Math.Max(int, int) |
| 521 | Math.Min | candidate | OverloadResolutionFailure |
| 529 | rowIndexes.Values.Min | resolved | ? System.Collections.Generic.IEnumerable<int[]>.Min<int[], >(System.Func<int[], >) |
| 530 | Math.Max | candidate | OverloadResolutionFailure |
| 530 | Math.Max | resolved | int System.Math.Max(int, int) |
| 531 | Math.Max | resolved | int System.Math.Max(int, int) |
| 531 | indexes.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum<int>(System.Func<int, int>) |
| 531 | Math.Max | resolved | int System.Math.Max(int, int) |
| 532 | rowNumbers.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, int>(System.Func<int, int>, System.Func<int, int>) |
| 533 | rowIndexes[row].Max | resolved | int System.Collections.Generic.IEnumerable<int>.Max<int>(System.Func<int, int>) |
| 533 | Math.Max | resolved | int System.Math.Max(int, int) |
| 534 | Math.Max | resolved | int System.Math.Max(int, int) |
| 536 | Math.Min | candidate | OverloadResolutionFailure |
| 536 | Math.Max | candidate | OverloadResolutionFailure |
| 537 | Math.Max | resolved | int System.Math.Max(int, int) |
| 537 | maximumRows.Values.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum() |
| 542 | indexes.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum<int>(System.Func<int, int>) |
| 542 | Math.Max | resolved | int System.Math.Max(int, int) |
| 543 | Math.Max | resolved | int System.Math.Max(int, int) |
| 544 | Math.Max | candidate | OverloadResolutionFailure |
| 549 | Math.Max | candidate | OverloadResolutionFailure |
| 549 | Math.Max | resolved | int System.Math.Max(int, int) |
| 550 | Math.Max | candidate | OverloadResolutionFailure |
| 550 | Math.Max | resolved | int System.Math.Max(int, int) |
| 560 | Math.Max | candidate | OverloadResolutionFailure |
| 561 | Math.Max | candidate | OverloadResolutionFailure |
| 562 | Math.Min | candidate | OverloadResolutionFailure |
| 581 | Math.Max | resolved | double System.Math.Max(double, double) |
| 584 | group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 584 | group.Select(p => p.Column).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 584 | group.Select(p => p.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 584 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 585 | group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 585 | group.Select(p => p.Row).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 585 | group.Select(p => p.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 585 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 591 | Math.Min | resolved | double System.Math.Min(double, double) |
| 592 | Math.Min | resolved | double System.Math.Min(double, double) |
| 597 | _frames.Add | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Add((Rect Bounds, Rect Grid, string Title, string Extents)) |
| 597 | new Rect | unresolved | None |
| 597 | new Rect | unresolved | None |
| 602 | new Rect | unresolved | None |
| 602 | Math.Min | resolved | double System.Math.Min(double, double) |
| 603 | _cellHeaders.Add | resolved | void System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.Add((int CellNo, Rect Header, Rect AllCells)) |
| 603 | new Rect | unresolved | None |
| 603 | Math.Min | resolved | double System.Math.Min(double, double) |
| 605 | columnKeys.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 605 | columnKeys.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 606 | rowKeys.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 606 | rowKeys.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 611 | group.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 623 | _slots.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Add(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| 623 | new Slot | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot.Slot(Drilling.UI.Views.CManualInspectionUiPoint, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:41 |
| 623 | new Rect | unresolved | None |
| 626 | _slots.RemoveRange | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.RemoveRange(int, int) |
| 628 | group.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int Row, int Column), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>) |
| 630 | bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 630 | bucket.OrderBy(p => p.BeamNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IComparer<string>?) |
| 630 | bucket.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 631 | Math.Max | resolved | int System.Math.Max(int, int) |
| 631 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 631 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 632 | Math.Max | resolved | int System.Math.Max(int, int) |
| 632 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 636 | _slots.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Add(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| 636 | new Slot | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot.Slot(Drilling.UI.Views.CManualInspectionUiPoint, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:41 |
| 636 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 389 | if | 조건에 따라 분기합니다: if (!_layoutDirty) |
| 389 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 390 | assignment | 값을 대상에 대입합니다: _layoutDirty = false |
| 391 | assignment | 값을 대상에 대입합니다: _slotsMatchPoints = true |
| 392 | assignment | 값을 대상에 대입합니다: _glassBounds = Rect.Empty |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Clear() |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Clear() |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Clear() |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.Clear() |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames.Clear() |
| 393 | assignment | 값을 대상에 대입합니다: _cellLabelLayoutKey = "" |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Clear() |
| 394 | assignment | 값을 대상에 대입합니다: _hasRecipeLayout = false |
| 395 | assignment | 값을 대상에 대입합니다: _hasCompactCellLayout = false |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, ActualWidth) |
| 396 | local-declaration | 지역 변수를 선언합니다: var width = Math.Max(80, ActualWidth); |
| 396 | variable-initializer | 변수의 초기값을 지정합니다: width = Math.Max(80, ActualWidth) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, ActualHeight) |
| 397 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(80, ActualHeight); |
| 397 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(80, ActualHeight) |
| 398 | assignment | 값을 대상에 대입합니다: _allCellsButton = ShowAllCellsButton && !_showCellOverview && (_snapshot.Points.Count > 0 &#124;&#124; _snapshot.CellLayouts.Count > 0) ? new Rect(Math.Max(8, width - 93), 1, 82, 18) : Rect.Empty |
| 398 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowAllCellsButton && !_showCellOverview && (_snapshot.Points.Count > 0 &#124;&#124; _snapshot.CellLayouts.Count > 0) ? new Rect(Math.Max(8, width - 93), 1, 82, 18) : Rect.Empty |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(Math.Max(8, width - 93), 1, 82, 18) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(8, width - 93) |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.EnsureCapacity(_all.Count) |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 401 | local-declaration | 지역 변수를 선언합니다: var groups = _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigne |
| 401 | variable-initializer | 변수의 초기값을 지정합니다: groups = _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/in |
| 406 | conditional-expression | 조건에 따라 결과식을 선택합니다: g.Key.HeadNo is >= 1 and <= 8 ? g.Key.HeadNo : int.MaxValue |
| 409 | assignment | 값을 대상에 대입합니다: _hasRecipeLayout = true |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildRecipeOverview(width, height) |
| 409 | if | 조건에 따라 분기합니다: if (_showCellOverview && BuildRecipeOverview(width, height)) |
| 409 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 410 | if | 조건에 따라 분기합니다: if (groups.Length == 0) |
| 410 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray() |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column).Distinct().Count() |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column).Distinct() |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row).Distinct().Count() |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row).Distinct() |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row) |
| 414 | local-declaration | 지역 변수를 선언합니다: var shapes = groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray(); |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: shapes = groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray() |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, (int Column, int Row)>() |
| 415 | local-declaration | 지역 변수를 선언합니다: var compactPlacement = new Dictionary<int, (int Column, int Row)>(); |
| 415 | variable-initializer | 변수의 초기값을 지정합니다: compactPlacement = new Dictionary<int, (int Column, int Row)>() |
| 416 | local-declaration | 지역 변수를 선언합니다: var compactColumns = 0; |
| 416 | variable-initializer | 변수의 초기값을 지정합니다: compactColumns = 0 |
| 417 | local-declaration | 지역 변수를 선언합니다: var compactRows = 0; |
| 417 | variable-initializer | 변수의 초기값을 지정합니다: compactRows = 0 |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>() |
| 418 | local-declaration | 지역 변수를 선언합니다: var groupPlacement = new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>(); |
| 418 | variable-initializer | 변수의 초기값을 지정합니다: groupPlacement = new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>() |
| 419 | local-declaration | 지역 변수를 선언합니다: var groupColumns = 0; |
| 419 | variable-initializer | 변수의 초기값을 지정합니다: groupColumns = 0 |
| 420 | local-declaration | 지역 변수를 선언합니다: var groupRows = 0; |
| 420 | variable-initializer | 변수의 초기값을 지정합니다: groupRows = 0 |
| 421 | local-declaration | 지역 변수를 선언합니다: var hasRecipeGroupPlacement = _arrangeCellGroupsByRecipeLayout && TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows); |
| 421 | variable-initializer | 변수의 초기값을 지정합니다: hasRecipeGroupPlacement = _arrangeCellGroupsByRecipeLayout && TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows) |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key) |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows) |
| 424 | local-declaration | 지역 변수를 선언합니다: var hasCompactPlacement = !hasRecipeGroupPlacement && _preserveCellPlacement && TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows); |
| 424 | variable-initializer | 변수의 초기값을 지정합니다: hasCompactPlacement = !hasRecipeGroupPlacement && _preserveCellPlacement && TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo) |
| 426 | local-declaration | 지역 변수를 선언합니다: var horizontalHeadRow = _arrangeHeadGroupsHorizontally && groups.Select(group => group.Key.CellNo).Distinct().Count() == 1; |
| 426 | variable-initializer | 변수의 초기값을 지정합니다: horizontalHeadRow = _arrangeHeadGroupsHorizontally && groups.Select(group => group.Key.CellNo).Distinct().Count() == 1 |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo).Distinct().Count() |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo).Distinct() |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo) |
| 428 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 428 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 428 | conditional-expression | 조건에 따라 결과식을 선택합니다: horizontalHeadRow ? groups.Length : 1 |
| 428 | local-declaration | 지역 변수를 선언합니다: var columns = hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1; |
| 428 | variable-initializer | 변수의 초기값을 지정합니다: columns = hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 429 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1 |
| 429 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactRows : 1 |
| 429 | local-declaration | 지역 변수를 선언합니다: var rows = hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1; |
| 429 | variable-initializer | 변수의 초기값을 지정합니다: rows = hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1 |
| 430 | assignment | 값을 대상에 대입합니다: _hasCompactCellLayout = true |
| 430 | if | 조건에 따라 분기합니다: if (hasCompactPlacement &#124;&#124; hasRecipeGroupPlacement) |
| 431 | if | 조건에 따라 분기합니다: if (!hasRecipeGroupPlacement && !hasCompactPlacement && !horizontalHeadRow) |
| 433 | local-declaration | 지역 변수를 선언합니다: var bestPitch = 0d; |
| 433 | variable-initializer | 변수의 초기값을 지정합니다: bestPitch = 0d |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows)) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Rows) |
| 434 | local-declaration | 지역 변수를 선언합니다: var narrowestAspect = Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))); |
| 434 | variable-initializer | 변수의 초기값을 지정합니다: narrowestAspect = Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))) |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)) |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8) |
| 435 | local-declaration | 지역 변수를 선언합니다: var maximumColumns = Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)); |
| 435 | variable-initializer | 변수의 초기값을 지정합니다: maximumColumns = Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(groups.Length * width / height / narrowestAspect) |
| 437 | variable-initializer | 변수의 초기값을 지정합니다: candidate = 1 |
| 437 | for | 초기화·조건·증감이 있는 반복입니다: for (var candidate = 1; candidate <= maximumColumns; candidate++) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)groups.Length / candidate) |
| 439 | local-declaration | 지역 변수를 선언합니다: var lines = (int)Math.Ceiling((double)groups.Length / candidate); |
| 439 | variable-initializer | 변수의 초기값을 지정합니다: lines = (int)Math.Ceiling((double)groups.Length / candidate) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(17, Math.Max(.1, height / lines / 8)) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, height / lines / 8) |
| 440 | local-declaration | 지역 변수를 선언합니다: var candidateGap = Math.Min(17, Math.Max(.1, height / lines / 8)); |
| 440 | variable-initializer | 변수의 초기값을 지정합니다: candidateGap = Math.Min(17, Math.Max(.1, height / lines / 8)) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate) |
| 441 | local-declaration | 지역 변수를 선언합니다: var candidateWidth = Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate); |
| 441 | variable-initializer | 변수의 초기값을 지정합니다: candidateWidth = Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines) |
| 442 | local-declaration | 지역 변수를 선언합니다: var candidateHeight = Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines); |
| 442 | variable-initializer | 변수의 초기값을 지정합니다: candidateHeight = Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, candidateHeight * .2) |
| 443 | local-declaration | 지역 변수를 선언합니다: var candidateTitle = Math.Min(22, candidateHeight * .2); |
| 443 | variable-initializer | 변수의 초기값을 지정합니다: candidateTitle = Math.Min(22, candidateHeight * .2) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Columns) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows)) |
| 444 | local-declaration | 지역 변수를 선언합니다: var pitch = shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))); |
| 444 | variable-initializer | 변수의 초기값을 지정합니다: pitch = shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Rows) |
| 446 | assignment | 값을 대상에 대입합니다: bestPitch = pitch |
| 446 | assignment | 값을 대상에 대입합니다: columns = candidate |
| 446 | if | 조건에 따라 분기합니다: if (pitch > bestPitch) |
| 448 | assignment | 값을 대상에 대입합니다: rows = Math.Max(1, (int)Math.Ceiling((double)groups.Length / columns)) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)groups.Length / columns)) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)groups.Length / columns) |
| 450 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d |
| 450 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowMapDescription ? 20d : 8d |
| 450 | local-declaration | 지역 변수를 선언합니다: var margin = hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d; |
| 450 | variable-initializer | 변수의 초기값을 지정합니다: margin = hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d |
| 453 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 453 | local-declaration | 지역 변수를 선언합니다: var gap = hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)); |
| 453 | variable-initializer | 변수의 초기값을 지정합니다: gap = hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0.1, height / Math.Max(1, rows) / 8) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rows) |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToArra… |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)) |
| 456 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 456 | local-declaration | 지역 변수를 선언합니다: var placements = groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)) |
| 456 | variable-initializer | 변수의 초기값을 지정합니다: placements = groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToA |
| 458 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 459 | conditional-expression | 조건에 따라 결과식을 선택합니다: horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 460 | local-declaration | 지역 변수를 선언합니다: var frameX = new double[groups.Length]; |
| 460 | variable-initializer | 변수의 초기값을 지정합니다: frameX = new double[groups.Length] |
| 461 | local-declaration | 지역 변수를 선언합니다: var frameY = new double[groups.Length]; |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: frameY = new double[groups.Length] |
| 462 | local-declaration | 지역 변수를 선언합니다: var frameWidth = new double[groups.Length]; |
| 462 | variable-initializer | 변수의 초기값을 지정합니다: frameWidth = new double[groups.Length] |
| 463 | local-declaration | 지역 변수를 선언합니다: var frameHeight = new double[groups.Length]; |
| 463 | variable-initializer | 변수의 초기값을 지정합니다: frameHeight = new double[groups.Length] |
| 464 | local-declaration | 지역 변수를 선언합니다: var frameTitle = new double[groups.Length]; |
| 464 | variable-initializer | 변수의 초기값을 지정합니다: frameTitle = new double[groups.Length] |
| 465 | local-declaration | 지역 변수를 선언합니다: var equalizeShotSize = hasRecipeGroupPlacement &#124;&#124; hasCompactPlacement &#124;&#124; horizontalHeadRow; |
| 465 | variable-initializer | 변수의 초기값을 지정합니다: equalizeShotSize = hasRecipeGroupPlacement &#124;&#124; hasCompactPlacement &#124;&#124; horizontalHeadRow |
| 466 | if | 조건에 따라 분기합니다: if (equalizeShotSize) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct().Order().ToArray() |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct().Order() |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct() |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2) |
| 468 | local-declaration | 지역 변수를 선언합니다: var rowNumbers = placements.Select(placement => placement.Item2).Distinct().Order().ToArray(); |
| 468 | variable-initializer | 변수의 초기값을 지정합니다: rowNumbers = placements.Select(placement => placement.Item2).Distinct().Order().ToArray() |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2) |
| 469 | local-declaration | 지역 변수를 선언합니다: var title = Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)); |
| 469 | variable-initializer | 변수의 초기값을 지정합니다: title = Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rowNumbers.Length) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()) |
| 471 | local-declaration | 지역 변수를 선언합니다: var rowIndexes = rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()); |
| 471 | variable-initializer | 변수의 초기값을 지정합니다: rowIndexes = rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray() |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1) |
| 474 | if | 조건에 따라 분기합니다: if (hasRecipeGroupPlacement && !_fitCellGroupsToViewport) |
| 478 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 478 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 479 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 481 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 481 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)) |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight) |
| 482 | local-declaration | 지역 변수를 선언합니다: var rowHeight = indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)); |
| 482 | variable-initializer | 변수의 초기값을 지정합니다: rowHeight = indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 484 | local-declaration | 지역 변수를 선언합니다: var x = margin; |
| 484 | variable-initializer | 변수의 초기값을 지정합니다: x = margin |
| 485 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth) |
| 487 | local-declaration | 지역 변수를 선언합니다: var cardWidth = Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth); |
| 487 | variable-initializer | 변수의 초기값을 지정합니다: cardWidth = Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 489 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 490 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 491 | assignment | 값을 대상에 대입합니다: frameWidth[index] = cardWidth |
| 492 | assignment | 값을 대상에 대입합니다: frameHeight[index] = rowHeight |
| 493 | assignment | 값을 대상에 대입합니다: frameTitle[index] = Math.Min(InspectionCardTitleHeight, rowHeight * .35) |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(InspectionCardTitleHeight, rowHeight * .35) |
| 494 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += cardWidth + gap |
| 496 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += rowHeight + gap |
| 499 | else | 앞 조건이 거짓인 경로입니다: else |
| 499 | if | 조건에 따라 분기합니다: if (hasRecipeGroupPlacement) |
| 504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)) |
| 504 | local-declaration | 지역 변수를 선언합니다: var rowHeight = Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)); |
| 504 | variable-initializer | 변수의 초기값을 지정합니다: rowHeight = Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)) |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rowNumbers.Length) |
| 507 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 507 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 508 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 510 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 510 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)) |
| 511 | local-declaration | 지역 변수를 선언합니다: var groupWidth = Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)); |
| 511 | variable-initializer | 변수의 초기값을 지정합니다: groupWidth = Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, indexes.Length) |
| 514 | local-declaration | 지역 변수를 선언합니다: var x = margin; |
| 514 | variable-initializer | 변수의 초기값을 지정합니다: x = margin |
| 515 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 517 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 518 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 519 | assignment | 값을 대상에 대입합니다: frameWidth[index] = groupWidth |
| 520 | assignment | 값을 대상에 대입합니다: frameHeight[index] = rowHeight |
| 521 | assignment | 값을 대상에 대입합니다: frameTitle[index] = Math.Min(title, rowHeight * .35) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(title, rowHeight * .35) |
| 522 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += groupWidth + gap |
| 524 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += rowHeight + gap |
| 527 | else | 앞 조건이 거짓인 경로입니다: else |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))) |
| 529 | local-declaration | 지역 변수를 선언합니다: var tileWidth = rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))); |
| 529 | variable-initializer | 변수의 초기값을 지정합니다: tileWidth = rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))) |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns)))) |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))) |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Sum(index => Math.Max(1, shapes[index].Columns)) |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))) |
| 532 | local-declaration | 지역 변수를 선언합니다: var maximumRows = rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))); |
| 532 | variable-initializer | 변수의 초기값을 지정합니다: maximumRows = rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows)) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 534 | local-declaration | 지역 변수를 선언합니다: var availableGridHeight = height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1) - title * rowNumbers.Length; |
| 534 | variable-initializer | 변수의 초기값을 지정합니다: availableGridHeight = height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1) - title * rowNumbers.Length |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))) |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum())) |
| 536 | local-declaration | 지역 변수를 선언합니다: var tileHeight = Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))); |
| 536 | variable-initializer | 변수의 초기값을 지정합니다: tileHeight = Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))) |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, maximumRows.Values.Sum()) |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maximumRows.Values.Sum() |
| 538 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 538 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 539 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 541 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 541 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 542 | local-declaration | 지역 변수를 선언합니다: var rowWidth = indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) + gap * Math.Max(0, indexes.Length - 1); |
| 542 | variable-initializer | 변수의 초기값을 지정합니다: rowWidth = indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) + gap * Math.Max(0, indexes.Length - 1) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, (width - margin * 2 - rowWidth) / 2) |
| 544 | local-declaration | 지역 변수를 선언합니다: var x = margin + Math.Max(0, (width - margin * 2 - rowWidth) / 2); |
| 544 | variable-initializer | 변수의 초기값을 지정합니다: x = margin + Math.Max(0, (width - margin * 2 - rowWidth) / 2) |
| 545 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 547 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 548 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 549 | assignment | 값을 대상에 대입합니다: frameWidth[index] = Math.Max(2, Math.Max(1, shapes[index].Columns) * tileWidth) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, Math.Max(1, shapes[index].Columns) * tileWidth) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 550 | assignment | 값을 대상에 대입합니다: frameHeight[index] = Math.Max(.1, title + Math.Max(1, shapes[index].Rows) * tileHeight) |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, title + Math.Max(1, shapes[index].Rows) * tileHeight) |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 551 | assignment | 값을 대상에 대입합니다: frameTitle[index] = title |
| 552 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += frameWidth[index] + gap |
| 554 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += title + maximumRows[row] * tileHeight + gap |
| 558 | else | 앞 조건이 거짓인 경로입니다: else |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns) |
| 560 | local-declaration | 지역 변수를 선언합니다: var groupWidth = Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns); |
| 560 | variable-initializer | 변수의 초기값을 지정합니다: groupWidth = Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows) |
| 561 | local-declaration | 지역 변수를 선언합니다: var groupHeight = Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows); |
| 561 | variable-initializer | 변수의 초기값을 지정합니다: groupHeight = Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows) |
| 562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, groupHeight * 0.2) |
| 562 | local-declaration | 지역 변수를 선언합니다: var title = Math.Min(22, groupHeight * 0.2); |
| 562 | variable-initializer | 변수의 초기값을 지정합니다: title = Math.Min(22, groupHeight * 0.2) |
| 563 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 563 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < groups.Length; index++) |
| 565 | assignment | 값을 대상에 대입합니다: frameX[index] = margin + placements[index].Item1 * (groupWidth + gap) |
| 566 | assignment | 값을 대상에 대입합니다: frameY[index] = margin + placements[index].Item2 * (groupHeight + gap) |
| 567 | assignment | 값을 대상에 대입합니다: frameWidth[index] = groupWidth |
| 568 | assignment | 값을 대상에 대입합니다: frameHeight[index] = groupHeight |
| 569 | assignment | 값을 대상에 대입합니다: frameTitle[index] = title |
| 572 | local-declaration | 지역 변수를 선언합니다: var allCellsPlaced = false; |
| 572 | variable-initializer | 변수의 초기값을 지정합니다: allCellsPlaced = false |
| 573 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 573 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < groups.Length; i++) |
| 575 | local-declaration | 지역 변수를 선언합니다: var group = groups[i]; |
| 575 | variable-initializer | 변수의 초기값을 지정합니다: group = groups[i] |
| 576 | local-declaration | 지역 변수를 선언합니다: var currentWidth = frameWidth[i]; |
| 576 | variable-initializer | 변수의 초기값을 지정합니다: currentWidth = frameWidth[i] |
| 577 | local-declaration | 지역 변수를 선언합니다: var currentHeight = frameHeight[i]; |
| 577 | variable-initializer | 변수의 초기값을 지정합니다: currentHeight = frameHeight[i] |
| 578 | local-declaration | 지역 변수를 선언합니다: var title = frameTitle[i]; |
| 578 | variable-initializer | 변수의 초기값을 지정합니다: title = frameTitle[i] |
| 579 | local-declaration | 지역 변수를 선언합니다: var gx = frameX[i]; |
| 579 | variable-initializer | 변수의 초기값을 지정합니다: gx = frameX[i] |
| 580 | local-declaration | 지역 변수를 선언합니다: var gy = frameY[i]; |
| 580 | variable-initializer | 변수의 초기값을 지정합니다: gy = frameY[i] |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, currentHeight - title) |
| 581 | local-declaration | 지역 변수를 선언합니다: var gridHeight = Math.Max(.01, currentHeight - title); |
| 581 | variable-initializer | 변수의 초기값을 지정합니다: gridHeight = Math.Max(.01, currentHeight - title) |
| 582 | local-declaration | 지역 변수를 선언합니다: var gridX = gx; |
| 582 | variable-initializer | 변수의 초기값을 지정합니다: gridX = gx |
| 583 | local-declaration | 지역 변수를 선언합니다: var gridY = gy + title; |
| 583 | variable-initializer | 변수의 초기값을 지정합니다: gridY = gy + title |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray() |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct().OrderBy(x => x) |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct() |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column) |
| 584 | local-declaration | 지역 변수를 선언합니다: var columnKeys = group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray(); |
| 584 | variable-initializer | 변수의 초기값을 지정합니다: columnKeys = group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray() |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray() |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct().OrderBy(x => x) |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct() |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row) |
| 585 | local-declaration | 지역 변수를 선언합니다: var rowKeys = group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray(); |
| 585 | variable-initializer | 변수의 초기값을 지정합니다: rowKeys = group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray() |
| 586 | local-declaration | 지역 변수를 선언합니다: var tileWidth = currentWidth / columnKeys.Length; |
| 586 | variable-initializer | 변수의 초기값을 지정합니다: tileWidth = currentWidth / columnKeys.Length |
| 587 | local-declaration | 지역 변수를 선언합니다: var tileHeight = gridHeight / rowKeys.Length; |
| 587 | variable-initializer | 변수의 초기값을 지정합니다: tileHeight = gridHeight / rowKeys.Length |
| 588 | if | 조건에 따라 분기합니다: if (_limitShotTileSize) |
| 591 | assignment | 값을 대상에 대입합니다: tileWidth = Math.Min(tileWidth, 104) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(tileWidth, 104) |
| 592 | assignment | 값을 대상에 대입합니다: tileHeight = Math.Min(tileHeight, _maximumTileHeight) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(tileHeight, _maximumTileHeight) |
| 593 | assignment | 값을 대상에 대입합니다: currentWidth = columnKeys.Length * tileWidth |
| 594 | assignment | 값을 대상에 대입합니다: gridHeight = rowKeys.Length * tileHeight |
| 595 | assignment | 값을 대상에 대입합니다: currentHeight = title + gridHeight |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx, gy, currentWidth, currentHeight) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gridX, gridY, currentWidth, gridHeight) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Add((new Rect(gx, gy, currentWidth, currentHeight), new Rect(gridX, gridY, currentWidth, gridHeight), $"CELL {group.Key.CellNo} · " + (group.Key.HeadNo > 0 ? $"H{group.Key.HeadNo:00}" : "미배정"), $"{rowKeys.Length}… |
| 598 | conditional-expression | 조건에 따라 결과식을 선택합니다: group.Key.HeadNo > 0 ? $"H{group.Key.HeadNo:00}" : "미배정" |
| 601 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty |
| 601 | local-declaration | 지역 변수를 선언합니다: var allCells = ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty; |
| 601 | variable-initializer | 변수의 초기값을 지정합니다: allCells = ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(18, title - 2) |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Add((group.Key.CellNo, new Rect(gx, gy, Math.Min(currentWidth, 160), title), allCells)) |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx, gy, Math.Min(currentWidth, 160), title) |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(currentWidth, 160) |
| 604 | assignment | 값을 대상에 대입합니다: allCellsPlaced = true |
| 604 | assignment | 값을 대상에 대입합니다: _allCellsButton = Rect.Empty |
| 604 | if | 조건에 따라 분기합니다: if (!allCells.IsEmpty) |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columnKeys.Select((key, index) => (key, index)) |
| 605 | local-declaration | 지역 변수를 선언합니다: var columnMap = columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index); |
| 605 | variable-initializer | 변수의 초기값을 지정합니다: columnMap = columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowKeys.Select((key, index) => (key, index)) |
| 606 | local-declaration | 지역 변수를 선언합니다: var rowMap = rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index); |
| 606 | variable-initializer | 변수의 초기값을 지정합니다: rowMap = rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 610 | local-declaration | 지역 변수를 선언합니다: var area = (long)columnKeys.Length * rowKeys.Length; |
| 610 | variable-initializer | 변수의 초기값을 지정합니다: area = (long)columnKeys.Length * rowKeys.Length |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Count() |
| 611 | if | 조건에 따라 분기합니다: if (area <= 4L * group.Count() && area <= int.MaxValue) |
| 613 | local-declaration | 지역 변수를 선언합니다: var occupied = new bool[(int)area]; |
| 613 | variable-initializer | 변수의 초기값을 지정합니다: occupied = new bool[(int)area] |
| 614 | local-declaration | 지역 변수를 선언합니다: var start = _slots.Count; |
| 614 | variable-initializer | 변수의 초기값을 지정합니다: start = _slots.Count |
| 615 | local-declaration | 지역 변수를 선언합니다: var unique = true; |
| 615 | variable-initializer | 변수의 초기값을 지정합니다: unique = true |
| 616 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in group) |
| 618 | local-declaration | 지역 변수를 선언합니다: var x = columnMap[point.Column]; |
| 618 | variable-initializer | 변수의 초기값을 지정합니다: x = columnMap[point.Column] |
| 619 | local-declaration | 지역 변수를 선언합니다: var y = rowMap[point.Row]; |
| 619 | variable-initializer | 변수의 초기값을 지정합니다: y = rowMap[point.Row] |
| 620 | local-declaration | 지역 변수를 선언합니다: var index = y * columnKeys.Length + x; |
| 620 | variable-initializer | 변수의 초기값을 지정합니다: index = y * columnKeys.Length + x |
| 621 | assignment | 값을 대상에 대입합니다: unique = false |
| 621 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 621 | if | 조건에 따라 분기합니다: if (occupied[index]) |
| 622 | assignment | 값을 대상에 대입합니다: occupied[index] = true |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Add(new Slot(point, new Rect(gridX + x * tileWidth, gridY + y * tileHeight, tileWidth, tileHeight))) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Slot(point, new Rect(gridX + x * tileWidth, gridY + y * tileHeight, tileWidth, tileHeight)) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gridX + x * tileWidth, gridY + y * tileHeight, tileWidth, tileHeight) |
| 625 | continue | 다음 반복으로 진행합니다: continue; |
| 625 | if | 조건에 따라 분기합니다: if (unique) |
| 626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.RemoveRange(start, _slots.Count - start) |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.GroupBy(p => (p.Row, p.Column)) |
| 628 | foreach | 컬렉션 요소를 순회합니다: foreach (var bucket in group.GroupBy(p => (p.Row, p.Column))) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray() |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo) |
| 630 | local-declaration | 지역 변수를 선언합니다: var points = bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray(); |
| 630 | variable-initializer | 변수의 초기값을 지정합니다: points = bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray() |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(points.Length)) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(points.Length) |
| 631 | local-declaration | 지역 변수를 선언합니다: var subColumns = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))); |
| 631 | variable-initializer | 변수의 초기값을 지정합니다: subColumns = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)points.Length / subColumns) |
| 632 | local-declaration | 지역 변수를 선언합니다: var subRows = Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)); |
| 632 | variable-initializer | 변수의 초기값을 지정합니다: subRows = Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)) |
| 633 | variable-initializer | 변수의 초기값을 지정합니다: j = 0 |
| 633 | for | 초기화·조건·증감이 있는 반복입니다: for (var j = 0; j < points.Length; j++) |
| 635 | local-declaration | 지역 변수를 선언합니다: var p = points[j]; |
| 635 | variable-initializer | 변수의 초기값을 지정합니다: p = points[j] |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Add(new Slot(p, new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileH… |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Slot(p, new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileHeight / sub… |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileHeight / subRows) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildLayout"]
 N0["L389 if"]
 M -->|포함| N0
 N1["L409 if"]
 M -->|포함| N1
 N2["L410 if"]
 M -->|포함| N2
 N3["L430 if"]
 M -->|포함| N3
 N4["L431 if"]
 M -->|포함| N4
 N5["L437 for"]
 N4 -->|포함| N5
 N6["L446 if"]
 N5 -->|포함| N6
 N7["L466 if"]
 M -->|포함| N7
 N8["L474 if"]
 N7 -->|포함| N8
 N9["L479 foreach"]
 N8 -->|포함| N9
 N10["L485 foreach"]
 N9 -->|포함| N10
 N11["L499 else"]
 N8 -->|포함| N11
 N12["L499 if"]
 N8 -->|포함| N12
 N13["L508 foreach"]
 N11 -->|포함| N13
 N14["L515 foreach"]
 N13 -->|포함| N14
 N15["L527 else"]
 N11 -->|포함| N15
 N16["L539 foreach"]
 N15 -->|포함| N16
 N17["L545 foreach"]
 N16 -->|포함| N17
 N18["L558 else"]
 N7 -->|포함| N18
 N19["L563 for"]
 N18 -->|포함| N19
 N20["L573 for"]
 M -->|포함| N20
 N21["L588 if"]
 N20 -->|포함| N21
 N22["L604 if"]
 N20 -->|포함| N22
 N23["L611 if"]
 N20 -->|포함| N23
 N24["L616 foreach"]
 N23 -->|포함| N24
 N25["L621 if"]
 N24 -->|포함| N25
 N26["L625 if"]
 N23 -->|포함| N26
 N27["L628 foreach"]
 N20 -->|포함| N27
 N28["L633 for"]
 N27 -->|포함| N28
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetCompactCellGrid` · L644–677

[Drilling.UI/Views/CManualInspectionMapControl.cs:644–677](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L644-L677)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:425–425](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L425-L425) | TryGetCompactCellGrid | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:688–689](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L688-L689) | TryGetCompactCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1703–1703](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1703-L1703) | CManualInspectionMapControl.TryGetCompactCellGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 649 | cellNumbers.Where(cell => cell > 0).Distinct().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 649 | cellNumbers.Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 649 | cellNumbers.Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 651 | requested.ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 652 | snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 652 | snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 652 | requestedSet.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 653 | layouts.Select(layout => layout.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 653 | layouts.Select(layout => layout.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 653 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 654 | layouts.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Any<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 654 | ValidCompactLayout | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ValidCompactLayout(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:740 |
| 662 | Math.Max | resolved | double System.Math.Max(double, double) |
| 662 | layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average | resolved | double System.Collections.Generic.IEnumerable<double>.Average() |
| 662 | layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 662 | layouts.Select(SpanX).Where | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Where<double>(System.Func<double, bool>) |
| 662 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 663 | Math.Max | resolved | double System.Math.Max(double, double) |
| 663 | layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average | resolved | double System.Collections.Generic.IEnumerable<double>.Average() |
| 663 | layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 663 | layouts.Select(SpanY).Where | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Where<double>(System.Func<double, bool>) |
| 663 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 664 | AxisBands | resolved | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:712 |
| 664 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 665 | AxisBands | resolved | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:712 |
| 665 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 670 | ClosestBand | resolved | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:732 |
| 670 | CenterX | resolved | double CenterX(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:656 |
| 670 | ClosestBand | resolved | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:732 |
| 670 | CenterY | resolved | double CenterY(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:657 |
| 671 | placement.Values.Contains | resolved | bool System.Collections.Generic.IEnumerable<(int, int)>.Contains<(int, int)>((int, int)) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 647 | assignment | 값을 대상에 대입합니다: placement = [] |
| 648 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 648 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0).Distinct().ToArray() |
| 649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0).Distinct() |
| 649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0) |
| 649 | local-declaration | 지역 변수를 선언합니다: var requested = cellNumbers.Where(cell => cell > 0).Distinct().ToArray(); |
| 649 | variable-initializer | 변수의 초기값을 지정합니다: requested = cellNumbers.Where(cell => cell > 0).Distinct().ToArray() |
| 650 | if | 조건에 따라 분기합니다: if (requested.Length == 0 &#124;&#124; snapshot.CellLayouts.Count == 0) |
| 650 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.ToHashSet() |
| 651 | local-declaration | 지역 변수를 선언합니다: var requestedSet = requested.ToHashSet(); |
| 651 | variable-initializer | 변수의 초기값을 지정합니다: requestedSet = requested.ToHashSet() |
| 652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray() |
| 652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)) |
| 652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedSet.Contains(layout.CellNo) |
| 652 | local-declaration | 지역 변수를 선언합니다: var layouts = snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray(); |
| 652 | variable-initializer | 변수의 초기값을 지정합니다: layouts = snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray() |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo).Distinct().Count() |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo).Distinct() |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo) |
| 653 | if | 조건에 따라 분기합니다: if (layouts.Length != requested.Length &#124;&#124; layouts.Select(layout => layout.CellNo).Distinct().Count() != requested.Length &#124;&#124; layouts.Any(layout => !ValidCompactLayout(layout))) |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Any(layout => !ValidCompactLayout(layout)) |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidCompactLayout(layout) |
| 654 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004) |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0) |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX) |
| 662 | local-declaration | 지역 변수를 선언합니다: var xTolerance = Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2); |
| 662 | variable-initializer | 변수의 초기값을 지정합니다: xTolerance = Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004) |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0) |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY) |
| 663 | local-declaration | 지역 변수를 선언합니다: var yTolerance = Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2); |
| 663 | variable-initializer | 변수의 초기값을 지정합니다: yTolerance = Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisBands(layouts.Select(CenterX), xTolerance, ascending: true) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(CenterX) |
| 664 | local-declaration | 지역 변수를 선언합니다: var xBands = AxisBands(layouts.Select(CenterX), xTolerance, ascending: true); |
| 664 | variable-initializer | 변수의 초기값을 지정합니다: xBands = AxisBands(layouts.Select(CenterX), xTolerance, ascending: true) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(CenterY) |
| 665 | local-declaration | 지역 변수를 선언합니다: var yBands = AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown); |
| 665 | variable-initializer | 변수의 초기값을 지정합니다: yBands = AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown) |
| 666 | if | 조건에 따라 분기합니다: if (xBands.Count == 0 &#124;&#124; yBands.Count == 0) |
| 666 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 668 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in layouts) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClosestBand(xBands, CenterX(layout)) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CenterX(layout) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClosestBand(yBands, CenterY(layout)) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CenterY(layout) |
| 670 | local-declaration | 지역 변수를 선언합니다: var slot = (ClosestBand(xBands, CenterX(layout)), ClosestBand(yBands, CenterY(layout))); |
| 670 | variable-initializer | 변수의 초기값을 지정합니다: slot = (ClosestBand(xBands, CenterX(layout)), ClosestBand(yBands, CenterY(layout))) |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placement.Values.Contains(slot) |
| 671 | if | 조건에 따라 분기합니다: if (placement.Values.Contains(slot)) |
| 671 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 672 | assignment | 값을 대상에 대입합니다: placement[layout.CellNo] = slot |
| 674 | assignment | 값을 대상에 대입합니다: columns = xBands.Count |
| 675 | assignment | 값을 대상에 대입합니다: rows = yBands.Count |
| 676 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetCompactCellGrid"]
 N0["L650 if"]
 M -->|포함| N0
 N1["L653 if"]
 M -->|포함| N1
 N2["L666 if"]
 M -->|포함| N2
 N3["L668 foreach"]
 M -->|포함| N3
 N4["L671 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CenterX` · L656–656

[Drilling.UI/Views/CManualInspectionMapControl.cs:656–656](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L656-L656)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:670–670](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L670-L670) | CenterX | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 656 | layout.BoundaryMm.Average | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Average<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Average(vertex => vertex.Xmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CenterY` · L657–657

[Drilling.UI/Views/CManualInspectionMapControl.cs:657–657](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L657-L657)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:670–670](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L670-L670) | CenterY | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 657 | layout.BoundaryMm.Average | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Average<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Average(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SpanX` · L658–659

[Drilling.UI/Views/CManualInspectionMapControl.cs:658–659](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L658-L659)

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
| 659 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 659 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Xmm) |
| 659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Xmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SpanY` · L660–661

[Drilling.UI/Views/CManualInspectionMapControl.cs:660–661](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L660-L661)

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
| 661 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 661 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Ymm) |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetPhysicalCellGroupGrid` · L679–710

[Drilling.UI/Views/CManualInspectionMapControl.cs:679–710](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L679-L710)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:422–423](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L422-L423) | TryGetPhysicalCellGroupGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1712–1712](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1712-L1712) | CManualInspectionMapControl.TryGetPhysicalCellGroupGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 687 | groupKeys.Distinct().ToArray | resolved | (int CellNo, int HeadNo)[] System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.ToArray<(int CellNo, int HeadNo)>() |
| 687 | groupKeys.Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Distinct<(int CellNo, int HeadNo)>() |
| 688 | TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:644 |
| 688 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Select<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 694 | groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>>.OrderBy<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>, int>(System.Func<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>, int>) |
| 694 | groups.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.GroupBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 696 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray | resolved | (int CellNo, int HeadNo)[] System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.ToArray<(int CellNo, int HeadNo)>() |
| 696 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 696 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 696 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 696 | row .OrderBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.OrderBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 706 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 685 | assignment | 값을 대상에 대입합니다: placement = [] |
| 686 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 686 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groupKeys.Distinct().ToArray() |
| 687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groupKeys.Distinct() |
| 687 | local-declaration | 지역 변수를 선언합니다: var groups = groupKeys.Distinct().ToArray(); |
| 687 | variable-initializer | 변수의 초기값을 지정합니다: groups = groupKeys.Distinct().ToArray() |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.CellNo) |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetCompactCellGrid(snapshot, groups.Select(group => group.CellNo), out var cellPlacement, out _, out var cellRows) |
| 688 | if | 조건에 따라 분기합니다: if (groups.Length == 0 &#124;&#124; !TryGetCompactCellGrid(snapshot, groups.Select(group => group.CellNo), out var cellPlacement, out _, out var cellRows)) |
| 691 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy(group => group.Key) |
| 694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.GroupBy(group => cellPlacement[group.CellNo].Row) |
| 694 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy(group => group.Key)) |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray() |
| 696 | local-declaration | 지역 변수를 선언합니다: var ordered = row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray(); |
| 696 | variable-initializer | 변수의 초기값을 지정합니다: ordered = row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray() |
| 699 | conditional-expression | 조건에 따라 결과식을 선택합니다: group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue |
| 702 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 702 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < ordered.Length; column++) |
| 704 | assignment | 값을 대상에 대입합니다: placement[ordered[column]] = (column, row.Key) |
| 706 | assignment | 값을 대상에 대입합니다: columns = Math.Max(columns, ordered.Length) |
| 706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(columns, ordered.Length) |
| 708 | assignment | 값을 대상에 대입합니다: rows = cellRows |
| 709 | return | 호출자에게 값 또는 제어를 반환합니다: return placement.Count == groups.Length && columns > 0 && rows > 0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetPhysicalCellGroupGrid"]
 N0["L688 if"]
 M -->|포함| N0
 N1["L694 foreach"]
 M -->|포함| N1
 N2["L702 for"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisBands` · L712–730

[Drilling.UI/Views/CManualInspectionMapControl.cs:712–730](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L712-L730)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:664–664](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L664-L664) | AxisBands | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:665–665](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L665-L665) | AxisBands | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 714 | values.Order().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 714 | values.Order | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.Order<double>() |
| 714 | values.OrderDescending().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 714 | values.OrderDescending | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.OrderDescending<double>() |
| 715 | new List<double> | resolved | System.Collections.Generic.List<double>.List() |
| 716 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 719 | Math.Abs | resolved | double System.Math.Abs(double) |
| 721 | bands.Add | resolved | void System.Collections.Generic.List<double>.Add(double) |
| 722 | counts.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Order().ToArray() |
| 714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Order() |
| 714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.OrderDescending().ToArray() |
| 714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.OrderDescending() |
| 714 | conditional-expression | 조건에 따라 결과식을 선택합니다: ascending ? values.Order().ToArray() : values.OrderDescending().ToArray() |
| 714 | local-declaration | 지역 변수를 선언합니다: var ordered = ascending ? values.Order().ToArray() : values.OrderDescending().ToArray(); |
| 714 | variable-initializer | 변수의 초기값을 지정합니다: ordered = ascending ? values.Order().ToArray() : values.OrderDescending().ToArray() |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<double>() |
| 715 | local-declaration | 지역 변수를 선언합니다: var bands = new List<double>(); |
| 715 | variable-initializer | 변수의 초기값을 지정합니다: bands = new List<double>() |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 716 | local-declaration | 지역 변수를 선언합니다: var counts = new List<int>(); |
| 716 | variable-initializer | 변수의 초기값을 지정합니다: counts = new List<int>() |
| 717 | foreach | 컬렉션 요소를 순회합니다: foreach (var value in ordered) |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value - bands[^1]) |
| 719 | if | 조건에 따라 분기합니다: if (bands.Count == 0 &#124;&#124; Math.Abs(value - bands[^1]) > tolerance) |
| 721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bands.Add(value) |
| 722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: counts.Add(1) |
| 723 | continue | 다음 반복으로 진행합니다: continue; |
| 725 | local-declaration | 지역 변수를 선언합니다: var count = counts[^1] + 1; |
| 725 | variable-initializer | 변수의 초기값을 지정합니다: count = counts[^1] + 1 |
| 726 | assignment | 값을 대상에 대입합니다: bands[^1] = (bands[^1] * counts[^1] + value) / count |
| 727 | assignment | 값을 대상에 대입합니다: counts[^1] = count |
| 729 | return | 호출자에게 값 또는 제어를 반환합니다: return bands; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AxisBands"]
 N0["L717 foreach"]
 M -->|포함| N0
 N1["L719 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClosestBand` · L732–738

[Drilling.UI/Views/CManualInspectionMapControl.cs:732–738](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L732-L738)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:670–670](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L670-L670) | ClosestBand | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:670–670](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L670-L670) | ClosestBand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 736 | Math.Abs | resolved | double System.Math.Abs(double) |
| 736 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 734 | local-declaration | 지역 변수를 선언합니다: var best = 0; |
| 734 | variable-initializer | 변수의 초기값을 지정합니다: best = 0 |
| 735 | variable-initializer | 변수의 초기값을 지정합니다: index = 1 |
| 735 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 1; index < bands.Count; index++) |
| 736 | assignment | 값을 대상에 대입합니다: best = index |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(bands[index] - value) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(bands[best] - value) |
| 736 | if | 조건에 따라 분기합니다: if (Math.Abs(bands[index] - value) < Math.Abs(bands[best] - value)) |
| 737 | return | 호출자에게 값 또는 제어를 반환합니다: return best; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ClosestBand"]
 N0["L735 for"]
 M -->|포함| N0
 N1["L736 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidCompactLayout` · L740–744

[Drilling.UI/Views/CManualInspectionMapControl.cs:740–744](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L740-L744)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:654–654](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L654-L654) | ValidCompactLayout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 742 | layout.BoundaryMm.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.All<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, bool>) |
| 742 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 742 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 743 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 743 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 744 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 744 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.All(vertex => double.IsFinite(vertex.Xmm) && double.IsFinite(vertex.Ymm)) |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Xmm) |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Ymm) |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Xmm) |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Xmm) |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Ymm) |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildRecipeOverview` · L746–813

[Drilling.UI/Views/CManualInspectionMapControl.cs:746–813](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L746-L813)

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
| 748 | _all.GroupBy(point => point.CellNo).ToArray | resolved | System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToArray<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>() |
| 748 | _all.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 749 | grouped.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>) |
| 749 | group.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 750 | _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiPoint[]> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int, Drilling.UI.Views.CManualInspectionUiPoint[]>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CManualInspectionUiPoint[]>) |
| 750 | _snapshot.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 750 | group.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 751 | new Dictionary<int, CManualInspectionUiCellLayout> | resolved | System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.Dictionary() |
| 755 | layout.BoundaryMm.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Any<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, bool>) |
| 755 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 755 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 756 | cells.TryAdd | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.TryAdd(int, Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 758 | Math.Abs | resolved | double System.Math.Abs(double) |
| 760 | Math.Abs | resolved | double System.Math.Abs(double) |
| 760 | Math.Abs | resolved | double System.Math.Abs(double) |
| 762 | grouped.Any | resolved | bool System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.Any<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, bool>) |
| 762 | cells.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.ContainsKey(int) |
| 763 | cells.Values.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 764 | layouts.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Min<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 764 | cell.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 765 | layouts.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Max<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 765 | cell.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 766 | layouts.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Min<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 766 | cell.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 767 | layouts.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Max<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 767 | cell.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 768 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 769 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 770 | Math.Min | resolved | double System.Math.Min(double, double) |
| 770 | Math.Min | resolved | double System.Math.Min(double, double) |
| 770 | Math.Max | resolved | double System.Math.Max(double, double) |
| 770 | Math.Max | resolved | double System.Math.Max(double, double) |
| 771 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 771 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 772 | Math.Min | resolved | double System.Math.Min(double, double) |
| 772 | Math.Max | resolved | double System.Math.Max(double, double) |
| 772 | Math.Max | resolved | double System.Math.Max(double, double) |
| 778 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:774 |
| 778 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:774 |
| 779 | new Rect | unresolved | None |
| 783 | layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 783 | layout.BoundaryMm.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Select<Drilling.UI.Views.CManualInspectionUiLayoutVertex, Point>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, Point>) |
| 783 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:774 |
| 784 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:815 |
| 785 | completeByCell.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint[]? System.Collections.Generic.IReadOnlyDictionary<int, Drilling.UI.Views.CManualInspectionUiPoint[]>.GetValueOrDefault<int, Drilling.UI.Views.CManualInspectionUiPoint[]>(int) |
| 786 | wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 786 | wholeCell.Select(point => point.Row).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 786 | wholeCell.Select(point => point.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 786 | wholeCell.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 787 | wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 787 | wholeCell.Select(point => point.Column).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 787 | wholeCell.Select(point => point.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 787 | wholeCell.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 788 | _frames.Add | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Add((Rect Bounds, Rect Grid, string Title, string Extents)) |
| 789 | _overviewFrames.Add | resolved | void System.Collections.Generic.List<Point[]>.Add(Point[]) |
| 790 | _cellHeaders.Add | candidate | OverloadResolutionFailure |
| 790 | new Rect | unresolved | None |
| 790 | Math.Min | candidate | OverloadResolutionFailure |
| 790 | Math.Min | candidate | OverloadResolutionFailure |
| 790 | Math.Max | candidate | OverloadResolutionFailure |
| 792 | rows.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 792 | rows.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 793 | columns.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 793 | columns.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 794 | scopedByCell.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>.TryGetValue(int, out System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 796 | wholeCell.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int Row, int Column), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>) |
| 798 | bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 798 | bucket.OrderBy(point => point.BeamNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IComparer<string>?) |
| 798 | bucket.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 799 | Math.Max | resolved | int System.Math.Max(int, int) |
| 799 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 799 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 799 | Math.Max | resolved | int System.Math.Max(int, int) |
| 799 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 802 | cellPoints.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 807 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:795 |
| 807 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:795 |
| 807 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:795 |
| 807 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:795 |
| 808 | _slots.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Add(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| 808 | new | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot.Slot(Drilling.UI.Views.CManualInspectionUiPoint, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:41 |
| 808 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:815 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(point => point.CellNo).ToArray() |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(point => point.CellNo) |
| 748 | local-declaration | 지역 변수를 선언합니다: var grouped = _all.GroupBy(point => point.CellNo).ToArray(); |
| 748 | variable-initializer | 변수의 초기값을 지정합니다: grouped = _all.GroupBy(point => point.CellNo).ToArray() |
| 749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)) |
| 749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToDictionary(point => point.Key, StringComparer.Ordinal) |
| 749 | local-declaration | 지역 변수를 선언합니다: var scopedByCell = grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)); |
| 749 | variable-initializer | 변수의 초기값을 지정합니다: scopedByCell = grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)) |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()) |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.GroupBy(point => point.CellNo) |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToArray() |
| 750 | local-declaration | 지역 변수를 선언합니다: var completeByCell = _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()); |
| 750 | variable-initializer | 변수의 초기값을 지정합니다: completeByCell = _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()) |
| 751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, CManualInspectionUiCellLayout>() |
| 751 | local-declaration | 지역 변수를 선언합니다: var cells = new Dictionary<int, CManualInspectionUiCellLayout>(); |
| 751 | variable-initializer | 변수의 초기값을 지정합니다: cells = new Dictionary<int, CManualInspectionUiCellLayout>() |
| 752 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in _snapshot.CellLayouts) |
| 754 | if | 조건에 따라 분기합니다: if (layout.CellNo <= 0 &#124;&#124; layout.BoundaryMm.Count != 4 &#124;&#124; layout.BoundaryMm.Any(vertex => !double.IsFinite(vertex.Xmm) &#124;&#124; !double.IsFinite(vertex.Ymm)) &#124;&#124; !cells.TryAdd(layout.CellNo, layout)) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Any(vertex => !double.IsFinite(vertex.Xmm) &#124;&#124; !double.IsFinite(vertex.Ymm)) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Xmm) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Ymm) |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.TryAdd(layout.CellNo, layout) |
| 756 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 757 | local-declaration | 지역 변수를 선언합니다: var a = layout.BoundaryMm[0]; |
| 757 | local-declaration | 지역 변수를 선언합니다: var b = layout.BoundaryMm[1]; |
| 757 | local-declaration | 지역 변수를 선언합니다: var d = layout.BoundaryMm[3]; |
| 757 | variable-initializer | 변수의 초기값을 지정합니다: a = layout.BoundaryMm[0] |
| 757 | variable-initializer | 변수의 초기값을 지정합니다: b = layout.BoundaryMm[1] |
| 757 | variable-initializer | 변수의 초기값을 지정합니다: d = layout.BoundaryMm[3] |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs((b.Xmm - a.Xmm) * (d.Ymm - a.Ymm) - (b.Ymm - a.Ymm) * (d.Xmm - a.Xmm)) |
| 758 | if | 조건에 따라 분기합니다: if (Math.Abs((b.Xmm - a.Xmm) * (d.Ymm - a.Ymm) - (b.Ymm - a.Ymm) * (d.Xmm - a.Xmm)) < 1e-12) |
| 758 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 759 | local-declaration | 지역 변수를 선언합니다: var c = layout.BoundaryMm[2]; |
| 759 | variable-initializer | 변수의 초기값을 지정합니다: c = layout.BoundaryMm[2] |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(c.Xmm - (b.Xmm + d.Xmm - a.Xmm)) |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(c.Ymm - (b.Ymm + d.Ymm - a.Ymm)) |
| 760 | if | 조건에 따라 분기합니다: if (Math.Abs(c.Xmm - (b.Xmm + d.Xmm - a.Xmm)) > .000001 &#124;&#124; Math.Abs(c.Ymm - (b.Ymm + d.Ymm - a.Ymm)) > .000001) |
| 760 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grouped.Any(group => !cells.ContainsKey(group.Key)) |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.ContainsKey(group.Key) |
| 762 | if | 조건에 따라 분기합니다: if (grouped.Any(group => !cells.ContainsKey(group.Key))) |
| 762 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.ToArray() |
| 763 | if | 조건에 따라 분기합니다: if (layouts.Length == 0) |
| 763 | local-declaration | 지역 변수를 선언합니다: var layouts = cells.Values.ToArray(); |
| 763 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 763 | variable-initializer | 변수의 초기값을 지정합니다: layouts = cells.Values.ToArray() |
| 764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)) |
| 764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Min(vertex => vertex.Xmm) |
| 764 | local-declaration | 지역 변수를 선언합니다: var xmin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)); |
| 764 | variable-initializer | 변수의 초기값을 지정합니다: xmin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)) |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)) |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Max(vertex => vertex.Xmm) |
| 765 | local-declaration | 지역 변수를 선언합니다: var xmax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)); |
| 765 | variable-initializer | 변수의 초기값을 지정합니다: xmax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)) |
| 766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)) |
| 766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Min(vertex => vertex.Ymm) |
| 766 | local-declaration | 지역 변수를 선언합니다: var ymin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)); |
| 766 | variable-initializer | 변수의 초기값을 지정합니다: ymin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Max(vertex => vertex.Ymm) |
| 767 | local-declaration | 지역 변수를 선언합니다: var ymax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)); |
| 767 | variable-initializer | 변수의 초기값을 지정합니다: ymax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_snapshot.GlassWidthMm) |
| 768 | local-declaration | 지역 변수를 선언합니다: var hasGlass = double.IsFinite(_snapshot.GlassWidthMm) && _snapshot.GlassWidthMm > 0 && double.IsFinite(_snapshot.GlassHeightMm) && _snapshot.GlassHeightMm > 0; |
| 768 | variable-initializer | 변수의 초기값을 지정합니다: hasGlass = double.IsFinite(_snapshot.GlassWidthMm) && _snapshot.GlassWidthMm > 0 && double.IsFinite(_snapshot.GlassHeightMm) && _snapshot.GlassHeightMm > 0 |
| 769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_snapshot.GlassHeightMm) |
| 770 | assignment | 값을 대상에 대입합니다: xmin = Math.Min(xmin, 0) |
| 770 | assignment | 값을 대상에 대입합니다: ymin = Math.Min(ymin, 0) |
| 770 | assignment | 값을 대상에 대입합니다: xmax = Math.Max(xmax, _snapshot.GlassWidthMm) |
| 770 | assignment | 값을 대상에 대입합니다: ymax = Math.Max(ymax, _snapshot.GlassHeightMm) |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(xmin, 0) |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(ymin, 0) |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(xmax, _snapshot.GlassWidthMm) |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(ymax, _snapshot.GlassHeightMm) |
| 770 | if | 조건에 따라 분기합니다: if (hasGlass) |
| 771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(xmax - xmin) |
| 771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(ymax - ymin) |
| 771 | if | 조건에 따라 분기합니다: if (!double.IsFinite(xmax - xmin) &#124;&#124; !double.IsFinite(ymax - ymin) &#124;&#124; xmax <= xmin &#124;&#124; ymax <= ymin) |
| 771 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)) |
| 772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, width - 48) |
| 772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, height - 56) |
| 772 | local-declaration | 지역 변수를 선언합니다: var scale = Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)); |
| 772 | variable-initializer | 변수의 초기값을 지정합니다: scale = Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)) |
| 773 | local-declaration | 지역 변수를 선언합니다: var ox = (width - (xmax - xmin) * scale) / 2; |
| 773 | local-declaration | 지역 변수를 선언합니다: var oy = 32 + (height - 48 - (ymax - ymin) * scale) / 2; |
| 773 | variable-initializer | 변수의 초기값을 지정합니다: ox = (width - (xmax - xmin) * scale) / 2 |
| 773 | variable-initializer | 변수의 초기값을 지정합니다: oy = 32 + (height - 48 - (ymax - ymin) * scale) / 2 |
| 776 | if | 조건에 따라 분기합니다: if (hasGlass) |
| 778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(0, 0) |
| 778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm) |
| 778 | local-declaration | 지역 변수를 선언합니다: var a = Display(0, 0); |
| 778 | local-declaration | 지역 변수를 선언합니다: var b = Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm); |
| 778 | variable-initializer | 변수의 초기값을 지정합니다: a = Display(0, 0) |
| 778 | variable-initializer | 변수의 초기값을 지정합니다: b = Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm) |
| 779 | assignment | 값을 대상에 대입합니다: _glassBounds = new Rect(a, b) |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(a, b) |
| 781 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in layouts) |
| 783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray() |
| 783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)) |
| 783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(vertex.Xmm, vertex.Ymm) |
| 783 | local-declaration | 지역 변수를 선언합니다: var corners = layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray(); |
| 783 | variable-initializer | 변수의 초기값을 지정합니다: corners = layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray() |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(corners) |
| 784 | local-declaration | 지역 변수를 선언합니다: var bounds = Bounds(corners); |
| 784 | variable-initializer | 변수의 초기값을 지정합니다: bounds = Bounds(corners) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: completeByCell.GetValueOrDefault(layout.CellNo) |
| 785 | local-declaration | 지역 변수를 선언합니다: var wholeCell = completeByCell.GetValueOrDefault(layout.CellNo) ?? []; |
| 785 | variable-initializer | 변수의 초기값을 지정합니다: wholeCell = completeByCell.GetValueOrDefault(layout.CellNo) ?? [] |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray() |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct() |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row) |
| 786 | local-declaration | 지역 변수를 선언합니다: var rows = wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray(); |
| 786 | variable-initializer | 변수의 초기값을 지정합니다: rows = wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray() |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray() |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column) |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct() |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column) |
| 787 | local-declaration | 지역 변수를 선언합니다: var columns = wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray(); |
| 787 | variable-initializer | 변수의 초기값을 지정합니다: columns = wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray() |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Add((bounds, bounds, $"CELL {layout.CellNo}" + (layout.Enabled ? "" : " · 미사용"), $"{rows.Length}행 × {columns.Length}열")) |
| 788 | conditional-expression | 조건에 따라 결과식을 선택합니다: layout.Enabled ? "" : " · 미사용" |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames.Add(corners) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Add((layout.CellNo, new Rect(bounds.Left, bounds.Top, Math.Min(bounds.Width, 170), Math.Min(19, Math.Max(4, bounds.Height * .2))), Rect.Empty)) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(bounds.Left, bounds.Top, Math.Min(bounds.Width, 170), Math.Min(19, Math.Max(4, bounds.Height * .2))) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(bounds.Width, 170) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(19, Math.Max(4, bounds.Height * .2)) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(4, bounds.Height * .2) |
| 791 | continue | 다음 반복으로 진행합니다: continue; |
| 791 | if | 조건에 따라 분기합니다: if (rows.Length == 0 &#124;&#124; columns.Length == 0) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select((key, index) => (key, index)) |
| 792 | local-declaration | 지역 변수를 선언합니다: var rowIndices = rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index); |
| 792 | variable-initializer | 변수의 초기값을 지정합니다: rowIndices = rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columns.Select((key, index) => (key, index)) |
| 793 | local-declaration | 지역 변수를 선언합니다: var columnIndices = columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index); |
| 793 | variable-initializer | 변수의 초기값을 지정합니다: columnIndices = columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scopedByCell.TryGetValue(layout.CellNo, out var cellPoints) |
| 794 | continue | 다음 반복으로 진행합니다: continue; |
| 794 | if | 조건에 따라 분기합니다: if (!scopedByCell.TryGetValue(layout.CellNo, out var cellPoints)) |
| 796 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.GroupBy(point => (point.Row, point.Column)) |
| 796 | foreach | 컬렉션 요소를 순회합니다: foreach (var bucket in wholeCell.GroupBy(point => (point.Row, point.Column))) |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray() |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal) |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo) |
| 798 | local-declaration | 지역 변수를 선언합니다: var points = bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray(); |
| 798 | variable-initializer | 변수의 초기값을 지정합니다: points = bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray() |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(points.Length)) |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(points.Length) |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)) |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)points.Length / nc) |
| 799 | local-declaration | 지역 변수를 선언합니다: var nc = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))); |
| 799 | local-declaration | 지역 변수를 선언합니다: var nr = Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)); |
| 799 | variable-initializer | 변수의 초기값을 지정합니다: nc = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 799 | variable-initializer | 변수의 초기값을 지정합니다: nr = Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)) |
| 800 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 800 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < points.Length; index++) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellPoints.TryGetValue(points[index].Key, out var point) |
| 802 | continue | 다음 반복으로 진행합니다: continue; |
| 802 | if | 조건에 따라 분기합니다: if (!cellPoints.TryGetValue(points[index].Key, out var point)) |
| 803 | local-declaration | 지역 변수를 선언합니다: var u0 = (columnIndices[point.Column] + (double)(index % nc) / nc) / columns.Length; |
| 803 | variable-initializer | 변수의 초기값을 지정합니다: u0 = (columnIndices[point.Column] + (double)(index % nc) / nc) / columns.Length |
| 804 | local-declaration | 지역 변수를 선언합니다: var u1 = (columnIndices[point.Column] + (double)(index % nc + 1) / nc) / columns.Length; |
| 804 | variable-initializer | 변수의 초기값을 지정합니다: u1 = (columnIndices[point.Column] + (double)(index % nc + 1) / nc) / columns.Length |
| 805 | local-declaration | 지역 변수를 선언합니다: var v0 = (rowIndices[point.Row] + (double)(index / nc) / nr) / rows.Length; |
| 805 | variable-initializer | 변수의 초기값을 지정합니다: v0 = (rowIndices[point.Row] + (double)(index / nc) / nr) / rows.Length |
| 806 | local-declaration | 지역 변수를 선언합니다: var v1 = (rowIndices[point.Row] + (double)(index / nc + 1) / nr) / rows.Length; |
| 806 | variable-initializer | 변수의 초기값을 지정합니다: v1 = (rowIndices[point.Row] + (double)(index / nc + 1) / nr) / rows.Length |
| 807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u0, v0) |
| 807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u1, v0) |
| 807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u1, v1) |
| 807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u0, v1) |
| 807 | local-declaration | 지역 변수를 선언합니다: var polygon = new[] { Affine(u0, v0), Affine(u1, v0), Affine(u1, v1), Affine(u0, v1) }; |
| 807 | variable-initializer | 변수의 초기값을 지정합니다: polygon = new[] { Affine(u0, v0), Affine(u1, v0), Affine(u1, v1), Affine(u0, v1) } |
| 808 | assignment | 값을 대상에 대입합니다: _overviewPolygons[point.Key] = polygon |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Add(new(point, Bounds(polygon))) |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point, Bounds(polygon)) |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(polygon) |
| 812 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildRecipeOverview"]
 N0["L752 foreach"]
 M -->|포함| N0
 N1["L754 if"]
 N0 -->|포함| N1
 N2["L758 if"]
 N0 -->|포함| N2
 N3["L760 if"]
 N0 -->|포함| N3
 N4["L762 if"]
 M -->|포함| N4
 N5["L763 if"]
 M -->|포함| N5
 N6["L770 if"]
 M -->|포함| N6
 N7["L771 if"]
 M -->|포함| N7
 N8["L776 if"]
 M -->|포함| N8
 N9["L781 foreach"]
 M -->|포함| N9
 N10["L791 if"]
 N9 -->|포함| N10
 N11["L794 if"]
 N9 -->|포함| N11
 N12["L796 foreach"]
 N9 -->|포함| N12
 N13["L800 for"]
 N12 -->|포함| N13
 N14["L802 if"]
 N13 -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Display` · L774–775

[Drilling.UI/Views/CManualInspectionMapControl.cs:774–775](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L774-L775)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:778–778](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L778-L778) | Display | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:778–778](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L778-L778) | Display | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:783–783](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L783-L783) | Display | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 774 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 774 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ox + (x - xmin) * scale, oy + (_snapshot.CellLayoutYDown ? y - ymin : ymax - y) * scale) |
| 775 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.CellLayoutYDown ? y - ymin : ymax - y |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Affine` · L795–795

[Drilling.UI/Views/CManualInspectionMapControl.cs:795–795](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L795-L795)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:807–807](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L807-L807) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:807–807](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L807-L807) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:807–807](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L807-L807) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:807–807](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L807-L807) | Affine | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Bounds` · L815–816

[Drilling.UI/Views/CManualInspectionMapControl.cs:815–816](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L815-L816)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:784–784](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L784-L784) | Bounds | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:808–808](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L808-L808) | Bounds | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1335–1335](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1335-L1335) | Bounds | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 816 | points.ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 816 | new Rect | unresolved | None |
| 816 | new Point | unresolved | None |
| 816 | values.Min | resolved | ? System.Collections.Generic.IEnumerable<Point>.Min<Point, >(System.Func<Point, >) |
| 816 | values.Min | resolved | ? System.Collections.Generic.IEnumerable<Point>.Min<Point, >(System.Func<Point, >) |
| 816 | new Point | unresolved | None |
| 816 | values.Max | resolved | ? System.Collections.Generic.IEnumerable<Point>.Max<Point, >(System.Func<Point, >) |
| 816 | values.Max | resolved | ? System.Collections.Generic.IEnumerable<Point>.Max<Point, >(System.Func<Point, >) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToArray() |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(new Point(values.Min(point => point.X), values.Min(point => point.Y)), new Point(values.Max(point => point.X), values.Max(point => point.Y))) |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(values.Min(point => point.X), values.Min(point => point.Y)) |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Min(point => point.X) |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Min(point => point.Y) |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(values.Max(point => point.X), values.Max(point => point.Y)) |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Max(point => point.X) |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Max(point => point.Y) |
| 816 | local-declaration | 지역 변수를 선언합니다: var values = points.ToArray(); |
| 816 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(new Point(values.Min(point => point.X), values.Min(point => point.Y)), new Point(values.Max(point => point.X), values.Max(point => point.Y))); |
| 816 | variable-initializer | 변수의 초기값을 지정합니다: values = points.ToArray() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnRender` · L818–1022

[Drilling.UI/Views/CManualInspectionMapControl.cs:818–1022](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L818-L1022)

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
| 820 | base.OnRender | unresolved | None |
| 821 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:387 |
| 821 | _hits.Clear | resolved | void System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)>.Clear() |
| 821 | _hitBuckets.Clear | resolved | void System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.Clear() |
| 821 | _hitPolygons.Clear | resolved | void System.Collections.Generic.List<Point[]?>.Clear() |
| 821 | _hitByKey.Clear | resolved | void System.Collections.Generic.Dictionary<string, int>.Clear() |
| 822 | context.DrawRectangle | unresolved | None |
| 822 | new Rect | unresolved | None |
| 823 | context.PushClip | unresolved | None |
| 823 | new RectangleGeometry | unresolved | None |
| 823 | new Rect | unresolved | None |
| 824 | new Rect | unresolved | None |
| 826 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 829 | new Dictionary<(Brush Brush, double Width), Pen> | resolved | System.Collections.Generic.Dictionary<(Brush Brush, double Width), Pen>.Dictionary() |
| 840 | OutlinePen | resolved | Pen OutlinePen(Brush, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:830 |
| 841 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 844 | new Point | unresolved | None |
| 845 | Math.Max | candidate | OverloadResolutionFailure |
| 846 | context.DrawRectangle | unresolved | None |
| 846 | new Pen | unresolved | None |
| 846 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1298 |
| 850 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1298 |
| 851 | r.IntersectsWith | unresolved | None |
| 854 | DrawPolygon | candidate | OverloadResolutionFailure |
| 854 | _overviewFrames[frameIndex].Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 854 | _overviewFrames[frameIndex].Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 854 | new Pen | unresolved | None |
| 855 | context.DrawRoundedRectangle | unresolved | None |
| 855 | new Pen | unresolved | None |
| 864 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 864 | new Point | unresolved | None |
| 865 | Math.Max | candidate | OverloadResolutionFailure |
| 866 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 867 | new Point | unresolved | None |
| 870 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1298 |
| 871 | context.DrawRoundedRectangle | unresolved | None |
| 871 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 871 | new Pen | unresolved | None |
| 872 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 872 | new Point | unresolved | None |
| 877 | CompactFrameTitle | resolved | string Drilling.UI.Views.CManualInspectionMapControl.CompactFrameTitle(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1074 |
| 878 | compactTitle.Sum | resolved | double System.Collections.Generic.IEnumerable<char>.Sum<char>(System.Func<char, double>) |
| 879 | Math.Clamp | candidate | OverloadResolutionFailure |
| 879 | Math.Max | resolved | double System.Math.Max(double, double) |
| 880 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 881 | new Point | unresolved | None |
| 882 | Math.Max | candidate | OverloadResolutionFailure |
| 886 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 891 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 892 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1298 |
| 893 | r.IntersectsWith | unresolved | None |
| 894 | _pointByKey.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.GetValueOrDefault<string, Drilling.UI.Views.CManualInspectionUiPoint>(string) |
| 897 | _overviewPolygons.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Point[]>.TryGetValue(string, out Point[]) |
| 897 | AxisAligned | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1338 |
| 898 | sourcePolygon.Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 898 | sourcePolygon.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 899 | Math.Min | candidate | OverloadResolutionFailure |
| 900 | Math.Min | candidate | OverloadResolutionFailure |
| 901 | _inspectionTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 902 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 905 | Math.Min | candidate | OverloadResolutionFailure |
| 906 | new Rect | unresolved | None |
| 906 | Math.Max | candidate | OverloadResolutionFailure |
| 906 | Math.Max | candidate | OverloadResolutionFailure |
| 907 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 909 | TileTextBrush | resolved | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) · Drilling.UI/Views/CManualInspectionMapControl.cs:1351 |
| 912 | InsetPolygon | candidate | OverloadResolutionFailure |
| 914 | DrawPolygon | candidate | OverloadResolutionFailure |
| 914 | context.PushClip | unresolved | None |
| 914 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1325 |
| 915 | context.DrawRectangle | unresolved | None |
| 920 | Math.Min | candidate | OverloadResolutionFailure |
| 920 | OutlinePen | resolved | Pen OutlinePen(Brush, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:830 |
| 921 | context.DrawLine | unresolved | None |
| 921 | new | unresolved | None |
| 921 | new | unresolved | None |
| 922 | context.DrawLine | unresolved | None |
| 922 | new | unresolved | None |
| 922 | new | unresolved | None |
| 930 | SelectionOutlineMetrics | candidate | OverloadResolutionFailure |
| 931 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1299 |
| 937 | DrawPolygon | candidate | OverloadResolutionFailure |
| 937 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1317 |
| 939 | context.DrawRectangle | unresolved | None |
| 943 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1317 |
| 944 | DrawPolygon | candidate | OverloadResolutionFailure |
| 944 | OutlinePen | resolved | Pen OutlinePen(Brush, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:830 |
| 945 | DrawPolygon | candidate | OverloadResolutionFailure |
| 945 | OutlinePen | resolved | Pen OutlinePen(Brush, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:830 |
| 949 | context.DrawRectangle | unresolved | None |
| 949 | OutlinePen | resolved | Pen OutlinePen(Brush, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:830 |
| 950 | context.DrawRectangle | unresolved | None |
| 950 | OutlinePen | resolved | Pen OutlinePen(Brush, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:830 |
| 957 | DrawPolygon | candidate | OverloadResolutionFailure |
| 957 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1317 |
| 957 | new Pen | unresolved | None |
| 958 | DrawPolygon | candidate | OverloadResolutionFailure |
| 958 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1317 |
| 958 | new Pen | unresolved | None |
| 958 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 960 | context.DrawRectangle | unresolved | None |
| 960 | new Pen | unresolved | None |
| 960 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1299 |
| 960 | context.DrawRectangle | unresolved | None |
| 960 | new Pen | unresolved | None |
| 960 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 960 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1299 |
| 965 | DrawTileValues | resolved | void Drilling.UI.Views.CManualInspectionMapControl.DrawTileValues(DrawingContext, Drilling.UI.Views.CManualInspectionUiPoint, Rect, Brush, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1078 |
| 977 | Math.Max | candidate | OverloadResolutionFailure |
| 977 | Math.Min | candidate | OverloadResolutionFailure |
| 978 | polygon.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 979 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 979 | new Point | unresolved | None |
| 979 | Math.Max | candidate | OverloadResolutionFailure |
| 980 | Math.Clamp | candidate | OverloadResolutionFailure |
| 983 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 983 | new Point | unresolved | None |
| 984 | context.Pop | unresolved | None |
| 985 | AddHit | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AddHit(Drilling.UI.Views.CManualInspectionUiPoint, Rect, Rect, Point[]?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1358 |
| 989 | BuildCellLabels | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildCellLabels(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1149 |
| 994 | context.PushClip | unresolved | None |
| 994 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1325 |
| 996 | new Point | unresolved | None |
| 997 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 997 | new Vector | unresolved | None |
| 998 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 1000 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1001 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 1003 | context.Pop | unresolved | None |
| 1008 | context.DrawRoundedRectangle | unresolved | None |
| 1008 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 1008 | new Pen | unresolved | None |
| 1009 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1009 | new Point | unresolved | None |
| 1012 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1012 | new Point | unresolved | None |
| 1013 | DrawMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.DrawMeasurementBlink(DrawingContext, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1271 |
| 1014 | RedrawSelectionOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:1035 |
| 1015 | context.DrawDrawing | unresolved | None |
| 1016 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:1024 |
| 1017 | context.DrawDrawing | unresolved | None |
| 1018 | context.Pop | unresolved | None |
| 1020 | context.DrawRectangle | unresolved | None |
| 1020 | new Pen | unresolved | None |
| 1020 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 1021 | new Rect | unresolved | None |
| 1021 | Math.Max | candidate | OverloadResolutionFailure |
| 1021 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 820 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnRender(context) |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Clear() |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.Clear() |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitPolygons.Clear() |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.Clear() |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(Background ?? Brushes.Transparent, null, new Rect(0, 0, ActualWidth, ActualHeight)) |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(new RectangleGeometry(new Rect(0, 0, ActualWidth, ActualHeight))) |
| 823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RectangleGeometry(new Rect(0, 0, ActualWidth, ActualHeight)) |
| 823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 824 | local-declaration | 지역 변수를 선언합니다: var viewport = new Rect(0, 0, ActualWidth, ActualHeight); |
| 824 | variable-initializer | 변수의 초기값을 지정합니다: viewport = new Rect(0, 0, ActualWidth, ActualHeight) |
| 825 | local-declaration | 지역 변수를 선언합니다: var line = BorderBrush ?? Brushes.Gray; |
| 825 | variable-initializer | 변수의 초기값을 지정합니다: line = BorderBrush ?? Brushes.Gray |
| 826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 826 | local-declaration | 지역 변수를 선언합니다: var accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue); |
| 826 | variable-initializer | 변수의 초기값을 지정합니다: accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<(Brush Brush, double Width), Pen>() |
| 829 | local-declaration | 지역 변수를 선언합니다: var outlinePens = new Dictionary<(Brush Brush, double Width), Pen>(); |
| 829 | variable-initializer | 변수의 초기값을 지정합니다: outlinePens = new Dictionary<(Brush Brush, double Width), Pen>() |
| 840 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OutlinePen(accent, .8) |
| 840 | local-declaration | 지역 변수를 선언합니다: var compactInspectionPen = OutlinePen(accent, .8); |
| 840 | variable-initializer | 변수의 초기값을 지정합니다: compactInspectionPen = OutlinePen(accent, .8) |
| 841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, _hasRecipeLayout ? "전체 CELL · 레시피 실제 배치 / 타일은 논리 측정 격자 / 이동은 원래 계획 좌표 사용" : _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정… |
| 841 | if | 조건에 따라 분기합니다: if (ShowMapDescription && _frames.Count > 0) |
| 842 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasRecipeLayout ? "전체 CELL · 레시피 실제 배치 / 타일은 논리 측정 격자 / 이동은 원래 계획 좌표 사용" : _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 843 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(12, 2) |
| 844 | conditional-expression | 조건에 따라 결과식을 선택합니다: _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualWidth - (_allCellsButton.IsEmpty ? 24 : 112)) |
| 845 | conditional-expression | 조건에 따라 결과식을 선택합니다: _allCellsButton.IsEmpty ? 24 : 112 |
| 846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(line, 1), Screen(_glassBounds)) |
| 846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, 1) |
| 846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_glassBounds) |
| 846 | if | 조건에 따라 분기합니다: if (!_glassBounds.IsEmpty) |
| 847 | variable-initializer | 변수의 초기값을 지정합니다: frameIndex = 0 |
| 847 | for | 초기화·조건·증감이 있는 반복입니다: for (var frameIndex = 0; frameIndex < _frames.Count; frameIndex++) |
| 849 | local-declaration | 지역 변수를 선언합니다: var frame = _frames[frameIndex]; |
| 849 | variable-initializer | 변수의 초기값을 지정합니다: frame = _frames[frameIndex] |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(frame.Bounds) |
| 850 | local-declaration | 지역 변수를 선언합니다: var r = Screen(frame.Bounds); |
| 850 | variable-initializer | 변수의 초기값을 지정합니다: r = Screen(frame.Bounds) |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.IntersectsWith(viewport) |
| 851 | continue | 다음 반복으로 진행합니다: continue; |
| 851 | if | 조건에 따라 분기합니다: if (!r.IntersectsWith(viewport)) |
| 852 | if | 조건에 따라 분기합니다: if (r.Width > 25 && r.Height > 22) |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, _overviewFrames[frameIndex].Select(Screen).ToArray(), null, new Pen(line, 1)) |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[frameIndex].Select(Screen).ToArray() |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[frameIndex].Select(Screen) |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, 1) |
| 854 | if | 조건에 따라 분기합니다: if (_hasRecipeLayout) |
| 855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRoundedRectangle(null, new Pen(line, .7), r, 5, 5) |
| 855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, .7) |
| 855 | else | 앞 조건이 거짓인 경로입니다: else |
| 857 | if | 조건에 따라 분기합니다: if (!_hasRecipeLayout && r.Height > 28 && r.Width > 32) |
| 859 | local-declaration | 지역 변수를 선언합니다: var all = _cellHeaders[frameIndex].AllCells; |
| 859 | variable-initializer | 변수의 초기값을 지정합니다: all = _cellHeaders[frameIndex].AllCells |
| 860 | local-declaration | 지역 변수를 선언합니다: var fullTitle = r.Width > 95 && r.Height > 48; |
| 860 | variable-initializer | 변수의 초기값을 지정합니다: fullTitle = r.Width > 95 && r.Height > 48 |
| 861 | if | 조건에 따라 분기합니다: if (fullTitle) |
| 863 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 195 : 245 |
| 863 | local-declaration | 지역 변수를 선언합니다: var extents = r.Width > (all.IsEmpty ? 195 : 245); |
| 863 | variable-initializer | 변수의 초기값을 지정합니다: extents = r.Width > (all.IsEmpty ? 195 : 245) |
| 864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Left + 6, r.Top + 2) |
| 864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, frame.Title, new Point(r.Left + 6, r.Top + 2), 11, Foreground, true, Math.Max(1, r.Width - (all.IsEmpty ? 12 : extents ? 164 : 88)), singleLine: true) |
| 865 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, r.Width - (all.IsEmpty ? 12 : extents ? 164 : 88)) |
| 865 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 12 : extents ? 164 : 88 |
| 865 | conditional-expression | 조건에 따라 결과식을 선택합니다: extents ? 164 : 88 |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, frame.Extents, new Point(r.Right - (all.IsEmpty ? 94 : 154), r.Top + 3), 9, Foreground, false, all.IsEmpty ? 88 : 68, singleLine: true) |
| 866 | if | 조건에 따라 분기합니다: if (extents) |
| 867 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Right - (all.IsEmpty ? 94 : 154), r.Top + 3) |
| 867 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 94 : 154 |
| 867 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 88 : 68 |
| 868 | if | 조건에 따라 분기합니다: if (!all.IsEmpty) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(all) |
| 870 | local-declaration | 지역 변수를 선언합니다: var button = Screen(all); |
| 870 | variable-initializer | 변수의 초기값을 지정합니다: button = Screen(all) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRoundedRectangle(CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent), new Pen(accent, .8), button, 3, 3) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, .8) |
| 872 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "전체 Cell", new Point(button.Left + 6, button.Top + 1), 10, Foreground, true, button.Width - 8, singleLine: true) |
| 872 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(button.Left + 6, button.Top + 1) |
| 875 | else | 앞 조건이 거짓인 경로입니다: else |
| 877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompactFrameTitle(frame.Title) |
| 877 | local-declaration | 지역 변수를 선언합니다: var compactTitle = CompactFrameTitle(frame.Title); |
| 877 | variable-initializer | 변수의 초기값을 지정합니다: compactTitle = CompactFrameTitle(frame.Title) |
| 878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: compactTitle.Sum(character => character > 127 ? 1d : .58d) |
| 878 | conditional-expression | 조건에 따라 결과식을 선택합니다: character > 127 ? 1d : .58d |
| 878 | local-declaration | 지역 변수를 선언합니다: var textUnits = compactTitle.Sum(character => character > 127 ? 1d : .58d); |
| 878 | variable-initializer | 변수의 초기값을 지정합니다: textUnits = compactTitle.Sum(character => character > 127 ? 1d : .58d) |
| 879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5) |
| 879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, textUnits) |
| 879 | local-declaration | 지역 변수를 선언합니다: var fontSize = Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5); |
| 879 | variable-initializer | 변수의 초기값을 지정합니다: fontSize = Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5) |
| 880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, compactTitle, new Point(r.Left + 3, r.Top + 1), fontSize, Foreground, true, Math.Max(1, r.Width - 6), singleLine: true) |
| 881 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Left + 3, r.Top + 1) |
| 882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, r.Width - 6) |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_visible, _all) |
| 886 | local-declaration | 지역 변수를 선언합니다: var allVisible = ReferenceEquals(_visible, _all); |
| 886 | variable-initializer | 변수의 초기값을 지정합니다: allVisible = ReferenceEquals(_visible, _all) |
| 887 | local-declaration | 지역 변수를 선언합니다: Brush? lastFill = null; |
| 887 | variable-initializer | 변수의 초기값을 지정합니다: lastFill = null |
| 888 | local-declaration | 지역 변수를 선언합니다: Brush textBrush = Brushes.Black; |
| 888 | variable-initializer | 변수의 초기값을 지정합니다: textBrush = Brushes.Black |
| 889 | foreach | 컬렉션 요소를 순회합니다: foreach (var slot in _slots) |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(slot.Point.Key) |
| 891 | continue | 다음 반복으로 진행합니다: continue; |
| 891 | if | 조건에 따라 분기합니다: if (!allVisible && !_visibleKeys.Contains(slot.Point.Key)) |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 892 | local-declaration | 지역 변수를 선언합니다: var r = Screen(slot.Bounds); |
| 892 | variable-initializer | 변수의 초기값을 지정합니다: r = Screen(slot.Bounds) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.IntersectsWith(viewport) |
| 893 | continue | 다음 반복으로 진행합니다: continue; |
| 893 | if | 조건에 따라 분기합니다: if (!r.IntersectsWith(viewport)) |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.GetValueOrDefault(slot.Point.Key) |
| 894 | conditional-expression | 조건에 따라 결과식을 선택합니다: _slotsMatchPoints ? slot.Point : _pointByKey.GetValueOrDefault(slot.Point.Key) ?? slot.Point |
| 894 | local-declaration | 지역 변수를 선언합니다: var p = _slotsMatchPoints ? slot.Point : _pointByKey.GetValueOrDefault(slot.Point.Key) ?? slot.Point; |
| 894 | variable-initializer | 변수의 초기값을 지정합니다: p = _slotsMatchPoints ? slot.Point : _pointByKey.GetValueOrDefault(slot.Point.Key) ?? slot.Point |
| 897 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) |
| 897 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisAligned(sourcePolygon) |
| 897 | conditional-expression | 조건에 따라 결과식을 선택합니다: _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null |
| 897 | local-declaration | 지역 변수를 선언합니다: var polygon = _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null; |
| 897 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourcePolygon.Select(Screen).ToArray() |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourcePolygon.Select(Screen) |
| 899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(r.Width, r.Height) |
| 899 | local-declaration | 지역 변수를 선언합니다: var minimum = Math.Min(r.Width, r.Height); |
| 899 | variable-initializer | 변수의 초기값을 지정합니다: minimum = Math.Min(r.Width, r.Height) |
| 900 | assignment | 값을 대상에 대입합니다: minimum = Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 900 | if | 조건에 따라 분기합니다: if (polygon is not null) |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionTargets.Contains(p.Key) |
| 901 | local-declaration | 지역 변수를 선언합니다: var inspectionTarget = _inspectionTargets.Contains(p.Key); |
| 901 | variable-initializer | 변수의 초기값을 지정합니다: inspectionTarget = _inspectionTargets.Contains(p.Key) |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot) |
| 902 | local-declaration | 지역 변수를 선언합니다: var brush = CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot); |
| 902 | variable-initializer | 변수의 초기값을 지정합니다: brush = CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot) |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.5, minimum * .04) |
| 905 | local-declaration | 지역 변수를 선언합니다: var gap = Math.Min(1.5, minimum * .04); |
| 905 | variable-initializer | 변수의 초기값을 지정합니다: gap = Math.Min(1.5, minimum * .04) |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)) |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.001, r.Width - gap) |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.001, r.Height - gap) |
| 906 | local-declaration | 지역 변수를 선언합니다: var tile = new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)); |
| 906 | variable-initializer | 변수의 초기값을 지정합니다: tile = new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)) |
| 907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(lastFill, brush) |
| 907 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(lastFill, brush)) |
| 909 | assignment | 값을 대상에 대입합니다: textBrush = TileTextBrush(brush) |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TileTextBrush(brush) |
| 910 | assignment | 값을 대상에 대입합니다: lastFill = brush |
| 912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(polygon, gap / 2) |
| 912 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? null : InsetPolygon(polygon, gap / 2) |
| 912 | local-declaration | 지역 변수를 선언합니다: Point[]? filledPolygon = polygon is null ? null : InsetPolygon(polygon, gap / 2); |
| 912 | variable-initializer | 변수의 초기값을 지정합니다: filledPolygon = polygon is null ? null : InsetPolygon(polygon, gap / 2) |
| 913 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, filledPolygon, brush, null) |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(PolygonGeometry(filledPolygon)) |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PolygonGeometry(filledPolygon) |
| 915 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(brush, null, tile) |
| 915 | else | 앞 조건이 거짓인 경로입니다: else |
| 916 | if | 조건에 따라 분기합니다: if (p.IsMasked) |
| 918 | if | 조건에 따라 분기합니다: if (minimum > 4) |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(5, minimum * .2) |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OutlinePen(textBrush, minimum > 12 ? 1.1 : .6) |
| 920 | conditional-expression | 조건에 따라 결과식을 선택합니다: minimum > 12 ? 1.1 : .6 |
| 920 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(5, minimum * .2); |
| 920 | local-declaration | 지역 변수를 선언합니다: var pen = OutlinePen(textBrush, minimum > 12 ? 1.1 : .6); |
| 920 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(5, minimum * .2) |
| 920 | variable-initializer | 변수의 초기값을 지정합니다: pen = OutlinePen(textBrush, minimum > 12 ? 1.1 : .6) |
| 921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new(tile.Left + inset, tile.Top + inset), new(tile.Right - inset, tile.Bottom - inset)) |
| 921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Left + inset, tile.Top + inset) |
| 921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Right - inset, tile.Bottom - inset) |
| 922 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new(tile.Right - inset, tile.Top + inset), new(tile.Left + inset, tile.Bottom - inset)) |
| 922 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Right - inset, tile.Top + inset) |
| 922 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Left + inset, tile.Bottom - inset) |
| 925 | if | 조건에 따라 분기합니다: if (inspectionTarget) |
| 930 | assignment | 값을 대상에 대입합니다: var (outlineInset, outerThickness, accentThickness) = SelectionOutlineMetrics(minimum, true) |
| 930 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectionOutlineMetrics(minimum, true) |
| 931 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(tile, outlineInset) |
| 931 | local-declaration | 지역 변수를 선언합니다: var outline = Inset(tile, outlineInset); |
| 931 | variable-initializer | 변수의 초기값을 지정합니다: outline = Inset(tile, outlineInset) |
| 934 | if | 조건에 따라 분기합니다: if (minimum <= 5) |
| 936 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, InsetPolygon(filledPolygon, outlineInset), null, compactInspectionPen) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, outlineInset) |
| 938 | else | 앞 조건이 거짓인 경로입니다: else |
| 939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, compactInspectionPen, outline) |
| 941 | else | 앞 조건이 거짓인 경로입니다: else |
| 941 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, outlineInset) |
| 943 | local-declaration | 지역 변수를 선언합니다: var outlinePolygon = InsetPolygon(filledPolygon, outlineInset); |
| 943 | variable-initializer | 변수의 초기값을 지정합니다: outlinePolygon = InsetPolygon(filledPolygon, outlineInset) |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outlinePolygon, null, OutlinePen(textBrush, outerThickness)) |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OutlinePen(textBrush, outerThickness) |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outlinePolygon, null, OutlinePen(accent, accentThickness)) |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OutlinePen(accent, accentThickness) |
| 947 | else | 앞 조건이 거짓인 경로입니다: else |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, OutlinePen(textBrush, outerThickness), outline) |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OutlinePen(textBrush, outerThickness) |
| 950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, OutlinePen(accent, accentThickness), outline) |
| 950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OutlinePen(accent, accentThickness) |
| 953 | if | 조건에 따라 분기합니다: if (p.Key == _representative && minimum > 12) |
| 955 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, InsetPolygon(filledPolygon, 3), null, new Pen(textBrush, 3.8)) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, 3) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, 3.8) |
| 958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, InsetPolygon(filledPolygon, 3), null, new Pen(CManualInspectionDrawing.Color("#D18B00"), 2)) |
| 958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, 3) |
| 958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Color("#D18B00"), 2) |
| 958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#D18B00") |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(textBrush, 3.8), Inset(tile, 3)) |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, 3.8) |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(tile, 3) |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(CManualInspectionDrawing.Color("#D18B00"), 2), Inset(tile, 3)) |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Color("#D18B00"), 2) |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#D18B00") |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(tile, 3) |
| 960 | else | 앞 조건이 거짓인 경로입니다: else |
| 962 | local-declaration | 지역 변수를 선언합니다: var showValues = ShowTileValues &#124;&#124; (ShowMeasuredTileValues && p.HasMeasurementHistory); |
| 962 | variable-initializer | 변수의 초기값을 지정합니다: showValues = ShowTileValues &#124;&#124; (ShowMeasuredTileValues && p.HasMeasurementHistory) |
| 963 | if | 조건에 따라 분기합니다: if (showValues && r.Width > 18 && r.Height > 15 && (polygon is null &#124;&#124; minimum > 15)) |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawTileValues(context, p, tile, textBrush, false) |
| 967 | else | 앞 조건이 거짓인 경로입니다: else |
| 967 | if | 조건에 따라 분기합니다: if (ShowTileValues && r.Width > 28 && r.Height > 18 && (polygon is null &#124;&#124; minimum > 18)) |
| 971 | conditional-expression | 조건에 따라 결과식을 선택합니다: _colorMode == "applied" ? p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" : p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsM |
| 971 | local-declaration | 지역 변수를 선언합니다: var state = _colorMode == "applied" ? p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" : p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ?  |
| 971 | variable-initializer | 변수의 초기값을 지정합니다: state = _colorMode == "applied" ? p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" : p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" |
| 972 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" |
| 972 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.HasAppliedOffset ? "" : "값 없음" |
| 973 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 973 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 973 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 974 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 974 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 975 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Width > 115 ? $" / B{p.BeamNo}" : "" |
| 975 | local-declaration | 지역 변수를 선언합니다: var label = "S" + p.ShotNo + (r.Width > 115 ? $" / B{p.BeamNo}" : "") + (r.Width > 75 && state.Length > 0 ? " · " + state : ""); |
| 975 | variable-initializer | 변수의 초기값을 지정합니다: label = "S" + p.ShotNo + (r.Width > 115 ? $" / B{p.BeamNo}" : "") + (r.Width > 75 && state.Length > 0 ? " · " + state : "") |
| 976 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Width > 75 && state.Length > 0 ? " · " + state : "" |
| 977 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7)) |
| 977 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(tile.Width - 10, minimum * .7) |
| 977 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7) |
| 977 | local-declaration | 지역 변수를 선언합니다: var textWidth = Math.Max(1, polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7)); |
| 977 | variable-initializer | 변수의 초기값을 지정합니다: textWidth = Math.Max(1, polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7)) |
| 978 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: polygon.Average(point => point.X) |
| 978 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? tile.Left + 5 : polygon.Average(point => point.X) - textWidth / 2 |
| 978 | local-declaration | 지역 변수를 선언합니다: var textX = polygon is null ? tile.Left + 5 : polygon.Average(point => point.X) - textWidth / 2; |
| 978 | variable-initializer | 변수의 초기값을 지정합니다: textX = polygon is null ? tile.Left + 5 : polygon.Average(point => point.X) - textWidth / 2 |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(textX, tile.Top + Math.Max(2, tile.Height / 2 - 7)) |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, tile.Height / 2 - 7) |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, label, new Point(textX, tile.Top + Math.Max(2, tile.Height / 2 - 7)), Math.Clamp(tile.Height / 3.3, 9, 12), textBrush, false, textWidth, singleLine: true) |
| 980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(tile.Height / 3.3, 9, 12) |
| 982 | else | 앞 조건이 거짓인 경로입니다: else |
| 982 | if | 조건에 따라 분기합니다: if (ShowTileValues && minimum > 12 && r.Width > 18 && p.WorkingJudge == "NG") |
| 983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "NG", new Point(tile.Left + 2, tile.Top + 1), 9, textBrush, true) |
| 983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(tile.Left + 2, tile.Top + 1) |
| 984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 984 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 985 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddHit(p, r, viewport, polygon) |
| 987 | if | 조건에 따라 분기합니다: if (_showCellOverview) |
| 989 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCellLabels(viewport) |
| 990 | foreach | 컬렉션 요소를 순회합니다: foreach (var label in _cellLabels) |
| 994 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(PolygonGeometry(polygon)) |
| 994 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PolygonGeometry(polygon) |
| 994 | if | 조건에 따라 분기합니다: if (label.CellPolygon is { } polygon) |
| 995 | local-declaration | 지역 변수를 선언합니다: var pad = label.FontSize * .16; |
| 995 | variable-initializer | 변수의 초기값을 지정합니다: pad = label.FontSize * .16 |
| 996 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(label.Bounds.Left + pad, label.Bounds.Top) |
| 996 | local-declaration | 지역 변수를 선언합니다: var origin = new Point(label.Bounds.Left + pad, label.Bounds.Top); |
| 996 | variable-initializer | 변수의 초기값을 지정합니다: origin = new Point(label.Bounds.Left + pad, label.Bounds.Top) |
| 997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(label.FontSize * .04, label.FontSize * .04) |
| 997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, label.Text, origin + new Vector(label.FontSize * .04, label.FontSize * .04), label.FontSize, CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brus… |
| 998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent) |
| 1000 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, label.Text, origin, label.FontSize, label.Enabled ? Foreground : CManualInspectionDrawing.Resource(this, "TextSecondaryBrush", Foreground ?? Brushes.Gray), true, label.Bounds.… |
| 1001 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "TextSecondaryBrush", Foreground ?? Brushes.Gray) |
| 1001 | conditional-expression | 조건에 따라 결과식을 선택합니다: label.Enabled ? Foreground : CManualInspectionDrawing.Resource(this, "TextSecondaryBrush", Foreground ?? Brushes.Gray) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 1003 | if | 조건에 따라 분기합니다: if (label.CellPolygon is not null) |
| 1006 | if | 조건에 따라 분기합니다: if (!_allCellsButton.IsEmpty) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRoundedRectangle(CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent), new Pen(accent, .8), _allCellsButton, 3, 3) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, .8) |
| 1009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "전체 Cell", new Point(_allCellsButton.Left + 9, _allCellsButton.Top + 1), 10, Foreground, true, 67, singleLine: true) |
| 1009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(_allCellsButton.Left + 9, _allCellsButton.Top + 1) |
| 1011 | if | 조건에 따라 분기합니다: if (_slots.Count == 0 && !_showCellOverview) |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "표시할 위치가 없습니다. 현재 Recipe를 불러오거나 필터를 바꾸세요.", new Point(18, 30), 13, Foreground) |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(18, 30) |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawMeasurementBlink(context, viewport) |
| 1014 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawSelectionOverlay() |
| 1015 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawDrawing(_selectionOverlay) |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawDrawing(_pointerOverlay) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 1019 | if | 조건에 따라 분기합니다: if (IsKeyboardFocusWithin) |
| 1020 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), 2) |
| 1020 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 1020 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), 2), new Rect(1, 1, Math.Max(1, ActualWidth - 2), Math.Max(1, ActualHeight - 2))) |
| 1021 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(1, 1, Math.Max(1, ActualWidth - 2), Math.Max(1, ActualHeight - 2)) |
| 1021 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualWidth - 2) |
| 1021 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualHeight - 2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnRender"]
 N0["L841 if"]
 M -->|포함| N0
 N1["L846 if"]
 M -->|포함| N1
 N2["L847 for"]
 M -->|포함| N2
 N3["L851 if"]
 N2 -->|포함| N3
 N4["L852 if"]
 N2 -->|포함| N4
 N5["L854 if"]
 N4 -->|포함| N5
 N6["L855 else"]
 N5 -->|포함| N6
 N7["L857 if"]
 N2 -->|포함| N7
 N8["L861 if"]
 N7 -->|포함| N8
 N9["L866 if"]
 N8 -->|포함| N9
 N10["L868 if"]
 N8 -->|포함| N10
 N11["L875 else"]
 N8 -->|포함| N11
 N12["L889 foreach"]
 M -->|포함| N12
 N13["L891 if"]
 N12 -->|포함| N13
 N14["L893 if"]
 N12 -->|포함| N14
 N15["L900 if"]
 N12 -->|포함| N15
 N16["L907 if"]
 N12 -->|포함| N16
 N17["L913 if"]
 N12 -->|포함| N17
 N18["L915 else"]
 N17 -->|포함| N18
 N19["L916 if"]
 N12 -->|포함| N19
 N20["L918 if"]
 N19 -->|포함| N20
 N21["L925 if"]
 N12 -->|포함| N21
 N22["L934 if"]
 N21 -->|포함| N22
 N23["L936 if"]
 N22 -->|포함| N23
 N24["L938 else"]
 N23 -->|포함| N24
 N25["L941 else"]
 N22 -->|포함| N25
 N26["L941 if"]
 N22 -->|포함| N26
 N27["L947 else"]
 N25 -->|포함| N27
 N28["L953 if"]
 N12 -->|포함| N28
 N29["L955 if"]
 N28 -->|포함| N29
 N30["L960 else"]
 N29 -->|포함| N30
 N31["L963 if"]
 N12 -->|포함| N31
 N32["L967 else"]
 N31 -->|포함| N32
 N33["L967 if"]
 N31 -->|포함| N33
 N34["L982 else"]
 N32 -->|포함| N34
 N35["L982 if"]
 N32 -->|포함| N35
 N36["L984 if"]
 N12 -->|포함| N36
 N37["L987 if"]
 M -->|포함| N37
 N38["L990 foreach"]
 N37 -->|포함| N38
 N39["L994 if"]
 N38 -->|포함| N39
 N40["L1003 if"]
 N38 -->|포함| N40
 N41["L1006 if"]
 M -->|포함| N41
 N42["L1011 if"]
 M -->|포함| N42
 N43["L1019 if"]
 M -->|포함| N43
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `OutlinePen` · L830–839

[Drilling.UI/Views/CManualInspectionMapControl.cs:830–839](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L830-L839)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Pen OutlinePen(Brush, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Pen |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| brush | Brush | None | False /  |
| width | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:840–840](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L840-L840) | OutlinePen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:920–920](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L920-L920) | OutlinePen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:944–944](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L944-L944) | OutlinePen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:945–945](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L945-L945) | OutlinePen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:949–949](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L949-L949) | OutlinePen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:950–950](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L950-L950) | OutlinePen | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 832 | outlinePens.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(Brush Brush, double Width), Pen>.TryGetValue((Brush Brush, double Width), out Pen) |
| 834 | new Pen | unresolved | None |
| 835 | pen.Freeze | unresolved | None |
| 836 | outlinePens.Add | resolved | void System.Collections.Generic.Dictionary<(Brush Brush, double Width), Pen>.Add((Brush Brush, double Width), Pen) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outlinePens.TryGetValue((brush, width), out var pen) |
| 832 | if | 조건에 따라 분기합니다: if (!outlinePens.TryGetValue((brush, width), out var pen)) |
| 834 | assignment | 값을 대상에 대입합니다: pen = new Pen(brush, width) |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(brush, width) |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pen.Freeze() |
| 835 | if | 조건에 따라 분기합니다: if (brush.IsFrozen) |
| 836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outlinePens.Add((brush, width), pen) |
| 838 | return | 호출자에게 값 또는 제어를 반환합니다: return pen; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OutlinePen"]
 N0["L832 if"]
 M -->|포함| N0
 N1["L835 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RedrawPointerOverlay` · L1024–1033

[Drilling.UI/Views/CManualInspectionMapControl.cs:1024–1033](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1024-L1033)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:340–340](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L340-L340) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1016–1016](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1016-L1016) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1524–1524](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1524-L1524) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1531–1531](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1531-L1531) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1574–1574](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1574-L1574) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1608–1608](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1608-L1608) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1627–1627](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1627-L1627) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1855–1855](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1855-L1855) | RedrawPointerOverlay | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1027 | _pointerOverlay.Open | unresolved | None |
| 1028 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 1029 | _hitByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, int>.TryGetValue(string, out int) |
| 1030 | DrawHitOutline | candidate | OverloadResolutionFailure |
| 1030 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1030 | _inspectionTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1032 | context.DrawRectangle | unresolved | None |
| 1032 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1032 | new Pen | unresolved | None |
| 1032 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1027 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointerOverlay.Open() |
| 1027 | using-declaration | 정리할 자원을 선언합니다: using var context = _pointerOverlay.Open(); |
| 1027 | variable-initializer | 변수의 초기값을 지정합니다: context = _pointerOverlay.Open() |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 1028 | local-declaration | 지역 변수를 선언합니다: var accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue); |
| 1028 | variable-initializer | 변수의 초기값을 지정합니다: accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 1029 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.TryGetValue(key, out var index) |
| 1029 | if | 조건에 따라 분기합니다: if (_hoverKey is { } key && _hitByKey.TryGetValue(key, out var index)) |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawHitOutline(context, index, accent, _selected.Contains(key) &#124;&#124; _inspectionTargets.Contains(key), false) |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(key) |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionTargets.Contains(key) |
| 1031 | if | 조건에 따라 분기합니다: if (_gesture && !_panning && _moved) |
| 1032 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(CManualInspectionDrawing.Color("#223F83B5"), new Pen(accent, 1), new Rect(_start, _last)) |
| 1032 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#223F83B5") |
| 1032 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, 1) |
| 1032 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(_start, _last) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RedrawPointerOverlay"]
 N0["L1029 if"]
 M -->|포함| N0
 N1["L1031 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RedrawSelectionOverlay` · L1035–1044

[Drilling.UI/Views/CManualInspectionMapControl.cs:1035–1044](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1035-L1044)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:339–339](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L339-L339) | RedrawSelectionOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1014–1014](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1014-L1014) | RedrawSelectionOverlay | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1037 | _selectionOverlay.Open | unresolved | None |
| 1038 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 1040 | _hitByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, int>.TryGetValue(string, out int) |
| 1041 | DrawHitOutline | candidate | OverloadResolutionFailure |
| 1042 | _hitByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, int>.TryGetValue(string, out int) |
| 1043 | DrawHitOutline | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1037 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectionOverlay.Open() |
| 1037 | using-declaration | 정리할 자원을 선언합니다: using var context = _selectionOverlay.Open(); |
| 1037 | variable-initializer | 변수의 초기값을 지정합니다: context = _selectionOverlay.Open() |
| 1038 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 1038 | local-declaration | 지역 변수를 선언합니다: var accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue); |
| 1038 | variable-initializer | 변수의 초기값을 지정합니다: accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 1039 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in _selected) |
| 1040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.TryGetValue(key, out var index) |
| 1040 | if | 조건에 따라 분기합니다: if (_hitByKey.TryGetValue(key, out var index)) |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawHitOutline(context, index, accent, true, false) |
| 1042 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.TryGetValue(focus, out var focusIndex) |
| 1042 | if | 조건에 따라 분기합니다: if (_focusKey is { } focus && _hitByKey.TryGetValue(focus, out var focusIndex)) |
| 1043 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawHitOutline(context, focusIndex, accent, true, true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RedrawSelectionOverlay"]
 N0["L1039 foreach"]
 M -->|포함| N0
 N1["L1040 if"]
 N0 -->|포함| N1
 N2["L1042 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawHitOutline` · L1046–1072

[Drilling.UI/Views/CManualInspectionMapControl.cs:1046–1072](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1046-L1072)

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
| 1051 | Math.Min | candidate | OverloadResolutionFailure |
| 1052 | Math.Min | candidate | OverloadResolutionFailure |
| 1054 | Math.Min | candidate | OverloadResolutionFailure |
| 1055 | SelectionOutlineMetrics | candidate | OverloadResolutionFailure |
| 1056 | TileTextBrush | resolved | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) · Drilling.UI/Views/CManualInspectionMapControl.cs:1351 |
| 1056 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 1058 | new Pen | unresolved | None |
| 1058 | new Pen | unresolved | None |
| 1059 | new Pen | unresolved | None |
| 1062 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1317 |
| 1062 | InsetPolygon | candidate | OverloadResolutionFailure |
| 1063 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1064 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1068 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1299 |
| 1068 | Inset | candidate | OverloadResolutionFailure |
| 1069 | context.DrawRectangle | unresolved | None |
| 1070 | context.DrawRectangle | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1048 | local-declaration | 지역 변수를 선언합니다: var hit = _hits[index]; |
| 1048 | variable-initializer | 변수의 초기값을 지정합니다: hit = _hits[index] |
| 1049 | local-declaration | 지역 변수를 선언합니다: var bounds = hit.Bounds; |
| 1049 | variable-initializer | 변수의 초기값을 지정합니다: bounds = hit.Bounds |
| 1050 | local-declaration | 지역 변수를 선언합니다: var polygon = _hitPolygons[index]; |
| 1050 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _hitPolygons[index] |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(bounds.Width, bounds.Height) |
| 1051 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1051 | local-declaration | 지역 변수를 선언합니다: var size = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length); |
| 1051 | variable-initializer | 변수의 초기값을 지정합니다: size = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1053 | if | 조건에 따라 분기합니다: if (focus && size <= 12) |
| 1053 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1054 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.5, size * .04) |
| 1054 | local-declaration | 지역 변수를 선언합니다: var gap = Math.Min(1.5, size * .04); |
| 1054 | variable-initializer | 변수의 초기값을 지정합니다: gap = Math.Min(1.5, size * .04) |
| 1055 | assignment | 값을 대상에 대입합니다: var (inset, outer, inner) = SelectionOutlineMetrics(size, strong) |
| 1055 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectionOutlineMetrics(size, strong) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TileTextBrush(CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot)) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot) |
| 1056 | local-declaration | 지역 변수를 선언합니다: var brush = TileTextBrush(CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot)); |
| 1056 | variable-initializer | 변수의 초기값을 지정합니다: brush = TileTextBrush(CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot)) |
| 1057 | assignment | 값을 대상에 대입합니다: inset = 4.5 |
| 1057 | if | 조건에 따라 분기합니다: if (focus) |
| 1058 | assignment | 값을 대상에 대입합니다: DashStyle = DashStyles.Dot |
| 1058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } |
| 1058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(brush, outer) |
| 1058 | conditional-expression | 조건에 따라 결과식을 선택합니다: focus ? new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } : new Pen(brush, outer) |
| 1058 | local-declaration | 지역 변수를 선언합니다: var pen = focus ? new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } : new Pen(brush, outer); |
| 1058 | variable-initializer | 변수의 초기값을 지정합니다: pen = focus ? new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } : new Pen(brush, outer) |
| 1059 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, inner) |
| 1059 | conditional-expression | 조건에 따라 결과식을 선택합니다: focus ? null : new Pen(accent, inner) |
| 1059 | local-declaration | 지역 변수를 선언합니다: var accentPen = focus ? null : new Pen(accent, inner); |
| 1059 | variable-initializer | 변수의 초기값을 지정합니다: accentPen = focus ? null : new Pen(accent, inner) |
| 1060 | if | 조건에 따라 분기합니다: if (polygon is not null) |
| 1062 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(InsetPolygon(polygon, gap / 2), inset) |
| 1062 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(polygon, gap / 2) |
| 1062 | local-declaration | 지역 변수를 선언합니다: var outline = InsetPolygon(InsetPolygon(polygon, gap / 2), inset); |
| 1062 | variable-initializer | 변수의 초기값을 지정합니다: outline = InsetPolygon(InsetPolygon(polygon, gap / 2), inset) |
| 1063 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outline, null, pen) |
| 1064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outline, null, accentPen) |
| 1064 | if | 조건에 따라 분기합니다: if (accentPen is not null) |
| 1066 | else | 앞 조건이 거짓인 경로입니다: else |
| 1068 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(Inset(bounds, gap / 2), inset) |
| 1068 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(bounds, gap / 2) |
| 1068 | local-declaration | 지역 변수를 선언합니다: var outline = Inset(Inset(bounds, gap / 2), inset); |
| 1068 | variable-initializer | 변수의 초기값을 지정합니다: outline = Inset(Inset(bounds, gap / 2), inset) |
| 1069 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, pen, outline) |
| 1070 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, accentPen, outline) |
| 1070 | if | 조건에 따라 분기합니다: if (accentPen is not null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawHitOutline"]
 N0["L1053 if"]
 M -->|포함| N0
 N1["L1057 if"]
 M -->|포함| N1
 N2["L1060 if"]
 M -->|포함| N2
 N3["L1064 if"]
 N2 -->|포함| N3
 N4["L1066 else"]
 N2 -->|포함| N4
 N5["L1070 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompactFrameTitle` · L1074–1076

[Drilling.UI/Views/CManualInspectionMapControl.cs:1074–1076](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1074-L1076)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:877–877](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L877-L877) | CompactFrameTitle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1074 | title .Replace("CELL ", "C", StringComparison.Ordinal) .Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1074 | title .Replace | resolved | string string.Replace(string, string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1074 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: title .Replace("CELL ", "C", StringComparison.Ordinal) |
| 1074 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: title .Replace("CELL ", "C", StringComparison.Ordinal) .Replace(" · ", "-", StringComparison.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawTileValues` · L1078–1109

[Drilling.UI/Views/CManualInspectionMapControl.cs:1078–1109](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1078-L1109)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:965–965](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L965-L965) | DrawTileValues | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1080 | MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1129 |
| 1095 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1116 |
| 1096 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1116 |
| 1098 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1098 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1099 | TileValueFontSize | candidate | OverloadResolutionFailure |
| 1101 | Math.Max | candidate | OverloadResolutionFailure |
| 1102 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1103 | Math.Max | candidate | OverloadResolutionFailure |
| 1103 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1104 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1104 | new Point | unresolved | None |
| 1105 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1106 | new Point | unresolved | None |
| 1107 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1108 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatrixShotName(point) |
| 1080 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.ShotNo > 0 ? MatrixShotName(point) : "" |
| 1080 | local-declaration | 지역 변수를 선언합니다: var shot = point.ShotNo > 0 ? MatrixShotName(point) : ""; |
| 1080 | variable-initializer | 변수의 초기값을 지정합니다: shot = point.ShotNo > 0 ? MatrixShotName(point) : "" |
| 1081 | local-declaration | 지역 변수를 선언합니다: double? x; |
| 1082 | local-declaration | 지역 변수를 선언합니다: double? y; |
| 1083 | if | 조건에 따라 분기합니다: if (IsOffsetMode) |
| 1085 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1085 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1086 | assignment | 값을 대상에 대입합니다: x = hasValue ? point.BaseXUm : null |
| 1086 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 1087 | assignment | 값을 대상에 대입합니다: y = hasValue ? point.BaseYUm : null |
| 1087 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 1089 | else | 앞 조건이 거짓인 경로입니다: else |
| 1091 | assignment | 값을 대상에 대입합니다: x = point.MeasurementXUm |
| 1092 | assignment | 값을 대상에 대입합니다: y = point.MeasurementYUm |
| 1095 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(x, true) |
| 1095 | local-declaration | 지역 변수를 선언합니다: var xText = "X " + DisplayNumber(x, true); |
| 1095 | variable-initializer | 변수의 초기값을 지정합니다: xText = "X " + DisplayNumber(x, true) |
| 1096 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(y, true) |
| 1096 | local-declaration | 지역 변수를 선언합니다: var yText = "Y " + DisplayNumber(y, true); |
| 1096 | variable-initializer | 변수의 초기값을 지정합니다: yText = "Y " + DisplayNumber(y, true) |
| 1098 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)) |
| 1098 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(xText.Length, yText.Length) |
| 1098 | local-declaration | 지역 변수를 선언합니다: var textLength = Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)); |
| 1098 | variable-initializer | 변수의 초기값을 지정합니다: textLength = Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)) |
| 1099 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TileValueFontSize(tile.Size, textLength) |
| 1099 | local-declaration | 지역 변수를 선언합니다: var font = TileValueFontSize(tile.Size, textLength); |
| 1099 | variable-initializer | 변수의 초기값을 지정합니다: font = TileValueFontSize(tile.Size, textLength) |
| 1100 | local-declaration | 지역 변수를 선언합니다: var lineHeight = font * 1.10; |
| 1100 | variable-initializer | 변수의 초기값을 지정합니다: lineHeight = font * 1.10 |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (tile.Height - lineHeight * 3) / 2) |
| 1101 | local-declaration | 지역 변수를 선언합니다: var top = tile.Top + Math.Max(1, (tile.Height - lineHeight * 3) / 2); |
| 1101 | variable-initializer | 변수의 초기값을 지정합니다: top = tile.Top + Math.Max(1, (tile.Height - lineHeight * 3) / 2) |
| 1102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1.5, font * .25) |
| 1102 | local-declaration | 지역 변수를 선언합니다: var left = tile.Left + Math.Max(1.5, font * .25); |
| 1102 | variable-initializer | 변수의 초기값을 지정합니다: left = tile.Left + Math.Max(1.5, font * .25) |
| 1103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, tile.Width - Math.Max(3, font * .5)) |
| 1103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(3, font * .5) |
| 1103 | local-declaration | 지역 변수를 선언합니다: var width = Math.Max(1, tile.Width - Math.Max(3, font * .5)); |
| 1103 | variable-initializer | 변수의 초기값을 지정합니다: width = Math.Max(1, tile.Width - Math.Max(3, font * .5)) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, shot, new Point(left, top), font, brush, true, width, singleLine: true) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top) |
| 1105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, xText, new Point(left, top + lineHeight), font, brush, emphasized, width, singleLine: true) |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top + lineHeight) |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, yText, new Point(left, top + lineHeight * 2), font, brush, emphasized, width, singleLine: true) |
| 1108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top + lineHeight * 2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawTileValues"]
 N0["L1083 if"]
 M -->|포함| N0
 N1["L1089 else"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TileValueFontSize` · L1111–1112

[Drilling.UI/Views/CManualInspectionMapControl.cs:1111–1112](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1111-L1112)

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
| 1112 | Math.Clamp | candidate | OverloadResolutionFailure |
| 1112 | Math.Min | candidate | OverloadResolutionFailure |
| 1112 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(Math.Min((tile.Height - 2) / 3.6, (tile.Width - 3) / (Math.Max(9, textLength) * .55)), 5.5, 13) |
| 1112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((tile.Height - 2) / 3.6, (tile.Width - 3) / (Math.Max(9, textLength) * .55)) |
| 1112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(9, textLength) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOffsetMode` · L1114–1114

[Drilling.UI/Views/CManualInspectionMapControl.cs:1114–1114](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1114-L1114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsOffsetMode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayNumber` · L1116–1124

[Drilling.UI/Views/CManualInspectionMapControl.cs:1116–1124](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1116-L1124)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1095–1095](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1095-L1095) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1096–1096](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1096-L1096) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1126–1126](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1126-L1126) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1126–1126](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1126-L1126) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1547–1547](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1547-L1547) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1547–1547](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1547-L1547) | DisplayNumber | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1118 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:125 |
| 1123 | displayed.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(value) |
| 1118 | if | 조건에 따라 분기합니다: if (!CManualInspectionUiPoint.Finite(value)) |
| 1118 | return | 호출자에게 값 또는 제어를 반환합니다: return "—"; |
| 1119 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? value!.Value / 1000.0 : value!.Value |
| 1119 | local-declaration | 지역 변수를 선언합니다: var displayed = _displayValuesInMm ? value!.Value / 1000.0 : value!.Value; |
| 1119 | variable-initializer | 변수의 초기값을 지정합니다: displayed = _displayValuesInMm ? value!.Value / 1000.0 : value!.Value |
| 1120 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1120 | local-declaration | 지역 변수를 선언합니다: var format = _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000"; |
| 1120 | variable-initializer | 변수의 초기값을 지정합니다: format = _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1121 | conditional-expression | 조건에 따라 결과식을 선택합니다: sign ? "+0.0000;-0.0000;0.0000" : "0.0000" |
| 1122 | conditional-expression | 조건에 따라 결과식을 선택합니다: sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayed.ToString(format, CultureInfo.InvariantCulture) |
| 1123 | return | 호출자에게 값 또는 제어를 반환합니다: return displayed.ToString(format, CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DisplayNumber"]
 N0["L1118 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayPair` · L1126–1126

[Drilling.UI/Views/CManualInspectionMapControl.cs:1126–1126](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1126-L1126)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1541–1541](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1541-L1541) | DisplayPair | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1543–1543](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1543-L1543) | DisplayPair | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1126 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1116 |
| 1126 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1116 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(x, true) |
| 1126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(y, true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayUnit` · L1127–1127

[Drilling.UI/Views/CManualInspectionMapControl.cs:1127–1127](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1127-L1127)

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
| 1127 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? "mm" : "µm" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MatrixShotName` · L1129–1141

[Drilling.UI/Views/CManualInspectionMapControl.cs:1129–1141](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1129-L1141)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1080–1080](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1080-L1080) | MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1145–1145](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1145-L1145) | MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L52-L52) | CManualInspectionMapControl.MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L69-L69) | CManualInspectionMapControl.MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:178–178](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L178-L178) | CManualInspectionMapControl.MatrixShotName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1131 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1132 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1140 | row.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.Column) |
| 1131 | local-declaration | 지역 변수를 선언합니다: var column = Math.Max(0, point.Column) + 1; |
| 1131 | variable-initializer | 변수의 초기값을 지정합니다: column = Math.Max(0, point.Column) + 1 |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.Row) |
| 1132 | local-declaration | 지역 변수를 선언합니다: var row = Math.Max(0, point.Row) + 1; |
| 1132 | variable-initializer | 변수의 초기값을 지정합니다: row = Math.Max(0, point.Row) + 1 |
| 1133 | local-declaration | 지역 변수를 선언합니다: var letters = ""; |
| 1133 | variable-initializer | 변수의 초기값을 지정합니다: letters = "" |
| 1134 | while | 조건을 먼저 확인하며 반복합니다: while (column > 0) |
| 1137 | assignment | 값을 대상에 대입합니다: letters = (char)('A' + column % 26) + letters |
| 1138 | assignment | 값을 대상에 대입합니다: column /= 26 |
| 1140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ToString(CultureInfo.InvariantCulture) |
| 1140 | return | 호출자에게 값 또는 제어를 반환합니다: return letters + row.ToString(CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MatrixShotName"]
 N0["L1134 while"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PointDisplayIdentity` · L1143–1147

[Drilling.UI/Views/CManualInspectionMapControl.cs:1143–1147](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1143-L1147)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1538–1538](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1538-L1538) | PointDisplayIdentity | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1145 | MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1129 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatrixShotName(point) |
| 1145 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.ShotNo > 0 ? MatrixShotName(point) : "-" |
| 1145 | local-declaration | 지역 변수를 선언합니다: var shot = point.ShotNo > 0 ? MatrixShotName(point) : "-"; |
| 1145 | variable-initializer | 변수의 초기값을 지정합니다: shot = point.ShotNo > 0 ? MatrixShotName(point) : "-" |
| 1146 | return | 호출자에게 값 또는 제어를 반환합니다: return $"CELL {point.CellNo:00} / H{point.HeadNo:00} / {shot} / B{point.BeamNo}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCellLabels` · L1149–1191

[Drilling.UI/Views/CManualInspectionMapControl.cs:1149–1191](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1149-L1191)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:989–989](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L989-L989) | BuildCellLabels | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1151 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 1154 | _cellLabels.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Clear() |
| 1156 | _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>> System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>.GroupBy<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), int>(System.Func<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), int>) |
| 1156 | _cellHeaders.Select | resolved | System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)> System.Collections.Generic.IEnumerable<(int CellNo, Rect Header, Rect AllCells)>.Select<(int CellNo, Rect Header, Rect AllCells), ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>(System.Func<(int CellNo, Rect Header, Rect AllCells), int, ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>) |
| 1158 | group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray | resolved | Rect[] System.Collections.Generic.IEnumerable<Rect>.ToArray<Rect>() |
| 1158 | group.Select(item => Screen(item.Frame.Bounds)).Where | resolved | System.Collections.Generic.IEnumerable<Rect> System.Collections.Generic.IEnumerable<Rect>.Where<Rect>(System.Func<Rect, bool>) |
| 1158 | group.Select | resolved | System.Collections.Generic.IEnumerable<Rect> System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>.Select<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), Rect>(System.Func<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), Rect>) |
| 1158 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1298 |
| 1158 | rect.IntersectsWith | unresolved | None |
| 1160 | displayed.Aggregate | candidate | OverloadResolutionFailure |
| 1161 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1163 | _cellHeaders.FindIndex | resolved | int System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.FindIndex(System.Predicate<(int CellNo, Rect Header, Rect AllCells)>) |
| 1164 | _overviewFrames[index].Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 1164 | _overviewFrames[index].Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 1167 | new Point | unresolved | None |
| 1171 | Math.Max | candidate | OverloadResolutionFailure |
| 1171 | Math.Min | candidate | OverloadResolutionFailure |
| 1171 | Math.Min | candidate | OverloadResolutionFailure |
| 1172 | Math.Min | candidate | OverloadResolutionFailure |
| 1172 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1175 | At | candidate | OverloadResolutionFailure |
| 1176 | viewport.Contains | unresolved | None |
| 1178 | ClipToViewport | candidate | OverloadResolutionFailure |
| 1180 | new | unresolved | None |
| 1180 | visibleShape.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 1180 | visibleShape.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 1181 | At | candidate | OverloadResolutionFailure |
| 1185 | InsideCell | resolved | bool InsideCell(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1183 |
| 1187 | At | candidate | OverloadResolutionFailure |
| 1189 | _cellLabels.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Add(Drilling.UI.Views.CManualInspectionMapControl.CellLabel) |
| 1189 | new | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}") |
| 1151 | local-declaration | 지역 변수를 선언합니다: var key = FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}"); |
| 1151 | variable-initializer | 변수의 초기값을 지정합니다: key = FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}") |
| 1152 | if | 조건에 따라 분기합니다: if (_cellLabelLayoutKey == key) |
| 1152 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1153 | assignment | 값을 대상에 대입합니다: _cellLabelLayoutKey = key |
| 1154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Clear() |
| 1155 | if | 조건에 따라 분기합니다: if (ActualWidth < 45 &#124;&#124; ActualHeight < 48) |
| 1155 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy(item => item.Header.CellNo) |
| 1156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])) |
| 1156 | foreach | 컬렉션 요소를 순회합니다: foreach (var group in _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy(item => item.Header.CellNo)) |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray() |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)) |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)) |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(item.Frame.Bounds) |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rect.IntersectsWith(viewport) |
| 1158 | local-declaration | 지역 변수를 선언합니다: var displayed = group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray(); |
| 1158 | variable-initializer | 변수의 초기값을 지정합니다: displayed = group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray() |
| 1159 | continue | 다음 반복으로 진행합니다: continue; |
| 1159 | if | 조건에 따라 분기합니다: if (displayed.Length == 0) |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayed.Aggregate(Rect.Union) |
| 1160 | local-declaration | 지역 변수를 선언합니다: var frame = displayed.Aggregate(Rect.Union); |
| 1160 | variable-initializer | 변수의 초기값을 지정합니다: frame = displayed.Aggregate(Rect.Union) |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key) |
| 1161 | local-declaration | 지역 변수를 선언합니다: var enabled = _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key)?.Enabled != false; |
| 1161 | variable-initializer | 변수의 초기값을 지정합니다: enabled = _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key)?.Enabled != false |
| 1162 | conditional-expression | 조건에 따라 결과식을 선택합니다: enabled ? "" : " · 미사용" |
| 1162 | local-declaration | 지역 변수를 선언합니다: var text = $"CELL {group.Key}" + (enabled ? "" : " · 미사용"); |
| 1162 | variable-initializer | 변수의 초기값을 지정합니다: text = $"CELL {group.Key}" + (enabled ? "" : " · 미사용") |
| 1163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.FindIndex(header => header.CellNo == group.Key) |
| 1163 | local-declaration | 지역 변수를 선언합니다: var index = _cellHeaders.FindIndex(header => header.CellNo == group.Key); |
| 1163 | variable-initializer | 변수의 초기값을 지정합니다: index = _cellHeaders.FindIndex(header => header.CellNo == group.Key) |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[index].Select(Screen).ToArray() |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[index].Select(Screen) |
| 1164 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null |
| 1164 | local-declaration | 지역 변수를 선언합니다: var polygon = _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null; |
| 1164 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null |
| 1165 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length |
| 1165 | local-declaration | 지역 변수를 선언합니다: var edgeWidth = polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length; |
| 1165 | variable-initializer | 변수의 초기값을 지정합니다: edgeWidth = polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length |
| 1166 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length |
| 1166 | local-declaration | 지역 변수를 선언합니다: var edgeHeight = polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length; |
| 1166 | variable-initializer | 변수의 초기값을 지정합니다: edgeHeight = polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length |
| 1167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) |
| 1167 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16 |
| 1167 | local-declaration | 지역 변수를 선언합니다: var center = polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16; |
| 1167 | variable-initializer | 변수의 초기값을 지정합니다: center = polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16 |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))) |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18))) |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)) |
| 1171 | local-declaration | 지역 변수를 선언합니다: var font = Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))); |
| 1171 | variable-initializer | 변수의 초기값을 지정합니다: font = Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))) |
| 1172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18) |
| 1172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, text.Length * .7) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1175 | local-declaration | 지역 변수를 선언합니다: var bounds = At(font); |
| 1175 | variable-initializer | 변수의 초기값을 지정합니다: bounds = At(font) |
| 1176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewport.Contains(bounds) |
| 1176 | if | 조건에 따라 분기합니다: if (!viewport.Contains(bounds)) |
| 1178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport) |
| 1178 | local-declaration | 지역 변수를 선언합니다: var visibleShape = ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport); |
| 1178 | variable-initializer | 변수의 초기값을 지정합니다: visibleShape = ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport) |
| 1179 | continue | 다음 반복으로 진행합니다: continue; |
| 1179 | if | 조건에 따라 분기합니다: if (visibleShape.Count < 3) |
| 1180 | assignment | 값을 대상에 대입합니다: center = new(visibleShape.Average(at => at.X), visibleShape.Average(at => at.Y)) |
| 1180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(visibleShape.Average(at => at.X), visibleShape.Average(at => at.Y)) |
| 1180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visibleShape.Average(at => at.X) |
| 1180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visibleShape.Average(at => at.Y) |
| 1181 | assignment | 값을 대상에 대입합니다: bounds = At(font) |
| 1181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsideCell(bounds) |
| 1185 | variable-initializer | 변수의 초기값을 지정합니다: attempt = 0 |
| 1185 | for | 초기화·조건·증감이 있는 반복입니다: for (var attempt = 0; attempt < 24 && !InsideCell(bounds); attempt++) |
| 1187 | assignment | 값을 대상에 대입합니다: font *= .8 |
| 1187 | assignment | 값을 대상에 대입합니다: bounds = At(font) |
| 1187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Add(new(group.Key, bounds, text, enabled, font, polygon)) |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(group.Key, bounds, text, enabled, font, polygon) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCellLabels"]
 N0["L1152 if"]
 M -->|포함| N0
 N1["L1155 if"]
 M -->|포함| N1
 N2["L1156 foreach"]
 M -->|포함| N2
 N3["L1159 if"]
 N2 -->|포함| N3
 N4["L1176 if"]
 N2 -->|포함| N4
 N5["L1179 if"]
 N4 -->|포함| N5
 N6["L1185 for"]
 N2 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `At` · L1173–1174

[Drilling.UI/Views/CManualInspectionMapControl.cs:1173–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1173-L1174)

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
| 1173 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(center.X - size * (text.Length * .7 + .32) / 2, center.Y - size * .72, size * (text.Length * .7 + .32), size * 1.44) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `InsideCell` · L1183–1184

[Drilling.UI/Views/CManualInspectionMapControl.cs:1183–1184](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1183-L1184)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1185–1185](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1185-L1185) | InsideCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1183 | viewport.Contains | unresolved | None |
| 1183 | frame.Contains | unresolved | None |
| 1184 | new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All | resolved | bool System.Collections.Generic.IEnumerable<>.All<>(System.Func<, bool>) |
| 1184 | ContainsPolygon | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewport.Contains(rect) |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Contains(rect) |
| 1183 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Contains(rect) : new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All(at => ContainsPolygon(polygon, at)) |
| 1184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All(at => ContainsPolygon(polygon, at)) |
| 1184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, at) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClipToViewport` · L1193–1215

[Drilling.UI/Views/CManualInspectionMapControl.cs:1193–1215](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1193-L1215)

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
| 1211 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1195 |
| 1211 | AtX | candidate | OverloadResolutionFailure |
| 1212 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1195 |
| 1212 | AtX | candidate | OverloadResolutionFailure |
| 1213 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1195 |
| 1213 | AtY | candidate | OverloadResolutionFailure |
| 1214 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1195 |
| 1214 | AtY | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)) |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtX(a, b, viewport.Left) |
| 1211 | local-declaration | 지역 변수를 선언합니다: var clipped = Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)); |
| 1211 | variable-initializer | 변수의 초기값을 지정합니다: clipped = Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)) |
| 1212 | assignment | 값을 대상에 대입합니다: clipped = Clip(clipped, p => p.X <= viewport.Right, (a, b) => AtX(a, b, viewport.Right)) |
| 1212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.X <= viewport.Right, (a, b) => AtX(a, b, viewport.Right)) |
| 1212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtX(a, b, viewport.Right) |
| 1213 | assignment | 값을 대상에 대입합니다: clipped = Clip(clipped, p => p.Y >= viewport.Top, (a, b) => AtY(a, b, viewport.Top)) |
| 1213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.Y >= viewport.Top, (a, b) => AtY(a, b, viewport.Top)) |
| 1213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtY(a, b, viewport.Top) |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.Y <= viewport.Bottom, (a, b) => AtY(a, b, viewport.Bottom)) |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtY(a, b, viewport.Bottom) |
| 1214 | return | 호출자에게 값 또는 제어를 반환합니다: return Clip(clipped, p => p.Y <= viewport.Bottom, (a, b) => AtY(a, b, viewport.Bottom)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Clip` · L1195–1208

[Drilling.UI/Views/CManualInspectionMapControl.cs:1195–1208](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1195-L1208)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1211–1211](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1211-L1211) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1212–1212](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1212-L1212) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1213–1213](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1213-L1213) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1214–1214](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1214-L1214) | Clip | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1197 | new List<Point> | resolved | System.Collections.Generic.List<Point>.List() |
| 1202 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1203 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1203 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1203 | crossing | resolved · 동적 구현 선택 가능 | Point System.Func<Point, Point, Point>.Invoke(Point, Point) |
| 1203 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1204 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1204 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1204 | crossing | resolved · 동적 구현 선택 가능 | Point System.Func<Point, Point, Point>.Invoke(Point, Point) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Point>() |
| 1197 | local-declaration | 지역 변수를 선언합니다: var output = new List<Point>(); |
| 1197 | variable-initializer | 변수의 초기값을 지정합니다: output = new List<Point>() |
| 1198 | if | 조건에 따라 분기합니다: if (input.Count == 0) |
| 1198 | return | 호출자에게 값 또는 제어를 반환합니다: return output; |
| 1199 | local-declaration | 지역 변수를 선언합니다: var previous = input[^1]; |
| 1199 | variable-initializer | 변수의 초기값을 지정합니다: previous = input[^1] |
| 1200 | foreach | 컬렉션 요소를 순회합니다: foreach (var current in input) |
| 1202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(current) |
| 1202 | if | 조건에 따라 분기합니다: if (inside(current)) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(previous) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(crossing(previous, current)) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: crossing(previous, current) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(current) |
| 1203 | if | 조건에 따라 분기합니다: if (!inside(previous)) |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(previous) |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(crossing(previous, current)) |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: crossing(previous, current) |
| 1204 | else | 앞 조건이 거짓인 경로입니다: else |
| 1204 | if | 조건에 따라 분기합니다: if (inside(previous)) |
| 1205 | assignment | 값을 대상에 대입합니다: previous = current |
| 1207 | return | 호출자에게 값 또는 제어를 반환합니다: return output; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Clip"]
 N0["L1198 if"]
 M -->|포함| N0
 N1["L1200 foreach"]
 M -->|포함| N1
 N2["L1202 if"]
 N1 -->|포함| N2
 N3["L1203 if"]
 N2 -->|포함| N3
 N4["L1204 else"]
 N2 -->|포함| N4
 N5["L1204 if"]
 N2 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AtX` · L1209–1209

[Drilling.UI/Views/CManualInspectionMapControl.cs:1209–1209](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1209-L1209)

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
| 1209 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(x, a.Y + (b.Y - a.Y) * (x - a.X) / (b.X - a.X)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AtY` · L1210–1210

[Drilling.UI/Views/CManualInspectionMapControl.cs:1210–1210](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1210-L1210)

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
| 1210 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(a.X + (b.X - a.X) * (y - a.Y) / (b.Y - a.Y), y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateMeasurementBlink` · L1217–1238

[Drilling.UI/Views/CManualInspectionMapControl.cs:1217–1238](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1217-L1238)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L217-L217) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L218-L218) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:320–320](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L320-L320) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1243–1243](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1243-L1243) | UpdateMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1221 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1221 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 1221 | _snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1223 | keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1223 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1223 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1223 | _pointByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1224 | disabledCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1225 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 1226 | _measurementBlinkKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1230 | _measurementBlinkTimer.Stop | unresolved | None |
| 1236 | _measurementBlinkTimer.Start | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1219 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1219 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<string> keys = _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : []; |
| 1219 | variable-initializer | 변수의 초기값을 지정합니다: keys = _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1220 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo) |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled) |
| 1221 | local-declaration | 지역 변수를 선언합니다: var disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet(); |
| 1221 | variable-initializer | 변수의 초기값을 지정합니다: disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1222 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(StringComp |
| 1222 | local-declaration | 지역 변수를 선언합니다: var next = _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet |
| 1222 | variable-initializer | 변수의 초기값을 지정합니다: next = _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(Str |
| 1223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.TryGetValue(key, out var point) |
| 1223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) |
| 1223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(StringComparer.Ordinal) |
| 1224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: disabledCells.Contains(point.CellNo) |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 1226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.SetEquals(next) |
| 1226 | local-declaration | 지역 변수를 선언합니다: var changed = !_measurementBlinkKeys.SetEquals(next); |
| 1226 | variable-initializer | 변수의 초기값을 지정합니다: changed = !_measurementBlinkKeys.SetEquals(next) |
| 1227 | assignment | 값을 대상에 대입합니다: _measurementBlinkKeys = next |
| 1228 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; next.Count == 0) |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 1231 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = false |
| 1233 | else | 앞 조건이 거짓인 경로입니다: else |
| 1235 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = true |
| 1235 | if | 조건에 따라 분기합니다: if (changed &#124;&#124; !_measurementBlinkTimer.IsEnabled) |
| 1236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Start() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateMeasurementBlink"]
 N0["L1228 if"]
 M -->|포함| N0
 N1["L1233 else"]
 N0 -->|포함| N1
 N2["L1235 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AdvanceMeasurementBlink` · L1240–1246

[Drilling.UI/Views/CManualInspectionMapControl.cs:1240–1246](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1240-L1246)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L197-L197) | AdvanceMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1243 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1217 |
| 1245 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1242 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; !_snapshot.IsBusy &#124;&#124; !_snapshot.IsMeasurementInProgress &#124;&#124; _measurementBlinkKeys.Count == 0) |
| 1243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 1243 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1244 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = !_measurementBlinkVisible |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AdvanceMeasurementBlink"]
 N0["L1242 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LocatePoint` · L1249–1256

[Drilling.UI/Views/CManualInspectionMapControl.cs:1249–1256](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1249-L1256)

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
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L77-L77) | map.LocatePoint | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L80-L80) | map.LocatePoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1251 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1251 | _pointByKey.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.ContainsKey(string) |
| 1252 | RevealPoint | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1829 |
| 1252 | Focus | unresolved | None |
| 1254 | _locationBlinkTimer.Start | unresolved | None |
| 1255 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.ContainsKey(key) |
| 1251 | if | 조건에 따라 분기합니다: if (!_visibleKeys.Contains(key) &#124;&#124; !_pointByKey.ContainsKey(key) &#124;&#124; _snapshot.CurrentPositionPointKey!=key) |
| 1251 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RevealPoint(key) |
| 1252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1253 | assignment | 값을 대상에 대입합니다: _locatedPointKey=key |
| 1253 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=true |
| 1253 | assignment | 값을 대상에 대입합니다: _locationBlinkTicks=8 |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _locationBlinkTimer.Start() |
| 1254 | if | 조건에 따라 분기합니다: if (IsLoaded && IsVisible) |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1255 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LocatePoint"]
 N0["L1251 if"]
 M -->|포함| N0
 N1["L1254 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearLocationBlink` · L1258–1262

[Drilling.UI/Views/CManualInspectionMapControl.cs:1258–1262](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1258-L1262)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L218-L218) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:223–223](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L223-L223) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:241–241](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L241-L241) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:314–314](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L314-L314) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1267–1267](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1267-L1267) | ClearLocationBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1260 | _locationBlinkTimer.Stop | unresolved | None |
| 1261 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1260 | assignment | 값을 대상에 대입합니다: _locatedPointKey=null |
| 1260 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=false |
| 1260 | assignment | 값을 대상에 대입합니다: _locationBlinkTicks=0 |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _locationBlinkTimer.Stop() |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AdvanceLocationBlink` · L1264–1269

[Drilling.UI/Views/CManualInspectionMapControl.cs:1264–1269](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1264-L1269)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L200-L200) | AdvanceLocationBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1267 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1258 |
| 1268 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1266 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; _locatedPointKey is null &#124;&#124; --_locationBlinkTicks<=0) |
| 1267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 1267 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1268 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=!_locationBlinkVisible |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AdvanceLocationBlink"]
 N0["L1266 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawMeasurementBlink` · L1271–1295

[Drilling.UI/Views/CManualInspectionMapControl.cs:1271–1295](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1271-L1295)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1013–1013](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1013-L1013) | DrawMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1276 | _measurementBlinkKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1278 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1298 |
| 1279 | bounds.IntersectsWith | unresolved | None |
| 1280 | _overviewPolygons.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Point[]>.TryGetValue(string, out Point[]) |
| 1280 | shape.Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 1280 | shape.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 1282 | Math.Min | candidate | OverloadResolutionFailure |
| 1283 | Math.Min | candidate | OverloadResolutionFailure |
| 1284 | new Pen | unresolved | None |
| 1284 | Math.Min | candidate | OverloadResolutionFailure |
| 1285 | new Pen | unresolved | None |
| 1285 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1285 | Math.Min | candidate | OverloadResolutionFailure |
| 1287 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1287 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1289 | context.DrawRectangle | unresolved | None |
| 1289 | context.DrawRectangle | unresolved | None |
| 1290 | new Point | unresolved | None |
| 1291 | Math.Min | candidate | OverloadResolutionFailure |
| 1292 | context.DrawLine | unresolved | None |
| 1292 | new Vector | unresolved | None |
| 1292 | new Vector | unresolved | None |
| 1293 | context.DrawLine | unresolved | None |
| 1293 | new Vector | unresolved | None |
| 1293 | new Vector | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1273 | if | 조건에 따라 분기합니다: if (!_measurementBlinkVisible && !_locationBlinkVisible) |
| 1273 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1274 | foreach | 컬렉션 요소를 순회합니다: foreach (var slot in _slots) |
| 1276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.Contains(slot.Point.Key) |
| 1276 | local-declaration | 지역 변수를 선언합니다: var measuring=_measurementBlinkVisible && _measurementBlinkKeys.Contains(slot.Point.Key); |
| 1276 | variable-initializer | 변수의 초기값을 지정합니다: measuring=_measurementBlinkVisible && _measurementBlinkKeys.Contains(slot.Point.Key) |
| 1277 | continue | 다음 반복으로 진행합니다: continue; |
| 1277 | if | 조건에 따라 분기합니다: if (!measuring && !(_locationBlinkVisible && slot.Point.Key==_locatedPointKey)) |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 1278 | local-declaration | 지역 변수를 선언합니다: var bounds = Screen(slot.Bounds); |
| 1278 | variable-initializer | 변수의 초기값을 지정합니다: bounds = Screen(slot.Bounds) |
| 1279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.IntersectsWith(viewport) |
| 1279 | continue | 다음 반복으로 진행합니다: continue; |
| 1279 | if | 조건에 따라 분기합니다: if (!bounds.IntersectsWith(viewport)) |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shape.Select(Screen).ToArray() |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shape.Select(Screen) |
| 1280 | conditional-expression | 조건에 따라 결과식을 선택합니다: _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null |
| 1280 | local-declaration | 지역 변수를 선언합니다: var polygon = _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null; |
| 1280 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null |
| 1282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(bounds.Width, bounds.Height) |
| 1282 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1282 | local-declaration | 지역 변수를 선언합니다: var extent = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length); |
| 1282 | variable-initializer | 변수의 초기값을 지정합니다: extent = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(Brushes.Black, Math.Min(4, extent * .12)) |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(4, extent * .12) |
| 1284 | local-declaration | 지역 변수를 선언합니다: var dark = new Pen(Brushes.Black, Math.Min(4, extent * .12)); |
| 1284 | variable-initializer | 변수의 초기값을 지정합니다: dark = new Pen(Brushes.Black, Math.Min(4, extent * .12)) |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)) |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5") |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(2, extent * .06) |
| 1285 | conditional-expression | 조건에 따라 결과식을 선택합니다: measuring?"#FFFFD54F":"#FF27C9D5" |
| 1285 | local-declaration | 지역 변수를 선언합니다: var bright = new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)); |
| 1285 | variable-initializer | 변수의 초기값을 지정합니다: bright = new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)) |
| 1286 | if | 조건에 따라 분기합니다: if (polygon is not null) |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, polygon, null, dark) |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, polygon, null, bright) |
| 1288 | else | 앞 조건이 거짓인 경로입니다: else |
| 1289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, dark, bounds) |
| 1289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, bright, bounds) |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2) |
| 1290 | local-declaration | 지역 변수를 선언합니다: var centre = new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2); |
| 1290 | variable-initializer | 변수의 초기값을 지정합니다: centre = new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2) |
| 1291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(12, extent * .15) |
| 1291 | local-declaration | 지역 변수를 선언합니다: var length = Math.Min(12, extent * .15); |
| 1291 | variable-initializer | 변수의 초기값을 지정합니다: length = Math.Min(12, extent * .15) |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(bright, centre - new Vector(length, 0), centre + new Vector(length, 0)) |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(length, 0) |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(length, 0) |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(bright, centre - new Vector(0, length), centre + new Vector(0, length)) |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, length) |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, length) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawMeasurementBlink"]
 N0["L1273 if"]
 M -->|포함| N0
 N1["L1274 foreach"]
 M -->|포함| N1
 N2["L1277 if"]
 N1 -->|포함| N2
 N3["L1279 if"]
 N1 -->|포함| N3
 N4["L1286 if"]
 N1 -->|포함| N4
 N5["L1288 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Screen` · L1297–1297

[Drilling.UI/Views/CManualInspectionMapControl.cs:1297–1297](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1297-L1297)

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
| 1297 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.X * _zoom + _pan.X, point.Y * _zoom + _pan.Y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Screen` · L1298–1298

[Drilling.UI/Views/CManualInspectionMapControl.cs:1298–1298](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1298-L1298)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:846–846](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L846-L846) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:850–850](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L850-L850) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:870–870](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L870-L870) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:892–892](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L892-L892) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1158–1158](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1158-L1158) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1278–1278](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1278-L1278) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1391–1391](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1391-L1391) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1416–1416](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1416-L1416) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1834–1834](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1834-L1834) | Screen | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1298 | new | unresolved | None |
| 1298 | Screen | candidate | OverloadResolutionFailure |
| 1298 | new Size | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Screen(rect.TopLeft), new Size(rect.Width * _zoom, rect.Height * _zoom)) |
| 1298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(rect.TopLeft) |
| 1298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(rect.Width * _zoom, rect.Height * _zoom) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Inset` · L1299–1303

[Drilling.UI/Views/CManualInspectionMapControl.cs:1299–1303](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1299-L1303)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:931–931](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L931-L931) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:960–960](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L960-L960) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:960–960](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L960-L960) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1068–1068](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1068-L1068) | Inset | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1301 | Math.Min | candidate | OverloadResolutionFailure |
| 1301 | Math.Max | candidate | OverloadResolutionFailure |
| 1301 | Math.Min | candidate | OverloadResolutionFailure |
| 1302 | new Rect | unresolved | None |
| 1302 | Math.Max | candidate | OverloadResolutionFailure |
| 1302 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)) |
| 1301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1) |
| 1301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(rect.Width, rect.Height) |
| 1301 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)); |
| 1301 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)) |
| 1302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(rect.Left + inset, rect.Top + inset, Math.Max(.1, rect.Width - inset * 2), Math.Max(.1, rect.Height - inset * 2)) |
| 1302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, rect.Width - inset * 2) |
| 1302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, rect.Height - inset * 2) |
| 1302 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(rect.Left + inset, rect.Top + inset, Math.Max(.1, rect.Width - inset * 2), Math.Max(.1, rect.Height - inset * 2)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectionOutlineMetrics` · L1305–1316

[Drilling.UI/Views/CManualInspectionMapControl.cs:1305–1316](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1305-L1316)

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
| 1308 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1308 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1310 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1310 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1311 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1311 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1313 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1313 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1314 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1314 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.4, Math.Max(.05, minimum * .18)) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, minimum * .18) |
| 1308 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(1.4, Math.Max(.05, minimum * .18)); |
| 1308 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(1.4, Math.Max(.05, minimum * .18)) |
| 1309 | conditional-expression | 조건에 따라 결과식을 선택합니다: strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1309 | local-declaration | 지역 변수를 선언합니다: var outer = strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)); |
| 1309 | variable-initializer | 변수의 초기값을 지정합니다: outer = strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(3.8, Math.Max(.7, minimum * .62)) |
| 1310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.7, minimum * .62) |
| 1311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.6, minimum * .42) |
| 1312 | conditional-expression | 조건에 따라 결과식을 선택합니다: strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1312 | local-declaration | 지역 변수를 선언합니다: var accent = strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)); |
| 1312 | variable-initializer | 변수의 초기값을 지정합니다: accent = strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.8, Math.Max(.55, minimum * .3)) |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.55, minimum * .3) |
| 1314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.45, minimum * .22) |
| 1315 | return | 호출자에게 값 또는 제어를 반환합니다: return (inset, outer, accent); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InsetPolygon` · L1317–1324

[Drilling.UI/Views/CManualInspectionMapControl.cs:1317–1324](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1317-L1324)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:937–937](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L937-L937) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:943–943](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L943-L943) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:957–957](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L957-L957) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:958–958](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L958-L958) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1062–1062](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1062-L1062) | InsetPolygon | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1320 | Math.Min | candidate | OverloadResolutionFailure |
| 1320 | Math.Max | candidate | OverloadResolutionFailure |
| 1320 | Math.Max | candidate | OverloadResolutionFailure |
| 1321 | Math.Min | candidate | OverloadResolutionFailure |
| 1321 | Math.Max | candidate | OverloadResolutionFailure |
| 1321 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1319 | local-declaration | 지역 변수를 선언합니다: var a = polygon[0]; |
| 1319 | local-declaration | 지역 변수를 선언합니다: var u = polygon[1] - a; |
| 1319 | local-declaration | 지역 변수를 선언합니다: var v = polygon[3] - a; |
| 1319 | variable-initializer | 변수의 초기값을 지정합니다: a = polygon[0] |
| 1319 | variable-initializer | 변수의 초기값을 지정합니다: u = polygon[1] - a |
| 1319 | variable-initializer | 변수의 초기값을 지정합니다: v = polygon[3] - a |
| 1320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))) |
| 1320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, inset / Math.Max(.000001, u.Length)) |
| 1320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, u.Length) |
| 1320 | local-declaration | 지역 변수를 선언합니다: var du = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))); |
| 1320 | variable-initializer | 변수의 초기값을 지정합니다: du = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))) |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))) |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, inset / Math.Max(.000001, v.Length)) |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, v.Length) |
| 1321 | local-declaration | 지역 변수를 선언합니다: var dv = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))); |
| 1321 | variable-initializer | 변수의 초기값을 지정합니다: dv = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))) |
| 1322 | return | 호출자에게 값 또는 제어를 반환합니다: return [a + u * du + v * dv, a + u * (1 - du) + v * dv, a + u * (1 - du) + v * (1 - dv), a + u * du + v * (1 - dv)]; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PolygonGeometry` · L1325–1331

[Drilling.UI/Views/CManualInspectionMapControl.cs:1325–1331](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1325-L1331)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:914–914](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L914-L914) | PolygonGeometry | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:994–994](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L994-L994) | PolygonGeometry | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1336–1336](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1336-L1336) | PolygonGeometry | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1327 | new StreamGeometry | unresolved | None |
| 1328 | geometry.Open | unresolved | None |
| 1329 | drawing.BeginFigure | unresolved | None |
| 1329 | drawing.LineTo | unresolved | None |
| 1330 | geometry.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 1327 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 1327 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 1328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 1328 | variable-initializer | 변수의 초기값을 지정합니다: drawing = geometry.Open() |
| 1328 | using | 자원 사용과 정리 범위를 지정합니다: using (var drawing = geometry.Open()) |
| 1329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.BeginFigure(polygon[0], true, true) |
| 1329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(polygon[i], true, false) |
| 1329 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 1; i < polygon.Length; i++) |
| 1329 | variable-initializer | 변수의 초기값을 지정합니다: i = 1 |
| 1330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 1330 | return | 호출자에게 값 또는 제어를 반환합니다: return geometry; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PolygonGeometry"]
 N0["L1328 using"]
 M -->|포함| N0
 N1["L1329 for"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawPolygon` · L1332–1337

[Drilling.UI/Views/CManualInspectionMapControl.cs:1332–1337](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1332-L1337)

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
| 1334 | AxisAligned | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1338 |
| 1335 | context.DrawRectangle | unresolved | None |
| 1335 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:815 |
| 1336 | context.DrawGeometry | unresolved | None |
| 1336 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1325 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisAligned(polygon) |
| 1334 | if | 조건에 따라 분기합니다: if (AxisAligned(polygon)) |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(fill, outline, Bounds(polygon)) |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(polygon) |
| 1336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(fill, outline, PolygonGeometry(polygon)) |
| 1336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PolygonGeometry(polygon) |
| 1336 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawPolygon"]
 N0["L1334 if"]
 M -->|포함| N0
 N1["L1336 else"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisAligned` · L1338–1339

[Drilling.UI/Views/CManualInspectionMapControl.cs:1338–1339](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1338-L1339)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:897–897](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L897-L897) | AxisAligned | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1334–1334](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1334-L1334) | AxisAligned | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1338 | Math.Abs | candidate | OverloadResolutionFailure |
| 1338 | Math.Abs | candidate | OverloadResolutionFailure |
| 1339 | Math.Abs | candidate | OverloadResolutionFailure |
| 1339 | Math.Abs | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].Y - polygon[1].Y) |
| 1338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].X - polygon[3].X) |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].X - polygon[1].X) |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].Y - polygon[3].Y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ContainsPolygon` · L1340–1350

[Drilling.UI/Views/CManualInspectionMapControl.cs:1340–1350](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1340-L1350)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1380–1380](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1380-L1380) | ContainsPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1390–1390](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1390-L1390) | ContainsPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1408–1408](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1408-L1408) | ContainsPolygon | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1342 | local-declaration | 지역 변수를 선언합니다: var positive = false; |
| 1342 | local-declaration | 지역 변수를 선언합니다: var negative = false; |
| 1342 | variable-initializer | 변수의 초기값을 지정합니다: positive = false |
| 1342 | variable-initializer | 변수의 초기값을 지정합니다: negative = false |
| 1343 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 1343 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < polygon.Length; i++) |
| 1345 | local-declaration | 지역 변수를 선언합니다: var a = polygon[i]; |
| 1345 | local-declaration | 지역 변수를 선언합니다: var b = polygon[(i + 1) % polygon.Length]; |
| 1345 | variable-initializer | 변수의 초기값을 지정합니다: a = polygon[i] |
| 1345 | variable-initializer | 변수의 초기값을 지정합니다: b = polygon[(i + 1) % polygon.Length] |
| 1346 | local-declaration | 지역 변수를 선언합니다: var cross = (b.X - a.X) * (at.Y - a.Y) - (b.Y - a.Y) * (at.X - a.X); |
| 1346 | variable-initializer | 변수의 초기값을 지정합니다: cross = (b.X - a.X) * (at.Y - a.Y) - (b.Y - a.Y) * (at.X - a.X) |
| 1347 | assignment | 값을 대상에 대입합니다: positive &#124;= cross > .000001 |
| 1347 | assignment | 값을 대상에 대입합니다: negative &#124;= cross < -.000001 |
| 1349 | return | 호출자에게 값 또는 제어를 반환합니다: return !(positive && negative); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ContainsPolygon"]
 N0["L1343 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TileTextBrush` · L1351–1357

[Drilling.UI/Views/CManualInspectionMapControl.cs:1351–1357](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1351-L1357)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:909–909](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L909-L909) | TileTextBrush | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1056–1056](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1056-L1056) | TileTextBrush | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1355 | Linear | candidate | OverloadResolutionFailure |
| 1355 | Linear | candidate | OverloadResolutionFailure |
| 1355 | Linear | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1353 | if | 조건에 따라 분기합니다: if (fill is not SolidColorBrush solid) |
| 1353 | return | 호출자에게 값 또는 제어를 반환합니다: return Brushes.Black; |
| 1355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.R) |
| 1355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.G) |
| 1355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.B) |
| 1355 | local-declaration | 지역 변수를 선언합니다: var luminance = .2126 * Linear(solid.Color.R) + .7152 * Linear(solid.Color.G) + .0722 * Linear(solid.Color.B); |
| 1355 | variable-initializer | 변수의 초기값을 지정합니다: luminance = .2126 * Linear(solid.Color.R) + .7152 * Linear(solid.Color.G) + .0722 * Linear(solid.Color.B) |
| 1356 | conditional-expression | 조건에 따라 결과식을 선택합니다: (luminance + .05) / .05 >= 1.05 / (luminance + .05) ? Brushes.Black : Brushes.White |
| 1356 | return | 호출자에게 값 또는 제어를 반환합니다: return (luminance + .05) / .05 >= 1.05 / (luminance + .05) ? Brushes.Black : Brushes.White; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TileTextBrush"]
 N0["L1353 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Linear` · L1354–1354

[Drilling.UI/Views/CManualInspectionMapControl.cs:1354–1354](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1354-L1354)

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
| 1354 | Math.Pow | resolved | double System.Math.Pow(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Pow((value + .055) / 1.055, 2.4) |
| 1354 | conditional-expression | 조건에 따라 결과식을 선택합니다: value <= .04045 ? value / 12.92 : Math.Pow((value + .055) / 1.055, 2.4) |
| 1354 | local-declaration | 지역 변수를 선언합니다: var value = channel / 255d; |
| 1354 | return | 호출자에게 값 또는 제어를 반환합니다: return value <= .04045 ? value / 12.92 : Math.Pow((value + .055) / 1.055, 2.4); |
| 1354 | variable-initializer | 변수의 초기값을 지정합니다: value = channel / 255d |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddHit` · L1358–1371

[Drilling.UI/Views/CManualInspectionMapControl.cs:1358–1371](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1358-L1371)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:985–985](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L985-L985) | AddHit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1360 | _hits.Add | resolved | void System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)>.Add((Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)) |
| 1362 | _hitPolygons.Add | resolved | void System.Collections.Generic.List<Point[]?>.Add(Point[]?) |
| 1363 | Rect.Intersect | unresolved | None |
| 1368 | _hitBuckets.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.TryGetValue((int X, int Y), out System.Collections.Generic.List<int>) |
| 1369 | bucket.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Add((point, rect)) |
| 1360 | local-declaration | 지역 변수를 선언합니다: var index = _hits.Count; |
| 1360 | variable-initializer | 변수의 초기값을 지정합니다: index = _hits.Count |
| 1361 | assignment | 값을 대상에 대입합니다: _hitByKey[point.Key] = index |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitPolygons.Add(polygon) |
| 1363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rect.Intersect(rect, viewport) |
| 1363 | local-declaration | 지역 변수를 선언합니다: var clipped = Rect.Intersect(rect, viewport); |
| 1363 | variable-initializer | 변수의 초기값을 지정합니다: clipped = Rect.Intersect(rect, viewport) |
| 1364 | if | 조건에 따라 분기합니다: if (clipped.IsEmpty) |
| 1364 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1365 | variable-initializer | 변수의 초기값을 지정합니다: y = (int)(clipped.Top / 32) |
| 1365 | for | 초기화·조건·증감이 있는 반복입니다: for (var y = (int)(clipped.Top / 32); y <= (int)(clipped.Bottom / 32); y++) |
| 1366 | variable-initializer | 변수의 초기값을 지정합니다: x = (int)(clipped.Left / 32) |
| 1366 | for | 초기화·조건·증감이 있는 반복입니다: for (var x = (int)(clipped.Left / 32); x <= (int)(clipped.Right / 32); x++) |
| 1368 | assignment | 값을 대상에 대입합니다: _hitBuckets[(x, y)] = bucket = [] |
| 1368 | assignment | 값을 대상에 대입합니다: bucket = [] |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.TryGetValue((x, y), out var bucket) |
| 1368 | if | 조건에 따라 분기합니다: if (!_hitBuckets.TryGetValue((x, y), out var bucket)) |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.Add(index) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddHit"]
 N0["L1364 if"]
 M -->|포함| N0
 N1["L1365 for"]
 M -->|포함| N1
 N2["L1366 for"]
 N1 -->|포함| N2
 N3["L1368 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Hit` · L1372–1383

[Drilling.UI/Views/CManualInspectionMapControl.cs:1372–1383](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1372-L1383)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1453–1453](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1453-L1453) | Hit | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1598–1598](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1598-L1598) | Hit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1374 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1374 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1375 | HitAllCells | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1414 |
| 1376 | _hitBuckets.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.TryGetValue((int X, int Y), out System.Collections.Generic.List<int>) |
| 1380 | _hits[index].Bounds.Contains | unresolved | None |
| 1380 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1340 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.X) |
| 1374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.Y) |
| 1374 | if | 조건에 따라 분기합니다: if (!double.IsFinite(point.X) &#124;&#124; !double.IsFinite(point.Y) &#124;&#124; point.X < 0 &#124;&#124; point.Y < 0 &#124;&#124; point.X > ActualWidth &#124;&#124; point.Y > ActualHeight) |
| 1374 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(point) |
| 1375 | if | 조건에 따라 분기합니다: if (HitAllCells(point)) |
| 1375 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.TryGetValue(((int)(point.X / 32), (int)(point.Y / 32)), out var bucket) |
| 1376 | if | 조건에 따라 분기합니다: if (!_hitBuckets.TryGetValue(((int)(point.X / 32), (int)(point.Y / 32)), out var bucket)) |
| 1376 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1377 | variable-initializer | 변수의 초기값을 지정합니다: i = bucket.Count - 1 |
| 1377 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = bucket.Count - 1; i >= 0; i--) |
| 1379 | local-declaration | 지역 변수를 선언합니다: var index = bucket[i]; |
| 1379 | variable-initializer | 변수의 초기값을 지정합니다: index = bucket[i] |
| 1380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits[index].Bounds.Contains(point) |
| 1380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, point) |
| 1380 | if | 조건에 따라 분기합니다: if (_hits[index].Bounds.Contains(point) && (_hitPolygons[index] is not { } polygon &#124;&#124; ContainsPolygon(polygon, point))) |
| 1380 | return | 호출자에게 값 또는 제어를 반환합니다: return _hits[index].Point; |
| 1382 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Hit"]
 N0["L1374 if"]
 M -->|포함| N0
 N1["L1375 if"]
 M -->|포함| N1
 N2["L1376 if"]
 M -->|포함| N2
 N3["L1377 for"]
 M -->|포함| N3
 N4["L1380 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitCell` · L1385–1393

[Drilling.UI/Views/CManualInspectionMapControl.cs:1385–1393](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1385-L1393)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1401–1401](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1401-L1401) | HitCell | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1421–1421](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1421-L1421) | HitCell | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1449–1449](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1449-L1449) | HitCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1389 | _cellLabels[i].Bounds.Contains | unresolved | None |
| 1390 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1340 |
| 1391 | Screen(_cellHeaders[i].Header).Contains | unresolved | None |
| 1391 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1298 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1387 | if | 조건에 따라 분기합니다: if (_showCellOverview) |
| 1388 | variable-initializer | 변수의 초기값을 지정합니다: i = _cellLabels.Count - 1 |
| 1388 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = _cellLabels.Count - 1; i >= 0; i--) |
| 1389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels[i].Bounds.Contains(at) |
| 1389 | if | 조건에 따라 분기합니다: if (_cellLabels[i].Bounds.Contains(at) && (_cellLabels[i].CellPolygon is not { } polygon &#124;&#124; ContainsPolygon(polygon, at))) |
| 1390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, at) |
| 1390 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellLabels[i].CellNo; |
| 1391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_cellHeaders[i].Header).Contains(at) |
| 1391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_cellHeaders[i].Header) |
| 1391 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = _cellHeaders.Count - 1; i >= 0; i--) |
| 1391 | if | 조건에 따라 분기합니다: if (Screen(_cellHeaders[i].Header).Contains(at)) |
| 1391 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellHeaders[i].CellNo; |
| 1391 | variable-initializer | 변수의 초기값을 지정합니다: i = _cellHeaders.Count - 1 |
| 1392 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HitCell"]
 N0["L1387 if"]
 M -->|포함| N0
 N1["L1388 for"]
 N0 -->|포함| N1
 N2["L1389 if"]
 N1 -->|포함| N2
 N3["L1391 for"]
 M -->|포함| N3
 N4["L1391 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitOverviewCell` · L1394–1413

[Drilling.UI/Views/CManualInspectionMapControl.cs:1394–1413](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1394-L1413)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1473–1473](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1473-L1473) | HitOverviewCell | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1594–1594](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1594-L1594) | HitOverviewCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1396 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1396 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1398 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:387 |
| 1401 | HitCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1385 |
| 1404 | new Point | unresolved | None |
| 1408 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1340 |
| 1409 | _frames[i].Bounds.Contains | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1396 | if | 조건에 따라 분기합니다: if ((!_showCellOverview && !NavigateCellHeadersOnClick) &#124;&#124; !double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y) &#124;&#124; at.X<0 &#124;&#124; at.Y<0 &#124;&#124; at.X>ActualWidth &#124;&#124; at.Y>ActualHeight) |
| 1397 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1401 | if | 조건에 따라 분기합니다: if (HitCell(at) is int headerCell) |
| 1401 | return | 호출자에게 값 또는 제어를 반환합니다: return headerCell; |
| 1403 | if | 조건에 따라 분기합니다: if (!_showCellOverview) |
| 1403 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom) |
| 1404 | local-declaration | 지역 변수를 선언합니다: var modelAt=new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom); |
| 1404 | variable-initializer | 변수의 초기값을 지정합니다: modelAt=new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom) |
| 1405 | variable-initializer | 변수의 초기값을 지정합니다: i=_frames.Count-1 |
| 1405 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=_frames.Count-1; i>=0; i--) |
| 1407 | conditional-expression | 조건에 따라 결과식을 선택합니다: _showCellOverview && _hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt) |
| 1407 | local-declaration | 지역 변수를 선언합니다: var inside=_showCellOverview && _hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt); |
| 1407 | variable-initializer | 변수의 초기값을 지정합니다: inside=_showCellOverview && _hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt) |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(_overviewFrames[i],modelAt) |
| 1409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames[i].Bounds.Contains(modelAt) |
| 1410 | if | 조건에 따라 분기합니다: if (inside) |
| 1410 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellHeaders[i].CellNo; |
| 1412 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HitOverviewCell"]
 N0["L1396 if"]
 M -->|포함| N0
 N1["L1401 if"]
 M -->|포함| N1
 N2["L1403 if"]
 M -->|포함| N2
 N3["L1405 for"]
 M -->|포함| N3
 N4["L1410 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitAllCells` · L1414–1416

[Drilling.UI/Views/CManualInspectionMapControl.cs:1414–1416](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1414-L1416)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1375–1375](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1375-L1375) | HitAllCells | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1419–1419](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1419-L1419) | HitAllCells | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1415 | _allCellsButton.Contains | unresolved | None |
| 1416 | _cellHeaders.Any | resolved | bool System.Collections.Generic.IEnumerable<(int CellNo, Rect Header, Rect AllCells)>.Any<(int CellNo, Rect Header, Rect AllCells)>(System.Func<(int CellNo, Rect Header, Rect AllCells), bool>) |
| 1416 | Screen(header.AllCells).Contains | unresolved | None |
| 1416 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1298 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _allCellsButton.Contains(at) |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Any(header => !header.AllCells.IsEmpty && Screen(header.AllCells).Contains(at)) |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(header.AllCells).Contains(at) |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(header.AllCells) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ActivateCellHeader` · L1417–1433

[Drilling.UI/Views/CManualInspectionMapControl.cs:1417–1433](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1417-L1433)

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
| 1419 | HitAllCells | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1414 |
| 1420 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |
| 1420 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 1421 | HitCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1385 |
| 1422 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |
| 1423 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<int>.Invoke(object?, int) |
| 1426 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1427 | _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1427 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1428 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1428 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1428 | points.Select(point => point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1428 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1429 | points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1429 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1430 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(at) |
| 1419 | if | 조건에 따라 분기합니다: if (HitAllCells(at)) |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 1420 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1421 | if | 조건에 따라 분기합니다: if (cell is null) |
| 1421 | local-declaration | 지역 변수를 선언합니다: var cell = HitCell(at); |
| 1421 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1421 | variable-initializer | 변수의 초기값을 지정합니다: cell = HitCell(at) |
| 1422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, cell.Value) |
| 1423 | if | 조건에 따라 분기합니다: if (_showCellOverview &#124;&#124; !control) |
| 1424 | else | 앞 조건이 거짓인 경로입니다: else |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value) |
| 1426 | local-declaration | 지역 변수를 선언합니다: var enabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value)?.Enabled != false; |
| 1426 | variable-initializer | 변수의 초기값을 지정합니다: enabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value)?.Enabled != false |
| 1427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray() |
| 1427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled) |
| 1427 | local-declaration | 지역 변수를 선언합니다: var points = _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray(); |
| 1427 | variable-initializer | 변수의 초기값을 지정합니다: points = _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray() |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToArray() |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(points.Select(point => point.Key).ToArray(), points[0].Key, additive: true, toggle: points.All(point => _selected.Contains(point.Key)))) |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points.Select(point => point.Key).ToArray(), points[0].Key, additive: true, toggle: points.All(point => _selected.Contains(point.Key))) |
| 1428 | if | 조건에 따라 분기합니다: if (points.Length > 0) |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.All(point => _selected.Contains(point.Key)) |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke($"셀 {cell.Value}에는 선택할 측정 대상이 없습니다.") |
| 1430 | else | 앞 조건이 거짓인 경로입니다: else |
| 1432 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ActivateCellHeader"]
 N0["L1419 if"]
 M -->|포함| N0
 N1["L1421 if"]
 M -->|포함| N1
 N2["L1423 if"]
 M -->|포함| N2
 N3["L1424 else"]
 N2 -->|포함| N3
 N4["L1428 if"]
 N3 -->|포함| N4
 N5["L1430 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeftButtonDown` · L1435–1443

[Drilling.UI/Views/CManualInspectionMapControl.cs:1435–1443](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1435-L1443)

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
| 1437 | base.OnMouseLeftButtonDown | unresolved | None |
| 1439 | Focus | unresolved | None |
| 1440 | BeginPointerGesture | candidate | OverloadResolutionFailure |
| 1440 | e.GetPosition | unresolved | None |
| 1441 | CaptureMouse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeftButtonDown(e) |
| 1438 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1438 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1438 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1439 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginPointerGesture(e.GetPosition(this),Keyboard.Modifiers,e.ClickCount) |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CaptureMouse() |
| 1441 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1442 | assignment | 값을 대상에 대입합니다: e.Handled=true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeftButtonDown"]
 N0["L1438 if"]
 M -->|포함| N0
 N1["L1441 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginPointerGesture` · L1445–1476

[Drilling.UI/Views/CManualInspectionMapControl.cs:1445–1476](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1445-L1476)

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
| 1447 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1447 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1448 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |
| 1449 | HitCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1385 |
| 1453 | Hit | resolved | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1372 |
| 1455 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1501 |
| 1458 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1458 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1459 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1459 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1463 | TryResetOnDoubleClick | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryResetOnDoubleClick(int) · Drilling.UI/Views/CManualInspectionMapControl.cs:1478 |
| 1464 | modifiers.HasFlag | unresolved | None |
| 1467 | ActivateCellHeader | candidate | OverloadResolutionFailure |
| 1467 | modifiers.HasFlag | unresolved | None |
| 1468 | RememberSelectionBeforeClick | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() · Drilling.UI/Views/CManualInspectionMapControl.cs:1489 |
| 1471 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1501 |
| 1472 | modifiers.HasFlag | unresolved | None |
| 1473 | HitOverviewCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1394 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1447 | if | 조건에 따라 분기합니다: if (!double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y)) |
| 1447 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1448 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1449 | local-declaration | 지역 변수를 선언합니다: var navigateCells = _showCellOverview &#124;&#124; (NavigateCellHeadersOnClick && HitCell(at) is not null); |
| 1449 | variable-initializer | 변수의 초기값을 지정합니다: navigateCells = _showCellOverview &#124;&#124; (NavigateCellHeadersOnClick && HitCell(at) is not null) |
| 1450 | local-declaration | 지역 변수를 선언합니다: var followedOverviewClick = clickCount >= 2 && _previousPressWasOverview; |
| 1450 | variable-initializer | 변수의 초기값을 지정합니다: followedOverviewClick = clickCount >= 2 && _previousPressWasOverview |
| 1451 | assignment | 값을 대상에 대입합니다: _previousPressWasOverview = navigateCells |
| 1452 | if | 조건에 따라 분기합니다: if (clickCount == 2 && !followedOverviewClick && !navigateCells && !IsPanTool && modifiers == ModifierKeys.None && Hit(at) is { IsMasked: false } inputPoint) |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(at) |
| 1455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1456 | if | 조건에 따라 분기합니다: if (!_snapshot.IsBusy && !_snapshot.IsOffsetEditPending) |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([inputPoint.Key], inputPoint.Key)) |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([inputPoint.Key], inputPoint.Key) |
| 1459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [inputPoint.Key], _snapshot.Version)) |
| 1459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [inputPoint.Key], _snapshot.Version) |
| 1461 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryResetOnDoubleClick(clickCount) |
| 1463 | if | 조건에 따라 분기합니다: if (TryResetOnDoubleClick(clickCount)) |
| 1463 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Alt) |
| 1464 | local-declaration | 지역 변수를 선언합니다: var pan=IsPanTool &#124;&#124; modifiers.HasFlag(ModifierKeys.Alt); |
| 1464 | variable-initializer | 변수의 초기값을 지정합니다: pan=IsPanTool &#124;&#124; modifiers.HasFlag(ModifierKeys.Alt) |
| 1467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActivateCellHeader(at,modifiers.HasFlag(ModifierKeys.Control)) |
| 1467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1467 | if | 조건에 따라 분기합니다: if (!pan && !navigateCells && ActivateCellHeader(at,modifiers.HasFlag(ModifierKeys.Control))) |
| 1467 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RememberSelectionBeforeClick() |
| 1469 | assignment | 값을 대상에 대입합니다: _gesture = true |
| 1469 | assignment | 값을 대상에 대입합니다: _moved = false |
| 1470 | assignment | 값을 대상에 대입합니다: _panning = pan |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1471 | if | 조건에 따라 분기합니다: if (_panning) |
| 1472 | assignment | 값을 대상에 대입합니다: _additive = modifiers.HasFlag(ModifierKeys.Control) |
| 1472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1473 | assignment | 값을 대상에 대입합니다: _overviewClickCell=!pan?HitOverviewCell(at):null |
| 1473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(at) |
| 1473 | conditional-expression | 조건에 따라 결과식을 선택합니다: !pan?HitOverviewCell(at):null |
| 1474 | assignment | 값을 대상에 대입합니다: _start = _last = at |
| 1474 | assignment | 값을 대상에 대입합니다: _last = at |
| 1474 | assignment | 값을 대상에 대입합니다: _startPan = _pan |
| 1475 | assignment | 값을 대상에 대입합니다: Cursor = _panning ? Cursors.ScrollAll : Cursors.Cross |
| 1475 | conditional-expression | 조건에 따라 결과식을 선택합니다: _panning ? Cursors.ScrollAll : Cursors.Cross |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BeginPointerGesture"]
 N0["L1447 if"]
 M -->|포함| N0
 N1["L1448 if"]
 M -->|포함| N1
 N2["L1452 if"]
 M -->|포함| N2
 N3["L1456 if"]
 N2 -->|포함| N3
 N4["L1463 if"]
 M -->|포함| N4
 N5["L1467 if"]
 M -->|포함| N5
 N6["L1471 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryResetOnDoubleClick` · L1478–1487

[Drilling.UI/Views/CManualInspectionMapControl.cs:1478–1487](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1478-L1487)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1463–1463](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1463-L1463) | TryResetOnDoubleClick | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1483 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1501 |
| 1484 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1485 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1485 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1486 | ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1480 | if | 조건에 따라 분기합니다: if (clickCount < 2) |
| 1480 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1481 | conditional-expression | 조건에 따라 결과식을 선택합니다: _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null |
| 1481 | local-declaration | 지역 변수를 선언합니다: var before = _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null; |
| 1481 | variable-initializer | 변수의 초기값을 지정합니다: before = _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null |
| 1483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(before.Keys) |
| 1484 | if | 조건에 따라 분기합니다: if (before is not null && (!_selected.SetEquals(before.Keys) &#124;&#124; _focusKey != before.FocusKey)) |
| 1485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(before.Keys, before.FocusKey, clearFocus: before.FocusKey is null)) |
| 1485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(before.Keys, before.FocusKey, clearFocus: before.FocusKey is null) |
| 1486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetView() |
| 1486 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryResetOnDoubleClick"]
 N0["L1480 if"]
 M -->|포함| N0
 N1["L1484 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RememberSelectionBeforeClick` · L1489–1493

[Drilling.UI/Views/CManualInspectionMapControl.cs:1489–1493](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1489-L1493)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1468–1468](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1468-L1468) | RememberSelectionBeforeClick | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1491 | new | resolved | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection.ClickSelection(string[], string?, long, string) · Drilling.UI/Views/CManualInspectionMapControl.cs:90 |
| 1491 | _selected.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1491 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = new(_selected.ToArray(), _focusKey, _snapshot.Version, _layoutSignature) |
| 1491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_selected.ToArray(), _focusKey, _snapshot.Version, _layoutSignature) |
| 1491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.ToArray() |
| 1492 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompleteClickSelectionTracking` · L1495–1499

[Drilling.UI/Views/CManualInspectionMapControl.cs:1495–1499](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1495-L1499)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1585–1585](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1585-L1585) | CompleteClickSelectionTracking | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1497 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1501 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1497 | if | 조건에 따라 분기합니다: if (panning &#124;&#124; moved) |
| 1497 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1498 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = _selectionBeforeClick is not null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompleteClickSelectionTracking"]
 N0["L1497 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InvalidateClickSelection` · L1501–1501

[Drilling.UI/Views/CManualInspectionMapControl.cs:1501–1501](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1501-L1501)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:291–291](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L291-L291) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L294-L294) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1455–1455](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1455-L1455) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1471–1471](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1471-L1471) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1483–1483](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1483-L1483) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1497–1497](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1497-L1497) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1572–1572](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1572-L1572) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1776–1776](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1776-L1776) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1847–1847](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1847-L1847) | InvalidateClickSelection | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1501 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = null |
| 1501 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseMove` · L1503–1534

[Drilling.UI/Views/CManualInspectionMapControl.cs:1503–1534](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1503-L1534)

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
| 1505 | base.OnMouseMove | unresolved | None |
| 1506 | e.GetPosition | unresolved | None |
| 1509 | UpdatePointerGesture | candidate | OverloadResolutionFailure |
| 1511 | HitOverviewCell | candidate | OverloadResolutionFailure |
| 1512 | HitCell | candidate | OverloadResolutionFailure |
| 1513 | HitAllCells | candidate | OverloadResolutionFailure |
| 1517 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1518 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1522 | Equals | candidate | OverloadResolutionFailure |
| 1524 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:1024 |
| 1528 | Hit | candidate | OverloadResolutionFailure |
| 1531 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:1024 |
| 1532 | BuildShotToolTip | resolved | string Drilling.UI.Views.CManualInspectionMapControl.BuildShotToolTip(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1536 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseMove(e) |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1506 | local-declaration | 지역 변수를 선언합니다: var at = e.GetPosition(this); |
| 1506 | variable-initializer | 변수의 초기값을 지정합니다: at = e.GetPosition(this) |
| 1507 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1509 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdatePointerGesture(at) |
| 1509 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(at) |
| 1511 | local-declaration | 지역 변수를 선언합니다: var overviewCell=HitOverviewCell(at); |
| 1511 | variable-initializer | 변수의 초기값을 지정합니다: overviewCell=HitOverviewCell(at) |
| 1512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1512 | local-declaration | 지역 변수를 선언합니다: var cell = overviewCell ?? HitCell(at); |
| 1512 | variable-initializer | 변수의 초기값을 지정합니다: cell = overviewCell ?? HitCell(at) |
| 1513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(at) |
| 1513 | local-declaration | 지역 변수를 선언합니다: var allCells = HitAllCells(at); |
| 1513 | variable-initializer | 변수의 초기값을 지정합니다: allCells = HitAllCells(at) |
| 1514 | if | 조건에 따라 분기합니다: if (cell.HasValue &#124;&#124; allCells) |
| 1516 | local-declaration | 지역 변수를 선언합니다: var hadHover = _hoverKey is not null; |
| 1516 | variable-initializer | 변수의 초기값을 지정합니다: hadHover = _hoverKey is not null |
| 1517 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 1517 | assignment | 값을 대상에 대입합니다: Cursor = IsReadOnly ? Cursors.Arrow : IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Alt) |
| 1517 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? Cursors.Arrow : IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1517 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell) |
| 1518 | local-declaration | 지역 변수를 선언합니다: var disabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell)?.Enabled == false; |
| 1518 | variable-initializer | 변수의 초기값을 지정합니다: disabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell)?.Enabled == false |
| 1519 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? $"셀 {cell}" + (disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset") : allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview &#124;&#124; NavigateCellHeadersO |
| 1519 | local-declaration | 지역 변수를 선언합니다: var tip = IsReadOnly ? $"셀 {cell}" + (disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset") : allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview &#124;&#124; NavigateCe |
| 1519 | variable-initializer | 변수의 초기값을 지정합니다: tip = IsReadOnly ? $"셀 {cell}" + (disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset") : allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview &#124;&#124; NavigateCellHe |
| 1520 | conditional-expression | 조건에 따라 결과식을 선택합니다: disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset" |
| 1520 | conditional-expression | 조건에 따라 결과식을 선택합니다: UseCompactShotToolTips ? "" : " · 현재 Review Offset" |
| 1521 | conditional-expression | 조건에 따라 결과식을 선택합니다: allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview &#124;&#124; NavigateCellHeadersOnClick ? " 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택" : " 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제") |
| 1521 | conditional-expression | 조건에 따라 결과식을 선택합니다: disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview &#124;&#124; NavigateCellHeadersOnClick ? " 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택" : " 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제" |
| 1521 | conditional-expression | 조건에 따라 결과식을 선택합니다: _showCellOverview &#124;&#124; NavigateCellHeadersOnClick ? " 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택" : " 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제" |
| 1522 | assignment | 값을 대상에 대입합니다: _tip.Content = tip |
| 1522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(_tip.Content, tip) |
| 1522 | if | 조건에 따라 분기합니다: if (!Equals(_tip.Content, tip)) |
| 1523 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = true |
| 1524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1524 | if | 조건에 따라 분기합니다: if (hadHover) |
| 1525 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1527 | assignment | 값을 대상에 대입합니다: Cursor = IsReadOnly ? Cursors.Arrow : IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1527 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? Cursors.Arrow : IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1527 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(at) |
| 1528 | local-declaration | 지역 변수를 선언합니다: var point = Hit(at); |
| 1528 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(at) |
| 1529 | if | 조건에 따라 분기합니다: if (_hoverKey == point?.Key && (point is not null &#124;&#124; !_tip.IsOpen)) |
| 1529 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1530 | assignment | 값을 대상에 대입합니다: _hoverKey = point?.Key |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1532 | assignment | 값을 대상에 대입합니다: _tip.Content = point is null ? null : BuildShotToolTip(point) |
| 1532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildShotToolTip(point) |
| 1532 | conditional-expression | 조건에 따라 결과식을 선택합니다: point is null ? null : BuildShotToolTip(point) |
| 1533 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = point is not null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseMove"]
 N0["L1507 if"]
 M -->|포함| N0
 N1["L1514 if"]
 M -->|포함| N1
 N2["L1522 if"]
 N1 -->|포함| N2
 N3["L1524 if"]
 N1 -->|포함| N3
 N4["L1529 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildShotToolTip` · L1536–1560

[Drilling.UI/Views/CManualInspectionMapControl.cs:1536–1560](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1536-L1560)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1532–1532](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1532-L1532) | BuildShotToolTip | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1538 | PointDisplayIdentity | resolved | string Drilling.UI.Views.CManualInspectionMapControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1143 |
| 1541 | DisplayPair | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1126 |
| 1543 | DisplayPair | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1126 |
| 1543 | CManualInspectionDrawing.MeasurementOrigin | resolved | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1969 |
| 1549 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1546 |
| 1549 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1546 |
| 1553 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1546 |
| 1553 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1546 |
| 1559 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1546 |
| 1559 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1546 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PointDisplayIdentity(point) |
| 1538 | local-declaration | 지역 변수를 선언합니다: var identity = PointDisplayIdentity(point); |
| 1538 | variable-initializer | 변수의 초기값을 지정합니다: identity = PointDisplayIdentity(point) |
| 1539 | if | 조건에 따라 분기합니다: if (!UseCompactShotToolTips) |
| 1540 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetMode ? $"{identity}\n현재 Review Offset X/Y {DisplayPair(point.BaseXUm, point.BaseYUm)} {DisplayUnit}\n" + (point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음") : $"{ide |
| 1540 | return | 호출자에게 값 또는 제어를 반환합니다: return IsOffsetMode ? $"{identity}\n현재 Review Offset X/Y {DisplayPair(point.BaseXUm, point.BaseYUm)} {DisplayUnit}\n" + (point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음") : |
| 1541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayPair(point.BaseXUm, point.BaseYUm) |
| 1542 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음" |
| 1542 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음" |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayPair(point.MeasurementXUm, point.MeasurementYUm) |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.MeasurementOrigin(point) |
| 1544 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "\nMasking · 측정 제외" : point.Key == _representative ? "\n대표값으로 선택됨" : "" |
| 1544 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Key == _representative ? "\n대표값으로 선택됨" : "" |
| 1548 | if | 조건에 따라 분기합니다: if (_colorMode == "offsetpreview") |
| 1549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementXUm) |
| 1549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementYUm) |
| 1549 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(point.MeasurementXUm)}\nY: {Axis(point.MeasurementYUm)}"; |
| 1550 | if | 조건에 따라 분기합니다: if (IsOffsetMode) |
| 1552 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1552 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(hasValue ? point.BaseXUm : null) |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(hasValue ? point.BaseYUm : null) |
| 1553 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 1553 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 1553 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(hasValue ? point.BaseXUm : null)}\nY: {Axis(hasValue ? point.BaseYUm : null)}"; |
| 1556 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1556 | local-declaration | 지역 변수를 선언합니다: var result = point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정"; |
| 1556 | variable-initializer | 변수의 초기값을 지정합니다: result = point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1557 | conditional-expression | 조건에 따라 결과식을 선택합니다: !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementXUm) |
| 1559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementYUm) |
| 1559 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(point.MeasurementXUm)}\nY: {Axis(point.MeasurementYUm)}\nRESULT: {result}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildShotToolTip"]
 N0["L1539 if"]
 M -->|포함| N0
 N1["L1548 if"]
 M -->|포함| N1
 N2["L1550 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Axis` · L1546–1547

[Drilling.UI/Views/CManualInspectionMapControl.cs:1546–1547](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1546-L1547)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1549–1549](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1549-L1549) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1549–1549](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1549-L1549) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1553–1553](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1553-L1553) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1553–1553](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1553-L1553) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1559–1559](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1559-L1559) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1559–1559](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1559-L1559) | Axis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1546 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:125 |
| 1547 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1116 |
| 1547 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1116 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(value) |
| 1546 | conditional-expression | 조건에 따라 결과식을 선택합니다: CManualInspectionUiPoint.Finite(value) ? $"{DisplayNumber(value, true)} {DisplayUnit}" : DisplayNumber(null) |
| 1547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(value, true) |
| 1547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeftButtonUp` · L1562–1566

[Drilling.UI/Views/CManualInspectionMapControl.cs:1562–1566](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1562-L1566)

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
| 1564 | base.OnMouseLeftButtonUp | unresolved | None |
| 1565 | CompletePointerGesture | candidate | OverloadResolutionFailure |
| 1565 | e.GetPosition | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeftButtonUp(e) |
| 1565 | assignment | 값을 대상에 대입합니다: e.Handled=true |
| 1565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompletePointerGesture(e.GetPosition(this)) |
| 1565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1565 | if | 조건에 따라 분기합니다: if (CompletePointerGesture(e.GetPosition(this))) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeftButtonUp"]
 N0["L1565 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdatePointerGesture` · L1568–1575

[Drilling.UI/Views/CManualInspectionMapControl.cs:1568–1575](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1568-L1575)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1581–1581](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1581-L1581) | UpdatePointerGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1570 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1570 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1572 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1501 |
| 1573 | InvalidateVisual | unresolved | None |
| 1574 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:1024 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1570 | if | 조건에 따라 분기합니다: if (!_gesture &#124;&#124; !double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y)) |
| 1570 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1571 | assignment | 값을 대상에 대입합니다: _last=at |
| 1571 | assignment | 값을 대상에 대입합니다: _moved&#124;=(at-_start).Length>4 |
| 1572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1572 | if | 조건에 따라 분기합니다: if (_moved) |
| 1573 | assignment | 값을 대상에 대입합니다: _pan = _startPan + at - _start |
| 1573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1573 | if | 조건에 따라 분기합니다: if (_panning) |
| 1574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1574 | else | 앞 조건이 거짓인 경로입니다: else |
| 1574 | if | 조건에 따라 분기합니다: if (_moved) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdatePointerGesture"]
 N0["L1570 if"]
 M -->|포함| N0
 N1["L1572 if"]
 M -->|포함| N1
 N2["L1573 if"]
 M -->|포함| N2
 N3["L1574 else"]
 N2 -->|포함| N3
 N4["L1574 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompletePointerGesture` · L1577–1609

[Drilling.UI/Views/CManualInspectionMapControl.cs:1577–1609](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1577-L1609)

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
| 1580 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1580 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1580 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |
| 1581 | UpdatePointerGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdatePointerGesture(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1568 |
| 1584 | ReleaseMouseCapture | unresolved | None |
| 1585 | CompleteClickSelectionTracking | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CompleteClickSelectionTracking(bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1495 |
| 1590 | SelectRectangle | resolved | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1611 |
| 1590 | new Rect | unresolved | None |
| 1594 | HitOverviewCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1394 |
| 1594 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<int>.Invoke(object?, int) |
| 1598 | Hit | resolved | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1372 |
| 1601 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1601 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1602 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1604 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1604 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1605 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1605 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1608 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:1024 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1579 | if | 조건에 따라 분기합니다: if (!_gesture) |
| 1579 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(end.X) |
| 1580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(end.Y) |
| 1580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1580 | if | 조건에 따라 분기합니다: if (!double.IsFinite(end.X) &#124;&#124; !double.IsFinite(end.Y)) |
| 1580 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdatePointerGesture(end) |
| 1582 | local-declaration | 지역 변수를 선언합니다: var panning = _panning; |
| 1582 | local-declaration | 지역 변수를 선언합니다: var moved = _moved; |
| 1582 | local-declaration | 지역 변수를 선언합니다: var additive = _additive; |
| 1582 | variable-initializer | 변수의 초기값을 지정합니다: panning = _panning |
| 1582 | variable-initializer | 변수의 초기값을 지정합니다: moved = _moved |
| 1582 | variable-initializer | 변수의 초기값을 지정합니다: additive = _additive |
| 1583 | assignment | 값을 대상에 대입합니다: _overviewClickCell=null |
| 1583 | assignment | 값을 대상에 대입합니다: _gesture = false |
| 1583 | local-declaration | 지역 변수를 선언합니다: var overviewCell=_overviewClickCell; |
| 1583 | variable-initializer | 변수의 초기값을 지정합니다: overviewCell=_overviewClickCell |
| 1584 | assignment | 값을 대상에 대입합니다: Cursor = IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseMouseCapture() |
| 1584 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompleteClickSelectionTracking(panning, moved) |
| 1586 | if | 조건에 따라 분기합니다: if (!panning) |
| 1588 | if | 조건에 따라 분기합니다: if (moved) |
| 1590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectRectangle(new Rect(_start, end), additive) |
| 1590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(_start, end) |
| 1592 | else | 앞 조건이 거짓인 경로입니다: else |
| 1592 | if | 조건에 따라 분기합니다: if (overviewCell is int cell) |
| 1594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(end) |
| 1594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this,cell) |
| 1594 | if | 조건에 따라 분기합니다: if (HitOverviewCell(end)==cell) |
| 1596 | else | 앞 조건이 거짓인 경로입니다: else |
| 1596 | if | 조건에 따라 분기합니다: if (!_showCellOverview) |
| 1598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(end) |
| 1598 | local-declaration | 지역 변수를 선언합니다: var point = Hit(end); |
| 1598 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(end) |
| 1599 | if | 조건에 따라 분기합니다: if (point?.IsMasked == true) |
| 1601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("Masking 위치는 대표점으로 지정할 수 있으며 이동·측정 대상에서는 제외됩니다.") |
| 1604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([point.Key], point.Key, additive, additive)) |
| 1604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([point.Key], point.Key, additive, additive) |
| 1604 | else | 앞 조건이 거짓인 경로입니다: else |
| 1604 | if | 조건에 따라 분기합니다: if (point is not null) |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], null)) |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], null) |
| 1605 | else | 앞 조건이 거짓인 경로입니다: else |
| 1605 | if | 조건에 따라 분기합니다: if (!additive) |
| 1608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1608 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompletePointerGesture"]
 N0["L1579 if"]
 M -->|포함| N0
 N1["L1580 if"]
 M -->|포함| N1
 N2["L1586 if"]
 M -->|포함| N2
 N3["L1588 if"]
 N2 -->|포함| N3
 N4["L1592 else"]
 N3 -->|포함| N4
 N5["L1592 if"]
 N3 -->|포함| N5
 N6["L1594 if"]
 N4 -->|포함| N6
 N7["L1596 else"]
 N4 -->|포함| N7
 N8["L1596 if"]
 N4 -->|포함| N8
 N9["L1599 if"]
 N7 -->|포함| N9
 N10["L1604 else"]
 N9 -->|포함| N10
 N11["L1604 if"]
 N9 -->|포함| N11
 N12["L1605 else"]
 N10 -->|포함| N12
 N13["L1605 if"]
 N10 -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectRectangle` · L1611–1616

[Drilling.UI/Views/CManualInspectionMapControl.cs:1611–1616](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1611-L1616)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1590–1590](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1590-L1590) | SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L89-L89) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L91-L91) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L127-L127) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L117-L117) | map.SelectRectangle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1613 | _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray | unresolved | None |
| 1613 | _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select | unresolved | None |
| 1613 | _hits.Where | candidate | OverloadResolutionFailure |
| 1613 | rectangle.Contains | unresolved | None |
| 1614 | new Point | unresolved | None |
| 1615 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1615 | new | candidate | OverloadResolutionFailure |
| 1615 | points.Select(x => x.Key).ToArray | unresolved | None |
| 1615 | points.Select | unresolved | None |
| 1615 | points.LastOrDefault | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray() |
| 1613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point) |
| 1613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))) |
| 1613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2)) |
| 1613 | local-declaration | 지역 변수를 선언합니다: var points = _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray(); |
| 1613 | variable-initializer | 변수의 초기값을 지정합니다: points = _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray() |
| 1614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2) |
| 1615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(points.Select(x => x.Key).ToArray(), points.LastOrDefault()?.Key, additive)) |
| 1615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points.Select(x => x.Key).ToArray(), points.LastOrDefault()?.Key, additive) |
| 1615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(x => x.Key).ToArray() |
| 1615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(x => x.Key) |
| 1615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.LastOrDefault() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnLostMouseCapture` · L1618–1622

[Drilling.UI/Views/CManualInspectionMapControl.cs:1618–1622](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1618-L1622)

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
| 1620 | base.OnLostMouseCapture | unresolved | None |
| 1621 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnLostMouseCapture(e) |
| 1621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1621 | if | 조건에 따라 분기합니다: if (_gesture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnLostMouseCapture"]
 N0["L1621 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeave` · L1624–1628

[Drilling.UI/Views/CManualInspectionMapControl.cs:1624–1628](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1624-L1628)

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
| 1626 | base.OnMouseLeave | unresolved | None |
| 1627 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:1024 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeave(e) |
| 1627 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1627 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 1627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1627 | if | 조건에 따라 분기합니다: if (!_gesture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeave"]
 N0["L1627 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseWheel` · L1630–1636

[Drilling.UI/Views/CManualInspectionMapControl.cs:1630–1636](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1630-L1636)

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
| 1632 | base.OnMouseWheel | unresolved | None |
| 1633 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1633 | base.OnMouseWheel | unresolved | None |
| 1634 | ZoomAt | candidate | OverloadResolutionFailure |
| 1634 | Math.Exp | candidate | OverloadResolutionFailure |
| 1634 | Math.Sign | candidate | OverloadResolutionFailure |
| 1634 | e.GetPosition | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseWheel(e) |
| 1632 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1632 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Control) |
| 1633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseWheel(e) |
| 1633 | if | 조건에 따라 분기합니다: if (!Keyboard.Modifiers.HasFlag(ModifierKeys.Control)) |
| 1633 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ZoomAt(Math.Exp(Math.Sign(e.Delta) * 0.14), e.GetPosition(this)) |
| 1634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Exp(Math.Sign(e.Delta) * 0.14) |
| 1634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(e.Delta) |
| 1634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1635 | assignment | 값을 대상에 대입합니다: e.Handled = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseWheel"]
 N0["L1632 if"]
 M -->|포함| N0
 N1["L1633 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseRightButtonDown` · L1638–1661

[Drilling.UI/Views/CManualInspectionMapControl.cs:1638–1661](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1638-L1661)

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
| 1640 | base.OnMouseRightButtonDown | unresolved | None |
| 1645 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |
| 1646 | Hit | candidate | OverloadResolutionFailure |
| 1646 | e.GetPosition | unresolved | None |
| 1648 | Focus | unresolved | None |
| 1651 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1651 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1652 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1656 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1656 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1656 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1657 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1657 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1658 | ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1663 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseRightButtonDown(e) |
| 1642 | assignment | 값을 대상에 대입합니다: previousMenu.IsOpen = false |
| 1642 | if | 조건에 따라 분기합니다: if (ContextMenu is { } previousMenu) |
| 1643 | assignment | 값을 대상에 대입합니다: ContextMenu = null |
| 1644 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1644 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1644 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(e.GetPosition(this)) |
| 1646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1646 | local-declaration | 지역 변수를 선언합니다: var point = Hit(e.GetPosition(this)); |
| 1646 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(e.GetPosition(this)) |
| 1647 | if | 조건에 따라 분기합니다: if (point is null) |
| 1647 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1649 | if | 조건에 따라 분기합니다: if (point.IsMasked) |
| 1651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("Masking 위치는 대표점으로 지정할 수 있으며 이동·측정·보정 대상에서는 제외됩니다.") |
| 1654 | else | 앞 조건이 거짓인 경로입니다: else |
| 1656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([point.Key], point.Key)) |
| 1656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([point.Key], point.Key) |
| 1656 | if | 조건에 따라 분기합니다: if (!_selected.Contains(point.Key)) |
| 1657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1657 | else | 앞 조건이 거짓인 경로입니다: else |
| 1658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowOperationMenu() |
| 1660 | assignment | 값을 대상에 대입합니다: e.Handled = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseRightButtonDown"]
 N0["L1642 if"]
 M -->|포함| N0
 N1["L1644 if"]
 M -->|포함| N1
 N2["L1647 if"]
 M -->|포함| N2
 N3["L1649 if"]
 M -->|포함| N3
 N4["L1654 else"]
 N3 -->|포함| N4
 N5["L1656 if"]
 N4 -->|포함| N5
 N6["L1657 else"]
 N5 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowOperationMenu` · L1663–1734

[Drilling.UI/Views/CManualInspectionMapControl.cs:1663–1734](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1663-L1734)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1658–1658](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1658-L1658) | ShowOperationMenu | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1760–1760](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1760-L1760) | ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L24-L24) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L373-L373) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:393–393](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L393-L393) | initialMap.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L157-L157) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L167-L167) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L171-L171) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L175-L175) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L94-L94) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L97-L97) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L99-L99) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L193-L193) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L198-L198) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L289-L289) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L161-L161) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L207-L207) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L46-L46) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L53-L53) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L63-L63) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L85-L85) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L287-L287) | map.ShowOperationMenu | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1667 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |
| 1669 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1669 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1670 | _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1670 | _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1670 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1670 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1671 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1674 | createMenu | resolved · 동적 구현 선택 가능 | ContextMenu? System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>.Invoke(System.Collections.Generic.IReadOnlyList<string>, string?) |
| 1682 | CManualInspectionDrawing.CreateContextMenu | candidate | OverloadResolutionFailure |
| 1683 | keys.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 1683 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1684 | menu.Items.Add | unresolved | None |
| 1684 | new MenuItem | unresolved | None |
| 1687 | menu.Items.Add | unresolved | None |
| 1687 | new Separator | unresolved | None |
| 1694 | new MenuItem | unresolved | None |
| 1696 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1697 | item.SetResourceReference | unresolved | None |
| 1698 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1698 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1699 | menu.Items.Add | unresolved | None |
| 1701 | menu.Items.Add | unresolved | None |
| 1701 | new Separator | unresolved | None |
| 1702 | new MenuItem | unresolved | None |
| 1705 | force.SetResourceReference | unresolved | None |
| 1706 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1707 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1707 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1708 | menu.Items.Add | unresolved | None |
| 1709 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1710 | _snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1711 | new MenuItem | unresolved | None |
| 1714 | edit.SetResourceReference | unresolved | None |
| 1715 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1716 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1716 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1717 | menu.Items.Add | unresolved | None |
| 1724 | new MenuItem | unresolved | None |
| 1728 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1729 | item.SetResourceReference | unresolved | None |
| 1730 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1730 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1731 | menu.Items.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1665 | if | 조건에 따라 분기합니다: if (IsReadOnly &#124;&#124; ContextMenu?.IsOpen == true) |
| 1665 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1666 | assignment | 값을 대상에 대입합니다: ContextMenu = null |
| 1667 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1668 | if | 조건에 따라 분기합니다: if (_selected.Count == 0 && _focusKey is not null) |
| 1669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([_focusKey], _focusKey)) |
| 1669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([_focusKey], _focusKey) |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray() |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key) |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked) |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(p.Key) |
| 1670 | local-declaration | 지역 변수를 선언합니다: var keys = _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray(); |
| 1670 | variable-initializer | 변수의 초기값을 지정합니다: keys = _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray() |
| 1671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("먼저 작업할 위치를 선택하세요.") |
| 1671 | if | 조건에 따라 분기합니다: if (keys.Length == 0) |
| 1671 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1672 | if | 조건에 따라 분기합니다: if (OperationMenuFactory is { } createMenu) |
| 1674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: createMenu(keys, _focusKey) |
| 1674 | if | 조건에 따라 분기합니다: if (createMenu(keys, _focusKey) is { } custom) |
| 1676 | assignment | 값을 대상에 대입합니다: ContextMenu = custom |
| 1677 | assignment | 값을 대상에 대입합니다: custom.IsOpen = true |
| 1679 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1681 | local-declaration | 지역 변수를 선언합니다: var version = _snapshot.Version; |
| 1681 | variable-initializer | 변수의 초기값을 지정합니다: version = _snapshot.Version |
| 1682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.CreateContextMenu(this) |
| 1682 | local-declaration | 지역 변수를 선언합니다: var menu = CManualInspectionDrawing.CreateContextMenu(this); |
| 1682 | variable-initializer | 변수의 초기값을 지정합니다: menu = CManualInspectionDrawing.CreateContextMenu(this) |
| 1683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Count(key => !_visibleKeys.Contains(key)) |
| 1683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1683 | local-declaration | 지역 변수를 선언합니다: var hidden = keys.Count(key => !_visibleKeys.Contains(key)); |
| 1683 | variable-initializer | 변수의 초기값을 지정합니다: hidden = keys.Count(key => !_visibleKeys.Contains(key)) |
| 1684 | conditional-expression | 조건에 따라 결과식을 선택합니다: hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "" |
| 1684 | assignment | 값을 대상에 대입합니다: Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}" |
| 1684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new MenuItem { Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}", IsEnabled = false }) |
| 1684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}", IsEnabled = false } |
| 1685 | assignment | 값을 대상에 대입합니다: IsEnabled = false |
| 1686 | assignment | 값을 대상에 대입합니다: menu.ToolTip = "숨김 선택도 대상에 포함됩니다. 이동 동작은 대상 확인 후 실행합니다." |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 1688 | foreach | 컬렉션 요소를 순회합니다: foreach (var (title, action) in new[] { ("이동만", EN_MANUAL_INSPECTION_UI_ACTION.Move), ("이동 후 측정", EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure) }) { var item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapsh |
| 1694 | assignment | 값을 대상에 대입합니다: Header = title |
| 1694 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title } |
| 1694 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title }; |
| 1694 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title } |
| 1695 | assignment | 값을 대상에 대입합니다: ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title |
| 1695 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title |
| 1696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(item, true) |
| 1697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(action, keys, version)) |
| 1698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(action, keys, version) |
| 1698 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += (_, _) => OperationRequested?.Invoke(this, new(action, keys, version)) |
| 1699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |
| 1701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 1701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 1702 | assignment | 값을 대상에 대입합니다: Header = $"측정 완료 · OK로 변경 · {keys.Length}점" |
| 1702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." } |
| 1702 | local-declaration | 지역 변수를 선언합니다: var force = new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." }; |
| 1702 | variable-initializer | 변수의 초기값을 지정합니다: force = new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." } |
| 1703 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1704 | assignment | 값을 대상에 대입합니다: ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." |
| 1705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: force.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(force, true) |
| 1707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version)) |
| 1707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version) |
| 1707 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: force.Click += (_, _) => OperationRequested?.Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version)) |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(force) |
| 1709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) |
| 1709 | local-declaration | 지역 변수를 선언합니다: var focus = _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) ?? _snapshot.Points.First(p => p.Key == keys[0]); |
| 1709 | variable-initializer | 변수의 초기값을 지정합니다: focus = _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) ?? _snapshot.Points.First(p => p.Key == keys[0]) |
| 1710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.First(p => p.Key == keys[0]) |
| 1711 | assignment | 값을 대상에 대입합니다: Header = "편차 직접 입력 · " + focus.Key |
| 1711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." } |
| 1711 | local-declaration | 지역 변수를 선언합니다: var edit = new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." }; |
| 1711 | variable-initializer | 변수의 초기값을 지정합니다: edit = new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." } |
| 1712 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1713 | assignment | 값을 대상에 대입합니다: ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." |
| 1714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edit.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(edit, true) |
| 1716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version)) |
| 1716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version) |
| 1716 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: edit.Click += (_, _) => ValueInputRequested?.Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version)) |
| 1717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(edit) |
| 1718 | foreach | 컬렉션 요소를 순회합니다: foreach (var (title, action) in new[] { ("현재 위치 한 점 측정", EN_MANUAL_INSPECTION_UI_ACTION.Measure), ("측정 · 출처 상세", EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint) }) { var item = new MenuItem { Header = title + " · " + focus.Key, IsEnable |
| 1724 | assignment | 값을 대상에 대입합니다: Header = title + " · " + focus.Key |
| 1724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTI… |
| 1724 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACT |
| 1724 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTION. |
| 1725 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending) |
| 1726 | assignment | 값을 대상에 대입합니다: ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 측정하세요." : title |
| 1726 | conditional-expression | 조건에 따라 결과식을 선택합니다: action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 측정하세요." : title |
| 1728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(item, true) |
| 1729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(action, [focus.Key], version)) |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(action, [focus.Key], version) |
| 1730 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += (_, _) => OperationRequested?.Invoke(this, new(action, [focus.Key], version)) |
| 1731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |
| 1733 | assignment | 값을 대상에 대입합니다: ContextMenu = menu |
| 1733 | assignment | 값을 대상에 대입합니다: menu.IsOpen = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowOperationMenu"]
 N0["L1665 if"]
 M -->|포함| N0
 N1["L1668 if"]
 M -->|포함| N1
 N2["L1671 if"]
 M -->|포함| N2
 N3["L1672 if"]
 M -->|포함| N3
 N4["L1674 if"]
 N3 -->|포함| N4
 N5["L1688 foreach"]
 M -->|포함| N5
 N6["L1718 foreach"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnPreviewKeyDown` · L1736–1743

[Drilling.UI/Views/CManualInspectionMapControl.cs:1736–1743](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1736-L1743)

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
| 1738 | base.OnPreviewKeyDown | unresolved | None |
| 1740 | HandleMapKey | candidate | OverloadResolutionFailure |
| 1742 | base.OnPreviewKeyDown | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnPreviewKeyDown(e) |
| 1738 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1738 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1739 | conditional-expression | 조건에 따라 결과식을 선택합니다: e.Key == Key.System ? e.SystemKey : e.Key |
| 1739 | local-declaration | 지역 변수를 선언합니다: var key = e.Key == Key.System ? e.SystemKey : e.Key; |
| 1739 | variable-initializer | 변수의 초기값을 지정합니다: key = e.Key == Key.System ? e.SystemKey : e.Key |
| 1740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HandleMapKey(key, Keyboard.Modifiers, e.IsRepeat) |
| 1740 | if | 조건에 따라 분기합니다: if (HandleMapKey(key, Keyboard.Modifiers, e.IsRepeat)) |
| 1741 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1741 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnPreviewKeyDown(e) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnPreviewKeyDown"]
 N0["L1738 if"]
 M -->|포함| N0
 N1["L1740 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HandleMapKey` · L1745–1763

[Drilling.UI/Views/CManualInspectionMapControl.cs:1745–1763](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1745-L1763)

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
| 1750 | TryCloseOperationMenu | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1765 |
| 1751 | modifiers.HasFlag | unresolved | None |
| 1753 | modifiers.HasFlag | unresolved | None |
| 1754 | PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:361 |
| 1754 | new Vector | unresolved | None |
| 1754 | new Vector | unresolved | None |
| 1754 | new Vector | unresolved | None |
| 1754 | new Vector | unresolved | None |
| 1758 | SelectDirectionalPoint | candidate | OverloadResolutionFailure |
| 1758 | modifiers.HasFlag | unresolved | None |
| 1758 | modifiers.HasFlag | unresolved | None |
| 1759 | modifiers.HasFlag | unresolved | None |
| 1760 | ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1663 |
| 1761 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1749 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen == true) |
| 1750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryCloseOperationMenu() |
| 1750 | return | 호출자에게 값 또는 제어를 반환합니다: return key == Key.Escape && TryCloseOperationMenu(); |
| 1751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Alt) |
| 1751 | if | 조건에 따라 분기합니다: if (modifiers.HasFlag(ModifierKeys.Alt) && key is Key.Left or Key.Right or Key.Up or Key.Down) |
| 1753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1753 | conditional-expression | 조건에 따라 결과식을 선택합니다: modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40 |
| 1753 | local-declaration | 지역 변수를 선언합니다: var step = modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40; |
| 1753 | variable-initializer | 변수의 초기값을 지정합니다: step = modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40 |
| 1754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PanBy(key switch { Key.Left => new Vector(-step, 0), Key.Right => new Vector(step, 0), Key.Up => new Vector(0, -step), _ => new Vector(0, step) }) |
| 1754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-step, 0) |
| 1754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(step, 0) |
| 1754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, -step) |
| 1754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, step) |
| 1754 | switch-expression | 값별 결과식을 선택합니다: key switch { Key.Left => new Vector(-step, 0), Key.Right => new Vector(step, 0), Key.Up => new Vector(0, -step), _ => new Vector(0, step) } |
| 1755 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1757 | if | 조건에 따라 분기합니다: if (key is Key.Left or Key.Right or Key.Up or Key.Down) |
| 1758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectDirectionalPoint(key, modifiers.HasFlag(ModifierKeys.Control), modifiers.HasFlag(ModifierKeys.Shift)) |
| 1758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1758 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1759 | if | 조건에 따라 분기합니다: if (key == Key.Space &#124;&#124; key == Key.Apps &#124;&#124; key == Key.F10 && modifiers.HasFlag(ModifierKeys.Shift)) |
| 1760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowOperationMenu() |
| 1760 | if | 조건에 따라 분기합니다: if (!isRepeat) |
| 1760 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1761 | if | 조건에 따라 분기합니다: if (key == Key.Escape && _gesture) |
| 1761 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1762 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HandleMapKey"]
 N0["L1749 if"]
 M -->|포함| N0
 N1["L1751 if"]
 M -->|포함| N1
 N2["L1754 switch-expression"]
 N1 -->|포함| N2
 N3["L1757 if"]
 M -->|포함| N3
 N4["L1759 if"]
 M -->|포함| N4
 N5["L1760 if"]
 N4 -->|포함| N5
 N6["L1761 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryCloseOperationMenu` · L1765–1771

[Drilling.UI/Views/CManualInspectionMapControl.cs:1765–1771](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1765-L1771)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L369-L369) | TryCloseOperationMenu | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1750–1750](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1750-L1750) | TryCloseOperationMenu | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1769 | Focus | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1767 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen != true) |
| 1767 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1768 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 1769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1770 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryCloseOperationMenu"]
 N0["L1767 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectDirectionalPoint` · L1773–1827

[Drilling.UI/Views/CManualInspectionMapControl.cs:1773–1827](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1773-L1827)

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
| 1775 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1845 |
| 1776 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1501 |
| 1777 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:387 |
| 1778 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1778 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 1778 | _snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1781 | _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ToArray<Drilling.UI.Views.CManualInspectionMapControl.Slot>() |
| 1781 | _slots.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1781 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1782 | _pointByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1783 | disabledCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1786 | eligible.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1789 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.First<Drilling.UI.Views.CManualInspectionMapControl.Slot>() |
| 1789 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ThenBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>, System.Collections.Generic.IComparer<string>?) |
| 1789 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ThenBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, >(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, >) |
| 1789 | eligible.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.OrderBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, >(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, >) |
| 1789 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1785 |
| 1789 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1785 |
| 1793 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1785 |
| 1794 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); return (Slot: slot, Forward: forward, Cross: cr… | unresolved | None |
| 1794 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); return (Slot: slot, Forward: forward, Cross: cr… | unresolved | None |
| 1794 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select | candidate | OverloadResolutionFailure |
| 1794 | eligible.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1796 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1785 |
| 1798 | Math.Abs | candidate | OverloadResolutionFailure |
| 1804 | candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray | unresolved | None |
| 1804 | candidates.Where | unresolved | None |
| 1806 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault | unresolved | None |
| 1806 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select | unresolved | None |
| 1806 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy | unresolved | None |
| 1806 | line.OrderByDescending(candidate => candidate.Forward).ThenBy | unresolved | None |
| 1806 | line.OrderByDescending | unresolved | None |
| 1808 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidat… | unresolved | None |
| 1808 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select | unresolved | None |
| 1808 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy | unresolved | None |
| 1808 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy | unresolved | None |
| 1808 | candidates.Where | unresolved | None |
| 1809 | Math.Sqrt | candidate | OverloadResolutionFailure |
| 1815 | eligible.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1817 | new Rect | unresolved | None |
| 1817 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1785 |
| 1817 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1785 |
| 1818 | range.Inflate | unresolved | None |
| 1819 | eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1819 | eligible.Where(slot => range.Contains(Centre(slot))).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Select<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>) |
| 1819 | eligible.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1819 | range.Contains | unresolved | None |
| 1819 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1785 |
| 1820 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1823 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1823 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1826 | RevealPoint | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1829 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1775 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1776 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo) |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled) |
| 1778 | local-declaration | 지역 변수를 선언합니다: var disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet(); |
| 1778 | variable-initializer | 변수의 초기값을 지정합니다: disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(slot.Point.Key) |
| 1781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray() |
| 1781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) |
| 1781 | local-declaration | 지역 변수를 선언합니다: var eligible = _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray(); |
| 1781 | variable-initializer | 변수의 초기값을 지정합니다: eligible = _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray() |
| 1782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.TryGetValue(slot.Point.Key, out var point) |
| 1783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: disabledCells.Contains(point.CellNo) |
| 1784 | if | 조건에 따라 분기합니다: if (eligible.Length == 0) |
| 1784 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey) |
| 1786 | local-declaration | 지역 변수를 선언합니다: var current = eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey); |
| 1786 | variable-initializer | 변수의 초기값을 지정합니다: current = eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey) |
| 1787 | local-declaration | 지역 변수를 선언합니다: Slot? next; |
| 1788 | if | 조건에 따라 분기합니다: if (current is null) |
| 1789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) |
| 1789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y) |
| 1789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1789 | assignment | 값을 대상에 대입합니다: next = eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First() |
| 1789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First() |
| 1789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal) |
| 1791 | else | 앞 조건이 거짓인 경로입니다: else |
| 1793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(current) |
| 1793 | local-declaration | 지역 변수를 선언합니다: var origin = Centre(current); |
| 1793 | variable-initializer | 변수의 초기값을 지정합니다: origin = Centre(current) |
| 1794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key) |
| 1794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1794 | local-declaration | 지역 변수를 선언합니다: var candidates = eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => |
| 1794 | variable-initializer | 변수의 초기값을 지정합니다: candidates = eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => del |
| 1796 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1796 | local-declaration | 지역 변수를 선언합니다: var delta = Centre(slot) - origin; |
| 1796 | variable-initializer | 변수의 초기값을 지정합니다: delta = Centre(slot) - origin |
| 1797 | local-declaration | 지역 변수를 선언합니다: var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; |
| 1797 | switch-expression | 값별 결과식을 선택합니다: direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y } |
| 1797 | variable-initializer | 변수의 초기값을 지정합니다: forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y } |
| 1798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X) |
| 1798 | conditional-expression | 조건에 따라 결과식을 선택합니다: direction is Key.Left or Key.Right ? delta.Y : delta.X |
| 1798 | local-declaration | 지역 변수를 선언합니다: var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); |
| 1798 | variable-initializer | 변수의 초기값을 지정합니다: cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X) |
| 1799 | return | 호출자에게 값 또는 제어를 반환합니다: return (Slot: slot, Forward: forward, Cross: cross); |
| 1803 | conditional-expression | 조건에 따라 결과식을 선택합니다: direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width |
| 1803 | local-declaration | 지역 변수를 선언합니다: var halfBand = (direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width) / 2; |
| 1803 | variable-initializer | 변수의 초기값을 지정합니다: halfBand = (direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width) / 2 |
| 1804 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray() |
| 1804 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7) |
| 1804 | local-declaration | 지역 변수를 선언합니다: var line = candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray(); |
| 1804 | variable-initializer | 변수의 초기값을 지정합니다: line = candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray() |
| 1805 | if | 조건에 따라 분기합니다: if (toEnd) |
| 1806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) |
| 1806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward) |
| 1806 | assignment | 값을 대상에 대입합니다: next = line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault() |
| 1806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault() |
| 1806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot) |
| 1806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal) |
| 1808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross <= candidate.Forward) |
| 1808 | conditional-expression | 조건에 따라 결과식을 선택합니다: line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward) |
| 1808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1808 | assignment | 값을 대상에 대입합니다: next = (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate. |
| 1808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1808 | else | 앞 조건이 거짓인 경로입니다: else |
| 1809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) |
| 1813 | assignment | 값을 대상에 대입합니다: next ??= current |
| 1814 | if | 조건에 따라 분기합니다: if (next is null) |
| 1814 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) |
| 1815 | conditional-expression | 조건에 따라 결과식을 선택합니다: extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next |
| 1815 | local-declaration | 지역 변수를 선언합니다: var anchor = extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next; |
| 1815 | variable-initializer | 변수의 초기값을 지정합니다: anchor = extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next |
| 1816 | assignment | 값을 대상에 대입합니다: _keyboardAnchorKey = anchor.Point.Key |
| 1817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(Centre(anchor), Centre(next)) |
| 1817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(anchor) |
| 1817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(next) |
| 1817 | local-declaration | 지역 변수를 선언합니다: var range = new Rect(Centre(anchor), Centre(next)); |
| 1817 | variable-initializer | 변수의 초기값을 지정합니다: range = new Rect(Centre(anchor), Centre(next)) |
| 1818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.Inflate(1e-7, 1e-7) |
| 1819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() |
| 1819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key) |
| 1819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))) |
| 1819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.Contains(Centre(slot)) |
| 1819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1819 | conditional-expression | 조건에 따라 결과식을 선택합니다: extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key] |
| 1819 | local-declaration | 지역 변수를 선언합니다: var keys = extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key]; |
| 1819 | variable-initializer | 변수의 초기값을 지정합니다: keys = extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key] |
| 1820 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(keys) |
| 1820 | if | 조건에 따라 분기합니다: if (!_selected.SetEquals(keys) &#124;&#124; _focusKey != next.Point.Key) |
| 1822 | assignment | 값을 대상에 대입합니다: _publishingKeyboardSelection = true |
| 1823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(keys, next.Point.Key)) |
| 1823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(keys, next.Point.Key) |
| 1823 | try | 예외 처리 범위입니다: try |
| 1824 | assignment | 값을 대상에 대입합니다: _publishingKeyboardSelection = false |
| 1824 | finally | 종료 정리 구간입니다: finally |
| 1826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RevealPoint(next.Point.Key) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectDirectionalPoint"]
 N0["L1775 if"]
 M -->|포함| N0
 N1["L1784 if"]
 M -->|포함| N1
 N2["L1788 if"]
 M -->|포함| N2
 N3["L1791 else"]
 N2 -->|포함| N3
 N4["L1797 switch-expression"]
 N3 -->|포함| N4
 N5["L1805 if"]
 N3 -->|포함| N5
 N6["L1808 else"]
 N5 -->|포함| N6
 N7["L1814 if"]
 M -->|포함| N7
 N8["L1820 if"]
 M -->|포함| N8
 N9["L1823 try"]
 N8 -->|포함| N9
 N10["L1824 finally"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Centre` · L1785–1785

[Drilling.UI/Views/CManualInspectionMapControl.cs:1785–1785](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1785-L1785)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1789–1789](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1789-L1789) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1789–1789](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1789-L1789) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1793–1793](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1793-L1793) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1796–1796](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1796-L1796) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1817–1817](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1817-L1817) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1817–1817](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1817-L1817) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1819–1819](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1819-L1819) | Centre | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1785 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(slot.Bounds.Left + slot.Bounds.Width / 2, slot.Bounds.Top + slot.Bounds.Height / 2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RevealPoint` · L1829–1843

[Drilling.UI/Views/CManualInspectionMapControl.cs:1829–1843](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1829-L1843)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1252–1252](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1252-L1252) | RevealPoint | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1826–1826](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1826-L1826) | RevealPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1831 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:387 |
| 1832 | _slots.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1834 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1298 |
| 1841 | PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:361 |
| 1841 | new | unresolved | None |
| 1842 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.FirstOrDefault(item => item.Point.Key == key) |
| 1832 | local-declaration | 지역 변수를 선언합니다: var slot = _slots.FirstOrDefault(item => item.Point.Key == key); |
| 1832 | variable-initializer | 변수의 초기값을 지정합니다: slot = _slots.FirstOrDefault(item => item.Point.Key == key) |
| 1833 | if | 조건에 따라 분기합니다: if (slot is null &#124;&#124; ActualWidth <= 0 &#124;&#124; ActualHeight <= 0) |
| 1833 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 1834 | local-declaration | 지역 변수를 선언합니다: var rect = Screen(slot.Bounds); |
| 1834 | variable-initializer | 변수의 초기값을 지정합니다: rect = Screen(slot.Bounds) |
| 1835 | local-declaration | 지역 변수를 선언합니다: const double margin = 12; |
| 1835 | variable-initializer | 변수의 초기값을 지정합니다: margin = 12 |
| 1836 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1836 | local-declaration | 지역 변수를 선언합니다: var dx = rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0; |
| 1836 | variable-initializer | 변수의 초기값을 지정합니다: dx = rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1837 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1837 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1838 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1838 | local-declaration | 지역 변수를 선언합니다: var dy = rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0; |
| 1838 | variable-initializer | 변수의 초기값을 지정합니다: dy = rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1839 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1839 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1840 | if | 조건에 따라 분기합니다: if (dx == 0 && dy == 0) |
| 1840 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PanBy(new(dx, dy)) |
| 1841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(dx, dy) |
| 1842 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RevealPoint"]
 N0["L1833 if"]
 M -->|포함| N0
 N1["L1840 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelGesture` · L1845–1856

[Drilling.UI/Views/CManualInspectionMapControl.cs:1845–1856](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1845-L1856)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L221-L221) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:297–297](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L297-L297) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:346–346](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L346-L346) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:356–356](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L356-L356) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:371–371](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L371-L371) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1420–1420](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1420-L1420) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1422–1422](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1422-L1422) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1448–1448](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1448-L1448) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1580–1580](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1580-L1580) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1621–1621](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1621-L1621) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1645–1645](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1645-L1645) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1667–1667](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1667-L1667) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1761–1761](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1761-L1761) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1775–1775](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1775-L1775) | CancelGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1847 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1501 |
| 1852 | ReleaseMouseCapture | unresolved | None |
| 1854 | InvalidateVisual | unresolved | None |
| 1855 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:1024 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1848 | local-declaration | 지역 변수를 선언합니다: var panChanged = restorePan && _gesture && _panning && _pan != _startPan; |
| 1848 | variable-initializer | 변수의 초기값을 지정합니다: panChanged = restorePan && _gesture && _panning && _pan != _startPan |
| 1849 | assignment | 값을 대상에 대입합니다: _pan = _startPan |
| 1849 | if | 조건에 따라 분기합니다: if (panChanged) |
| 1850 | assignment | 값을 대상에 대입합니다: _gesture = false |
| 1851 | assignment | 값을 대상에 대입합니다: _panning = false |
| 1851 | assignment | 값을 대상에 대입합니다: _moved = false |
| 1851 | assignment | 값을 대상에 대입합니다: _overviewClickCell=null |
| 1852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseMouseCapture() |
| 1852 | if | 조건에 따라 분기합니다: if (IsMouseCaptured) |
| 1853 | assignment | 값을 대상에 대입합니다: Cursor = IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1853 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1854 | if | 조건에 따라 분기합니다: if (panChanged) |
| 1855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CancelGesture"]
 N0["L1849 if"]
 M -->|포함| N0
 N1["L1852 if"]
 M -->|포함| N1
 N2["L1854 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `BrushesByColor` · L1861–1861

[Drilling.UI/Views/CManualInspectionMapControl.cs:1861–1861](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1861-L1861)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Brush> Drilling.UI.Views.CManualInspectionDrawing.BrushesByColor |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Brush> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1861 | new | resolved | System.Collections.Generic.Dictionary<string, Brush>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 1861 | variable-initializer | 변수의 초기값을 지정합니다: BrushesByColor = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FlatMenuStyles` · L1864–1923

[Drilling.UI/Views/CManualInspectionMapControl.cs:1864–1923](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1864-L1923)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ResourceDictionary Drilling.UI.Views.CManualInspectionDrawing.FlatMenuStyles |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | ResourceDictionary |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1864 | System.Windows.Markup.XamlReader.Parse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Windows.Markup.XamlReader.Parse(""" <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"> <Style TargetType="ContextMenu"> <Setter Property="OverridesDefaultStyle" Value="True" /> … |
| 1864 | variable-initializer | 변수의 초기값을 지정합니다: FlatMenuStyles = (ResourceDictionary)System.Windows.Markup.XamlReader.Parse(""" <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"> <Style TargetType="ContextMenu"> <Setter Property="OverridesDef |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateContextMenu` · L1925–1931

[Drilling.UI/Views/CManualInspectionMapControl.cs:1925–1931](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1925-L1931)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ContextMenu Drilling.UI.Views.CManualInspectionDrawing.CreateContextMenu(UIElement) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | ContextMenu |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | UIElement | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1927 | new ContextMenu | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1927 | assignment | 값을 대상에 대입합니다: PlacementTarget = owner |
| 1927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ContextMenu { PlacementTarget = owner } |
| 1927 | local-declaration | 지역 변수를 선언합니다: var menu = new ContextMenu { PlacementTarget = owner }; |
| 1927 | variable-initializer | 변수의 초기값을 지정합니다: menu = new ContextMenu { PlacementTarget = owner } |
| 1928 | assignment | 값을 대상에 대입합니다: menu.Resources[key] = FlatMenuStyles[key] |
| 1928 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in FlatMenuStyles.Keys) |
| 1929 | assignment | 값을 대상에 대입합니다: menu.Style = (Style)FlatMenuStyles[typeof(ContextMenu)] |
| 1930 | return | 호출자에게 값 또는 제어를 반환합니다: return menu; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateContextMenu"]
 N0["L1928 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `HeadColors` · L1932–1932

[Drilling.UI/Views/CManualInspectionMapControl.cs:1932–1932](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1932-L1932)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Views.CManualInspectionDrawing.HeadColors |
| 접근/수식자 | Internal / internal, static, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1932 | variable-initializer | 변수의 초기값을 지정합니다: HeadColors = ["#2B7AA7", "#5A9A76", "#A36A9D", "#B38649", "#697DB5", "#B66575", "#5A9BA2", "#8C9454"] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Color` · L1933–1938

[Drilling.UI/Views/CManualInspectionMapControl.cs:1933–1938](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1933-L1938)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:958–958](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L958-L958) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:960–960](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L960-L960) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1032–1032](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1032-L1032) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1285–1285](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1285-L1285) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1949–1949](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1949-L1949) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1950–1950](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1950-L1950) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1953–1953](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1953-L1953) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1954–1954](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1954-L1954) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1955–1955](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1955-L1955) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1960–1960](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1960-L1960) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1961–1961](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1961-L1961) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1961–1961](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1961-L1961) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1963–1963](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1963-L1963) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1965–1965](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1965-L1965) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1965–1965](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1965-L1965) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1965–1965](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1965-L1965) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1965–1965](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1965-L1965) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1965–1965](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1965-L1965) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1966–1966](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1966-L1966) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1967–1967](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1967-L1967) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1967–1967](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1967-L1967) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1967–1967](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1967-L1967) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1967–1967](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1967-L1967) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1978–1978](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1978-L1978) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1979–1979](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1979-L1979) | Color | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1767–1767](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1767-L1767) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionScatterControl.cs#L308-L308) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionScatterControl.cs#L317-L317) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionScatterControl.cs#L343-L343) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:344–344](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionScatterControl.cs#L344-L344) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionScatterControl.cs#L345-L345) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionScatterControl.cs#L385-L385) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionView.xaml.cs#L638-L638) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:640–640](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionView.xaml.cs#L640-L640) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:641–641](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionView.xaml.cs#L641-L641) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:690–690](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionView.xaml.cs#L690-L690) | CManualInspectionDrawing.Color | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1935 | BrushesByColor.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Brush>.TryGetValue(string, out Brush) |
| 1936 | new BrushConverter().ConvertFromString | unresolved | None |
| 1936 | new BrushConverter | unresolved | None |
| 1936 | brush.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1935 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BrushesByColor.TryGetValue(value, out var existing) |
| 1935 | if | 조건에 따라 분기합니다: if (BrushesByColor.TryGetValue(value, out var existing)) |
| 1935 | return | 호출자에게 값 또는 제어를 반환합니다: return existing; |
| 1936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new BrushConverter().ConvertFromString(value) |
| 1936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new BrushConverter() |
| 1936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: brush.Freeze() |
| 1936 | local-declaration | 지역 변수를 선언합니다: var brush = (SolidColorBrush)new BrushConverter().ConvertFromString(value)!; |
| 1936 | variable-initializer | 변수의 초기값을 지정합니다: brush = (SolidColorBrush)new BrushConverter().ConvertFromString(value)! |
| 1937 | assignment | 값을 대상에 대입합니다: BrushesByColor[value] = brush |
| 1937 | return | 호출자에게 값 또는 제어를 반환합니다: return brush; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Color"]
 N0["L1935 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Resource` · L1939–1939

[Drilling.UI/Views/CManualInspectionMapControl.cs:1939–1939](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1939-L1939)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | FrameworkElement | None | False /  |
| key | string | None | False /  |
| fallback | Brush | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1950–1950](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1950-L1950) | Resource | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1939 | owner.TryFindResource | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.TryFindResource(key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Level` · L1940–1944

[Drilling.UI/Views/CManualInspectionMapControl.cs:1940–1944](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1940-L1944)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1964–1964](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1964-L1964) | Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:459–459](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionView.xaml.cs#L459-L459) | CManualInspectionDrawing.Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:533–533](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionView.xaml.cs#L533-L533) | CManualInspectionDrawing.Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:550–550](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionView.xaml.cs#L550-L550) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L94-L94) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L61-L61) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L63-L63) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L66-L66) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L69-L69) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L71-L71) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L75-L75) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L76-L76) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L146-L146) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L35-L35) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L36-L36) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/OffsetInitCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L24-L24) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L59-L59) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L48-L48) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L58-L58) | CManualInspectionDrawing.Level | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1943 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1942 | if | 조건에 따라 분기합니다: if (point.IsMeasurementOffsetInitialized &#124;&#124; !point.HasMeasurementHistory) |
| 1942 | return | 호출자에게 값 또는 제어를 반환합니다: return -1; |
| 1943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(point.MeasurementXUm, point.MeasurementYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) |
| 1943 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionLevels.Evaluate(point.MeasurementXUm, point.MeasurementYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) ?? -1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Level"]
 N0["L1942 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppliedLevel` · L1945–1946

[Drilling.UI/Views/CManualInspectionMapControl.cs:1945–1946](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1945-L1946)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1951–1951](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1951-L1951) | AppliedLevel | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L66-L66) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L264-L264) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L302-L302) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/tests/ManualInspection/UiHarness/Program.cs#L303-L303) | CManualInspectionDrawing.AppliedLevel | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1946 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1945 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked &#124;&#124; point.IsMeasurementOffsetInitialized &#124;&#124; !point.HasAppliedOffset ? -1 : CManualInspectionLevels.Evaluate(point.BaseXUm, point.BaseYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) ?? -1 |
| 1946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(point.BaseXUm, point.BaseYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PointBrush` · L1947–1968

[Drilling.UI/Views/CManualInspectionMapControl.cs:1947–1968](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1947-L1968)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.PointBrush(FrameworkElement, Drilling.UI.Views.CManualInspectionUiPoint, string, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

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
| 1949 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1950 | Resource | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) · Drilling.UI/Views/CManualInspectionMapControl.cs:1939 |
| 1950 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1951 | LevelBrush | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1976 |
| 1951 | AppliedLevel | resolved | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1945 |
| 1953 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1954 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1955 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1958 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1958 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1959 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1959 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1959 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1959 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1960 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1961 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1961 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1963 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1963 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1964 | LevelBrush | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1976 |
| 1964 | Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1940 |
| 1965 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1965 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1965 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1965 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1965 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1966 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1967 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1967 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1967 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1967 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1949 | if | 조건에 따라 분기합니다: if (mode == "offsetplain") |
| 1949 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#DBE4EA"); |
| 1950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Resource(owner, "ReviewMaskBackgroundBrush", Color("#EFF2F5")) |
| 1950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#EFF2F5") |
| 1950 | if | 조건에 따라 분기합니다: if (point.IsMasked) |
| 1950 | return | 호출자에게 값 또는 제어를 반환합니다: return Resource(owner, "ReviewMaskBackgroundBrush", Color("#EFF2F5")); |
| 1951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelBrush(AppliedLevel(point, snapshot), snapshot) |
| 1951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppliedLevel(point, snapshot) |
| 1951 | if | 조건에 따라 분기합니다: if (mode == "applied") |
| 1951 | return | 호출자에게 값 또는 제어를 반환합니다: return LevelBrush(AppliedLevel(point, snapshot), snapshot); |
| 1953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1953 | if | 조건에 따라 분기합니다: if (point.WorkingJudge == "NG") |
| 1953 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D16776"); |
| 1954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D39A45") |
| 1954 | if | 조건에 따라 분기합니다: if (point.WorkingJudge == "ERROR") |
| 1954 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D39A45"); |
| 1955 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1955 | if | 조건에 따라 분기합니다: if (point.IsMeasurementOffsetInitialized) |
| 1955 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#DBE4EA"); |
| 1956 | if | 조건에 따라 분기합니다: if (mode == "offsetdiff") |
| 1958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateDeltaXUm ?? 0) |
| 1958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateDeltaYUm ?? 0) |
| 1958 | local-declaration | 지역 변수를 선언합니다: var dx=Math.Abs(point.CandidateDeltaXUm ?? 0); |
| 1958 | local-declaration | 지역 변수를 선언합니다: var dy=Math.Abs(point.CandidateDeltaYUm ?? 0); |
| 1958 | variable-initializer | 변수의 초기값을 지정합니다: dx=Math.Abs(point.CandidateDeltaXUm ?? 0) |
| 1958 | variable-initializer | 변수의 초기값을 지정합니다: dy=Math.Abs(point.CandidateDeltaYUm ?? 0) |
| 1959 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(dx,dy) |
| 1959 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)) |
| 1959 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateXUm ?? point.BaseXUm) |
| 1959 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateYUm ?? point.BaseYUm) |
| 1959 | local-declaration | 지역 변수를 선언합니다: var change=Math.Max(dx,dy); |
| 1959 | local-declaration | 지역 변수를 선언합니다: var total=Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)); |
| 1959 | variable-initializer | 변수의 초기값을 지정합니다: change=Math.Max(dx,dy) |
| 1959 | variable-initializer | 변수의 초기값을 지정합니다: total=Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)) |
| 1960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1960 | if | 조건에 따라 분기합니다: if (change>snapshot.DeltaLimitUm+1e-9&#124;&#124;total>snapshot.TotalLimitUm+1e-9) |
| 1960 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D16776"); |
| 1961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#4A8FD8") |
| 1961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#AAB7C4") |
| 1961 | conditional-expression | 조건에 따라 결과식을 선택합니다: change>5e-4?Color("#4A8FD8"):Color("#AAB7C4") |
| 1961 | return | 호출자에게 값 또는 제어를 반환합니다: return change>5e-4?Color("#4A8FD8"):Color("#AAB7C4"); |
| 1963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(HeadColors[Math.Max(0, point.HeadNo - 1) % HeadColors.Length]) |
| 1963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.HeadNo - 1) |
| 1963 | if | 조건에 따라 분기합니다: if (mode == "head") |
| 1963 | return | 호출자에게 값 또는 제어를 반환합니다: return Color(HeadColors[Math.Max(0, point.HeadNo - 1) % HeadColors.Length]); |
| 1964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelBrush(Level(point, snapshot), snapshot) |
| 1964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Level(point, snapshot) |
| 1964 | if | 조건에 따라 분기합니다: if (mode is "level" or "offsetpreview") |
| 1964 | return | 호출자에게 값 또는 제어를 반환합니다: return LevelBrush(Level(point, snapshot), snapshot); |
| 1965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#3B9870") |
| 1965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#7899A8") |
| 1965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#77A6CD") |
| 1965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#A482BE") |
| 1965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1965 | if | 조건에 따라 분기합니다: if (mode == "source") |
| 1965 | return | 호출자에게 값 또는 제어를 반환합니다: return point.Source switch { "MEASURED" => Color("#3B9870"), "IMPORTED" => Color("#7899A8"), "INTERPOLATED" => Color("#77A6CD"), "MANUAL" => Color("#A482BE"), _ => Color("#DBE4EA") }; |
| 1965 | switch-expression | 값별 결과식을 선택합니다: point.Source switch { "MEASURED" => Color("#3B9870"), "IMPORTED" => Color("#7899A8"), "INTERPOLATED" => Color("#77A6CD"), "MANUAL" => Color("#A482BE"), _ => Color("#DBE4EA") } |
| 1966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#638CA8") |
| 1966 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.UsesAppliedMeasurement ? Color("#638CA8") : point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") } |
| 1966 | return | 호출자에게 값 또는 제어를 반환합니다: return point.UsesAppliedMeasurement ? Color("#638CA8") : point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") }; |
| 1967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#3B9870") |
| 1967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D39A45") |
| 1967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1967 | switch-expression | 값별 결과식을 선택합니다: point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PointBrush"]
 N0["L1949 if"]
 M -->|포함| N0
 N1["L1950 if"]
 M -->|포함| N1
 N2["L1951 if"]
 M -->|포함| N2
 N3["L1953 if"]
 M -->|포함| N3
 N4["L1954 if"]
 M -->|포함| N4
 N5["L1955 if"]
 M -->|포함| N5
 N6["L1956 if"]
 M -->|포함| N6
 N7["L1960 if"]
 N6 -->|포함| N7
 N8["L1963 if"]
 M -->|포함| N8
 N9["L1964 if"]
 M -->|포함| N9
 N10["L1965 if"]
 M -->|포함| N10
 N11["L1965 switch-expression"]
 M -->|포함| N11
 N12["L1967 switch-expression"]
 M -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MeasurementOrigin` · L1969–1975

[Drilling.UI/Views/CManualInspectionMapControl.cs:1969–1975](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1969-L1975)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1543–1543](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1543-L1543) | CManualInspectionDrawing.MeasurementOrigin | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:498–498](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionScatterControl.cs#L498-L498) | CManualInspectionDrawing.MeasurementOrigin | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1969 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "사용 제외" : point.IsMeasurementOffsetInitialized ? "측정 보정 초기화 · 새 측정 전" : point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" :  |
| 1970 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMeasurementOffsetInitialized ? "측정 보정 초기화 · 새 측정 전" : point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED"  |
| 1971 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1972 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1973 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1974 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Source == "MEASURED" ? "실측" : "측정 전" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LevelBrush` · L1976–1979

[Drilling.UI/Views/CManualInspectionMapControl.cs:1976–1979](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1976-L1979)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| level | int | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1951–1951](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1951-L1951) | LevelBrush | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1964–1964](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1964-L1964) | LevelBrush | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1978 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1979 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1977 | conditional-expression | 조건에 따라 결과식을 선택합니다: level >= 0 && level < snapshot.LevelColors.Count ? Color(snapshot.LevelColors[level]) : Color("#DBE4EA") |
| 1978 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(snapshot.LevelColors[level]) |
| 1979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Marker` · L1980–1998

[Drilling.UI/Views/CManualInspectionMapControl.cs:1980–1998](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1980-L1998)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionDrawing.Marker(DrawingContext, Point, double, Brush, string, bool) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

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
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:347–348](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionScatterControl.cs#L347-L348) | CManualInspectionDrawing.Marker | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionScatterControl.cs#L386-L386) | CManualInspectionDrawing.Marker | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1982 | new Pen | unresolved | None |
| 1984 | dc.DrawRectangle | unresolved | None |
| 1984 | new Rect | unresolved | None |
| 1987 | new StreamGeometry | unresolved | None |
| 1988 | geometry.Open | unresolved | None |
| 1990 | drawing.BeginFigure | unresolved | None |
| 1990 | new Point | unresolved | None |
| 1991 | drawing.LineTo | unresolved | None |
| 1991 | new Point | unresolved | None |
| 1992 | drawing.LineTo | unresolved | None |
| 1992 | new Point | unresolved | None |
| 1993 | drawing.LineTo | unresolved | None |
| 1993 | new Point | unresolved | None |
| 1995 | geometry.Freeze | unresolved | None |
| 1995 | dc.DrawGeometry | unresolved | None |
| 1997 | dc.DrawEllipse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1982 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(color, 1.5) |
| 1982 | conditional-expression | 조건에 따라 결과식을 선택합니다: hollow ? new Pen(color, 1.5) : null |
| 1982 | local-declaration | 지역 변수를 선언합니다: var pen = hollow ? new Pen(color, 1.5) : null; |
| 1982 | variable-initializer | 변수의 초기값을 지정합니다: pen = hollow ? new Pen(color, 1.5) : null |
| 1983 | conditional-expression | 조건에 따라 결과식을 선택합니다: hollow ? null : color |
| 1983 | local-declaration | 지역 변수를 선언합니다: var fill = hollow ? null : color; |
| 1983 | variable-initializer | 변수의 초기값을 지정합니다: fill = hollow ? null : color |
| 1984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawRectangle(fill, pen, new Rect(at.X - radius, at.Y - radius, radius * 2, radius * 2)) |
| 1984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(at.X - radius, at.Y - radius, radius * 2, radius * 2) |
| 1984 | if | 조건에 따라 분기합니다: if (shape == "square") |
| 1985 | else | 앞 조건이 거짓인 경로입니다: else |
| 1985 | if | 조건에 따라 분기합니다: if (shape == "diamond") |
| 1987 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 1987 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 1987 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 1988 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 1988 | variable-initializer | 변수의 초기값을 지정합니다: drawing = geometry.Open() |
| 1988 | using | 자원 사용과 정리 범위를 지정합니다: using (var drawing = geometry.Open()) |
| 1990 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.BeginFigure(new Point(at.X, at.Y - radius), !hollow, true) |
| 1990 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X, at.Y - radius) |
| 1991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X + radius, at.Y), true, false) |
| 1991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X + radius, at.Y) |
| 1992 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X, at.Y + radius), true, false) |
| 1992 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X, at.Y + radius) |
| 1993 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X - radius, at.Y), true, false) |
| 1993 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X - radius, at.Y) |
| 1995 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 1995 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawGeometry(fill, pen, geometry) |
| 1997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawEllipse(fill, pen, at, radius, radius) |
| 1997 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Marker"]
 N0["L1984 if"]
 M -->|포함| N0
 N1["L1985 else"]
 N0 -->|포함| N1
 N2["L1985 if"]
 N0 -->|포함| N2
 N3["L1988 using"]
 N1 -->|포함| N3
 N4["L1997 else"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Text` · L1999–2008

[Drilling.UI/Views/CManualInspectionMapControl.cs:1999–2008](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1999-L2008)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionDrawing.Text(DrawingContext, FrameworkElement, string, Point, double, Brush?, bool, double, bool) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:105377:ClassDeclaration |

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
| 2002 | new FormattedText | unresolved | None |
| 2003 | new Typeface | unresolved | None |
| 2003 | new FontFamily | unresolved | None |
| 2004 | VisualTreeHelper.GetDpi | unresolved | None |
| 2005 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 2005 | Math.Max | resolved | double System.Math.Max(double, double) |
| 2007 | drawing.DrawText | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2002 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, … |
| 2002 | local-declaration | 지역 변수를 선언합니다: var ft = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, c |
| 2002 | variable-initializer | 변수의 초기값을 지정합니다: ft = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, color |
| 2003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal) |
| 2003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FontFamily("Segoe UI") |
| 2003 | conditional-expression | 조건에 따라 결과식을 선택합니다: bold ? FontWeights.SemiBold : FontWeights.Normal |
| 2004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualTreeHelper.GetDpi(owner) |
| 2005 | assignment | 값을 대상에 대입합니다: ft.MaxTextWidth = Math.Max(1, maxWidth) |
| 2005 | assignment | 값을 대상에 대입합니다: ft.Trimming = TextTrimming.CharacterEllipsis |
| 2005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(maxWidth) |
| 2005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, maxWidth) |
| 2005 | if | 조건에 따라 분기합니다: if (double.IsFinite(maxWidth)) |
| 2006 | assignment | 값을 대상에 대입합니다: ft.MaxLineCount = 1 |
| 2006 | if | 조건에 따라 분기합니다: if (singleLine) |
| 2007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.DrawText(ft, origin) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Text"]
 N0["L2005 if"]
 M -->|포함| N0
 N1["L2006 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetClassNameCore` · L2014–2014

[Drilling.UI/Views/CManualInspectionMapControl.cs:2014–2014](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L2014-L2014)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSurfacePeer.GetClassNameCore() |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:116188:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2014 | Owner.GetType | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2014 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Owner.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAutomationControlTypeCore` · L2015–2015

[Drilling.UI/Views/CManualInspectionMapControl.cs:2015–2015](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L2015-L2015)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | AutomationControlType Drilling.UI.Views.CManualInspectionSurfacePeer.GetAutomationControlTypeCore() |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | AutomationControlType |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:116188:ClassDeclaration |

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
