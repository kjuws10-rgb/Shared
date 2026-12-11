# Drilling.UI/Views/CManualInspectionMapControl.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | bc5c69d7c68cb9ec696ec8f697be5429dede65e9c099f6ff61bbda1c062c2bad |
| 파일 분류 | code |
| 원본 크기/행 | 116,164 bytes / 1,965 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/717db3c6a3d9813f8e17.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSelectionEventArgs | ClassDeclaration | 12–20 | CManualInspectionSelectionEventArgs: EventArgs |
| CManualInspectionOperationEventArgs | ClassDeclaration | 22–28 | CManualInspectionOperationEventArgs: EventArgs |
| CManualInspectionMapControl | ClassDeclaration | 35–1806 | CManualInspectionMapControl: Control |
| Slot | RecordDeclaration | 41–41 | Slot |
| CellLabel | RecordDeclaration | 53–53 | CellLabel |
| ClickSelection | RecordDeclaration | 89–89 | ClickSelection |
| CManualInspectionDrawing | ClassDeclaration | 1808–1958 | CManualInspectionDrawing |
| CManualInspectionSurfacePeer | ClassDeclaration | 1961–1965 | CManualInspectionSurfacePeer: FrameworkElementAutomationPeer(owner) |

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
| NavigateCellHeadersOnClick | PropertyDeclaration | L119–119 | bool Drilling.UI.Views.CManualInspectionMapControl.NavigateCellHeadersOnClick |
| get_NavigateCellHeadersOnClick | GetAccessorDeclaration | L119–119 | bool Drilling.UI.Views.CManualInspectionMapControl.NavigateCellHeadersOnClick.get |
| set_NavigateCellHeadersOnClick | SetAccessorDeclaration | L119–119 | void Drilling.UI.Views.CManualInspectionMapControl.NavigateCellHeadersOnClick.set |
| IsReadOnly | PropertyDeclaration | L120–120 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly |
| get_IsReadOnly | GetAccessorDeclaration | L120–120 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.get |
| set_IsReadOnly | SetAccessorDeclaration | L120–120 | void Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.set |
| UseCompactShotToolTips | PropertyDeclaration | L121–121 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips |
| get_UseCompactShotToolTips | GetAccessorDeclaration | L121–121 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.get |
| set_UseCompactShotToolTips | SetAccessorDeclaration | L121–121 | void Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.set |
| DisplayValuesInMm | PropertyDeclaration | L122–126 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm |
| get_DisplayValuesInMm | GetAccessorDeclaration | L124–124 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.get |
| set_DisplayValuesInMm | SetAccessorDeclaration | L125–125 | void Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.set |
| ShowTileValues | PropertyDeclaration | L127–131 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues |
| get_ShowTileValues | GetAccessorDeclaration | L129–129 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.get |
| set_ShowTileValues | SetAccessorDeclaration | L130–130 | void Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.set |
| _showMeasuredTileValues | FieldDeclaration | L132–132 | bool Drilling.UI.Views.CManualInspectionMapControl._showMeasuredTileValues |
| ShowMeasuredTileValues | PropertyDeclaration | L133–137 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues |
| get_ShowMeasuredTileValues | GetAccessorDeclaration | L135–135 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.get |
| set_ShowMeasuredTileValues | SetAccessorDeclaration | L136–136 | void Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.set |
| ShowMapDescription | PropertyDeclaration | L138–148 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription |
| get_ShowMapDescription | GetAccessorDeclaration | L140–140 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.get |
| set_ShowMapDescription | SetAccessorDeclaration | L141–147 | void Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.set |
| ShowAllCellsButton | PropertyDeclaration | L149–159 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton |
| get_ShowAllCellsButton | GetAccessorDeclaration | L151–151 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.get |
| set_ShowAllCellsButton | SetAccessorDeclaration | L152–158 | void Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.set |
| _showTileValues | FieldDeclaration | L160–160 | bool Drilling.UI.Views.CManualInspectionMapControl._showTileValues |
| _displayValuesInMm | FieldDeclaration | L161–161 | bool Drilling.UI.Views.CManualInspectionMapControl._displayValuesInMm |
| _showMapDescription | FieldDeclaration | L162–162 | bool Drilling.UI.Views.CManualInspectionMapControl._showMapDescription |
| _showAllCellsButton | FieldDeclaration | L163–163 | bool Drilling.UI.Views.CManualInspectionMapControl._showAllCellsButton |
| _maximumTileHeight | FieldDeclaration | L164–164 | double Drilling.UI.Views.CManualInspectionMapControl._maximumTileHeight |
| _limitShotTileSize | FieldDeclaration | L165–165 | bool Drilling.UI.Views.CManualInspectionMapControl._limitShotTileSize |
| LimitShotTileSize | PropertyDeclaration | L167–177 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize |
| get_LimitShotTileSize | GetAccessorDeclaration | L169–169 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.get |
| set_LimitShotTileSize | SetAccessorDeclaration | L170–176 | void Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.set |
| MaximumTileHeight | PropertyDeclaration | L179–190 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight |
| get_MaximumTileHeight | GetAccessorDeclaration | L181–181 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.get |
| set_MaximumTileHeight | SetAccessorDeclaration | L182–189 | void Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.set |
| .ctor | ConstructorDeclaration | L192–224 | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() |
| OnCreateAutomationPeer | MethodDeclaration | L227–227 | AutomationPeer Drilling.UI.Views.CManualInspectionMapControl.OnCreateAutomationPeer() |
| Configure | MethodDeclaration | L229–334 | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) |
| ResetView | MethodDeclaration | L336–342 | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() |
| RestoreView | MethodDeclaration | L344–351 | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) |
| PanBy | MethodDeclaration | L353–358 | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) |
| TryCancelGesture | MethodDeclaration | L359–364 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() |
| ZoomAt | MethodDeclaration | L366–377 | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) |
| BuildLayout | MethodDeclaration | L379–611 | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() |
| TryGetCompactCellGrid | MethodDeclaration | L613–646 | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) |
| CenterX | LocalFunctionStatement | L625–625 | double CenterX(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| CenterY | LocalFunctionStatement | L626–626 | double CenterY(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| SpanX | LocalFunctionStatement | L627–628 | double SpanX(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| SpanY | LocalFunctionStatement | L629–630 | double SpanY(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| TryGetPhysicalCellGroupGrid | MethodDeclaration | L648–679 | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) |
| AxisBands | MethodDeclaration | L681–699 | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) |
| ClosestBand | MethodDeclaration | L701–707 | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) |
| ValidCompactLayout | MethodDeclaration | L709–713 | bool Drilling.UI.Views.CManualInspectionMapControl.ValidCompactLayout(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| BuildRecipeOverview | MethodDeclaration | L715–782 | bool Drilling.UI.Views.CManualInspectionMapControl.BuildRecipeOverview(double, double) |
| Display | LocalFunctionStatement | L743–744 | Point Display(double, double) |
| Affine | LocalFunctionStatement | L764–764 | Point Affine(double, double) |
| Bounds | MethodDeclaration | L784–785 | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) |
| OnRender | MethodDeclaration | L787–971 | void Drilling.UI.Views.CManualInspectionMapControl.OnRender(DrawingContext) |
| RedrawPointerOverlay | MethodDeclaration | L973–982 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() |
| RedrawSelectionOverlay | MethodDeclaration | L984–993 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() |
| DrawHitOutline | MethodDeclaration | L995–1021 | void Drilling.UI.Views.CManualInspectionMapControl.DrawHitOutline(DrawingContext, int, Brush, bool, bool) |
| CompactFrameTitle | MethodDeclaration | L1023–1025 | string Drilling.UI.Views.CManualInspectionMapControl.CompactFrameTitle(string) |
| DrawTileValues | MethodDeclaration | L1027–1058 | void Drilling.UI.Views.CManualInspectionMapControl.DrawTileValues(DrawingContext, Drilling.UI.Views.CManualInspectionUiPoint, Rect, Brush, bool) |
| TileValueFontSize | MethodDeclaration | L1060–1061 | double Drilling.UI.Views.CManualInspectionMapControl.TileValueFontSize(Size, int) |
| IsOffsetMode | PropertyDeclaration | L1063–1063 | bool Drilling.UI.Views.CManualInspectionMapControl.IsOffsetMode |
| DisplayNumber | MethodDeclaration | L1065–1073 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) |
| DisplayPair | MethodDeclaration | L1075–1075 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) |
| DisplayUnit | PropertyDeclaration | L1076–1076 | string Drilling.UI.Views.CManualInspectionMapControl.DisplayUnit |
| MatrixShotName | MethodDeclaration | L1078–1090 | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) |
| PointDisplayIdentity | MethodDeclaration | L1092–1096 | string Drilling.UI.Views.CManualInspectionMapControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) |
| BuildCellLabels | MethodDeclaration | L1098–1140 | void Drilling.UI.Views.CManualInspectionMapControl.BuildCellLabels(Rect) |
| At | LocalFunctionStatement | L1122–1123 | Rect At(double) |
| InsideCell | LocalFunctionStatement | L1132–1133 | bool InsideCell(Rect) |
| ClipToViewport | MethodDeclaration | L1142–1164 | System.Collections.Generic.IReadOnlyList<Point> Drilling.UI.Views.CManualInspectionMapControl.ClipToViewport(System.Collections.Generic.IReadOnlyList<Point>, Rect) |
| Clip | LocalFunctionStatement | L1144–1157 | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) |
| AtX | LocalFunctionStatement | L1158–1158 | Point AtX(Point, Point, double) |
| AtY | LocalFunctionStatement | L1159–1159 | Point AtY(Point, Point, double) |
| UpdateMeasurementBlink | MethodDeclaration | L1166–1187 | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() |
| AdvanceMeasurementBlink | MethodDeclaration | L1189–1195 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() |
| LocatePoint | MethodDeclaration | L1198–1205 | bool Drilling.UI.Views.CManualInspectionMapControl.LocatePoint(string) |
| ClearLocationBlink | MethodDeclaration | L1207–1211 | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() |
| AdvanceLocationBlink | MethodDeclaration | L1213–1218 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() |
| DrawMeasurementBlink | MethodDeclaration | L1220–1244 | void Drilling.UI.Views.CManualInspectionMapControl.DrawMeasurementBlink(DrawingContext, Rect) |
| Screen | MethodDeclaration | L1246–1246 | Point Drilling.UI.Views.CManualInspectionMapControl.Screen(Point) |
| Screen | MethodDeclaration | L1247–1247 | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) |
| Inset | MethodDeclaration | L1248–1252 | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) |
| SelectionOutlineMetrics | MethodDeclaration | L1254–1265 | (double Inset, double OuterThickness, double AccentThickness) Drilling.UI.Views.CManualInspectionMapControl.SelectionOutlineMetrics(double, bool) |
| InsetPolygon | MethodDeclaration | L1266–1273 | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) |
| PolygonGeometry | MethodDeclaration | L1274–1280 | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) |
| DrawPolygon | MethodDeclaration | L1281–1286 | void Drilling.UI.Views.CManualInspectionMapControl.DrawPolygon(DrawingContext, Point[], Brush?, Pen?) |
| AxisAligned | MethodDeclaration | L1287–1288 | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) |
| ContainsPolygon | MethodDeclaration | L1289–1299 | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) |
| TileTextBrush | MethodDeclaration | L1300–1306 | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) |
| Linear | LocalFunctionStatement | L1303–1303 | double Linear(byte) |
| AddHit | MethodDeclaration | L1307–1320 | void Drilling.UI.Views.CManualInspectionMapControl.AddHit(Drilling.UI.Views.CManualInspectionUiPoint, Rect, Rect, Point[]?) |
| Hit | MethodDeclaration | L1321–1332 | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) |
| HitCell | MethodDeclaration | L1334–1342 | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) |
| HitOverviewCell | MethodDeclaration | L1343–1362 | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) |
| HitAllCells | MethodDeclaration | L1363–1365 | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) |
| ActivateCellHeader | MethodDeclaration | L1366–1382 | bool Drilling.UI.Views.CManualInspectionMapControl.ActivateCellHeader(Point, bool) |
| OnMouseLeftButtonDown | MethodDeclaration | L1384–1392 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeftButtonDown(MouseButtonEventArgs) |
| BeginPointerGesture | MethodDeclaration | L1394–1425 | void Drilling.UI.Views.CManualInspectionMapControl.BeginPointerGesture(Point, ModifierKeys, int) |
| TryResetOnDoubleClick | MethodDeclaration | L1427–1436 | bool Drilling.UI.Views.CManualInspectionMapControl.TryResetOnDoubleClick(int) |
| RememberSelectionBeforeClick | MethodDeclaration | L1438–1442 | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() |
| CompleteClickSelectionTracking | MethodDeclaration | L1444–1448 | void Drilling.UI.Views.CManualInspectionMapControl.CompleteClickSelectionTracking(bool, bool) |
| InvalidateClickSelection | MethodDeclaration | L1450–1450 | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() |
| OnMouseMove | MethodDeclaration | L1452–1483 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseMove(MouseEventArgs) |
| BuildShotToolTip | MethodDeclaration | L1485–1509 | string Drilling.UI.Views.CManualInspectionMapControl.BuildShotToolTip(Drilling.UI.Views.CManualInspectionUiPoint) |
| Axis | LocalFunctionStatement | L1495–1496 | string Axis(double?) |
| OnMouseLeftButtonUp | MethodDeclaration | L1511–1515 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeftButtonUp(MouseButtonEventArgs) |
| UpdatePointerGesture | MethodDeclaration | L1517–1524 | void Drilling.UI.Views.CManualInspectionMapControl.UpdatePointerGesture(Point) |
| CompletePointerGesture | MethodDeclaration | L1526–1558 | bool Drilling.UI.Views.CManualInspectionMapControl.CompletePointerGesture(Point) |
| SelectRectangle | MethodDeclaration | L1560–1565 | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) |
| OnLostMouseCapture | MethodDeclaration | L1567–1571 | void Drilling.UI.Views.CManualInspectionMapControl.OnLostMouseCapture(MouseEventArgs) |
| OnMouseLeave | MethodDeclaration | L1573–1577 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseLeave(MouseEventArgs) |
| OnMouseWheel | MethodDeclaration | L1579–1585 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseWheel(MouseWheelEventArgs) |
| OnMouseRightButtonDown | MethodDeclaration | L1587–1610 | void Drilling.UI.Views.CManualInspectionMapControl.OnMouseRightButtonDown(MouseButtonEventArgs) |
| ShowOperationMenu | MethodDeclaration | L1612–1683 | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() |
| OnPreviewKeyDown | MethodDeclaration | L1685–1692 | void Drilling.UI.Views.CManualInspectionMapControl.OnPreviewKeyDown(KeyEventArgs) |
| HandleMapKey | MethodDeclaration | L1694–1712 | bool Drilling.UI.Views.CManualInspectionMapControl.HandleMapKey(Key, ModifierKeys, bool) |
| TryCloseOperationMenu | MethodDeclaration | L1714–1720 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() |
| SelectDirectionalPoint | MethodDeclaration | L1722–1776 | void Drilling.UI.Views.CManualInspectionMapControl.SelectDirectionalPoint(Key, bool, bool) |
| Centre | LocalFunctionStatement | L1734–1734 | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| RevealPoint | MethodDeclaration | L1778–1792 | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) |
| CancelGesture | MethodDeclaration | L1794–1805 | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) |
| BrushesByColor | FieldDeclaration | L1810–1810 | System.Collections.Generic.Dictionary<string, Brush> Drilling.UI.Views.CManualInspectionDrawing.BrushesByColor |
| FlatMenuStyles | FieldDeclaration | L1813–1872 | ResourceDictionary Drilling.UI.Views.CManualInspectionDrawing.FlatMenuStyles |
| CreateContextMenu | MethodDeclaration | L1874–1880 | ContextMenu Drilling.UI.Views.CManualInspectionDrawing.CreateContextMenu(UIElement) |
| HeadColors | FieldDeclaration | L1881–1881 | string[] Drilling.UI.Views.CManualInspectionDrawing.HeadColors |
| Color | MethodDeclaration | L1882–1887 | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) |
| Resource | MethodDeclaration | L1888–1888 | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) |
| Level | MethodDeclaration | L1889–1893 | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| AppliedLevel | MethodDeclaration | L1894–1895 | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| PointBrush | MethodDeclaration | L1896–1917 | Brush Drilling.UI.Views.CManualInspectionDrawing.PointBrush(FrameworkElement, Drilling.UI.Views.CManualInspectionUiPoint, string, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| MeasurementOrigin | MethodDeclaration | L1918–1924 | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) |
| LevelBrush | MethodDeclaration | L1925–1928 | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| Marker | MethodDeclaration | L1929–1947 | void Drilling.UI.Views.CManualInspectionDrawing.Marker(DrawingContext, Point, double, Brush, string, bool) |
| Text | MethodDeclaration | L1948–1957 | void Drilling.UI.Views.CManualInspectionDrawing.Text(DrawingContext, FrameworkElement, string, Point, double, Brush?, bool, double, bool) |
| GetClassNameCore | MethodDeclaration | L1963–1963 | string Drilling.UI.Views.CManualInspectionSurfacePeer.GetClassNameCore() |
| GetAutomationControlTypeCore | MethodDeclaration | L1964–1964 | AutomationControlType Drilling.UI.Views.CManualInspectionSurfacePeer.GetAutomationControlTypeCore() |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Keys` · L15–15

[Drilling.UI/Views/CManualInspectionMapControl.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionSelectionEventArgs.Keys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Keys` · L15–15

[Drilling.UI/Views/CManualInspectionMapControl.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionSelectionEventArgs.Keys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FocusKey` · L16–16

[Drilling.UI/Views/CManualInspectionMapControl.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSelectionEventArgs.FocusKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FocusKey` · L16–16

[Drilling.UI/Views/CManualInspectionMapControl.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSelectionEventArgs.FocusKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Additive` · L17–17

[Drilling.UI/Views/CManualInspectionMapControl.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Additive |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Additive` · L17–17

[Drilling.UI/Views/CManualInspectionMapControl.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Additive.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Toggle` · L18–18

[Drilling.UI/Views/CManualInspectionMapControl.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Toggle |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Toggle` · L18–18

[Drilling.UI/Views/CManualInspectionMapControl.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.Toggle.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ClearFocus` · L19–19

[Drilling.UI/Views/CManualInspectionMapControl.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.ClearFocus |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ClearFocus` · L19–19

[Drilling.UI/Views/CManualInspectionMapControl.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSelectionEventArgs.ClearFocus.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:283:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Action` · L25–25

[Drilling.UI/Views/CManualInspectionMapControl.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Drilling.UI.Views.CManualInspectionOperationEventArgs.Action |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Action` · L25–25

[Drilling.UI/Views/CManualInspectionMapControl.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Drilling.UI.Views.CManualInspectionOperationEventArgs.Action.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Keys` · L26–26

[Drilling.UI/Views/CManualInspectionMapControl.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionOperationEventArgs.Keys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Keys` · L26–26

[Drilling.UI/Views/CManualInspectionMapControl.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.UI.Views.CManualInspectionOperationEventArgs.Keys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ExpectedVersion` · L27–27

[Drilling.UI/Views/CManualInspectionMapControl.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionOperationEventArgs.ExpectedVersion |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ExpectedVersion` · L27–27

[Drilling.UI/Views/CManualInspectionMapControl.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionOperationEventArgs.ExpectedVersion.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:728:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InspectionCardMinWidth` · L37–37

[Drilling.UI/Views/CManualInspectionMapControl.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L37-L37)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L38-L38)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L39-L39)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L40-L40)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L42-L42)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L43-L43)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L44-L44)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L45-L45)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L46-L46)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L47-L47)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L48-L48)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L49-L49)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L50-L50)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L51-L51)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L52-L52)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L54-L54)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L55-L55)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L56-L56)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L57-L57)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L58-L58)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showCellOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_preserveCellPlacement` · L60–60

[Drilling.UI/Views/CManualInspectionMapControl.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._preserveCellPlacement |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_arrangeHeadGroupsHorizontally` · L61–61

[Drilling.UI/Views/CManualInspectionMapControl.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeHeadGroupsHorizontally |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_arrangeCellGroupsByRecipeLayout` · L62–62

[Drilling.UI/Views/CManualInspectionMapControl.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._arrangeCellGroupsByRecipeLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fitCellGroupsToViewport` · L63–63

[Drilling.UI/Views/CManualInspectionMapControl.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fitCellGroupsToViewport |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasRecipeLayout` · L64–64

[Drilling.UI/Views/CManualInspectionMapControl.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._hasRecipeLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasCompactCellLayout` · L65–65

[Drilling.UI/Views/CManualInspectionMapControl.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._hasCompactCellLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellLayoutFingerprint` · L66–66

[Drilling.UI/Views/CManualInspectionMapControl.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L66-L66)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? Drilling.UI.Views.CManualInspectionMapControl._fingerprintedLayouts |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintGlassWidth` · L68–68

[Drilling.UI/Views/CManualInspectionMapControl.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassWidth |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintGlassHeight` · L68–68

[Drilling.UI/Views/CManualInspectionMapControl.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl._fingerprintGlassHeight |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintYDown` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintYDown |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintOverview` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintPlacement` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintPlacement |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintHeadRow` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintHeadRow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintCellGroupLayout` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintCellGroupLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fingerprintFitCellGroups` · L69–70

[Drilling.UI/Views/CManualInspectionMapControl.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L69-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._fingerprintFitCellGroups |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_glassBounds` · L71–71

[Drilling.UI/Views/CManualInspectionMapControl.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionMapControl._glassBounds |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_allCellsButton` · L72–72

[Drilling.UI/Views/CManualInspectionMapControl.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionMapControl._allCellsButton |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hitBuckets` · L73–73

[Drilling.UI/Views/CManualInspectionMapControl.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L73-L73)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L74-L74)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L75-L75)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L76-L76)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._representative |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_focusKey` · L78–78

[Drilling.UI/Views/CManualInspectionMapControl.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._focusKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_keyboardAnchorKey` · L79–79

[Drilling.UI/Views/CManualInspectionMapControl.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._keyboardAnchorKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_publishingKeyboardSelection` · L80–80

[Drilling.UI/Views/CManualInspectionMapControl.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._publishingKeyboardSelection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_colorMode` · L81–81

[Drilling.UI/Views/CManualInspectionMapControl.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L81-L81)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L82-L82)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L83-L83)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._gesture |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_panning` · L85–85

[Drilling.UI/Views/CManualInspectionMapControl.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._panning |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_additive` · L86–86

[Drilling.UI/Views/CManualInspectionMapControl.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._additive |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_moved` · L87–87

[Drilling.UI/Views/CManualInspectionMapControl.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._moved |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_overviewClickCell` · L88–88

[Drilling.UI/Views/CManualInspectionMapControl.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.UI.Views.CManualInspectionMapControl._overviewClickCell |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectionBeforeClick` · L90–90

[Drilling.UI/Views/CManualInspectionMapControl.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection? Drilling.UI.Views.CManualInspectionMapControl._selectionBeforeClick |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_canRestoreClickSelection` · L91–91

[Drilling.UI/Views/CManualInspectionMapControl.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._canRestoreClickSelection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_previousPressWasOverview` · L92–92

[Drilling.UI/Views/CManualInspectionMapControl.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._previousPressWasOverview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_start` · L93–93

[Drilling.UI/Views/CManualInspectionMapControl.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Drilling.UI.Views.CManualInspectionMapControl._start |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_last` · L94–94

[Drilling.UI/Views/CManualInspectionMapControl.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Drilling.UI.Views.CManualInspectionMapControl._last |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_startPan` · L95–95

[Drilling.UI/Views/CManualInspectionMapControl.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl._startPan |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pan` · L96–96

[Drilling.UI/Views/CManualInspectionMapControl.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl._pan |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_zoom` · L97–97

[Drilling.UI/Views/CManualInspectionMapControl.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L97-L97)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._hoverKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_tip` · L99–99

[Drilling.UI/Views/CManualInspectionMapControl.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L99-L99)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkTimer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementBlinkKeys` · L101–101

[Drilling.UI/Views/CManualInspectionMapControl.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L101-L101)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._measurementBlinkVisible |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkTimer` · L103–103

[Drilling.UI/Views/CManualInspectionMapControl.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTimer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locatedPointKey` · L104–104

[Drilling.UI/Views/CManualInspectionMapControl.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionMapControl._locatedPointKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkVisible` · L105–105

[Drilling.UI/Views/CManualInspectionMapControl.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._locationBlinkVisible |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_locationBlinkTicks` · L106–106

[Drilling.UI/Views/CManualInspectionMapControl.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L106-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionMapControl._locationBlinkTicks |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `SelectionRequested` · L108–108

[Drilling.UI/Views/CManualInspectionMapControl.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.SelectionRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `OperationRequested` · L109–109

[Drilling.UI/Views/CManualInspectionMapControl.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.OperationRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `ValueInputRequested` · L110–110

[Drilling.UI/Views/CManualInspectionMapControl.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? Drilling.UI.Views.CManualInspectionMapControl.ValueInputRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `ViewChanged` · L111–111

[Drilling.UI/Views/CManualInspectionMapControl.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.ViewChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `CellRequested` · L112–112

[Drilling.UI/Views/CManualInspectionMapControl.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<int>? Drilling.UI.Views.CManualInspectionMapControl.CellRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<int>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `AllCellsRequested` · L113–113

[Drilling.UI/Views/CManualInspectionMapControl.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L113-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.CManualInspectionMapControl.AllCellsRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `MessageRequested` · L114–114

[Drilling.UI/Views/CManualInspectionMapControl.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string>? Drilling.UI.Views.CManualInspectionMapControl.MessageRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.Action<string>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OperationMenuFactory` · L115–115

[Drilling.UI/Views/CManualInspectionMapControl.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OperationMenuFactory` · L115–115

[Drilling.UI/Views/CManualInspectionMapControl.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? Drilling.UI.Views.CManualInspectionMapControl.OperationMenuFactory.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_OperationMenuFactory` · L115–115

[Drilling.UI/Views/CManualInspectionMapControl.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L115-L115)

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

[Drilling.UI/Views/CManualInspectionMapControl.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.Zoom |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Pan` · L117–117

[Drilling.UI/Views/CManualInspectionMapControl.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionMapControl.Pan |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsPanTool` · L118–118

[Drilling.UI/Views/CManualInspectionMapControl.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsPanTool` · L118–118

[Drilling.UI/Views/CManualInspectionMapControl.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsPanTool.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsPanTool` · L118–118

[Drilling.UI/Views/CManualInspectionMapControl.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L118-L118)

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

### PropertyDeclaration `NavigateCellHeadersOnClick` · L119–119

[Drilling.UI/Views/CManualInspectionMapControl.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.NavigateCellHeadersOnClick |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_NavigateCellHeadersOnClick` · L119–119

[Drilling.UI/Views/CManualInspectionMapControl.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.NavigateCellHeadersOnClick.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_NavigateCellHeadersOnClick` · L119–119

[Drilling.UI/Views/CManualInspectionMapControl.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L119-L119)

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

### PropertyDeclaration `IsReadOnly` · L120–120

[Drilling.UI/Views/CManualInspectionMapControl.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsReadOnly` · L120–120

[Drilling.UI/Views/CManualInspectionMapControl.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsReadOnly.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsReadOnly` · L120–120

[Drilling.UI/Views/CManualInspectionMapControl.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L120-L120)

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

### PropertyDeclaration `UseCompactShotToolTips` · L121–121

[Drilling.UI/Views/CManualInspectionMapControl.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L121-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_UseCompactShotToolTips` · L121–121

[Drilling.UI/Views/CManualInspectionMapControl.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L121-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.UseCompactShotToolTips.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_UseCompactShotToolTips` · L121–121

[Drilling.UI/Views/CManualInspectionMapControl.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L121-L121)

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

### PropertyDeclaration `DisplayValuesInMm` · L122–126

[Drilling.UI/Views/CManualInspectionMapControl.cs:122–126](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L122-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayValuesInMm` · L124–124

[Drilling.UI/Views/CManualInspectionMapControl.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L124-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.DisplayValuesInMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_DisplayValuesInMm` · L125–125

[Drilling.UI/Views/CManualInspectionMapControl.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L125-L125)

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
| 125 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 125 | assignment | 값을 대상에 대입합니다: _displayValuesInMm = value |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 125 | if | 조건에 따라 분기합니다: if (_displayValuesInMm == value) |
| 125 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_DisplayValuesInMm"]
 N0["L125 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowTileValues` · L127–131

[Drilling.UI/Views/CManualInspectionMapControl.cs:127–131](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L127-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowTileValues` · L129–129

[Drilling.UI/Views/CManualInspectionMapControl.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L129-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowTileValues.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowTileValues` · L130–130

[Drilling.UI/Views/CManualInspectionMapControl.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L130-L130)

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
| 130 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 130 | assignment | 값을 대상에 대입합니다: _showTileValues = value |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 130 | if | 조건에 따라 분기합니다: if (_showTileValues == value) |
| 130 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowTileValues"]
 N0["L130 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showMeasuredTileValues` · L132–132

[Drilling.UI/Views/CManualInspectionMapControl.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L132-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showMeasuredTileValues |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowMeasuredTileValues` · L133–137

[Drilling.UI/Views/CManualInspectionMapControl.cs:133–137](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L133-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowMeasuredTileValues` · L135–135

[Drilling.UI/Views/CManualInspectionMapControl.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L135-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMeasuredTileValues.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowMeasuredTileValues` · L136–136

[Drilling.UI/Views/CManualInspectionMapControl.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L136-L136)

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
| 136 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 136 | assignment | 값을 대상에 대입합니다: _showMeasuredTileValues = value |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 136 | if | 조건에 따라 분기합니다: if (_showMeasuredTileValues == value) |
| 136 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowMeasuredTileValues"]
 N0["L136 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowMapDescription` · L138–148

[Drilling.UI/Views/CManualInspectionMapControl.cs:138–148](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L138-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowMapDescription` · L140–140

[Drilling.UI/Views/CManualInspectionMapControl.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L140-L140)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowMapDescription.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowMapDescription` · L141–147

[Drilling.UI/Views/CManualInspectionMapControl.cs:141–147](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L141-L147)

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
| 146 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 143 | if | 조건에 따라 분기합니다: if (_showMapDescription == value) |
| 143 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 144 | assignment | 값을 대상에 대입합니다: _showMapDescription = value |
| 145 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowMapDescription"]
 N0["L143 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShowAllCellsButton` · L149–159

[Drilling.UI/Views/CManualInspectionMapControl.cs:149–159](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L149-L159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShowAllCellsButton` · L151–151

[Drilling.UI/Views/CManualInspectionMapControl.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L151-L151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.ShowAllCellsButton.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShowAllCellsButton` · L152–158

[Drilling.UI/Views/CManualInspectionMapControl.cs:152–158](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L152-L158)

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
| 157 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 154 | if | 조건에 따라 분기합니다: if (_showAllCellsButton == value) |
| 154 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 155 | assignment | 값을 대상에 대입합니다: _showAllCellsButton = value |
| 156 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_ShowAllCellsButton"]
 N0["L154 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showTileValues` · L160–160

[Drilling.UI/Views/CManualInspectionMapControl.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L160-L160)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._showTileValues |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_displayValuesInMm` · L161–161

[Drilling.UI/Views/CManualInspectionMapControl.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L161-L161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._displayValuesInMm |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showMapDescription` · L162–162

[Drilling.UI/Views/CManualInspectionMapControl.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L162-L162)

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
| 162 | variable-initializer | 변수의 초기값을 지정합니다: _showMapDescription = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_showAllCellsButton` · L163–163

[Drilling.UI/Views/CManualInspectionMapControl.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L163-L163)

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
| 163 | variable-initializer | 변수의 초기값을 지정합니다: _showAllCellsButton = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_maximumTileHeight` · L164–164

[Drilling.UI/Views/CManualInspectionMapControl.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L164-L164)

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
| 164 | variable-initializer | 변수의 초기값을 지정합니다: _maximumTileHeight = double.PositiveInfinity |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_limitShotTileSize` · L165–165

[Drilling.UI/Views/CManualInspectionMapControl.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L165-L165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl._limitShotTileSize |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LimitShotTileSize` · L167–177

[Drilling.UI/Views/CManualInspectionMapControl.cs:167–177](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L167-L177)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LimitShotTileSize` · L169–169

[Drilling.UI/Views/CManualInspectionMapControl.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L169-L169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.LimitShotTileSize.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LimitShotTileSize` · L170–176

[Drilling.UI/Views/CManualInspectionMapControl.cs:170–176](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L170-L176)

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
| 175 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | if | 조건에 따라 분기합니다: if (_limitShotTileSize == value) |
| 172 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 173 | assignment | 값을 대상에 대입합니다: _limitShotTileSize = value |
| 174 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_LimitShotTileSize"]
 N0["L172 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaximumTileHeight` · L179–190

[Drilling.UI/Views/CManualInspectionMapControl.cs:179–190](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L179-L190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MaximumTileHeight` · L181–181

[Drilling.UI/Views/CManualInspectionMapControl.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L181-L181)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionMapControl.MaximumTileHeight.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_MaximumTileHeight` · L182–189

[Drilling.UI/Views/CManualInspectionMapControl.cs:182–189](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L182-L189)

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
| 184 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 185 | _maximumTileHeight.Equals | resolved | bool double.Equals(double) |
| 188 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 184 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity |
| 184 | local-declaration | 지역 변수를 선언합니다: var next = double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity; |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: next = double.IsFinite(value) && value > 0 ? value : double.PositiveInfinity |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _maximumTileHeight.Equals(next) |
| 185 | if | 조건에 따라 분기합니다: if (_maximumTileHeight.Equals(next)) |
| 185 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 186 | assignment | 값을 대상에 대입합니다: _maximumTileHeight = next |
| 187 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_MaximumTileHeight"]
 N0["L185 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L192–224

[Drilling.UI/Views/CManualInspectionMapControl.cs:192–224](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L192-L224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L246-L246) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L271-L271) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L368-L368) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:406–406](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L406-L406) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:527–527](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L527-L527) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:572–572](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L572-L572) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L136-L136) | new CManualInspectionMapControl | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L171-L171) | new CManualInspectionMapControl | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 194 | new DispatcherTimer | unresolved | None |
| 195 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 196 | AdvanceMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1189 |
| 197 | new DispatcherTimer | unresolved | None |
| 198 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 199 | AdvanceLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1213 |
| 205 | SetResourceReference | unresolved | None |
| 206 | SetResourceReference | unresolved | None |
| 207 | SetResourceReference | unresolved | None |
| 209 | _tip.SetResourceReference | unresolved | None |
| 210 | _tip.SetResourceReference | unresolved | None |
| 211 | ToolTipService.SetInitialShowDelay | unresolved | None |
| 212 | ToolTipService.SetShowDuration | unresolved | None |
| 213 | AutomationProperties.SetName | unresolved | None |
| 214 | AutomationProperties.SetHelpText | unresolved | None |
| 215 | InvalidateVisual | unresolved | None |
| 216 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1166 |
| 217 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1166 |
| 217 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1207 |
| 220 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |
| 221 | _measurementBlinkTimer.Stop | unresolved | None |
| 222 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1207 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 194 | assignment | 값을 대상에 대입합니다: _measurementBlinkTimer = new DispatcherTimer(DispatcherPriority.Render, Dispatcher) { Interval = TimeSpan.FromMilliseconds(500) } |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer(DispatcherPriority.Render, Dispatcher) { Interval = TimeSpan.FromMilliseconds(500) } |
| 195 | assignment | 값을 대상에 대입합니다: Interval = TimeSpan.FromMilliseconds(500) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(500) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AdvanceMeasurementBlink() |
| 196 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _measurementBlinkTimer.Tick += (_, _) => AdvanceMeasurementBlink() |
| 197 | assignment | 값을 대상에 대입합니다: _locationBlinkTimer=new DispatcherTimer(DispatcherPriority.Render,Dispatcher) { Interval=TimeSpan.FromMilliseconds(500) } |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer(DispatcherPriority.Render,Dispatcher) { Interval=TimeSpan.FromMilliseconds(500) } |
| 198 | assignment | 값을 대상에 대입합니다: Interval=TimeSpan.FromMilliseconds(500) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(500) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AdvanceLocationBlink() |
| 199 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _locationBlinkTimer.Tick+=(_,_)=>AdvanceLocationBlink() |
| 200 | assignment | 값을 대상에 대입합니다: Focusable = true |
| 201 | assignment | 값을 대상에 대입합니다: ClipToBounds = true |
| 202 | assignment | 값을 대상에 대입합니다: SnapsToDevicePixels = true |
| 203 | assignment | 값을 대상에 대입합니다: MinHeight = 100 |
| 204 | assignment | 값을 대상에 대입합니다: Cursor = Cursors.Cross |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(BackgroundProperty, "GridBackgroundBrush") |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(BorderBrushProperty, "GridLineBrush") |
| 208 | assignment | 값을 대상에 대입합니다: ToolTip = _tip |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(Control.BackgroundProperty, "PreviewHoverTipBackgroundBrush") |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(Control.ForegroundProperty, "PreviewHoverTipTextBrush") |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetInitialShowDelay(this, 180) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowDuration(this, 15000) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.SetName(this, "리뷰 측정 위치 논리 행렬") |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.SetHelpText(this, "전체 Cell 보기에서는 셀 내부를 클릭하면 해당 Cell을 엽니다. 드래그로 측정점을 선택하고 Ctrl 드래그로 추가합니다. 단일 Cell에서는 Ctrl 클릭으로 복수 선택합니다. 방향키는 한 점, Ctrl 방향키는 행·열 끝, Shift 방향키는 사각 범위, Ctrl Shift 방향키는 끝까지 범위를 선택합니다. Sp… |
| 215 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 215 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: SizeChanged += (_, _) => { _layoutDirty = true; InvalidateVisual(); } |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 216 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Loaded += (_, _) => UpdateMeasurementBlink() |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 217 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: IsVisibleChanged += (_, _) => { UpdateMeasurementBlink(); if (!IsVisible) ClearLocationBlink(); } |
| 217 | if | 조건에 따라 분기합니다: if (!IsVisible) |
| 218 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Unloaded += (_, _) => { CancelGesture(true); _tip.IsOpen = false; if (ContextMenu is not null) ContextMenu.IsOpen = false; _measurementBlinkTimer.Stop(); _measurementBlinkVisible = false; ClearLocationBlink(); } |
| 220 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 220 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 220 | if | 조건에 따라 분기합니다: if (ContextMenu is not null) |
| 221 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = false |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L217 if"]
 M -->|포함| N0
 N1["L220 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnCreateAutomationPeer` · L227–227

[Drilling.UI/Views/CManualInspectionMapControl.cs:227–227](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L227-L227)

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
| 227 | new CManualInspectionSurfacePeer | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSurfacePeer(this) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Configure` · L229–334

[Drilling.UI/Views/CManualInspectionMapControl.cs:229–334](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L229-L334)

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
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L248-L248) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L255-L255) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L279-L279) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L328-L328) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L345-L345) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L373-L373) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L380-L380) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L409-L409) | map.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:576–576](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L576-L576) | map.Configure | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L139-L139) | tileMap.Configure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 239 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1207 |
| 242 | _snapshot.LevelBoundsUm.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<double>.SequenceEqual<double>(System.Collections.Generic.IEnumerable<double>) |
| 243 | _snapshot.LevelColors.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 246 | _measurementBlinkTimer.Stop | unresolved | None |
| 246 | _measurementBlinkKeys.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 247 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 248 | _all.Zip(allScopedPoints).All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>.All<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>(System.Func<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second), bool>) |
| 248 | _all.Zip | resolved | System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Zip<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 248 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 249 | _all.Zip(allScopedPoints).All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>.All<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>(System.Func<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second), bool>) |
| 249 | _all.Zip | resolved | System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Zip<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 252 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 253 | visiblePoints.Select(p => p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 253 | visiblePoints.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 254 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 256 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 257 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 258 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 258 | _visibleKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 259 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 260 | _inspectionTargets.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 264 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 277 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 277 | snapshot.CellLayouts.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, string>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, string>) |
| 278 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 278 | cell.BoundaryMm.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Select<Drilling.UI.Views.CManualInspectionUiLayoutVertex, string>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, string>) |
| 278 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 279 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 287 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1450 |
| 290 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1450 |
| 293 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |
| 303 | allScopedPoints.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 305 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 306 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1207 |
| 312 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1166 |
| 313 | oldBlinkKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 321 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 325 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 327 | InvalidateVisual | unresolved | None |
| 328 | InvalidateVisual | unresolved | None |
| 331 | RedrawSelectionOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:984 |
| 332 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:973 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 237 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 237 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen == true) |
| 238 | if | 조건에 따라 분기합니다: if (_locatedPointKey is not null && (_snapshot.RecipeId!=snapshot.RecipeId &#124;&#124; _snapshot.RunId!=snapshot.RunId &#124;&#124; _snapshot.CoordinateSignature!=snapshot.CoordinateSignature)) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 240 | local-declaration | 지역 변수를 선언합니다: var hadHover = _hoverKey is not null; |
| 240 | variable-initializer | 변수의 초기값을 지정합니다: hadHover = _hoverKey is not null |
| 241 | local-declaration | 지역 변수를 선언합니다: var colorChanged = _colorMode != colorMode &#124;&#124; _snapshot.LevelMetric != snapshot.LevelMetric &#124;&#124; !_snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) &#124;&#124; !_snapshot.LevelColors.SequenceEqual(snapshot.LevelColors); |
| 241 | variable-initializer | 변수의 초기값을 지정합니다: colorChanged = _colorMode != colorMode &#124;&#124; _snapshot.LevelMetric != snapshot.LevelMetric &#124;&#124; !_snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) &#124;&#124; !_snapshot.LevelColors.SequenceEqual(snapshot.LevelColors) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelBoundsUm.SequenceEqual(snapshot.LevelBoundsUm) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelColors.SequenceEqual(snapshot.LevelColors) |
| 244 | if | 조건에 따라 분기합니다: if (_snapshot.RecipeId != snapshot.RecipeId &#124;&#124; _snapshot.RunId != snapshot.RunId &#124;&#124; _snapshot.CoordinateSignature != snapshot.CoordinateSignature) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.Clear() |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_all, allScopedPoints) |
| 247 | local-declaration | 지역 변수를 선언합니다: var samePoints = ReferenceEquals(_all, allScopedPoints) &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)); |
| 247 | variable-initializer | 변수의 초기값을 지정합니다: samePoints = ReferenceEquals(_all, allScopedPoints) &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints).All(pair => ReferenceEquals(pair.First, pair.Second)) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(pair.First, pair.Second) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo == pair.Second.HeadNo && pair.First.Row == pair.Second.Row && pair.First.Column == p… |
| 249 | local-declaration | 지역 변수를 선언합니다: var sameGeometry = samePoints &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo == pair.Second.HeadNo  |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: sameGeometry = samePoints &#124;&#124; _all.Count == allScopedPoints.Count && _all.Zip(allScopedPoints).All(pair => pair.First.Key == pair.Second.Key && pair.First.CellNo == pair.Second.CellNo && pair.First.HeadNo == pair.Second.HeadNo && p |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_visible, visiblePoints) |
| 252 | conditional-expression | 조건에 따라 결과식을 선택합니다: ReferenceEquals(_visible, visiblePoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 252 | local-declaration | 지역 변수를 선언합니다: var nextVisibleKeys = ReferenceEquals(_visible, visiblePoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal); |
| 252 | variable-initializer | 변수의 초기값을 지정합니다: nextVisibleKeys = ReferenceEquals(_visible, visiblePoints) ? _visibleKeys : visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visiblePoints.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visiblePoints.Select(p => p.Key) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(selectedKeys, StringComparer.Ordinal) |
| 254 | local-declaration | 지역 변수를 선언합니다: var nextSelected = new HashSet<string>(selectedKeys, StringComparer.Ordinal); |
| 254 | variable-initializer | 변수의 초기값을 지정합니다: nextSelected = new HashSet<string>(selectedKeys, StringComparer.Ordinal) |
| 255 | conditional-expression | 조건에 따라 결과식을 선택합니다: inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 255 | local-declaration | 지역 변수를 선언합니다: var nextInspectionTargets = inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal); |
| 255 | variable-initializer | 변수의 초기값을 지정합니다: nextInspectionTargets = inspectionTargetKeys is null ? new HashSet<string>(StringComparer.Ordinal) : new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(inspectionTargetKeys, StringComparer.Ordinal) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_visibleKeys, nextVisibleKeys) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.SetEquals(nextVisibleKeys) |
| 258 | local-declaration | 지역 변수를 선언합니다: var visibleChanged = !ReferenceEquals(_visibleKeys, nextVisibleKeys) && !_visibleKeys.SetEquals(nextVisibleKeys); |
| 258 | variable-initializer | 변수의 초기값을 지정합니다: visibleChanged = !ReferenceEquals(_visibleKeys, nextVisibleKeys) && !_visibleKeys.SetEquals(nextVisibleKeys) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(nextSelected) |
| 259 | local-declaration | 지역 변수를 선언합니다: var selectionChanged = !_selected.SetEquals(nextSelected); |
| 259 | variable-initializer | 변수의 초기값을 지정합니다: selectionChanged = !_selected.SetEquals(nextSelected) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionTargets.SetEquals(nextInspectionTargets) |
| 260 | local-declaration | 지역 변수를 선언합니다: var inspectionTargetsChanged = !_inspectionTargets.SetEquals(nextInspectionTargets); |
| 260 | variable-initializer | 변수의 초기값을 지정합니다: inspectionTargetsChanged = !_inspectionTargets.SetEquals(nextInspectionTargets) |
| 261 | local-declaration | 지역 변수를 선언합니다: var selectionPresentationChanged = selectionChanged &#124;&#124; _focusKey != focusKey; |
| 261 | variable-initializer | 변수의 초기값을 지정합니다: selectionPresentationChanged = selectionChanged &#124;&#124; _focusKey != focusKey |
| 262 | local-declaration | 지역 변수를 선언합니다: var presentationChanged = inspectionTargetsChanged &#124;&#124; _representative != representativeKey &#124;&#124; colorChanged; |
| 262 | variable-initializer | 변수의 초기값을 지정합니다: presentationChanged = inspectionTargetsChanged &#124;&#124; _representative != representativeKey &#124;&#124; colorChanged |
| 263 | local-declaration | 지역 변수를 선언합니다: var layoutFingerprint = _cellLayoutFingerprint; |
| 263 | variable-initializer | 변수의 초기값을 지정합니다: layoutFingerprint = _cellLayoutFingerprint |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_fingerprintedLayouts,snapshot.CellLayouts) |
| 264 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_fingerprintedLayouts,snapshot.CellLayouts) &#124;&#124; _fingerprintYDown!=snapshot.CellLayoutYDown &#124;&#124; _fingerprintGlassWidth!=snapshot.GlassWidthMm &#124;&#124; _fingerprintGlassHeight!=snapshot.GlassHeightMm &#124;&#124; _fingerpr…) |
| 271 | assignment | 값을 대상에 대입합니다: _fingerprintedLayouts=snapshot.CellLayouts |
| 271 | assignment | 값을 대상에 대입합니다: _fingerprintYDown=snapshot.CellLayoutYDown |
| 272 | assignment | 값을 대상에 대입합니다: _fingerprintGlassWidth=snapshot.GlassWidthMm |
| 272 | assignment | 값을 대상에 대입합니다: _fingerprintGlassHeight=snapshot.GlassHeightMm |
| 273 | assignment | 값을 대상에 대입합니다: _fingerprintOverview=showCellOverview |
| 273 | assignment | 값을 대상에 대입합니다: _fingerprintPlacement=preserveCellPlacement |
| 274 | assignment | 값을 대상에 대입합니다: _fingerprintHeadRow=arrangeHeadGroupsHorizontally |
| 275 | assignment | 값을 대상에 대입합니다: _fingerprintCellGroupLayout=arrangeCellGroupsByRecipeLayout |
| 276 | assignment | 값을 대상에 대입합니다: _fingerprintFitCellGroups=fitCellGroupsToViewport |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(";", snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}"))))) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")))) |
| 277 | assignment | 값을 대상에 대입합니다: layoutFingerprint = string.Join(";", snapshot.CellLayouts.Select(cell => cell.CellNo + ":" + cell.Enabled + ":" + string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")))))  |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("/", cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}"))) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Select(vertex => FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}")) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{vertex.Xmm:R},{vertex.Ymm:R}") |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"&#124;{snapshot.CellLayoutYDown}&#124;{snapshot.GlassWidthMm:R}&#124;{snapshot.GlassHeightMm:R}&#124;{showCellOverview}&#124;{preserveCellPlacement}&#124;{arrangeHeadGroupsHorizontally}&#124;{arrangeCellGroupsByRecipeLayout}&#124;… |
| 281 | local-declaration | 지역 변수를 선언합니다: var scopeIdentity = snapshot.RunId + "&#124;" + scopeSignature + "&#124;" + allScopedPoints.Count + "&#124;" + layoutFingerprint; |
| 281 | variable-initializer | 변수의 초기값을 지정합니다: scopeIdentity = snapshot.RunId + "&#124;" + scopeSignature + "&#124;" + allScopedPoints.Count + "&#124;" + layoutFingerprint |
| 282 | local-declaration | 지역 변수를 선언합니다: var scopeChanged = _layoutSignature != scopeIdentity; |
| 282 | variable-initializer | 변수의 초기값을 지정합니다: scopeChanged = _layoutSignature != scopeIdentity |
| 283 | if | 조건에 따라 분기합니다: if (!sameGeometry &#124;&#124; visibleChanged &#124;&#124; _layoutSignature != scopeIdentity &#124;&#124; !_publishingKeyboardSelection && (selectionChanged &#124;&#124; _focusKey != focusKey)) |
| 285 | assignment | 값을 대상에 대입합니다: _keyboardAnchorKey = null |
| 286 | if | 조건에 따라 분기합니다: if (_cellLayoutFingerprint != layoutFingerprint) |
| 287 | assignment | 값을 대상에 대입합니다: _cellLayoutFingerprint = layoutFingerprint |
| 287 | assignment | 값을 대상에 대입합니다: sameGeometry = false |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 288 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; visibleChanged &#124;&#124; _snapshot.Version != snapshot.Version &#124;&#124; _layoutSignature != scopeIdentity) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 291 | if | 조건에 따라 분기합니다: if (_gesture && (!sameGeometry &#124;&#124; visibleChanged &#124;&#124; _snapshot.Version != snapshot.Version &#124;&#124; _layoutSignature != scopeIdentity)) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 294 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 294 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 294 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; _snapshot.Version != snapshot.Version) |
| 295 | assignment | 값을 대상에 대입합니다: _snapshot = snapshot |
| 296 | assignment | 값을 대상에 대입합니다: _showCellOverview = showCellOverview |
| 297 | assignment | 값을 대상에 대입합니다: _preserveCellPlacement = preserveCellPlacement |
| 298 | assignment | 값을 대상에 대입합니다: _arrangeHeadGroupsHorizontally = arrangeHeadGroupsHorizontally |
| 299 | assignment | 값을 대상에 대입합니다: _arrangeCellGroupsByRecipeLayout = arrangeCellGroupsByRecipeLayout |
| 300 | assignment | 값을 대상에 대입합니다: _fitCellGroupsToViewport = fitCellGroupsToViewport |
| 301 | assignment | 값을 대상에 대입합니다: _all = allScopedPoints |
| 302 | assignment | 값을 대상에 대입합니다: _visible = visiblePoints |
| 303 | assignment | 값을 대상에 대입합니다: _pointByKey = allScopedPoints.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: allScopedPoints.ToDictionary(p => p.Key, StringComparer.Ordinal) |
| 303 | if | 조건에 따라 분기합니다: if (!samePoints) |
| 304 | assignment | 값을 대상에 대입합니다: _visibleKeys = nextVisibleKeys |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(located) |
| 305 | if | 조건에 따라 분기합니다: if (_locatedPointKey is {} located && (snapshot.CurrentPositionPointKey!=located &#124;&#124; !_visibleKeys.Contains(located))) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 307 | assignment | 값을 대상에 대입합니다: _selected = nextSelected |
| 308 | assignment | 값을 대상에 대입합니다: _inspectionTargets = nextInspectionTargets |
| 309 | assignment | 값을 대상에 대입합니다: _focusKey = focusKey |
| 310 | local-declaration | 지역 변수를 선언합니다: var oldBlinkKeys = _measurementBlinkKeys; |
| 310 | variable-initializer | 변수의 초기값을 지정합니다: oldBlinkKeys = _measurementBlinkKeys |
| 311 | local-declaration | 지역 변수를 선언합니다: var oldBlinkVisible = _measurementBlinkVisible; |
| 311 | variable-initializer | 변수의 초기값을 지정합니다: oldBlinkVisible = _measurementBlinkVisible |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: oldBlinkKeys.SetEquals(_measurementBlinkKeys) |
| 313 | local-declaration | 지역 변수를 선언합니다: var blinkChanged = oldBlinkVisible != _measurementBlinkVisible &#124;&#124; !oldBlinkKeys.SetEquals(_measurementBlinkKeys); |
| 313 | variable-initializer | 변수의 초기값을 지정합니다: blinkChanged = oldBlinkVisible != _measurementBlinkVisible &#124;&#124; !oldBlinkKeys.SetEquals(_measurementBlinkKeys) |
| 314 | assignment | 값을 대상에 대입합니다: _representative = representativeKey |
| 315 | assignment | 값을 대상에 대입합니다: _colorMode = colorMode |
| 316 | local-declaration | 지역 변수를 선언합니다: var nextSignature = scopeIdentity; |
| 316 | variable-initializer | 변수의 초기값을 지정합니다: nextSignature = scopeIdentity |
| 317 | if | 조건에 따라 분기합니다: if (_layoutSignature != nextSignature) |
| 319 | assignment | 값을 대상에 대입합니다: _layoutSignature = nextSignature |
| 320 | assignment | 값을 대상에 대입합니다: _zoom = 1 |
| 320 | assignment | 값을 대상에 대입합니다: _pan = default |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 324 | assignment | 값을 대상에 대입합니다: _layoutDirty = true |
| 324 | if | 조건에 따라 분기합니다: if (!sameGeometry) |
| 325 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 325 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(_hoverKey) |
| 325 | if | 조건에 따라 분기합니다: if (_hoverKey is not null && !_visibleKeys.Contains(_hoverKey)) |
| 326 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; !sameGeometry &#124;&#124; visibleChanged &#124;&#124; presentationChanged &#124;&#124; scopeChanged) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 328 | else | 앞 조건이 거짓인 경로입니다: else |
| 328 | if | 조건에 따라 분기합니다: if (blinkChanged) |
| 329 | else | 앞 조건이 거짓인 경로입니다: else |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawSelectionOverlay() |
| 331 | if | 조건에 따라 분기합니다: if (selectionPresentationChanged) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 332 | if | 조건에 따라 분기합니다: if (selectionPresentationChanged &#124;&#124; hadHover && _hoverKey is null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Configure"]
 N0["L237 if"]
 M -->|포함| N0
 N1["L238 if"]
 M -->|포함| N1
 N2["L244 if"]
 M -->|포함| N2
 N3["L264 if"]
 M -->|포함| N3
 N4["L283 if"]
 M -->|포함| N4
 N5["L286 if"]
 M -->|포함| N5
 N6["L288 if"]
 M -->|포함| N6
 N7["L291 if"]
 M -->|포함| N7
 N8["L294 if"]
 M -->|포함| N8
 N9["L303 if"]
 M -->|포함| N9
 N10["L305 if"]
 M -->|포함| N10
 N11["L317 if"]
 M -->|포함| N11
 N12["L324 if"]
 M -->|포함| N12
 N13["L325 if"]
 M -->|포함| N13
 N14["L326 if"]
 M -->|포함| N14
 N15["L328 else"]
 N14 -->|포함| N15
 N16["L328 if"]
 N14 -->|포함| N16
 N17["L329 else"]
 N15 -->|포함| N17
 N18["L331 if"]
 N17 -->|포함| N18
 N19["L332 if"]
 N17 -->|포함| N19
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetView` · L336–342

[Drilling.UI/Views/CManualInspectionMapControl.cs:336–342](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L336-L342)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1435–1435](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1435-L1435) | ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L141-L141) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L278-L278) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:417–417](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L417-L417) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:639–639](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L639-L639) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L46-L46) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L163-L163) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/Program.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L77-L77) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/Program.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L82-L82) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L113-L113) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L138-L138) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L144-L144) | map.ResetView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L301-L301) | map.ResetView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 338 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |
| 340 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 341 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 338 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 338 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 339 | assignment | 값을 대상에 대입합니다: _zoom = 1 |
| 339 | assignment | 값을 대상에 대입합니다: _pan = default |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreView` · L344–351

[Drilling.UI/Views/CManualInspectionMapControl.cs:344–351](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L344-L351)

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
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L126-L126) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L132-L132) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L200-L200) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L211-L211) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L342-L342) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L345-L345) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:480–480](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L480-L480) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:541–541](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L541-L541) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:552–552](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L552-L552) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L212-L212) | map.RestoreView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L214-L214) | map.RestoreView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 346 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 346 | double.IsFinite | candidate | OverloadResolutionFailure |
| 346 | double.IsFinite | candidate | OverloadResolutionFailure |
| 347 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 347 | nameof | unresolved | None |
| 348 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |
| 349 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 350 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 350 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(zoom) |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.X) |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.Y) |
| 346 | if | 조건에 따라 분기합니다: if (!double.IsFinite(zoom) &#124;&#124; !double.IsFinite(pan.X) &#124;&#124; !double.IsFinite(pan.Y)) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(zoom), "보기 배율과 이동값은 유한한 숫자여야 합니다.") |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(zoom) |
| 347 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(zoom), "보기 배율과 이동값은 유한한 숫자여야 합니다."); |
| 348 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 348 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 349 | assignment | 값을 대상에 대입합니다: _zoom = Math.Clamp(zoom, .4, 12) |
| 349 | assignment | 값을 대상에 대입합니다: _pan = pan |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(zoom, .4, 12) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreView"]
 N0["L346 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PanBy` · L353–358

[Drilling.UI/Views/CManualInspectionMapControl.cs:353–358](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L353-L358)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1703–1703](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1703-L1703) | PanBy | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1790–1790](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1790-L1790) | PanBy | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L91-L91) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L101-L101) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/Program.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L80-L80) | map.PanBy | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L101-L101) | map.PanBy | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 355 | double.IsFinite | candidate | OverloadResolutionFailure |
| 355 | double.IsFinite | candidate | OverloadResolutionFailure |
| 356 | double.IsFinite | candidate | OverloadResolutionFailure |
| 356 | double.IsFinite | candidate | OverloadResolutionFailure |
| 357 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(delta.X) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(delta.Y) |
| 355 | if | 조건에 따라 분기합니다: if (!double.IsFinite(delta.X) &#124;&#124; !double.IsFinite(delta.Y)) |
| 355 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(next.X) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(next.Y) |
| 356 | if | 조건에 따라 분기합니다: if (!double.IsFinite(next.X) &#124;&#124; !double.IsFinite(next.Y)) |
| 356 | local-declaration | 지역 변수를 선언합니다: var next = _pan + delta; |
| 356 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 356 | variable-initializer | 변수의 초기값을 지정합니다: next = _pan + delta |
| 357 | assignment | 값을 대상에 대입합니다: _pan = next |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PanBy"]
 N0["L355 if"]
 M -->|포함| N0
 N1["L356 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryCancelGesture` · L359–364

[Drilling.UI/Views/CManualInspectionMapControl.cs:359–364](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L359-L364)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L332-L332) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:494–494](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L494-L494) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L122-L122) | map.TryCancelGesture | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L137-L137) | map.TryCancelGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 361 | TryCloseOperationMenu | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1714 |
| 363 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryCloseOperationMenu() |
| 361 | if | 조건에 따라 분기합니다: if (TryCloseOperationMenu()) |
| 361 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 362 | if | 조건에 따라 분기합니다: if (!_gesture) |
| 362 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 363 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryCancelGesture"]
 N0["L361 if"]
 M -->|포함| N0
 N1["L362 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ZoomAt` · L366–377

[Drilling.UI/Views/CManualInspectionMapControl.cs:366–377](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L366-L377)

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
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L91-L91) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L101-L101) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L89-L89) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L72-L72) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L74-L74) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/Program.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L76-L76) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L101-L101) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L140-L140) | map.ZoomAt | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L142-L142) | map.ZoomAt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 368 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 368 | double.IsFinite | candidate | OverloadResolutionFailure |
| 368 | double.IsFinite | candidate | OverloadResolutionFailure |
| 370 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 371 | new Vector | unresolved | None |
| 373 | double.IsFinite | candidate | OverloadResolutionFailure |
| 373 | double.IsFinite | candidate | OverloadResolutionFailure |
| 375 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 376 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(factor) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(origin.X) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(origin.Y) |
| 368 | if | 조건에 따라 분기합니다: if (!double.IsFinite(factor) &#124;&#124; factor <= 0 &#124;&#124; !double.IsFinite(origin.X) &#124;&#124; !double.IsFinite(origin.Y)) |
| 368 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 369 | local-declaration | 지역 변수를 선언합니다: var old = _zoom; |
| 369 | variable-initializer | 변수의 초기값을 지정합니다: old = _zoom |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(old * factor, 0.4, 12) |
| 370 | local-declaration | 지역 변수를 선언합니다: var zoom = Math.Clamp(old * factor, 0.4, 12); |
| 370 | variable-initializer | 변수의 초기값을 지정합니다: zoom = Math.Clamp(old * factor, 0.4, 12) |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old) |
| 371 | local-declaration | 지역 변수를 선언합니다: var pan = new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old); |
| 371 | variable-initializer | 변수의 초기값을 지정합니다: pan = new Vector(origin.X - (origin.X - _pan.X) * zoom / old, origin.Y - (origin.Y - _pan.Y) * zoom / old) |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.X) |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pan.Y) |
| 373 | if | 조건에 따라 분기합니다: if (!double.IsFinite(pan.X) &#124;&#124; !double.IsFinite(pan.Y)) |
| 373 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 374 | assignment | 값을 대상에 대입합니다: _zoom = zoom |
| 374 | assignment | 값을 대상에 대입합니다: _pan = pan |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ZoomAt"]
 N0["L368 if"]
 M -->|포함| N0
 N1["L373 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildLayout` · L379–611

[Drilling.UI/Views/CManualInspectionMapControl.cs:379–611](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L379-L611)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:790–790](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L790-L790) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1347–1347](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1347-L1347) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1726–1726](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1726-L1726) | BuildLayout | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1780–1780](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1780-L1780) | BuildLayout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 383 | _slots.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Clear() |
| 383 | _frames.Clear | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Clear() |
| 383 | _cellHeaders.Clear | resolved | void System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.Clear() |
| 383 | _overviewPolygons.Clear | resolved | void System.Collections.Generic.Dictionary<string, Point[]>.Clear() |
| 383 | _overviewFrames.Clear | resolved | void System.Collections.Generic.List<Point[]>.Clear() |
| 384 | _cellLabels.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Clear() |
| 387 | Math.Max | candidate | OverloadResolutionFailure |
| 388 | Math.Max | candidate | OverloadResolutionFailure |
| 390 | new Rect | unresolved | None |
| 390 | Math.Max | candidate | OverloadResolutionFailure |
| 391 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy(g => g.Key.HeadNo is >= 1 and <= 8 ? g.Key.He… | resolved | System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ToArray<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>() |
| 391 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy(g => g.Key.HeadNo is >= 1 and <= 8 ? g.Key.He… | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 391 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/invalid // groups after them so the H08-side matrix is not visually mirrored. .ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.ThenBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 391 | _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.OrderBy<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 391 | _all.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 399 | BuildRecipeOverview | candidate | OverloadResolutionFailure |
| 404 | groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray | resolved | (int Columns, int Rows)[] System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.ToArray<(int Columns, int Rows)>() |
| 404 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int Columns, int Rows)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int Columns, int Rows)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int Columns, int Rows)>) |
| 404 | g.Select(p => p.Column).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 404 | g.Select(p => p.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 404 | g.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 404 | g.Select(p => p.Row).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 404 | g.Select(p => p.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 404 | g.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 405 | new Dictionary<int, (int Column, int Row)> | resolved | System.Collections.Generic.Dictionary<int, (int Column, int Row)>.Dictionary() |
| 408 | new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)> | resolved | System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>.Dictionary() |
| 412 | TryGetPhysicalCellGroupGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:648 |
| 412 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int CellNo, int HeadNo)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int CellNo, int HeadNo)>) |
| 415 | TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:613 |
| 415 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 417 | groups.Select(group => group.Key.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 417 | groups.Select(group => group.Key.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 417 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 424 | Math.Max | resolved | double System.Math.Max(double, double) |
| 424 | shapes.Min | resolved | double System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.Min<(int Columns, int Rows)>(System.Func<(int Columns, int Rows), double>) |
| 424 | Math.Max | resolved | int System.Math.Max(int, int) |
| 425 | Math.Min | candidate | OverloadResolutionFailure |
| 425 | Math.Max | candidate | OverloadResolutionFailure |
| 426 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 426 | Math.Sqrt | candidate | OverloadResolutionFailure |
| 429 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 430 | Math.Min | candidate | OverloadResolutionFailure |
| 430 | Math.Max | candidate | OverloadResolutionFailure |
| 431 | Math.Max | candidate | OverloadResolutionFailure |
| 432 | Math.Max | candidate | OverloadResolutionFailure |
| 433 | Math.Min | candidate | OverloadResolutionFailure |
| 434 | shapes.Min | resolved | ? System.Collections.Generic.IEnumerable<(int Columns, int Rows)>.Min<(int Columns, int Rows), >(System.Func<(int Columns, int Rows), >) |
| 434 | Math.Min | candidate | OverloadResolutionFailure |
| 434 | Math.Max | resolved | int System.Math.Max(int, int) |
| 435 | Math.Max | resolved | int System.Math.Max(int, int) |
| 438 | Math.Max | resolved | int System.Math.Max(int, int) |
| 438 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 445 | Math.Min | candidate | OverloadResolutionFailure |
| 445 | Math.Max | candidate | OverloadResolutionFailure |
| 445 | Math.Max | resolved | int System.Math.Max(int, int) |
| 446 | groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToArray | resolved | (int, int)[] System.Collections.Generic.IEnumerable<(int, int)>.ToArray<(int, int)>() |
| 446 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int, int)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, (int, int)>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int, (int, int)>) |
| 458 | placements.Select(placement => placement.Item2).Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 458 | placements.Select(placement => placement.Item2).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 458 | placements.Select(placement => placement.Item2).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 458 | placements.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<(int, int)>.Select<(int, int), int>(System.Func<(int, int), int>) |
| 459 | Math.Min | candidate | OverloadResolutionFailure |
| 459 | Math.Max | candidate | OverloadResolutionFailure |
| 460 | Math.Max | resolved | int System.Math.Max(int, int) |
| 460 | Math.Max | resolved | int System.Math.Max(int, int) |
| 461 | rowNumbers.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int[]> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, int[]>(System.Func<int, int>, System.Func<int, int[]>) |
| 462 | Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 462 | Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 462 | Enumerable.Range(0, groups.Length).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 462 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 472 | indexes.Max | resolved | double System.Collections.Generic.IEnumerable<int>.Max<int>(System.Func<int, double>) |
| 472 | Math.Max | resolved | double System.Math.Max(double, double) |
| 473 | Math.Max | resolved | int System.Math.Max(int, int) |
| 477 | Math.Max | resolved | double System.Math.Max(double, double) |
| 478 | Math.Max | resolved | int System.Math.Max(int, int) |
| 483 | Math.Min | resolved | double System.Math.Min(double, double) |
| 494 | Math.Max | candidate | OverloadResolutionFailure |
| 495 | Math.Max | resolved | int System.Math.Max(int, int) |
| 496 | Math.Max | resolved | int System.Math.Max(int, int) |
| 501 | Math.Max | candidate | OverloadResolutionFailure |
| 502 | Math.Max | resolved | int System.Math.Max(int, int) |
| 503 | Math.Max | resolved | int System.Math.Max(int, int) |
| 511 | Math.Min | candidate | OverloadResolutionFailure |
| 519 | rowIndexes.Values.Min | resolved | ? System.Collections.Generic.IEnumerable<int[]>.Min<int[], >(System.Func<int[], >) |
| 520 | Math.Max | candidate | OverloadResolutionFailure |
| 520 | Math.Max | resolved | int System.Math.Max(int, int) |
| 521 | Math.Max | resolved | int System.Math.Max(int, int) |
| 521 | indexes.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum<int>(System.Func<int, int>) |
| 521 | Math.Max | resolved | int System.Math.Max(int, int) |
| 522 | rowNumbers.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, int>(System.Func<int, int>, System.Func<int, int>) |
| 523 | rowIndexes[row].Max | resolved | int System.Collections.Generic.IEnumerable<int>.Max<int>(System.Func<int, int>) |
| 523 | Math.Max | resolved | int System.Math.Max(int, int) |
| 524 | Math.Max | resolved | int System.Math.Max(int, int) |
| 526 | Math.Min | candidate | OverloadResolutionFailure |
| 526 | Math.Max | candidate | OverloadResolutionFailure |
| 527 | Math.Max | resolved | int System.Math.Max(int, int) |
| 527 | maximumRows.Values.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum() |
| 532 | indexes.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum<int>(System.Func<int, int>) |
| 532 | Math.Max | resolved | int System.Math.Max(int, int) |
| 533 | Math.Max | resolved | int System.Math.Max(int, int) |
| 534 | Math.Max | candidate | OverloadResolutionFailure |
| 539 | Math.Max | candidate | OverloadResolutionFailure |
| 539 | Math.Max | resolved | int System.Math.Max(int, int) |
| 540 | Math.Max | candidate | OverloadResolutionFailure |
| 540 | Math.Max | resolved | int System.Math.Max(int, int) |
| 550 | Math.Max | candidate | OverloadResolutionFailure |
| 551 | Math.Max | candidate | OverloadResolutionFailure |
| 552 | Math.Min | candidate | OverloadResolutionFailure |
| 571 | Math.Max | resolved | double System.Math.Max(double, double) |
| 574 | group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 574 | group.Select(p => p.Column).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 574 | group.Select(p => p.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 574 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 575 | group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 575 | group.Select(p => p.Row).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 575 | group.Select(p => p.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 575 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 581 | Math.Min | resolved | double System.Math.Min(double, double) |
| 582 | Math.Min | resolved | double System.Math.Min(double, double) |
| 587 | _frames.Add | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Add((Rect Bounds, Rect Grid, string Title, string Extents)) |
| 587 | new Rect | unresolved | None |
| 587 | new Rect | unresolved | None |
| 592 | new Rect | unresolved | None |
| 592 | Math.Min | resolved | double System.Math.Min(double, double) |
| 593 | _cellHeaders.Add | resolved | void System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.Add((int CellNo, Rect Header, Rect AllCells)) |
| 593 | new Rect | unresolved | None |
| 593 | Math.Min | resolved | double System.Math.Min(double, double) |
| 595 | columnKeys.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 595 | columnKeys.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 596 | rowKeys.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 596 | rowKeys.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 597 | group.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int Row, int Column), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>) |
| 599 | bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 599 | bucket.OrderBy(p => p.BeamNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IComparer<string>?) |
| 599 | bucket.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 600 | Math.Max | resolved | int System.Math.Max(int, int) |
| 600 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 600 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 601 | Math.Max | resolved | int System.Math.Max(int, int) |
| 601 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 605 | _slots.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Add(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| 605 | new Slot | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot.Slot(Drilling.UI.Views.CManualInspectionUiPoint, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:41 |
| 605 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 381 | if | 조건에 따라 분기합니다: if (!_layoutDirty) |
| 381 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 382 | assignment | 값을 대상에 대입합니다: _layoutDirty = false |
| 383 | assignment | 값을 대상에 대입합니다: _glassBounds = Rect.Empty |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Clear() |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Clear() |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Clear() |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.Clear() |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames.Clear() |
| 384 | assignment | 값을 대상에 대입합니다: _cellLabelLayoutKey = "" |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Clear() |
| 385 | assignment | 값을 대상에 대입합니다: _hasRecipeLayout = false |
| 386 | assignment | 값을 대상에 대입합니다: _hasCompactCellLayout = false |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, ActualWidth) |
| 387 | local-declaration | 지역 변수를 선언합니다: var width = Math.Max(80, ActualWidth); |
| 387 | variable-initializer | 변수의 초기값을 지정합니다: width = Math.Max(80, ActualWidth) |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, ActualHeight) |
| 388 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(80, ActualHeight); |
| 388 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(80, ActualHeight) |
| 389 | assignment | 값을 대상에 대입합니다: _allCellsButton = ShowAllCellsButton && !_showCellOverview && (_snapshot.Points.Count > 0 &#124;&#124; _snapshot.CellLayouts.Count > 0) ? new Rect(Math.Max(8, width - 93), 1, 82, 18) : Rect.Empty |
| 389 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowAllCellsButton && !_showCellOverview && (_snapshot.Points.Count > 0 &#124;&#124; _snapshot.CellLayouts.Count > 0) ? new Rect(Math.Max(8, width - 93), 1, 82, 18) : Rect.Empty |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(Math.Max(8, width - 93), 1, 82, 18) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(8, width - 93) |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/i… |
| 391 | local-declaration | 지역 변수를 선언합니다: var groups = _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigne |
| 391 | variable-initializer | 변수의 초기값을 지정합니다: groups = _all.GroupBy(p => (p.CellNo, p.HeadNo)) .OrderBy(g => g.Key.CellNo) // Head 0 is an unassigned diagnostic group, not a scanner located before H01. // Keep every real H01-H08 group in physical order and place unassigned/in |
| 396 | conditional-expression | 조건에 따라 결과식을 선택합니다: g.Key.HeadNo is >= 1 and <= 8 ? g.Key.HeadNo : int.MaxValue |
| 399 | assignment | 값을 대상에 대입합니다: _hasRecipeLayout = true |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildRecipeOverview(width, height) |
| 399 | if | 조건에 따라 분기합니다: if (_showCellOverview && BuildRecipeOverview(width, height)) |
| 399 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 400 | if | 조건에 따라 분기합니다: if (groups.Length == 0) |
| 400 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray() |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column).Distinct().Count() |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column).Distinct() |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Column) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row).Distinct().Count() |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row).Distinct() |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p => p.Row) |
| 404 | local-declaration | 지역 변수를 선언합니다: var shapes = groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray(); |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: shapes = groups.Select(g => (Columns: g.Select(p => p.Column).Distinct().Count(), Rows: g.Select(p => p.Row).Distinct().Count())).ToArray() |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, (int Column, int Row)>() |
| 405 | local-declaration | 지역 변수를 선언합니다: var compactPlacement = new Dictionary<int, (int Column, int Row)>(); |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: compactPlacement = new Dictionary<int, (int Column, int Row)>() |
| 406 | local-declaration | 지역 변수를 선언합니다: var compactColumns = 0; |
| 406 | variable-initializer | 변수의 초기값을 지정합니다: compactColumns = 0 |
| 407 | local-declaration | 지역 변수를 선언합니다: var compactRows = 0; |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: compactRows = 0 |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>() |
| 408 | local-declaration | 지역 변수를 선언합니다: var groupPlacement = new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>(); |
| 408 | variable-initializer | 변수의 초기값을 지정합니다: groupPlacement = new Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>() |
| 409 | local-declaration | 지역 변수를 선언합니다: var groupColumns = 0; |
| 409 | variable-initializer | 변수의 초기값을 지정합니다: groupColumns = 0 |
| 410 | local-declaration | 지역 변수를 선언합니다: var groupRows = 0; |
| 410 | variable-initializer | 변수의 초기값을 지정합니다: groupRows = 0 |
| 411 | local-declaration | 지역 변수를 선언합니다: var hasRecipeGroupPlacement = _arrangeCellGroupsByRecipeLayout && TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows); |
| 411 | variable-initializer | 변수의 초기값을 지정합니다: hasRecipeGroupPlacement = _arrangeCellGroupsByRecipeLayout && TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows) |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key) |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetPhysicalCellGroupGrid(_snapshot, groups.Select(group => group.Key), out groupPlacement, out groupColumns, out groupRows) |
| 414 | local-declaration | 지역 변수를 선언합니다: var hasCompactPlacement = !hasRecipeGroupPlacement && _preserveCellPlacement && TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows); |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: hasCompactPlacement = !hasRecipeGroupPlacement && _preserveCellPlacement && TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows) |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetCompactCellGrid(_snapshot, groups.Select(group => group.Key.CellNo), out compactPlacement, out compactColumns, out compactRows) |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo) |
| 416 | local-declaration | 지역 변수를 선언합니다: var horizontalHeadRow = _arrangeHeadGroupsHorizontally && groups.Select(group => group.Key.CellNo).Distinct().Count() == 1; |
| 416 | variable-initializer | 변수의 초기값을 지정합니다: horizontalHeadRow = _arrangeHeadGroupsHorizontally && groups.Select(group => group.Key.CellNo).Distinct().Count() == 1 |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo).Distinct().Count() |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo).Distinct() |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.Key.CellNo) |
| 418 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 418 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 418 | conditional-expression | 조건에 따라 결과식을 선택합니다: horizontalHeadRow ? groups.Length : 1 |
| 418 | local-declaration | 지역 변수를 선언합니다: var columns = hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1; |
| 418 | variable-initializer | 변수의 초기값을 지정합니다: columns = hasRecipeGroupPlacement ? groupColumns : hasCompactPlacement ? compactColumns : horizontalHeadRow ? groups.Length : 1 |
| 419 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1 |
| 419 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactRows : 1 |
| 419 | local-declaration | 지역 변수를 선언합니다: var rows = hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1; |
| 419 | variable-initializer | 변수의 초기값을 지정합니다: rows = hasRecipeGroupPlacement ? groupRows : hasCompactPlacement ? compactRows : 1 |
| 420 | assignment | 값을 대상에 대입합니다: _hasCompactCellLayout = true |
| 420 | if | 조건에 따라 분기합니다: if (hasCompactPlacement &#124;&#124; hasRecipeGroupPlacement) |
| 421 | if | 조건에 따라 분기합니다: if (!hasRecipeGroupPlacement && !hasCompactPlacement && !horizontalHeadRow) |
| 423 | local-declaration | 지역 변수를 선언합니다: var bestPitch = 0d; |
| 423 | variable-initializer | 변수의 초기값을 지정합니다: bestPitch = 0d |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows)) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Rows) |
| 424 | local-declaration | 지역 변수를 선언합니다: var narrowestAspect = Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))); |
| 424 | variable-initializer | 변수의 초기값을 지정합니다: narrowestAspect = Math.Max(.05, shapes.Min(shape => (double)shape.Columns / Math.Max(1, shape.Rows))) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8) |
| 425 | local-declaration | 지역 변수를 선언합니다: var maximumColumns = Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)); |
| 425 | variable-initializer | 변수의 초기값을 지정합니다: maximumColumns = Math.Min(groups.Length, Math.Max(12, (int)Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) + 8)) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(groups.Length * width / height / narrowestAspect) * 2) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(groups.Length * width / height / narrowestAspect) |
| 427 | variable-initializer | 변수의 초기값을 지정합니다: candidate = 1 |
| 427 | for | 초기화·조건·증감이 있는 반복입니다: for (var candidate = 1; candidate <= maximumColumns; candidate++) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)groups.Length / candidate) |
| 429 | local-declaration | 지역 변수를 선언합니다: var lines = (int)Math.Ceiling((double)groups.Length / candidate); |
| 429 | variable-initializer | 변수의 초기값을 지정합니다: lines = (int)Math.Ceiling((double)groups.Length / candidate) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(17, Math.Max(.1, height / lines / 8)) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, height / lines / 8) |
| 430 | local-declaration | 지역 변수를 선언합니다: var candidateGap = Math.Min(17, Math.Max(.1, height / lines / 8)); |
| 430 | variable-initializer | 변수의 초기값을 지정합니다: candidateGap = Math.Min(17, Math.Max(.1, height / lines / 8)) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate) |
| 431 | local-declaration | 지역 변수를 선언합니다: var candidateWidth = Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate); |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: candidateWidth = Math.Max(.01, (width - 40 - (candidate - 1) * candidateGap) / candidate) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines) |
| 432 | local-declaration | 지역 변수를 선언합니다: var candidateHeight = Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines); |
| 432 | variable-initializer | 변수의 초기값을 지정합니다: candidateHeight = Math.Max(.01, (height - 40 - (lines - 1) * candidateGap) / lines) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, candidateHeight * .2) |
| 433 | local-declaration | 지역 변수를 선언합니다: var candidateTitle = Math.Min(22, candidateHeight * .2); |
| 433 | variable-initializer | 변수의 초기값을 지정합니다: candidateTitle = Math.Min(22, candidateHeight * .2) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Columns) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows)) |
| 434 | local-declaration | 지역 변수를 선언합니다: var pitch = shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))); |
| 434 | variable-initializer | 변수의 초기값을 지정합니다: pitch = shapes.Min(shape => Math.Min(candidateWidth / Math.Max(1, shape.Columns), (candidateHeight - candidateTitle) / Math.Max(1, shape.Rows))) |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shape.Rows) |
| 436 | assignment | 값을 대상에 대입합니다: bestPitch = pitch |
| 436 | assignment | 값을 대상에 대입합니다: columns = candidate |
| 436 | if | 조건에 따라 분기합니다: if (pitch > bestPitch) |
| 438 | assignment | 값을 대상에 대입합니다: rows = Math.Max(1, (int)Math.Ceiling((double)groups.Length / columns)) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)groups.Length / columns)) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)groups.Length / columns) |
| 440 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d |
| 440 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowMapDescription ? 20d : 8d |
| 440 | local-declaration | 지역 변수를 선언합니다: var margin = hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d; |
| 440 | variable-initializer | 변수의 초기값을 지정합니다: margin = hasRecipeGroupPlacement ? 3d : ShowMapDescription ? 20d : 8d |
| 443 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 443 | local-declaration | 지역 변수를 선언합니다: var gap = hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)); |
| 443 | variable-initializer | 변수의 초기값을 지정합니다: gap = hasRecipeGroupPlacement ? 4d : Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(17, Math.Max(0.1, height / Math.Max(1, rows) / 8)) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0.1, height / Math.Max(1, rows) / 8) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rows) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToArra… |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)) |
| 446 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 446 | local-declaration | 지역 변수를 선언합니다: var placements = groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)) |
| 446 | variable-initializer | 변수의 초기값을 지정합니다: placements = groups.Select((group, index) => hasRecipeGroupPlacement ? groupPlacement[group.Key] : hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns)).ToA |
| 448 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasCompactPlacement ? compactPlacement[group.Key.CellNo] : horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 449 | conditional-expression | 조건에 따라 결과식을 선택합니다: horizontalHeadRow ? (index, 0) : (index % columns, index / columns) |
| 450 | local-declaration | 지역 변수를 선언합니다: var frameX = new double[groups.Length]; |
| 450 | variable-initializer | 변수의 초기값을 지정합니다: frameX = new double[groups.Length] |
| 451 | local-declaration | 지역 변수를 선언합니다: var frameY = new double[groups.Length]; |
| 451 | variable-initializer | 변수의 초기값을 지정합니다: frameY = new double[groups.Length] |
| 452 | local-declaration | 지역 변수를 선언합니다: var frameWidth = new double[groups.Length]; |
| 452 | variable-initializer | 변수의 초기값을 지정합니다: frameWidth = new double[groups.Length] |
| 453 | local-declaration | 지역 변수를 선언합니다: var frameHeight = new double[groups.Length]; |
| 453 | variable-initializer | 변수의 초기값을 지정합니다: frameHeight = new double[groups.Length] |
| 454 | local-declaration | 지역 변수를 선언합니다: var frameTitle = new double[groups.Length]; |
| 454 | variable-initializer | 변수의 초기값을 지정합니다: frameTitle = new double[groups.Length] |
| 455 | local-declaration | 지역 변수를 선언합니다: var equalizeShotSize = hasRecipeGroupPlacement &#124;&#124; hasCompactPlacement &#124;&#124; horizontalHeadRow; |
| 455 | variable-initializer | 변수의 초기값을 지정합니다: equalizeShotSize = hasRecipeGroupPlacement &#124;&#124; hasCompactPlacement &#124;&#124; horizontalHeadRow |
| 456 | if | 조건에 따라 분기합니다: if (equalizeShotSize) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct().Order().ToArray() |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct().Order() |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2).Distinct() |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placements.Select(placement => placement.Item2) |
| 458 | local-declaration | 지역 변수를 선언합니다: var rowNumbers = placements.Select(placement => placement.Item2).Distinct().Order().ToArray(); |
| 458 | variable-initializer | 변수의 초기값을 지정합니다: rowNumbers = placements.Select(placement => placement.Item2).Distinct().Order().ToArray() |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2) |
| 459 | local-declaration | 지역 변수를 선언합니다: var title = Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)); |
| 459 | variable-initializer | 변수의 초기값을 지정합니다: title = Math.Min(22, Math.Max(8, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length) * .2)) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rowNumbers.Length) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()) |
| 461 | local-declaration | 지역 변수를 선언합니다: var rowIndexes = rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()); |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: rowIndexes = rowNumbers.ToDictionary(row => row, row => Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray()) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1).ToArray() |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, groups.Length).Where(index => placements[index].Item2 == row) .OrderBy(index => placements[index].Item1) |
| 464 | if | 조건에 따라 분기합니다: if (hasRecipeGroupPlacement && !_fitCellGroupsToViewport) |
| 468 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 468 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 469 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 471 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 471 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight) |
| 472 | local-declaration | 지역 변수를 선언합니다: var rowHeight = indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)); |
| 472 | variable-initializer | 변수의 초기값을 지정합니다: rowHeight = indexes.Max(index => Math.Max(72, InspectionCardTitleHeight + Math.Max(1, shapes[index].Rows) * InspectionTileHeight)) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 474 | local-declaration | 지역 변수를 선언합니다: var x = margin; |
| 474 | variable-initializer | 변수의 초기값을 지정합니다: x = margin |
| 475 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth) |
| 477 | local-declaration | 지역 변수를 선언합니다: var cardWidth = Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth); |
| 477 | variable-initializer | 변수의 초기값을 지정합니다: cardWidth = Math.Max(InspectionCardMinWidth, Math.Max(1, shapes[index].Columns) * InspectionTileWidth) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 479 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 480 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 481 | assignment | 값을 대상에 대입합니다: frameWidth[index] = cardWidth |
| 482 | assignment | 값을 대상에 대입합니다: frameHeight[index] = rowHeight |
| 483 | assignment | 값을 대상에 대입합니다: frameTitle[index] = Math.Min(InspectionCardTitleHeight, rowHeight * .35) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(InspectionCardTitleHeight, rowHeight * .35) |
| 484 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += cardWidth + gap |
| 486 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += rowHeight + gap |
| 489 | else | 앞 조건이 거짓인 경로입니다: else |
| 489 | if | 조건에 따라 분기합니다: if (hasRecipeGroupPlacement) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)) |
| 494 | local-declaration | 지역 변수를 선언합니다: var rowHeight = Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)); |
| 494 | variable-initializer | 변수의 초기값을 지정합니다: rowHeight = Math.Max(.1, (height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1)) / Math.Max(1, rowNumbers.Length)) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, rowNumbers.Length) |
| 497 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 497 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 498 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 500 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 500 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)) |
| 501 | local-declaration | 지역 변수를 선언합니다: var groupWidth = Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)); |
| 501 | variable-initializer | 변수의 초기값을 지정합니다: groupWidth = Math.Max(2, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Length)) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, indexes.Length) |
| 504 | local-declaration | 지역 변수를 선언합니다: var x = margin; |
| 504 | variable-initializer | 변수의 초기값을 지정합니다: x = margin |
| 505 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 507 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 508 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 509 | assignment | 값을 대상에 대입합니다: frameWidth[index] = groupWidth |
| 510 | assignment | 값을 대상에 대입합니다: frameHeight[index] = rowHeight |
| 511 | assignment | 값을 대상에 대입합니다: frameTitle[index] = Math.Min(title, rowHeight * .35) |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(title, rowHeight * .35) |
| 512 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += groupWidth + gap |
| 514 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += rowHeight + gap |
| 517 | else | 앞 조건이 거짓인 경로입니다: else |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))) |
| 519 | local-declaration | 지역 변수를 선언합니다: var tileWidth = rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))); |
| 519 | variable-initializer | 변수의 초기값을 지정합니다: tileWidth = rowIndexes.Values.Min(indexes => Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))))) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, (width - margin * 2 - gap * Math.Max(0, indexes.Length - 1)) / Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns)))) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, indexes.Sum(index => Math.Max(1, shapes[index].Columns))) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Sum(index => Math.Max(1, shapes[index].Columns)) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))) |
| 522 | local-declaration | 지역 변수를 선언합니다: var maximumRows = rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))); |
| 522 | variable-initializer | 변수의 초기값을 지정합니다: maximumRows = rowNumbers.ToDictionary(row => row, row => rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows))) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowIndexes[row].Max(index => Math.Max(1, shapes[index].Rows)) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, rowNumbers.Length - 1) |
| 524 | local-declaration | 지역 변수를 선언합니다: var availableGridHeight = height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1) - title * rowNumbers.Length; |
| 524 | variable-initializer | 변수의 초기값을 지정합니다: availableGridHeight = height - margin * 2 - gap * Math.Max(0, rowNumbers.Length - 1) - title * rowNumbers.Length |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))) |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum())) |
| 526 | local-declaration | 지역 변수를 선언합니다: var tileHeight = Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))); |
| 526 | variable-initializer | 변수의 초기값을 지정합니다: tileHeight = Math.Min(_maximumTileHeight, Math.Max(.01, availableGridHeight / Math.Max(1, maximumRows.Values.Sum()))) |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, maximumRows.Values.Sum()) |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maximumRows.Values.Sum() |
| 528 | local-declaration | 지역 변수를 선언합니다: var y = margin; |
| 528 | variable-initializer | 변수의 초기값을 지정합니다: y = margin |
| 529 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rowNumbers) |
| 531 | local-declaration | 지역 변수를 선언합니다: var indexes = rowIndexes[row]; |
| 531 | variable-initializer | 변수의 초기값을 지정합니다: indexes = rowIndexes[row] |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 532 | local-declaration | 지역 변수를 선언합니다: var rowWidth = indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) + gap * Math.Max(0, indexes.Length - 1); |
| 532 | variable-initializer | 변수의 초기값을 지정합니다: rowWidth = indexes.Sum(index => Math.Max(1, shapes[index].Columns) * tileWidth) + gap * Math.Max(0, indexes.Length - 1) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, indexes.Length - 1) |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, (width - margin * 2 - rowWidth) / 2) |
| 534 | local-declaration | 지역 변수를 선언합니다: var x = margin + Math.Max(0, (width - margin * 2 - rowWidth) / 2); |
| 534 | variable-initializer | 변수의 초기값을 지정합니다: x = margin + Math.Max(0, (width - margin * 2 - rowWidth) / 2) |
| 535 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in indexes) |
| 537 | assignment | 값을 대상에 대입합니다: frameX[index] = x |
| 538 | assignment | 값을 대상에 대입합니다: frameY[index] = y |
| 539 | assignment | 값을 대상에 대입합니다: frameWidth[index] = Math.Max(2, Math.Max(1, shapes[index].Columns) * tileWidth) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, Math.Max(1, shapes[index].Columns) * tileWidth) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Columns) |
| 540 | assignment | 값을 대상에 대입합니다: frameHeight[index] = Math.Max(.1, title + Math.Max(1, shapes[index].Rows) * tileHeight) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, title + Math.Max(1, shapes[index].Rows) * tileHeight) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shapes[index].Rows) |
| 541 | assignment | 값을 대상에 대입합니다: frameTitle[index] = title |
| 542 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += frameWidth[index] + gap |
| 544 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: y += title + maximumRows[row] * tileHeight + gap |
| 548 | else | 앞 조건이 거짓인 경로입니다: else |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns) |
| 550 | local-declaration | 지역 변수를 선언합니다: var groupWidth = Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns); |
| 550 | variable-initializer | 변수의 초기값을 지정합니다: groupWidth = Math.Max(2, (width - margin * 2 - gap * (columns - 1)) / columns) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows) |
| 551 | local-declaration | 지역 변수를 선언합니다: var groupHeight = Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows); |
| 551 | variable-initializer | 변수의 초기값을 지정합니다: groupHeight = Math.Max(0.1, (height - margin * 2 - gap * (rows - 1)) / rows) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, groupHeight * 0.2) |
| 552 | local-declaration | 지역 변수를 선언합니다: var title = Math.Min(22, groupHeight * 0.2); |
| 552 | variable-initializer | 변수의 초기값을 지정합니다: title = Math.Min(22, groupHeight * 0.2) |
| 553 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 553 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < groups.Length; index++) |
| 555 | assignment | 값을 대상에 대입합니다: frameX[index] = margin + placements[index].Item1 * (groupWidth + gap) |
| 556 | assignment | 값을 대상에 대입합니다: frameY[index] = margin + placements[index].Item2 * (groupHeight + gap) |
| 557 | assignment | 값을 대상에 대입합니다: frameWidth[index] = groupWidth |
| 558 | assignment | 값을 대상에 대입합니다: frameHeight[index] = groupHeight |
| 559 | assignment | 값을 대상에 대입합니다: frameTitle[index] = title |
| 562 | local-declaration | 지역 변수를 선언합니다: var allCellsPlaced = false; |
| 562 | variable-initializer | 변수의 초기값을 지정합니다: allCellsPlaced = false |
| 563 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 563 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < groups.Length; i++) |
| 565 | local-declaration | 지역 변수를 선언합니다: var group = groups[i]; |
| 565 | variable-initializer | 변수의 초기값을 지정합니다: group = groups[i] |
| 566 | local-declaration | 지역 변수를 선언합니다: var currentWidth = frameWidth[i]; |
| 566 | variable-initializer | 변수의 초기값을 지정합니다: currentWidth = frameWidth[i] |
| 567 | local-declaration | 지역 변수를 선언합니다: var currentHeight = frameHeight[i]; |
| 567 | variable-initializer | 변수의 초기값을 지정합니다: currentHeight = frameHeight[i] |
| 568 | local-declaration | 지역 변수를 선언합니다: var title = frameTitle[i]; |
| 568 | variable-initializer | 변수의 초기값을 지정합니다: title = frameTitle[i] |
| 569 | local-declaration | 지역 변수를 선언합니다: var gx = frameX[i]; |
| 569 | variable-initializer | 변수의 초기값을 지정합니다: gx = frameX[i] |
| 570 | local-declaration | 지역 변수를 선언합니다: var gy = frameY[i]; |
| 570 | variable-initializer | 변수의 초기값을 지정합니다: gy = frameY[i] |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.01, currentHeight - title) |
| 571 | local-declaration | 지역 변수를 선언합니다: var gridHeight = Math.Max(.01, currentHeight - title); |
| 571 | variable-initializer | 변수의 초기값을 지정합니다: gridHeight = Math.Max(.01, currentHeight - title) |
| 572 | local-declaration | 지역 변수를 선언합니다: var gridX = gx; |
| 572 | variable-initializer | 변수의 초기값을 지정합니다: gridX = gx |
| 573 | local-declaration | 지역 변수를 선언합니다: var gridY = gy + title; |
| 573 | variable-initializer | 변수의 초기값을 지정합니다: gridY = gy + title |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray() |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct().OrderBy(x => x) |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column).Distinct() |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Column) |
| 574 | local-declaration | 지역 변수를 선언합니다: var columnKeys = group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray(); |
| 574 | variable-initializer | 변수의 초기값을 지정합니다: columnKeys = group.Select(p => p.Column).Distinct().OrderBy(x => x).ToArray() |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray() |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct().OrderBy(x => x) |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row).Distinct() |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(p => p.Row) |
| 575 | local-declaration | 지역 변수를 선언합니다: var rowKeys = group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray(); |
| 575 | variable-initializer | 변수의 초기값을 지정합니다: rowKeys = group.Select(p => p.Row).Distinct().OrderBy(x => x).ToArray() |
| 576 | local-declaration | 지역 변수를 선언합니다: var tileWidth = currentWidth / columnKeys.Length; |
| 576 | variable-initializer | 변수의 초기값을 지정합니다: tileWidth = currentWidth / columnKeys.Length |
| 577 | local-declaration | 지역 변수를 선언합니다: var tileHeight = gridHeight / rowKeys.Length; |
| 577 | variable-initializer | 변수의 초기값을 지정합니다: tileHeight = gridHeight / rowKeys.Length |
| 578 | if | 조건에 따라 분기합니다: if (_limitShotTileSize) |
| 581 | assignment | 값을 대상에 대입합니다: tileWidth = Math.Min(tileWidth, 104) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(tileWidth, 104) |
| 582 | assignment | 값을 대상에 대입합니다: tileHeight = Math.Min(tileHeight, _maximumTileHeight) |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(tileHeight, _maximumTileHeight) |
| 583 | assignment | 값을 대상에 대입합니다: currentWidth = columnKeys.Length * tileWidth |
| 584 | assignment | 값을 대상에 대입합니다: gridHeight = rowKeys.Length * tileHeight |
| 585 | assignment | 값을 대상에 대입합니다: currentHeight = title + gridHeight |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx, gy, currentWidth, currentHeight) |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gridX, gridY, currentWidth, gridHeight) |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Add((new Rect(gx, gy, currentWidth, currentHeight), new Rect(gridX, gridY, currentWidth, gridHeight), $"CELL {group.Key.CellNo} · " + (group.Key.HeadNo > 0 ? $"H{group.Key.HeadNo:00}" : "미배정"), $"{rowKeys.Length}… |
| 588 | conditional-expression | 조건에 따라 결과식을 선택합니다: group.Key.HeadNo > 0 ? $"H{group.Key.HeadNo:00}" : "미배정" |
| 591 | conditional-expression | 조건에 따라 결과식을 선택합니다: ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty |
| 591 | local-declaration | 지역 변수를 선언합니다: var allCells = ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty; |
| 591 | variable-initializer | 변수의 초기값을 지정합니다: allCells = ShowAllCellsButton && !_showCellOverview && !allCellsPlaced && currentWidth > 180 && title > 14 ? new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) : Rect.Empty |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx + currentWidth - 77, gy + 2, 73, Math.Min(18, title - 2)) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(18, title - 2) |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Add((group.Key.CellNo, new Rect(gx, gy, Math.Min(currentWidth, 160), title), allCells)) |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gx, gy, Math.Min(currentWidth, 160), title) |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(currentWidth, 160) |
| 594 | assignment | 값을 대상에 대입합니다: allCellsPlaced = true |
| 594 | assignment | 값을 대상에 대입합니다: _allCellsButton = Rect.Empty |
| 594 | if | 조건에 따라 분기합니다: if (!allCells.IsEmpty) |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columnKeys.Select((key, index) => (key, index)) |
| 595 | local-declaration | 지역 변수를 선언합니다: var columnMap = columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index); |
| 595 | variable-initializer | 변수의 초기값을 지정합니다: columnMap = columnKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowKeys.Select((key, index) => (key, index)) |
| 596 | local-declaration | 지역 변수를 선언합니다: var rowMap = rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index); |
| 596 | variable-initializer | 변수의 초기값을 지정합니다: rowMap = rowKeys.Select((key, index) => (key, index)).ToDictionary(x => x.key, x => x.index) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.GroupBy(p => (p.Row, p.Column)) |
| 597 | foreach | 컬렉션 요소를 순회합니다: foreach (var bucket in group.GroupBy(p => (p.Row, p.Column))) |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray() |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal) |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(p => p.BeamNo) |
| 599 | local-declaration | 지역 변수를 선언합니다: var points = bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray(); |
| 599 | variable-initializer | 변수의 초기값을 지정합니다: points = bucket.OrderBy(p => p.BeamNo).ThenBy(p => p.Key, StringComparer.Ordinal).ToArray() |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(points.Length)) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(points.Length) |
| 600 | local-declaration | 지역 변수를 선언합니다: var subColumns = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))); |
| 600 | variable-initializer | 변수의 초기값을 지정합니다: subColumns = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)) |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)points.Length / subColumns) |
| 601 | local-declaration | 지역 변수를 선언합니다: var subRows = Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)); |
| 601 | variable-initializer | 변수의 초기값을 지정합니다: subRows = Math.Max(1, (int)Math.Ceiling((double)points.Length / subColumns)) |
| 602 | variable-initializer | 변수의 초기값을 지정합니다: j = 0 |
| 602 | for | 초기화·조건·증감이 있는 반복입니다: for (var j = 0; j < points.Length; j++) |
| 604 | local-declaration | 지역 변수를 선언합니다: var p = points[j]; |
| 604 | variable-initializer | 변수의 초기값을 지정합니다: p = points[j] |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Add(new Slot(p, new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileH… |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Slot(p, new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileHeight / sub… |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(gridX + columnMap[p.Column] * tileWidth + j % subColumns * tileWidth / subColumns, gridY + rowMap[p.Row] * tileHeight + j / subColumns * tileHeight / subRows, tileWidth / subColumns, tileHeight / subRows) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildLayout"]
 N0["L381 if"]
 M -->|포함| N0
 N1["L399 if"]
 M -->|포함| N1
 N2["L400 if"]
 M -->|포함| N2
 N3["L420 if"]
 M -->|포함| N3
 N4["L421 if"]
 M -->|포함| N4
 N5["L427 for"]
 N4 -->|포함| N5
 N6["L436 if"]
 N5 -->|포함| N6
 N7["L456 if"]
 M -->|포함| N7
 N8["L464 if"]
 N7 -->|포함| N8
 N9["L469 foreach"]
 N8 -->|포함| N9
 N10["L475 foreach"]
 N9 -->|포함| N10
 N11["L489 else"]
 N8 -->|포함| N11
 N12["L489 if"]
 N8 -->|포함| N12
 N13["L498 foreach"]
 N11 -->|포함| N13
 N14["L505 foreach"]
 N13 -->|포함| N14
 N15["L517 else"]
 N11 -->|포함| N15
 N16["L529 foreach"]
 N15 -->|포함| N16
 N17["L535 foreach"]
 N16 -->|포함| N17
 N18["L548 else"]
 N7 -->|포함| N18
 N19["L553 for"]
 N18 -->|포함| N19
 N20["L563 for"]
 M -->|포함| N20
 N21["L578 if"]
 N20 -->|포함| N21
 N22["L594 if"]
 N20 -->|포함| N22
 N23["L597 foreach"]
 N20 -->|포함| N23
 N24["L602 for"]
 N23 -->|포함| N24
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetCompactCellGrid` · L613–646

[Drilling.UI/Views/CManualInspectionMapControl.cs:613–646](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L613-L646)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:415–415](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L415-L415) | TryGetCompactCellGrid | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:657–658](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L657-L658) | TryGetCompactCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1610–1610](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1610-L1610) | CManualInspectionMapControl.TryGetCompactCellGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 618 | cellNumbers.Where(cell => cell > 0).Distinct().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 618 | cellNumbers.Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 618 | cellNumbers.Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 620 | requested.ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 621 | snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 621 | snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 621 | requestedSet.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 622 | layouts.Select(layout => layout.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 622 | layouts.Select(layout => layout.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 622 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 623 | layouts.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Any<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 623 | ValidCompactLayout | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ValidCompactLayout(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:709 |
| 631 | Math.Max | resolved | double System.Math.Max(double, double) |
| 631 | layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average | resolved | double System.Collections.Generic.IEnumerable<double>.Average() |
| 631 | layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 631 | layouts.Select(SpanX).Where | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Where<double>(System.Func<double, bool>) |
| 631 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 632 | Math.Max | resolved | double System.Math.Max(double, double) |
| 632 | layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average | resolved | double System.Collections.Generic.IEnumerable<double>.Average() |
| 632 | layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 632 | layouts.Select(SpanY).Where | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Where<double>(System.Func<double, bool>) |
| 632 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 633 | AxisBands | resolved | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:681 |
| 633 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 634 | AxisBands | resolved | System.Collections.Generic.IReadOnlyList<double> Drilling.UI.Views.CManualInspectionMapControl.AxisBands(System.Collections.Generic.IEnumerable<double>, double, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:681 |
| 634 | layouts.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, double>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 639 | ClosestBand | resolved | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:701 |
| 639 | CenterX | resolved | double CenterX(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:625 |
| 639 | ClosestBand | resolved | int Drilling.UI.Views.CManualInspectionMapControl.ClosestBand(System.Collections.Generic.IReadOnlyList<double>, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:701 |
| 639 | CenterY | resolved | double CenterY(Drilling.UI.Views.CManualInspectionUiCellLayout) · Drilling.UI/Views/CManualInspectionMapControl.cs:626 |
| 640 | placement.Values.Contains | resolved | bool System.Collections.Generic.IEnumerable<(int, int)>.Contains<(int, int)>((int, int)) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 616 | assignment | 값을 대상에 대입합니다: placement = [] |
| 617 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 617 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0).Distinct().ToArray() |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0).Distinct() |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellNumbers.Where(cell => cell > 0) |
| 618 | local-declaration | 지역 변수를 선언합니다: var requested = cellNumbers.Where(cell => cell > 0).Distinct().ToArray(); |
| 618 | variable-initializer | 변수의 초기값을 지정합니다: requested = cellNumbers.Where(cell => cell > 0).Distinct().ToArray() |
| 619 | if | 조건에 따라 분기합니다: if (requested.Length == 0 &#124;&#124; snapshot.CellLayouts.Count == 0) |
| 619 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.ToHashSet() |
| 620 | local-declaration | 지역 변수를 선언합니다: var requestedSet = requested.ToHashSet(); |
| 620 | variable-initializer | 변수의 초기값을 지정합니다: requestedSet = requested.ToHashSet() |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray() |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedSet.Contains(layout.CellNo) |
| 621 | local-declaration | 지역 변수를 선언합니다: var layouts = snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray(); |
| 621 | variable-initializer | 변수의 초기값을 지정합니다: layouts = snapshot.CellLayouts.Where(layout => requestedSet.Contains(layout.CellNo)).ToArray() |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo).Distinct().Count() |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo).Distinct() |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(layout => layout.CellNo) |
| 622 | if | 조건에 따라 분기합니다: if (layouts.Length != requested.Length &#124;&#124; layouts.Select(layout => layout.CellNo).Distinct().Count() != requested.Length &#124;&#124; layouts.Any(layout => !ValidCompactLayout(layout))) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Any(layout => !ValidCompactLayout(layout)) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidCompactLayout(layout) |
| 623 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX).Where(value => value > 0) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanX) |
| 631 | local-declaration | 지역 변수를 선언합니다: var xTolerance = Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2); |
| 631 | variable-initializer | 변수의 초기값을 지정합니다: xTolerance = Math.Max(.000001, layouts.Select(SpanX).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY).Where(value => value > 0) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(SpanY) |
| 632 | local-declaration | 지역 변수를 선언합니다: var yTolerance = Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2); |
| 632 | variable-initializer | 변수의 초기값을 지정합니다: yTolerance = Math.Max(.000001, layouts.Select(SpanY).Where(value => value > 0).DefaultIfEmpty(.000004).Average() * .2) |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisBands(layouts.Select(CenterX), xTolerance, ascending: true) |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(CenterX) |
| 633 | local-declaration | 지역 변수를 선언합니다: var xBands = AxisBands(layouts.Select(CenterX), xTolerance, ascending: true); |
| 633 | variable-initializer | 변수의 초기값을 지정합니다: xBands = AxisBands(layouts.Select(CenterX), xTolerance, ascending: true) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Select(CenterY) |
| 634 | local-declaration | 지역 변수를 선언합니다: var yBands = AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown); |
| 634 | variable-initializer | 변수의 초기값을 지정합니다: yBands = AxisBands(layouts.Select(CenterY), yTolerance, ascending: snapshot.CellLayoutYDown) |
| 635 | if | 조건에 따라 분기합니다: if (xBands.Count == 0 &#124;&#124; yBands.Count == 0) |
| 635 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 637 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in layouts) |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClosestBand(xBands, CenterX(layout)) |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CenterX(layout) |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClosestBand(yBands, CenterY(layout)) |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CenterY(layout) |
| 639 | local-declaration | 지역 변수를 선언합니다: var slot = (ClosestBand(xBands, CenterX(layout)), ClosestBand(yBands, CenterY(layout))); |
| 639 | variable-initializer | 변수의 초기값을 지정합니다: slot = (ClosestBand(xBands, CenterX(layout)), ClosestBand(yBands, CenterY(layout))) |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: placement.Values.Contains(slot) |
| 640 | if | 조건에 따라 분기합니다: if (placement.Values.Contains(slot)) |
| 640 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 641 | assignment | 값을 대상에 대입합니다: placement[layout.CellNo] = slot |
| 643 | assignment | 값을 대상에 대입합니다: columns = xBands.Count |
| 644 | assignment | 값을 대상에 대입합니다: rows = yBands.Count |
| 645 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetCompactCellGrid"]
 N0["L619 if"]
 M -->|포함| N0
 N1["L622 if"]
 M -->|포함| N1
 N2["L635 if"]
 M -->|포함| N2
 N3["L637 foreach"]
 M -->|포함| N3
 N4["L640 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CenterX` · L625–625

[Drilling.UI/Views/CManualInspectionMapControl.cs:625–625](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L625-L625)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:639–639](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L639-L639) | CenterX | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 625 | layout.BoundaryMm.Average | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Average<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Average(vertex => vertex.Xmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CenterY` · L626–626

[Drilling.UI/Views/CManualInspectionMapControl.cs:626–626](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L626-L626)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:639–639](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L639-L639) | CenterY | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 626 | layout.BoundaryMm.Average | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Average<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Average(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SpanX` · L627–628

[Drilling.UI/Views/CManualInspectionMapControl.cs:627–628](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L627-L628)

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
| 628 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 628 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Xmm) |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Xmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SpanY` · L629–630

[Drilling.UI/Views/CManualInspectionMapControl.cs:629–630](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L629-L630)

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
| 630 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 630 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Ymm) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetPhysicalCellGroupGrid` · L648–679

[Drilling.UI/Views/CManualInspectionMapControl.cs:648–679](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L648-L679)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:412–413](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L412-L413) | TryGetPhysicalCellGroupGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1619–1619](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1619-L1619) | CManualInspectionMapControl.TryGetPhysicalCellGroupGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 656 | groupKeys.Distinct().ToArray | resolved | (int CellNo, int HeadNo)[] System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.ToArray<(int CellNo, int HeadNo)>() |
| 656 | groupKeys.Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Distinct<(int CellNo, int HeadNo)>() |
| 657 | TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:613 |
| 657 | groups.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Select<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 663 | groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>>.OrderBy<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>, int>(System.Func<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>, int>) |
| 663 | groups.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, (int CellNo, int HeadNo)>> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.GroupBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 665 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray | resolved | (int CellNo, int HeadNo)[] System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.ToArray<(int CellNo, int HeadNo)>() |
| 665 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 665 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 665 | row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)>.ThenBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 665 | row .OrderBy | resolved | System.Linq.IOrderedEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.OrderBy<(int CellNo, int HeadNo), int>(System.Func<(int CellNo, int HeadNo), int>) |
| 675 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 654 | assignment | 값을 대상에 대입합니다: placement = [] |
| 655 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 655 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groupKeys.Distinct().ToArray() |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groupKeys.Distinct() |
| 656 | local-declaration | 지역 변수를 선언합니다: var groups = groupKeys.Distinct().ToArray(); |
| 656 | variable-initializer | 변수의 초기값을 지정합니다: groups = groupKeys.Distinct().ToArray() |
| 657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(group => group.CellNo) |
| 657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetCompactCellGrid(snapshot, groups.Select(group => group.CellNo), out var cellPlacement, out _, out var cellRows) |
| 657 | if | 조건에 따라 분기합니다: if (groups.Length == 0 &#124;&#124; !TryGetCompactCellGrid(snapshot, groups.Select(group => group.CellNo), out var cellPlacement, out _, out var cellRows)) |
| 660 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy(group => group.Key) |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.GroupBy(group => cellPlacement[group.CellNo].Row) |
| 663 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in groups.GroupBy(group => cellPlacement[group.CellNo].Row).OrderBy(group => group.Key)) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray() |
| 665 | local-declaration | 지역 변수를 선언합니다: var ordered = row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray(); |
| 665 | variable-initializer | 변수의 초기값을 지정합니다: ordered = row .OrderBy(group => cellPlacement[group.CellNo].Column) .ThenBy(group => group.CellNo) .ThenBy(group => group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue) .ThenBy(group => group.HeadNo) .ToArray() |
| 668 | conditional-expression | 조건에 따라 결과식을 선택합니다: group.HeadNo is >= 1 and <= 8 ? group.HeadNo : int.MaxValue |
| 671 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 671 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < ordered.Length; column++) |
| 673 | assignment | 값을 대상에 대입합니다: placement[ordered[column]] = (column, row.Key) |
| 675 | assignment | 값을 대상에 대입합니다: columns = Math.Max(columns, ordered.Length) |
| 675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(columns, ordered.Length) |
| 677 | assignment | 값을 대상에 대입합니다: rows = cellRows |
| 678 | return | 호출자에게 값 또는 제어를 반환합니다: return placement.Count == groups.Length && columns > 0 && rows > 0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetPhysicalCellGroupGrid"]
 N0["L657 if"]
 M -->|포함| N0
 N1["L663 foreach"]
 M -->|포함| N1
 N2["L671 for"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisBands` · L681–699

[Drilling.UI/Views/CManualInspectionMapControl.cs:681–699](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L681-L699)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:633–633](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L633-L633) | AxisBands | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:634–634](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L634-L634) | AxisBands | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 683 | values.Order().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 683 | values.Order | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.Order<double>() |
| 683 | values.OrderDescending().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 683 | values.OrderDescending | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.OrderDescending<double>() |
| 684 | new List<double> | resolved | System.Collections.Generic.List<double>.List() |
| 685 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 688 | Math.Abs | resolved | double System.Math.Abs(double) |
| 690 | bands.Add | resolved | void System.Collections.Generic.List<double>.Add(double) |
| 691 | counts.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Order().ToArray() |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Order() |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.OrderDescending().ToArray() |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.OrderDescending() |
| 683 | conditional-expression | 조건에 따라 결과식을 선택합니다: ascending ? values.Order().ToArray() : values.OrderDescending().ToArray() |
| 683 | local-declaration | 지역 변수를 선언합니다: var ordered = ascending ? values.Order().ToArray() : values.OrderDescending().ToArray(); |
| 683 | variable-initializer | 변수의 초기값을 지정합니다: ordered = ascending ? values.Order().ToArray() : values.OrderDescending().ToArray() |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<double>() |
| 684 | local-declaration | 지역 변수를 선언합니다: var bands = new List<double>(); |
| 684 | variable-initializer | 변수의 초기값을 지정합니다: bands = new List<double>() |
| 685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 685 | local-declaration | 지역 변수를 선언합니다: var counts = new List<int>(); |
| 685 | variable-initializer | 변수의 초기값을 지정합니다: counts = new List<int>() |
| 686 | foreach | 컬렉션 요소를 순회합니다: foreach (var value in ordered) |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value - bands[^1]) |
| 688 | if | 조건에 따라 분기합니다: if (bands.Count == 0 &#124;&#124; Math.Abs(value - bands[^1]) > tolerance) |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bands.Add(value) |
| 691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: counts.Add(1) |
| 692 | continue | 다음 반복으로 진행합니다: continue; |
| 694 | local-declaration | 지역 변수를 선언합니다: var count = counts[^1] + 1; |
| 694 | variable-initializer | 변수의 초기값을 지정합니다: count = counts[^1] + 1 |
| 695 | assignment | 값을 대상에 대입합니다: bands[^1] = (bands[^1] * counts[^1] + value) / count |
| 696 | assignment | 값을 대상에 대입합니다: counts[^1] = count |
| 698 | return | 호출자에게 값 또는 제어를 반환합니다: return bands; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AxisBands"]
 N0["L686 foreach"]
 M -->|포함| N0
 N1["L688 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClosestBand` · L701–707

[Drilling.UI/Views/CManualInspectionMapControl.cs:701–707](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L701-L707)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:639–639](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L639-L639) | ClosestBand | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:639–639](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L639-L639) | ClosestBand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 705 | Math.Abs | resolved | double System.Math.Abs(double) |
| 705 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 703 | local-declaration | 지역 변수를 선언합니다: var best = 0; |
| 703 | variable-initializer | 변수의 초기값을 지정합니다: best = 0 |
| 704 | variable-initializer | 변수의 초기값을 지정합니다: index = 1 |
| 704 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 1; index < bands.Count; index++) |
| 705 | assignment | 값을 대상에 대입합니다: best = index |
| 705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(bands[index] - value) |
| 705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(bands[best] - value) |
| 705 | if | 조건에 따라 분기합니다: if (Math.Abs(bands[index] - value) < Math.Abs(bands[best] - value)) |
| 706 | return | 호출자에게 값 또는 제어를 반환합니다: return best; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ClosestBand"]
 N0["L704 for"]
 M -->|포함| N0
 N1["L705 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidCompactLayout` · L709–713

[Drilling.UI/Views/CManualInspectionMapControl.cs:709–713](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L709-L713)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:623–623](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L623-L623) | ValidCompactLayout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 711 | layout.BoundaryMm.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.All<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, bool>) |
| 711 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 711 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 712 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 712 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 713 | layout.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 713 | layout.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.All(vertex => double.IsFinite(vertex.Xmm) && double.IsFinite(vertex.Ymm)) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Xmm) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Ymm) |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Xmm) |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Xmm) |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Max(vertex => vertex.Ymm) |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Min(vertex => vertex.Ymm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildRecipeOverview` · L715–782

[Drilling.UI/Views/CManualInspectionMapControl.cs:715–782](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L715-L782)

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
| 717 | _all.GroupBy(point => point.CellNo).ToArray | resolved | System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToArray<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>() |
| 717 | _all.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 718 | grouped.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>) |
| 718 | group.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 719 | _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiPoint[]> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int, Drilling.UI.Views.CManualInspectionUiPoint[]>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CManualInspectionUiPoint[]>) |
| 719 | _snapshot.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 719 | group.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 720 | new Dictionary<int, CManualInspectionUiCellLayout> | resolved | System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.Dictionary() |
| 724 | layout.BoundaryMm.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Any<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, bool>) |
| 724 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 724 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 725 | cells.TryAdd | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.TryAdd(int, Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 727 | Math.Abs | resolved | double System.Math.Abs(double) |
| 729 | Math.Abs | resolved | double System.Math.Abs(double) |
| 729 | Math.Abs | resolved | double System.Math.Abs(double) |
| 731 | grouped.Any | resolved | bool System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.Any<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, bool>) |
| 731 | cells.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.UI.Views.CManualInspectionUiCellLayout>.ContainsKey(int) |
| 732 | cells.Values.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 733 | layouts.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Min<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 733 | cell.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 734 | layouts.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Max<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 734 | cell.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 735 | layouts.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Min<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 735 | cell.BoundaryMm.Min | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Min<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 736 | layouts.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Max<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, double>) |
| 736 | cell.BoundaryMm.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Max<Drilling.UI.Views.CManualInspectionUiLayoutVertex>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, double>) |
| 737 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 738 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 739 | Math.Min | resolved | double System.Math.Min(double, double) |
| 739 | Math.Min | resolved | double System.Math.Min(double, double) |
| 739 | Math.Max | resolved | double System.Math.Max(double, double) |
| 739 | Math.Max | resolved | double System.Math.Max(double, double) |
| 740 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 740 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 741 | Math.Min | resolved | double System.Math.Min(double, double) |
| 741 | Math.Max | resolved | double System.Math.Max(double, double) |
| 741 | Math.Max | resolved | double System.Math.Max(double, double) |
| 747 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:743 |
| 747 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:743 |
| 748 | new Rect | unresolved | None |
| 752 | layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 752 | layout.BoundaryMm.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiLayoutVertex>.Select<Drilling.UI.Views.CManualInspectionUiLayoutVertex, Point>(System.Func<Drilling.UI.Views.CManualInspectionUiLayoutVertex, Point>) |
| 752 | Display | resolved | Point Display(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:743 |
| 753 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:784 |
| 754 | completeByCell.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint[]? System.Collections.Generic.IReadOnlyDictionary<int, Drilling.UI.Views.CManualInspectionUiPoint[]>.GetValueOrDefault<int, Drilling.UI.Views.CManualInspectionUiPoint[]>(int) |
| 755 | wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 755 | wholeCell.Select(point => point.Row).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 755 | wholeCell.Select(point => point.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 755 | wholeCell.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 756 | wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 756 | wholeCell.Select(point => point.Column).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 756 | wholeCell.Select(point => point.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 756 | wholeCell.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 757 | _frames.Add | resolved | void System.Collections.Generic.List<(Rect Bounds, Rect Grid, string Title, string Extents)>.Add((Rect Bounds, Rect Grid, string Title, string Extents)) |
| 758 | _overviewFrames.Add | resolved | void System.Collections.Generic.List<Point[]>.Add(Point[]) |
| 759 | _cellHeaders.Add | candidate | OverloadResolutionFailure |
| 759 | new Rect | unresolved | None |
| 759 | Math.Min | candidate | OverloadResolutionFailure |
| 759 | Math.Min | candidate | OverloadResolutionFailure |
| 759 | Math.Max | candidate | OverloadResolutionFailure |
| 761 | rows.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 761 | rows.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 762 | columns.Select((key, index) => (key, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int key, int index)>.ToDictionary<(int key, int index), int, int>(System.Func<(int key, int index), int>, System.Func<(int key, int index), int>) |
| 762 | columns.Select | resolved | System.Collections.Generic.IEnumerable<(int key, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int key, int index)>(System.Func<int, int, (int key, int index)>) |
| 763 | scopedByCell.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>>.TryGetValue(int, out System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 765 | wholeCell.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int Row, int Column), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int Row, int Column)>) |
| 767 | bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 767 | bucket.OrderBy(point => point.BeamNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IComparer<string>?) |
| 767 | bucket.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 768 | Math.Max | resolved | int System.Math.Max(int, int) |
| 768 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 768 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 768 | Math.Max | resolved | int System.Math.Max(int, int) |
| 768 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 771 | cellPoints.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 776 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:764 |
| 776 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:764 |
| 776 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:764 |
| 776 | Affine | resolved | Point Affine(double, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:764 |
| 777 | _slots.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Add(Drilling.UI.Views.CManualInspectionMapControl.Slot) |
| 777 | new | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot.Slot(Drilling.UI.Views.CManualInspectionUiPoint, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:41 |
| 777 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:784 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(point => point.CellNo).ToArray() |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _all.GroupBy(point => point.CellNo) |
| 717 | local-declaration | 지역 변수를 선언합니다: var grouped = _all.GroupBy(point => point.CellNo).ToArray(); |
| 717 | variable-initializer | 변수의 초기값을 지정합니다: grouped = _all.GroupBy(point => point.CellNo).ToArray() |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)) |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToDictionary(point => point.Key, StringComparer.Ordinal) |
| 718 | local-declaration | 지역 변수를 선언합니다: var scopedByCell = grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)); |
| 718 | variable-initializer | 변수의 초기값을 지정합니다: scopedByCell = grouped.ToDictionary(group => group.Key, group => group.ToDictionary(point => point.Key, StringComparer.Ordinal)) |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()) |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.GroupBy(point => point.CellNo) |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToArray() |
| 719 | local-declaration | 지역 변수를 선언합니다: var completeByCell = _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()); |
| 719 | variable-initializer | 변수의 초기값을 지정합니다: completeByCell = _snapshot.Points.GroupBy(point => point.CellNo).ToDictionary(group => group.Key, group => group.ToArray()) |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, CManualInspectionUiCellLayout>() |
| 720 | local-declaration | 지역 변수를 선언합니다: var cells = new Dictionary<int, CManualInspectionUiCellLayout>(); |
| 720 | variable-initializer | 변수의 초기값을 지정합니다: cells = new Dictionary<int, CManualInspectionUiCellLayout>() |
| 721 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in _snapshot.CellLayouts) |
| 723 | if | 조건에 따라 분기합니다: if (layout.CellNo <= 0 &#124;&#124; layout.BoundaryMm.Count != 4 &#124;&#124; layout.BoundaryMm.Any(vertex => !double.IsFinite(vertex.Xmm) &#124;&#124; !double.IsFinite(vertex.Ymm)) &#124;&#124; !cells.TryAdd(layout.CellNo, layout)) |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Any(vertex => !double.IsFinite(vertex.Xmm) &#124;&#124; !double.IsFinite(vertex.Ymm)) |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Xmm) |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(vertex.Ymm) |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.TryAdd(layout.CellNo, layout) |
| 725 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 726 | local-declaration | 지역 변수를 선언합니다: var a = layout.BoundaryMm[0]; |
| 726 | local-declaration | 지역 변수를 선언합니다: var b = layout.BoundaryMm[1]; |
| 726 | local-declaration | 지역 변수를 선언합니다: var d = layout.BoundaryMm[3]; |
| 726 | variable-initializer | 변수의 초기값을 지정합니다: a = layout.BoundaryMm[0] |
| 726 | variable-initializer | 변수의 초기값을 지정합니다: b = layout.BoundaryMm[1] |
| 726 | variable-initializer | 변수의 초기값을 지정합니다: d = layout.BoundaryMm[3] |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs((b.Xmm - a.Xmm) * (d.Ymm - a.Ymm) - (b.Ymm - a.Ymm) * (d.Xmm - a.Xmm)) |
| 727 | if | 조건에 따라 분기합니다: if (Math.Abs((b.Xmm - a.Xmm) * (d.Ymm - a.Ymm) - (b.Ymm - a.Ymm) * (d.Xmm - a.Xmm)) < 1e-12) |
| 727 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 728 | local-declaration | 지역 변수를 선언합니다: var c = layout.BoundaryMm[2]; |
| 728 | variable-initializer | 변수의 초기값을 지정합니다: c = layout.BoundaryMm[2] |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(c.Xmm - (b.Xmm + d.Xmm - a.Xmm)) |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(c.Ymm - (b.Ymm + d.Ymm - a.Ymm)) |
| 729 | if | 조건에 따라 분기합니다: if (Math.Abs(c.Xmm - (b.Xmm + d.Xmm - a.Xmm)) > .000001 &#124;&#124; Math.Abs(c.Ymm - (b.Ymm + d.Ymm - a.Ymm)) > .000001) |
| 729 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grouped.Any(group => !cells.ContainsKey(group.Key)) |
| 731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.ContainsKey(group.Key) |
| 731 | if | 조건에 따라 분기합니다: if (grouped.Any(group => !cells.ContainsKey(group.Key))) |
| 731 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.ToArray() |
| 732 | if | 조건에 따라 분기합니다: if (layouts.Length == 0) |
| 732 | local-declaration | 지역 변수를 선언합니다: var layouts = cells.Values.ToArray(); |
| 732 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 732 | variable-initializer | 변수의 초기값을 지정합니다: layouts = cells.Values.ToArray() |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)) |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Min(vertex => vertex.Xmm) |
| 733 | local-declaration | 지역 변수를 선언합니다: var xmin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)); |
| 733 | variable-initializer | 변수의 초기값을 지정합니다: xmin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Xmm)) |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)) |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Max(vertex => vertex.Xmm) |
| 734 | local-declaration | 지역 변수를 선언합니다: var xmax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)); |
| 734 | variable-initializer | 변수의 초기값을 지정합니다: xmax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Xmm)) |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)) |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Min(vertex => vertex.Ymm) |
| 735 | local-declaration | 지역 변수를 선언합니다: var ymin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)); |
| 735 | variable-initializer | 변수의 초기값을 지정합니다: ymin = layouts.Min(cell => cell.BoundaryMm.Min(vertex => vertex.Ymm)) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.BoundaryMm.Max(vertex => vertex.Ymm) |
| 736 | local-declaration | 지역 변수를 선언합니다: var ymax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)); |
| 736 | variable-initializer | 변수의 초기값을 지정합니다: ymax = layouts.Max(cell => cell.BoundaryMm.Max(vertex => vertex.Ymm)) |
| 737 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_snapshot.GlassWidthMm) |
| 737 | local-declaration | 지역 변수를 선언합니다: var hasGlass = double.IsFinite(_snapshot.GlassWidthMm) && _snapshot.GlassWidthMm > 0 && double.IsFinite(_snapshot.GlassHeightMm) && _snapshot.GlassHeightMm > 0; |
| 737 | variable-initializer | 변수의 초기값을 지정합니다: hasGlass = double.IsFinite(_snapshot.GlassWidthMm) && _snapshot.GlassWidthMm > 0 && double.IsFinite(_snapshot.GlassHeightMm) && _snapshot.GlassHeightMm > 0 |
| 738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_snapshot.GlassHeightMm) |
| 739 | assignment | 값을 대상에 대입합니다: xmin = Math.Min(xmin, 0) |
| 739 | assignment | 값을 대상에 대입합니다: ymin = Math.Min(ymin, 0) |
| 739 | assignment | 값을 대상에 대입합니다: xmax = Math.Max(xmax, _snapshot.GlassWidthMm) |
| 739 | assignment | 값을 대상에 대입합니다: ymax = Math.Max(ymax, _snapshot.GlassHeightMm) |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(xmin, 0) |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(ymin, 0) |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(xmax, _snapshot.GlassWidthMm) |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(ymax, _snapshot.GlassHeightMm) |
| 739 | if | 조건에 따라 분기합니다: if (hasGlass) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(xmax - xmin) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(ymax - ymin) |
| 740 | if | 조건에 따라 분기합니다: if (!double.IsFinite(xmax - xmin) &#124;&#124; !double.IsFinite(ymax - ymin) &#124;&#124; xmax <= xmin &#124;&#124; ymax <= ymin) |
| 740 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)) |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, width - 48) |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, height - 56) |
| 741 | local-declaration | 지역 변수를 선언합니다: var scale = Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)); |
| 741 | variable-initializer | 변수의 초기값을 지정합니다: scale = Math.Min(Math.Max(1, width - 48) / (xmax - xmin), Math.Max(1, height - 56) / (ymax - ymin)) |
| 742 | local-declaration | 지역 변수를 선언합니다: var ox = (width - (xmax - xmin) * scale) / 2; |
| 742 | local-declaration | 지역 변수를 선언합니다: var oy = 32 + (height - 48 - (ymax - ymin) * scale) / 2; |
| 742 | variable-initializer | 변수의 초기값을 지정합니다: ox = (width - (xmax - xmin) * scale) / 2 |
| 742 | variable-initializer | 변수의 초기값을 지정합니다: oy = 32 + (height - 48 - (ymax - ymin) * scale) / 2 |
| 745 | if | 조건에 따라 분기합니다: if (hasGlass) |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(0, 0) |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm) |
| 747 | local-declaration | 지역 변수를 선언합니다: var a = Display(0, 0); |
| 747 | local-declaration | 지역 변수를 선언합니다: var b = Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm); |
| 747 | variable-initializer | 변수의 초기값을 지정합니다: a = Display(0, 0) |
| 747 | variable-initializer | 변수의 초기값을 지정합니다: b = Display(_snapshot.GlassWidthMm, _snapshot.GlassHeightMm) |
| 748 | assignment | 값을 대상에 대입합니다: _glassBounds = new Rect(a, b) |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(a, b) |
| 750 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in layouts) |
| 752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray() |
| 752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)) |
| 752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Display(vertex.Xmm, vertex.Ymm) |
| 752 | local-declaration | 지역 변수를 선언합니다: var corners = layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray(); |
| 752 | variable-initializer | 변수의 초기값을 지정합니다: corners = layout.BoundaryMm.Select(vertex => Display(vertex.Xmm, vertex.Ymm)).ToArray() |
| 753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(corners) |
| 753 | local-declaration | 지역 변수를 선언합니다: var bounds = Bounds(corners); |
| 753 | variable-initializer | 변수의 초기값을 지정합니다: bounds = Bounds(corners) |
| 754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: completeByCell.GetValueOrDefault(layout.CellNo) |
| 754 | local-declaration | 지역 변수를 선언합니다: var wholeCell = completeByCell.GetValueOrDefault(layout.CellNo) ?? []; |
| 754 | variable-initializer | 변수의 초기값을 지정합니다: wholeCell = completeByCell.GetValueOrDefault(layout.CellNo) ?? [] |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray() |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row).Distinct() |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Row) |
| 755 | local-declaration | 지역 변수를 선언합니다: var rows = wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray(); |
| 755 | variable-initializer | 변수의 초기값을 지정합니다: rows = wholeCell.Select(point => point.Row).Distinct().OrderBy(row => row).ToArray() |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray() |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column) |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column).Distinct() |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.Select(point => point.Column) |
| 756 | local-declaration | 지역 변수를 선언합니다: var columns = wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray(); |
| 756 | variable-initializer | 변수의 초기값을 지정합니다: columns = wholeCell.Select(point => point.Column).Distinct().OrderBy(column => column).ToArray() |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames.Add((bounds, bounds, $"CELL {layout.CellNo}" + (layout.Enabled ? "" : " · 미사용"), $"{rows.Length}행 × {columns.Length}열")) |
| 757 | conditional-expression | 조건에 따라 결과식을 선택합니다: layout.Enabled ? "" : " · 미사용" |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames.Add(corners) |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Add((layout.CellNo, new Rect(bounds.Left, bounds.Top, Math.Min(bounds.Width, 170), Math.Min(19, Math.Max(4, bounds.Height * .2))), Rect.Empty)) |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(bounds.Left, bounds.Top, Math.Min(bounds.Width, 170), Math.Min(19, Math.Max(4, bounds.Height * .2))) |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(bounds.Width, 170) |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(19, Math.Max(4, bounds.Height * .2)) |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(4, bounds.Height * .2) |
| 760 | continue | 다음 반복으로 진행합니다: continue; |
| 760 | if | 조건에 따라 분기합니다: if (rows.Length == 0 &#124;&#124; columns.Length == 0) |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select((key, index) => (key, index)) |
| 761 | local-declaration | 지역 변수를 선언합니다: var rowIndices = rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index); |
| 761 | variable-initializer | 변수의 초기값을 지정합니다: rowIndices = rows.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columns.Select((key, index) => (key, index)) |
| 762 | local-declaration | 지역 변수를 선언합니다: var columnIndices = columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index); |
| 762 | variable-initializer | 변수의 초기값을 지정합니다: columnIndices = columns.Select((key, index) => (key, index)).ToDictionary(pair => pair.key, pair => pair.index) |
| 763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scopedByCell.TryGetValue(layout.CellNo, out var cellPoints) |
| 763 | continue | 다음 반복으로 진행합니다: continue; |
| 763 | if | 조건에 따라 분기합니다: if (!scopedByCell.TryGetValue(layout.CellNo, out var cellPoints)) |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wholeCell.GroupBy(point => (point.Row, point.Column)) |
| 765 | foreach | 컬렉션 요소를 순회합니다: foreach (var bucket in wholeCell.GroupBy(point => (point.Row, point.Column))) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray() |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.OrderBy(point => point.BeamNo) |
| 767 | local-declaration | 지역 변수를 선언합니다: var points = bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray(); |
| 767 | variable-initializer | 변수의 초기값을 지정합니다: points = bucket.OrderBy(point => point.BeamNo).ThenBy(point => point.Key, StringComparer.Ordinal).ToArray() |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(points.Length)) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(points.Length) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling((double)points.Length / nc) |
| 768 | local-declaration | 지역 변수를 선언합니다: var nc = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))); |
| 768 | local-declaration | 지역 변수를 선언합니다: var nr = Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)); |
| 768 | variable-initializer | 변수의 초기값을 지정합니다: nc = Math.Max(1, (int)Math.Ceiling(Math.Sqrt(points.Length))) |
| 768 | variable-initializer | 변수의 초기값을 지정합니다: nr = Math.Max(1, (int)Math.Ceiling((double)points.Length / nc)) |
| 769 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 769 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < points.Length; index++) |
| 771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellPoints.TryGetValue(points[index].Key, out var point) |
| 771 | continue | 다음 반복으로 진행합니다: continue; |
| 771 | if | 조건에 따라 분기합니다: if (!cellPoints.TryGetValue(points[index].Key, out var point)) |
| 772 | local-declaration | 지역 변수를 선언합니다: var u0 = (columnIndices[point.Column] + (double)(index % nc) / nc) / columns.Length; |
| 772 | variable-initializer | 변수의 초기값을 지정합니다: u0 = (columnIndices[point.Column] + (double)(index % nc) / nc) / columns.Length |
| 773 | local-declaration | 지역 변수를 선언합니다: var u1 = (columnIndices[point.Column] + (double)(index % nc + 1) / nc) / columns.Length; |
| 773 | variable-initializer | 변수의 초기값을 지정합니다: u1 = (columnIndices[point.Column] + (double)(index % nc + 1) / nc) / columns.Length |
| 774 | local-declaration | 지역 변수를 선언합니다: var v0 = (rowIndices[point.Row] + (double)(index / nc) / nr) / rows.Length; |
| 774 | variable-initializer | 변수의 초기값을 지정합니다: v0 = (rowIndices[point.Row] + (double)(index / nc) / nr) / rows.Length |
| 775 | local-declaration | 지역 변수를 선언합니다: var v1 = (rowIndices[point.Row] + (double)(index / nc + 1) / nr) / rows.Length; |
| 775 | variable-initializer | 변수의 초기값을 지정합니다: v1 = (rowIndices[point.Row] + (double)(index / nc + 1) / nr) / rows.Length |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u0, v0) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u1, v0) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u1, v1) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Affine(u0, v1) |
| 776 | local-declaration | 지역 변수를 선언합니다: var polygon = new[] { Affine(u0, v0), Affine(u1, v0), Affine(u1, v1), Affine(u0, v1) }; |
| 776 | variable-initializer | 변수의 초기값을 지정합니다: polygon = new[] { Affine(u0, v0), Affine(u1, v0), Affine(u1, v1), Affine(u0, v1) } |
| 777 | assignment | 값을 대상에 대입합니다: _overviewPolygons[point.Key] = polygon |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Add(new(point, Bounds(polygon))) |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point, Bounds(polygon)) |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(polygon) |
| 781 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildRecipeOverview"]
 N0["L721 foreach"]
 M -->|포함| N0
 N1["L723 if"]
 N0 -->|포함| N1
 N2["L727 if"]
 N0 -->|포함| N2
 N3["L729 if"]
 N0 -->|포함| N3
 N4["L731 if"]
 M -->|포함| N4
 N5["L732 if"]
 M -->|포함| N5
 N6["L739 if"]
 M -->|포함| N6
 N7["L740 if"]
 M -->|포함| N7
 N8["L745 if"]
 M -->|포함| N8
 N9["L750 foreach"]
 M -->|포함| N9
 N10["L760 if"]
 N9 -->|포함| N10
 N11["L763 if"]
 N9 -->|포함| N11
 N12["L765 foreach"]
 N9 -->|포함| N12
 N13["L769 for"]
 N12 -->|포함| N13
 N14["L771 if"]
 N13 -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Display` · L743–744

[Drilling.UI/Views/CManualInspectionMapControl.cs:743–744](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L743-L744)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:747–747](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L747-L747) | Display | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:747–747](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L747-L747) | Display | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:752–752](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L752-L752) | Display | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 743 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ox + (x - xmin) * scale, oy + (_snapshot.CellLayoutYDown ? y - ymin : ymax - y) * scale) |
| 744 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.CellLayoutYDown ? y - ymin : ymax - y |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Affine` · L764–764

[Drilling.UI/Views/CManualInspectionMapControl.cs:764–764](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L764-L764)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:776–776](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L776-L776) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:776–776](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L776-L776) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:776–776](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L776-L776) | Affine | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:776–776](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L776-L776) | Affine | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Bounds` · L784–785

[Drilling.UI/Views/CManualInspectionMapControl.cs:784–785](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L784-L785)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:753–753](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L753-L753) | Bounds | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:777–777](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L777-L777) | Bounds | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1284–1284](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1284-L1284) | Bounds | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 785 | points.ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 785 | new Rect | unresolved | None |
| 785 | new Point | unresolved | None |
| 785 | values.Min | resolved | ? System.Collections.Generic.IEnumerable<Point>.Min<Point, >(System.Func<Point, >) |
| 785 | values.Min | resolved | ? System.Collections.Generic.IEnumerable<Point>.Min<Point, >(System.Func<Point, >) |
| 785 | new Point | unresolved | None |
| 785 | values.Max | resolved | ? System.Collections.Generic.IEnumerable<Point>.Max<Point, >(System.Func<Point, >) |
| 785 | values.Max | resolved | ? System.Collections.Generic.IEnumerable<Point>.Max<Point, >(System.Func<Point, >) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToArray() |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(new Point(values.Min(point => point.X), values.Min(point => point.Y)), new Point(values.Max(point => point.X), values.Max(point => point.Y))) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(values.Min(point => point.X), values.Min(point => point.Y)) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Min(point => point.X) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Min(point => point.Y) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(values.Max(point => point.X), values.Max(point => point.Y)) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Max(point => point.X) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Max(point => point.Y) |
| 785 | local-declaration | 지역 변수를 선언합니다: var values = points.ToArray(); |
| 785 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(new Point(values.Min(point => point.X), values.Min(point => point.Y)), new Point(values.Max(point => point.X), values.Max(point => point.Y))); |
| 785 | variable-initializer | 변수의 초기값을 지정합니다: values = points.ToArray() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnRender` · L787–971

[Drilling.UI/Views/CManualInspectionMapControl.cs:787–971](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L787-L971)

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
| 789 | base.OnRender | unresolved | None |
| 790 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:379 |
| 790 | _hits.Clear | resolved | void System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)>.Clear() |
| 790 | _hitBuckets.Clear | resolved | void System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.Clear() |
| 790 | _hitPolygons.Clear | resolved | void System.Collections.Generic.List<Point[]?>.Clear() |
| 790 | _hitByKey.Clear | resolved | void System.Collections.Generic.Dictionary<string, int>.Clear() |
| 791 | context.DrawRectangle | unresolved | None |
| 791 | new Rect | unresolved | None |
| 792 | context.PushClip | unresolved | None |
| 792 | new RectangleGeometry | unresolved | None |
| 792 | new Rect | unresolved | None |
| 793 | new Rect | unresolved | None |
| 795 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 796 | new Pen | unresolved | None |
| 797 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 800 | new Point | unresolved | None |
| 801 | Math.Max | candidate | OverloadResolutionFailure |
| 802 | context.DrawRectangle | unresolved | None |
| 802 | new Pen | unresolved | None |
| 802 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |
| 806 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |
| 807 | r.IntersectsWith | unresolved | None |
| 810 | DrawPolygon | candidate | OverloadResolutionFailure |
| 810 | _overviewFrames[frameIndex].Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 810 | _overviewFrames[frameIndex].Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 810 | new Pen | unresolved | None |
| 811 | context.DrawRoundedRectangle | unresolved | None |
| 811 | new Pen | unresolved | None |
| 820 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 820 | new Point | unresolved | None |
| 821 | Math.Max | candidate | OverloadResolutionFailure |
| 822 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 823 | new Point | unresolved | None |
| 826 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |
| 827 | context.DrawRoundedRectangle | unresolved | None |
| 827 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 827 | new Pen | unresolved | None |
| 828 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 828 | new Point | unresolved | None |
| 833 | CompactFrameTitle | resolved | string Drilling.UI.Views.CManualInspectionMapControl.CompactFrameTitle(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1023 |
| 834 | compactTitle.Sum | resolved | double System.Collections.Generic.IEnumerable<char>.Sum<char>(System.Func<char, double>) |
| 835 | Math.Clamp | candidate | OverloadResolutionFailure |
| 835 | Math.Max | resolved | double System.Math.Max(double, double) |
| 836 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 837 | new Point | unresolved | None |
| 838 | Math.Max | candidate | OverloadResolutionFailure |
| 844 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 845 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |
| 846 | r.IntersectsWith | unresolved | None |
| 847 | _pointByKey.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.GetValueOrDefault<string, Drilling.UI.Views.CManualInspectionUiPoint>(string) |
| 850 | _overviewPolygons.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Point[]>.TryGetValue(string, out Point[]) |
| 850 | AxisAligned | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1287 |
| 851 | sourcePolygon.Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 851 | sourcePolygon.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 852 | Math.Min | candidate | OverloadResolutionFailure |
| 853 | Math.Min | candidate | OverloadResolutionFailure |
| 854 | _inspectionTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 855 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 858 | Math.Min | candidate | OverloadResolutionFailure |
| 859 | new Rect | unresolved | None |
| 859 | Math.Max | candidate | OverloadResolutionFailure |
| 859 | Math.Max | candidate | OverloadResolutionFailure |
| 860 | TileTextBrush | resolved | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) · Drilling.UI/Views/CManualInspectionMapControl.cs:1300 |
| 861 | InsetPolygon | candidate | OverloadResolutionFailure |
| 863 | DrawPolygon | candidate | OverloadResolutionFailure |
| 863 | context.PushClip | unresolved | None |
| 863 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1274 |
| 864 | context.DrawRectangle | unresolved | None |
| 869 | Math.Min | candidate | OverloadResolutionFailure |
| 869 | new Pen | unresolved | None |
| 870 | context.DrawLine | unresolved | None |
| 870 | new | unresolved | None |
| 870 | new | unresolved | None |
| 871 | context.DrawLine | unresolved | None |
| 871 | new | unresolved | None |
| 871 | new | unresolved | None |
| 879 | SelectionOutlineMetrics | candidate | OverloadResolutionFailure |
| 880 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1248 |
| 886 | DrawPolygon | candidate | OverloadResolutionFailure |
| 886 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1266 |
| 888 | context.DrawRectangle | unresolved | None |
| 892 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1266 |
| 893 | DrawPolygon | candidate | OverloadResolutionFailure |
| 893 | new Pen | unresolved | None |
| 894 | DrawPolygon | candidate | OverloadResolutionFailure |
| 894 | new Pen | unresolved | None |
| 898 | context.DrawRectangle | unresolved | None |
| 898 | new Pen | unresolved | None |
| 899 | context.DrawRectangle | unresolved | None |
| 899 | new Pen | unresolved | None |
| 906 | DrawPolygon | candidate | OverloadResolutionFailure |
| 906 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1266 |
| 906 | new Pen | unresolved | None |
| 907 | DrawPolygon | candidate | OverloadResolutionFailure |
| 907 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1266 |
| 907 | new Pen | unresolved | None |
| 907 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 909 | context.DrawRectangle | unresolved | None |
| 909 | new Pen | unresolved | None |
| 909 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1248 |
| 909 | context.DrawRectangle | unresolved | None |
| 909 | new Pen | unresolved | None |
| 909 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 909 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1248 |
| 914 | DrawTileValues | resolved | void Drilling.UI.Views.CManualInspectionMapControl.DrawTileValues(DrawingContext, Drilling.UI.Views.CManualInspectionUiPoint, Rect, Brush, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1027 |
| 926 | Math.Max | candidate | OverloadResolutionFailure |
| 926 | Math.Min | candidate | OverloadResolutionFailure |
| 927 | polygon.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 928 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 928 | new Point | unresolved | None |
| 928 | Math.Max | candidate | OverloadResolutionFailure |
| 929 | Math.Clamp | candidate | OverloadResolutionFailure |
| 932 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 932 | new Point | unresolved | None |
| 933 | context.Pop | unresolved | None |
| 934 | AddHit | resolved | void Drilling.UI.Views.CManualInspectionMapControl.AddHit(Drilling.UI.Views.CManualInspectionUiPoint, Rect, Rect, Point[]?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1307 |
| 938 | BuildCellLabels | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildCellLabels(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1098 |
| 943 | context.PushClip | unresolved | None |
| 943 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1274 |
| 945 | new Point | unresolved | None |
| 946 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 946 | new Vector | unresolved | None |
| 947 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 949 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 950 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 952 | context.Pop | unresolved | None |
| 957 | context.DrawRoundedRectangle | unresolved | None |
| 957 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 957 | new Pen | unresolved | None |
| 958 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 958 | new Point | unresolved | None |
| 961 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 961 | new Point | unresolved | None |
| 962 | DrawMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.DrawMeasurementBlink(DrawingContext, Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1220 |
| 963 | RedrawSelectionOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:984 |
| 964 | context.DrawDrawing | unresolved | None |
| 965 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:973 |
| 966 | context.DrawDrawing | unresolved | None |
| 967 | context.Pop | unresolved | None |
| 969 | context.DrawRectangle | unresolved | None |
| 969 | new Pen | unresolved | None |
| 969 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 970 | new Rect | unresolved | None |
| 970 | Math.Max | candidate | OverloadResolutionFailure |
| 970 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnRender(context) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Clear() |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.Clear() |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitPolygons.Clear() |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.Clear() |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(Background ?? Brushes.Transparent, null, new Rect(0, 0, ActualWidth, ActualHeight)) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(new RectangleGeometry(new Rect(0, 0, ActualWidth, ActualHeight))) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RectangleGeometry(new Rect(0, 0, ActualWidth, ActualHeight)) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 793 | local-declaration | 지역 변수를 선언합니다: var viewport = new Rect(0, 0, ActualWidth, ActualHeight); |
| 793 | variable-initializer | 변수의 초기값을 지정합니다: viewport = new Rect(0, 0, ActualWidth, ActualHeight) |
| 794 | local-declaration | 지역 변수를 선언합니다: var line = BorderBrush ?? Brushes.Gray; |
| 794 | variable-initializer | 변수의 초기값을 지정합니다: line = BorderBrush ?? Brushes.Gray |
| 795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 795 | local-declaration | 지역 변수를 선언합니다: var accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue); |
| 795 | variable-initializer | 변수의 초기값을 지정합니다: accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 796 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, .8) |
| 796 | local-declaration | 지역 변수를 선언합니다: var compactInspectionPen = new Pen(accent, .8); |
| 796 | variable-initializer | 변수의 초기값을 지정합니다: compactInspectionPen = new Pen(accent, .8) |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, _hasRecipeLayout ? "전체 CELL · 레시피 실제 배치 / 타일은 논리 측정 격자 / 이동은 원래 계획 좌표 사용" : _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정… |
| 797 | if | 조건에 따라 분기합니다: if (ShowMapDescription && _frames.Count > 0) |
| 798 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasRecipeLayout ? "전체 CELL · 레시피 실제 배치 / 타일은 논리 측정 격자 / 이동은 원래 계획 좌표 사용" : _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 799 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasCompactCellLayout ? "선택 HEAD · 실제 CELL 행열 순서 / 빈 Glass 열은 압축 표시" : _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(12, 2) |
| 800 | conditional-expression | 조건에 따라 결과식을 선택합니다: _showCellOverview ? "실제 배치 정보 미확인 · CELL/HEAD 논리 분리 표시" : "단일 CELL · 행/열 논리 측정 격자" |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualWidth - (_allCellsButton.IsEmpty ? 24 : 112)) |
| 801 | conditional-expression | 조건에 따라 결과식을 선택합니다: _allCellsButton.IsEmpty ? 24 : 112 |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(line, 1), Screen(_glassBounds)) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, 1) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_glassBounds) |
| 802 | if | 조건에 따라 분기합니다: if (!_glassBounds.IsEmpty) |
| 803 | variable-initializer | 변수의 초기값을 지정합니다: frameIndex = 0 |
| 803 | for | 초기화·조건·증감이 있는 반복입니다: for (var frameIndex = 0; frameIndex < _frames.Count; frameIndex++) |
| 805 | local-declaration | 지역 변수를 선언합니다: var frame = _frames[frameIndex]; |
| 805 | variable-initializer | 변수의 초기값을 지정합니다: frame = _frames[frameIndex] |
| 806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(frame.Bounds) |
| 806 | local-declaration | 지역 변수를 선언합니다: var r = Screen(frame.Bounds); |
| 806 | variable-initializer | 변수의 초기값을 지정합니다: r = Screen(frame.Bounds) |
| 807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.IntersectsWith(viewport) |
| 807 | continue | 다음 반복으로 진행합니다: continue; |
| 807 | if | 조건에 따라 분기합니다: if (!r.IntersectsWith(viewport)) |
| 808 | if | 조건에 따라 분기합니다: if (r.Width > 25 && r.Height > 22) |
| 810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, _overviewFrames[frameIndex].Select(Screen).ToArray(), null, new Pen(line, 1)) |
| 810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[frameIndex].Select(Screen).ToArray() |
| 810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[frameIndex].Select(Screen) |
| 810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, 1) |
| 810 | if | 조건에 따라 분기합니다: if (_hasRecipeLayout) |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRoundedRectangle(null, new Pen(line, .7), r, 5, 5) |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, .7) |
| 811 | else | 앞 조건이 거짓인 경로입니다: else |
| 813 | if | 조건에 따라 분기합니다: if (!_hasRecipeLayout && r.Height > 28 && r.Width > 32) |
| 815 | local-declaration | 지역 변수를 선언합니다: var all = _cellHeaders[frameIndex].AllCells; |
| 815 | variable-initializer | 변수의 초기값을 지정합니다: all = _cellHeaders[frameIndex].AllCells |
| 816 | local-declaration | 지역 변수를 선언합니다: var fullTitle = r.Width > 95 && r.Height > 48; |
| 816 | variable-initializer | 변수의 초기값을 지정합니다: fullTitle = r.Width > 95 && r.Height > 48 |
| 817 | if | 조건에 따라 분기합니다: if (fullTitle) |
| 819 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 195 : 245 |
| 819 | local-declaration | 지역 변수를 선언합니다: var extents = r.Width > (all.IsEmpty ? 195 : 245); |
| 819 | variable-initializer | 변수의 초기값을 지정합니다: extents = r.Width > (all.IsEmpty ? 195 : 245) |
| 820 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Left + 6, r.Top + 2) |
| 820 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, frame.Title, new Point(r.Left + 6, r.Top + 2), 11, Foreground, true, Math.Max(1, r.Width - (all.IsEmpty ? 12 : extents ? 164 : 88)), singleLine: true) |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, r.Width - (all.IsEmpty ? 12 : extents ? 164 : 88)) |
| 821 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 12 : extents ? 164 : 88 |
| 821 | conditional-expression | 조건에 따라 결과식을 선택합니다: extents ? 164 : 88 |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, frame.Extents, new Point(r.Right - (all.IsEmpty ? 94 : 154), r.Top + 3), 9, Foreground, false, all.IsEmpty ? 88 : 68, singleLine: true) |
| 822 | if | 조건에 따라 분기합니다: if (extents) |
| 823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Right - (all.IsEmpty ? 94 : 154), r.Top + 3) |
| 823 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 94 : 154 |
| 823 | conditional-expression | 조건에 따라 결과식을 선택합니다: all.IsEmpty ? 88 : 68 |
| 824 | if | 조건에 따라 분기합니다: if (!all.IsEmpty) |
| 826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(all) |
| 826 | local-declaration | 지역 변수를 선언합니다: var button = Screen(all); |
| 826 | variable-initializer | 변수의 초기값을 지정합니다: button = Screen(all) |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRoundedRectangle(CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent), new Pen(accent, .8), button, 3, 3) |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent) |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, .8) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "전체 Cell", new Point(button.Left + 6, button.Top + 1), 10, Foreground, true, button.Width - 8, singleLine: true) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(button.Left + 6, button.Top + 1) |
| 831 | else | 앞 조건이 거짓인 경로입니다: else |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompactFrameTitle(frame.Title) |
| 833 | local-declaration | 지역 변수를 선언합니다: var compactTitle = CompactFrameTitle(frame.Title); |
| 833 | variable-initializer | 변수의 초기값을 지정합니다: compactTitle = CompactFrameTitle(frame.Title) |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: compactTitle.Sum(character => character > 127 ? 1d : .58d) |
| 834 | conditional-expression | 조건에 따라 결과식을 선택합니다: character > 127 ? 1d : .58d |
| 834 | local-declaration | 지역 변수를 선언합니다: var textUnits = compactTitle.Sum(character => character > 127 ? 1d : .58d); |
| 834 | variable-initializer | 변수의 초기값을 지정합니다: textUnits = compactTitle.Sum(character => character > 127 ? 1d : .58d) |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5) |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, textUnits) |
| 835 | local-declaration | 지역 변수를 선언합니다: var fontSize = Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5); |
| 835 | variable-initializer | 변수의 초기값을 지정합니다: fontSize = Math.Clamp((r.Width - 6) / Math.Max(1, textUnits), 7.2, 11.5) |
| 836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, compactTitle, new Point(r.Left + 3, r.Top + 1), fontSize, Foreground, true, Math.Max(1, r.Width - 6), singleLine: true) |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Left + 3, r.Top + 1) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, r.Width - 6) |
| 842 | foreach | 컬렉션 요소를 순회합니다: foreach (var slot in _slots) |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(slot.Point.Key) |
| 844 | continue | 다음 반복으로 진행합니다: continue; |
| 844 | if | 조건에 따라 분기합니다: if (!_visibleKeys.Contains(slot.Point.Key)) |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 845 | local-declaration | 지역 변수를 선언합니다: var r = Screen(slot.Bounds); |
| 845 | variable-initializer | 변수의 초기값을 지정합니다: r = Screen(slot.Bounds) |
| 846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.IntersectsWith(viewport) |
| 846 | continue | 다음 반복으로 진행합니다: continue; |
| 846 | if | 조건에 따라 분기합니다: if (!r.IntersectsWith(viewport)) |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.GetValueOrDefault(slot.Point.Key) |
| 847 | local-declaration | 지역 변수를 선언합니다: var p = _pointByKey.GetValueOrDefault(slot.Point.Key) ?? slot.Point; |
| 847 | variable-initializer | 변수의 초기값을 지정합니다: p = _pointByKey.GetValueOrDefault(slot.Point.Key) ?? slot.Point |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisAligned(sourcePolygon) |
| 850 | conditional-expression | 조건에 따라 결과식을 선택합니다: _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null |
| 850 | local-declaration | 지역 변수를 선언합니다: var polygon = _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null; |
| 850 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _overviewPolygons.TryGetValue(p.Key, out var sourcePolygon) && !AxisAligned(sourcePolygon) ? sourcePolygon.Select(Screen).ToArray() : null |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourcePolygon.Select(Screen).ToArray() |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourcePolygon.Select(Screen) |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(r.Width, r.Height) |
| 852 | local-declaration | 지역 변수를 선언합니다: var minimum = Math.Min(r.Width, r.Height); |
| 852 | variable-initializer | 변수의 초기값을 지정합니다: minimum = Math.Min(r.Width, r.Height) |
| 853 | assignment | 값을 대상에 대입합니다: minimum = Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 853 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 853 | if | 조건에 따라 분기합니다: if (polygon is not null) |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionTargets.Contains(p.Key) |
| 854 | local-declaration | 지역 변수를 선언합니다: var inspectionTarget = _inspectionTargets.Contains(p.Key); |
| 854 | variable-initializer | 변수의 초기값을 지정합니다: inspectionTarget = _inspectionTargets.Contains(p.Key) |
| 855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot) |
| 855 | local-declaration | 지역 변수를 선언합니다: var brush = CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot); |
| 855 | variable-initializer | 변수의 초기값을 지정합니다: brush = CManualInspectionDrawing.PointBrush(this, p, _colorMode, _snapshot) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.5, minimum * .04) |
| 858 | local-declaration | 지역 변수를 선언합니다: var gap = Math.Min(1.5, minimum * .04); |
| 858 | variable-initializer | 변수의 초기값을 지정합니다: gap = Math.Min(1.5, minimum * .04) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.001, r.Width - gap) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.001, r.Height - gap) |
| 859 | local-declaration | 지역 변수를 선언합니다: var tile = new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)); |
| 859 | variable-initializer | 변수의 초기값을 지정합니다: tile = new Rect(r.Left + gap / 2, r.Top + gap / 2, Math.Max(.001, r.Width - gap), Math.Max(.001, r.Height - gap)) |
| 860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TileTextBrush(brush) |
| 860 | local-declaration | 지역 변수를 선언합니다: var textBrush = TileTextBrush(brush); |
| 860 | variable-initializer | 변수의 초기값을 지정합니다: textBrush = TileTextBrush(brush) |
| 861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(polygon, gap / 2) |
| 861 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? null : InsetPolygon(polygon, gap / 2) |
| 861 | local-declaration | 지역 변수를 선언합니다: Point[]? filledPolygon = polygon is null ? null : InsetPolygon(polygon, gap / 2); |
| 861 | variable-initializer | 변수의 초기값을 지정합니다: filledPolygon = polygon is null ? null : InsetPolygon(polygon, gap / 2) |
| 862 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, filledPolygon, brush, null) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(PolygonGeometry(filledPolygon)) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PolygonGeometry(filledPolygon) |
| 864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(brush, null, tile) |
| 864 | else | 앞 조건이 거짓인 경로입니다: else |
| 865 | if | 조건에 따라 분기합니다: if (p.IsMasked) |
| 867 | if | 조건에 따라 분기합니다: if (minimum > 4) |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(5, minimum * .2) |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, minimum > 12 ? 1.1 : .6) |
| 869 | conditional-expression | 조건에 따라 결과식을 선택합니다: minimum > 12 ? 1.1 : .6 |
| 869 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(5, minimum * .2); |
| 869 | local-declaration | 지역 변수를 선언합니다: var pen = new Pen(textBrush, minimum > 12 ? 1.1 : .6); |
| 869 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(5, minimum * .2) |
| 869 | variable-initializer | 변수의 초기값을 지정합니다: pen = new Pen(textBrush, minimum > 12 ? 1.1 : .6) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new(tile.Left + inset, tile.Top + inset), new(tile.Right - inset, tile.Bottom - inset)) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Left + inset, tile.Top + inset) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Right - inset, tile.Bottom - inset) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new(tile.Right - inset, tile.Top + inset), new(tile.Left + inset, tile.Bottom - inset)) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Right - inset, tile.Top + inset) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(tile.Left + inset, tile.Bottom - inset) |
| 874 | if | 조건에 따라 분기합니다: if (inspectionTarget) |
| 879 | assignment | 값을 대상에 대입합니다: var (outlineInset, outerThickness, accentThickness) = SelectionOutlineMetrics(minimum, true) |
| 879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectionOutlineMetrics(minimum, true) |
| 880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(tile, outlineInset) |
| 880 | local-declaration | 지역 변수를 선언합니다: var outline = Inset(tile, outlineInset); |
| 880 | variable-initializer | 변수의 초기값을 지정합니다: outline = Inset(tile, outlineInset) |
| 883 | if | 조건에 따라 분기합니다: if (minimum <= 5) |
| 885 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, InsetPolygon(filledPolygon, outlineInset), null, compactInspectionPen) |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, outlineInset) |
| 887 | else | 앞 조건이 거짓인 경로입니다: else |
| 888 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, compactInspectionPen, outline) |
| 890 | else | 앞 조건이 거짓인 경로입니다: else |
| 890 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, outlineInset) |
| 892 | local-declaration | 지역 변수를 선언합니다: var outlinePolygon = InsetPolygon(filledPolygon, outlineInset); |
| 892 | variable-initializer | 변수의 초기값을 지정합니다: outlinePolygon = InsetPolygon(filledPolygon, outlineInset) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outlinePolygon, null, new Pen(textBrush, outerThickness)) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, outerThickness) |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outlinePolygon, null, new Pen(accent, accentThickness)) |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, accentThickness) |
| 896 | else | 앞 조건이 거짓인 경로입니다: else |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(textBrush, outerThickness), outline) |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, outerThickness) |
| 899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(accent, accentThickness), outline) |
| 899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, accentThickness) |
| 902 | if | 조건에 따라 분기합니다: if (p.Key == _representative && minimum > 12) |
| 904 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, InsetPolygon(filledPolygon, 3), null, new Pen(textBrush, 3.8)) |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, 3) |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, 3.8) |
| 907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, InsetPolygon(filledPolygon, 3), null, new Pen(CManualInspectionDrawing.Color("#D18B00"), 2)) |
| 907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(filledPolygon, 3) |
| 907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Color("#D18B00"), 2) |
| 907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#D18B00") |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(textBrush, 3.8), Inset(tile, 3)) |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(textBrush, 3.8) |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(tile, 3) |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(CManualInspectionDrawing.Color("#D18B00"), 2), Inset(tile, 3)) |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Color("#D18B00"), 2) |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#D18B00") |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(tile, 3) |
| 909 | else | 앞 조건이 거짓인 경로입니다: else |
| 911 | local-declaration | 지역 변수를 선언합니다: var showValues = ShowTileValues &#124;&#124; (ShowMeasuredTileValues && p.HasMeasurementHistory); |
| 911 | variable-initializer | 변수의 초기값을 지정합니다: showValues = ShowTileValues &#124;&#124; (ShowMeasuredTileValues && p.HasMeasurementHistory) |
| 912 | if | 조건에 따라 분기합니다: if (showValues && r.Width > 18 && r.Height > 15 && (polygon is null &#124;&#124; minimum > 15)) |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawTileValues(context, p, tile, textBrush, false) |
| 916 | else | 앞 조건이 거짓인 경로입니다: else |
| 916 | if | 조건에 따라 분기합니다: if (ShowTileValues && r.Width > 28 && r.Height > 18 && (polygon is null &#124;&#124; minimum > 18)) |
| 920 | conditional-expression | 조건에 따라 결과식을 선택합니다: _colorMode == "applied" ? p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" : p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsM |
| 920 | local-declaration | 지역 변수를 선언합니다: var state = _colorMode == "applied" ? p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" : p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ?  |
| 920 | variable-initializer | 변수의 초기값을 지정합니다: state = _colorMode == "applied" ? p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" : p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" |
| 921 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized ? "초기화" : p.HasAppliedOffset ? "" : "값 없음" |
| 921 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.HasAppliedOffset ? "" : "값 없음" |
| 922 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key == _representative ? "대표" : p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 922 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMasked ? "제외" : p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 922 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.WorkingJudge == "NG" ? "NG" : p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 923 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.WorkingJudge == "ERROR" ? "오류" : p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 923 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsMeasurementOffsetInitialized ? "초기화" : "" |
| 924 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Width > 115 ? $" / B{p.BeamNo}" : "" |
| 924 | local-declaration | 지역 변수를 선언합니다: var label = "S" + p.ShotNo + (r.Width > 115 ? $" / B{p.BeamNo}" : "") + (r.Width > 75 && state.Length > 0 ? " · " + state : ""); |
| 924 | variable-initializer | 변수의 초기값을 지정합니다: label = "S" + p.ShotNo + (r.Width > 115 ? $" / B{p.BeamNo}" : "") + (r.Width > 75 && state.Length > 0 ? " · " + state : "") |
| 925 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Width > 75 && state.Length > 0 ? " · " + state : "" |
| 926 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7)) |
| 926 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(tile.Width - 10, minimum * .7) |
| 926 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7) |
| 926 | local-declaration | 지역 변수를 선언합니다: var textWidth = Math.Max(1, polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7)); |
| 926 | variable-initializer | 변수의 초기값을 지정합니다: textWidth = Math.Max(1, polygon is null ? tile.Width - 10 : Math.Min(tile.Width - 10, minimum * .7)) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: polygon.Average(point => point.X) |
| 927 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? tile.Left + 5 : polygon.Average(point => point.X) - textWidth / 2 |
| 927 | local-declaration | 지역 변수를 선언합니다: var textX = polygon is null ? tile.Left + 5 : polygon.Average(point => point.X) - textWidth / 2; |
| 927 | variable-initializer | 변수의 초기값을 지정합니다: textX = polygon is null ? tile.Left + 5 : polygon.Average(point => point.X) - textWidth / 2 |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(textX, tile.Top + Math.Max(2, tile.Height / 2 - 7)) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, tile.Height / 2 - 7) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, label, new Point(textX, tile.Top + Math.Max(2, tile.Height / 2 - 7)), Math.Clamp(tile.Height / 3.3, 9, 12), textBrush, false, textWidth, singleLine: true) |
| 929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(tile.Height / 3.3, 9, 12) |
| 931 | else | 앞 조건이 거짓인 경로입니다: else |
| 931 | if | 조건에 따라 분기합니다: if (ShowTileValues && minimum > 12 && r.Width > 18 && p.WorkingJudge == "NG") |
| 932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "NG", new Point(tile.Left + 2, tile.Top + 1), 9, textBrush, true) |
| 932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(tile.Left + 2, tile.Top + 1) |
| 933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 933 | if | 조건에 따라 분기합니다: if (filledPolygon is not null) |
| 934 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddHit(p, r, viewport, polygon) |
| 936 | if | 조건에 따라 분기합니다: if (_showCellOverview) |
| 938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCellLabels(viewport) |
| 939 | foreach | 컬렉션 요소를 순회합니다: foreach (var label in _cellLabels) |
| 943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(PolygonGeometry(polygon)) |
| 943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PolygonGeometry(polygon) |
| 943 | if | 조건에 따라 분기합니다: if (label.CellPolygon is { } polygon) |
| 944 | local-declaration | 지역 변수를 선언합니다: var pad = label.FontSize * .16; |
| 944 | variable-initializer | 변수의 초기값을 지정합니다: pad = label.FontSize * .16 |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(label.Bounds.Left + pad, label.Bounds.Top) |
| 945 | local-declaration | 지역 변수를 선언합니다: var origin = new Point(label.Bounds.Left + pad, label.Bounds.Top); |
| 945 | variable-initializer | 변수의 초기값을 지정합니다: origin = new Point(label.Bounds.Left + pad, label.Bounds.Top) |
| 946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(label.FontSize * .04, label.FontSize * .04) |
| 946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, label.Text, origin + new Vector(label.FontSize * .04, label.FontSize * .04), label.FontSize, CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brus… |
| 947 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent) |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, label.Text, origin, label.FontSize, label.Enabled ? Foreground : CManualInspectionDrawing.Resource(this, "TextSecondaryBrush", Foreground ?? Brushes.Gray), true, label.Bounds.… |
| 950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "TextSecondaryBrush", Foreground ?? Brushes.Gray) |
| 950 | conditional-expression | 조건에 따라 결과식을 선택합니다: label.Enabled ? Foreground : CManualInspectionDrawing.Resource(this, "TextSecondaryBrush", Foreground ?? Brushes.Gray) |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 952 | if | 조건에 따라 분기합니다: if (label.CellPolygon is not null) |
| 955 | if | 조건에 따라 분기합니다: if (!_allCellsButton.IsEmpty) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRoundedRectangle(CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent), new Pen(accent, .8), _allCellsButton, 3, 3) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "PanelBackgroundBrush", Background ?? Brushes.Transparent) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, .8) |
| 958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "전체 Cell", new Point(_allCellsButton.Left + 9, _allCellsButton.Top + 1), 10, Foreground, true, 67, singleLine: true) |
| 958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(_allCellsButton.Left + 9, _allCellsButton.Top + 1) |
| 960 | if | 조건에 따라 분기합니다: if (_slots.Count == 0 && !_showCellOverview) |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, "표시할 위치가 없습니다. 현재 Recipe를 불러오거나 필터를 바꾸세요.", new Point(18, 30), 13, Foreground) |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(18, 30) |
| 962 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawMeasurementBlink(context, viewport) |
| 963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawSelectionOverlay() |
| 964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawDrawing(_selectionOverlay) |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawDrawing(_pointerOverlay) |
| 967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 968 | if | 조건에 따라 분기합니다: if (IsKeyboardFocusWithin) |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), 2) |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), 2), new Rect(1, 1, Math.Max(1, ActualWidth - 2), Math.Max(1, ActualHeight - 2))) |
| 970 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(1, 1, Math.Max(1, ActualWidth - 2), Math.Max(1, ActualHeight - 2)) |
| 970 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualWidth - 2) |
| 970 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualHeight - 2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnRender"]
 N0["L797 if"]
 M -->|포함| N0
 N1["L802 if"]
 M -->|포함| N1
 N2["L803 for"]
 M -->|포함| N2
 N3["L807 if"]
 N2 -->|포함| N3
 N4["L808 if"]
 N2 -->|포함| N4
 N5["L810 if"]
 N4 -->|포함| N5
 N6["L811 else"]
 N5 -->|포함| N6
 N7["L813 if"]
 N2 -->|포함| N7
 N8["L817 if"]
 N7 -->|포함| N8
 N9["L822 if"]
 N8 -->|포함| N9
 N10["L824 if"]
 N8 -->|포함| N10
 N11["L831 else"]
 N8 -->|포함| N11
 N12["L842 foreach"]
 M -->|포함| N12
 N13["L844 if"]
 N12 -->|포함| N13
 N14["L846 if"]
 N12 -->|포함| N14
 N15["L853 if"]
 N12 -->|포함| N15
 N16["L862 if"]
 N12 -->|포함| N16
 N17["L864 else"]
 N16 -->|포함| N17
 N18["L865 if"]
 N12 -->|포함| N18
 N19["L867 if"]
 N18 -->|포함| N19
 N20["L874 if"]
 N12 -->|포함| N20
 N21["L883 if"]
 N20 -->|포함| N21
 N22["L885 if"]
 N21 -->|포함| N22
 N23["L887 else"]
 N22 -->|포함| N23
 N24["L890 else"]
 N21 -->|포함| N24
 N25["L890 if"]
 N21 -->|포함| N25
 N26["L896 else"]
 N24 -->|포함| N26
 N27["L902 if"]
 N12 -->|포함| N27
 N28["L904 if"]
 N27 -->|포함| N28
 N29["L909 else"]
 N28 -->|포함| N29
 N30["L912 if"]
 N12 -->|포함| N30
 N31["L916 else"]
 N30 -->|포함| N31
 N32["L916 if"]
 N30 -->|포함| N32
 N33["L931 else"]
 N31 -->|포함| N33
 N34["L931 if"]
 N31 -->|포함| N34
 N35["L933 if"]
 N12 -->|포함| N35
 N36["L936 if"]
 M -->|포함| N36
 N37["L939 foreach"]
 N36 -->|포함| N37
 N38["L943 if"]
 N37 -->|포함| N38
 N39["L952 if"]
 N37 -->|포함| N39
 N40["L955 if"]
 M -->|포함| N40
 N41["L960 if"]
 M -->|포함| N41
 N42["L968 if"]
 M -->|포함| N42
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RedrawPointerOverlay` · L973–982

[Drilling.UI/Views/CManualInspectionMapControl.cs:973–982](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L973-L982)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L332-L332) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:965–965](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L965-L965) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1473–1473](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1473-L1473) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1480–1480](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1480-L1480) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1523–1523](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1523-L1523) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1557–1557](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1557-L1557) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1576–1576](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1576-L1576) | RedrawPointerOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1804–1804](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1804-L1804) | RedrawPointerOverlay | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 976 | _pointerOverlay.Open | unresolved | None |
| 977 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 978 | _hitByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, int>.TryGetValue(string, out int) |
| 979 | DrawHitOutline | candidate | OverloadResolutionFailure |
| 979 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 979 | _inspectionTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 981 | context.DrawRectangle | unresolved | None |
| 981 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 981 | new Pen | unresolved | None |
| 981 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointerOverlay.Open() |
| 976 | using-declaration | 정리할 자원을 선언합니다: using var context = _pointerOverlay.Open(); |
| 976 | variable-initializer | 변수의 초기값을 지정합니다: context = _pointerOverlay.Open() |
| 977 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 977 | local-declaration | 지역 변수를 선언합니다: var accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue); |
| 977 | variable-initializer | 변수의 초기값을 지정합니다: accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 978 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.TryGetValue(key, out var index) |
| 978 | if | 조건에 따라 분기합니다: if (_hoverKey is { } key && _hitByKey.TryGetValue(key, out var index)) |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawHitOutline(context, index, accent, _selected.Contains(key) &#124;&#124; _inspectionTargets.Contains(key), false) |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(key) |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionTargets.Contains(key) |
| 980 | if | 조건에 따라 분기합니다: if (_gesture && !_panning && _moved) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(CManualInspectionDrawing.Color("#223F83B5"), new Pen(accent, 1), new Rect(_start, _last)) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#223F83B5") |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, 1) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(_start, _last) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RedrawPointerOverlay"]
 N0["L978 if"]
 M -->|포함| N0
 N1["L980 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RedrawSelectionOverlay` · L984–993

[Drilling.UI/Views/CManualInspectionMapControl.cs:984–993](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L984-L993)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RedrawSelectionOverlay() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:331–331](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L331-L331) | RedrawSelectionOverlay | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:963–963](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L963-L963) | RedrawSelectionOverlay | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 986 | _selectionOverlay.Open | unresolved | None |
| 987 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 989 | _hitByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, int>.TryGetValue(string, out int) |
| 990 | DrawHitOutline | candidate | OverloadResolutionFailure |
| 991 | _hitByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, int>.TryGetValue(string, out int) |
| 992 | DrawHitOutline | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectionOverlay.Open() |
| 986 | using-declaration | 정리할 자원을 선언합니다: using var context = _selectionOverlay.Open(); |
| 986 | variable-initializer | 변수의 초기값을 지정합니다: context = _selectionOverlay.Open() |
| 987 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 987 | local-declaration | 지역 변수를 선언합니다: var accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue); |
| 987 | variable-initializer | 변수의 초기값을 지정합니다: accent = CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 988 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in _selected) |
| 989 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.TryGetValue(key, out var index) |
| 989 | if | 조건에 따라 분기합니다: if (_hitByKey.TryGetValue(key, out var index)) |
| 990 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawHitOutline(context, index, accent, true, false) |
| 991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitByKey.TryGetValue(focus, out var focusIndex) |
| 991 | if | 조건에 따라 분기합니다: if (_focusKey is { } focus && _hitByKey.TryGetValue(focus, out var focusIndex)) |
| 992 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawHitOutline(context, focusIndex, accent, true, true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RedrawSelectionOverlay"]
 N0["L988 foreach"]
 M -->|포함| N0
 N1["L989 if"]
 N0 -->|포함| N1
 N2["L991 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawHitOutline` · L995–1021

[Drilling.UI/Views/CManualInspectionMapControl.cs:995–1021](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L995-L1021)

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
| 1000 | Math.Min | candidate | OverloadResolutionFailure |
| 1001 | Math.Min | candidate | OverloadResolutionFailure |
| 1003 | Math.Min | candidate | OverloadResolutionFailure |
| 1004 | SelectionOutlineMetrics | candidate | OverloadResolutionFailure |
| 1005 | TileTextBrush | resolved | Brush Drilling.UI.Views.CManualInspectionMapControl.TileTextBrush(Brush) · Drilling.UI/Views/CManualInspectionMapControl.cs:1300 |
| 1005 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 1007 | new Pen | unresolved | None |
| 1007 | new Pen | unresolved | None |
| 1008 | new Pen | unresolved | None |
| 1011 | InsetPolygon | resolved | Point[] Drilling.UI.Views.CManualInspectionMapControl.InsetPolygon(Point[], double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1266 |
| 1011 | InsetPolygon | candidate | OverloadResolutionFailure |
| 1012 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1013 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1017 | Inset | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Inset(Rect, double) · Drilling.UI/Views/CManualInspectionMapControl.cs:1248 |
| 1017 | Inset | candidate | OverloadResolutionFailure |
| 1018 | context.DrawRectangle | unresolved | None |
| 1019 | context.DrawRectangle | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 997 | local-declaration | 지역 변수를 선언합니다: var hit = _hits[index]; |
| 997 | variable-initializer | 변수의 초기값을 지정합니다: hit = _hits[index] |
| 998 | local-declaration | 지역 변수를 선언합니다: var bounds = hit.Bounds; |
| 998 | variable-initializer | 변수의 초기값을 지정합니다: bounds = hit.Bounds |
| 999 | local-declaration | 지역 변수를 선언합니다: var polygon = _hitPolygons[index]; |
| 999 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _hitPolygons[index] |
| 1000 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(bounds.Width, bounds.Height) |
| 1000 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1000 | local-declaration | 지역 변수를 선언합니다: var size = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length); |
| 1000 | variable-initializer | 변수의 초기값을 지정합니다: size = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1001 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1002 | if | 조건에 따라 분기합니다: if (focus && size <= 12) |
| 1002 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.5, size * .04) |
| 1003 | local-declaration | 지역 변수를 선언합니다: var gap = Math.Min(1.5, size * .04); |
| 1003 | variable-initializer | 변수의 초기값을 지정합니다: gap = Math.Min(1.5, size * .04) |
| 1004 | assignment | 값을 대상에 대입합니다: var (inset, outer, inner) = SelectionOutlineMetrics(size, strong) |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectionOutlineMetrics(size, strong) |
| 1005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TileTextBrush(CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot)) |
| 1005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot) |
| 1005 | local-declaration | 지역 변수를 선언합니다: var brush = TileTextBrush(CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot)); |
| 1005 | variable-initializer | 변수의 초기값을 지정합니다: brush = TileTextBrush(CManualInspectionDrawing.PointBrush(this, hit.Point, _colorMode, _snapshot)) |
| 1006 | assignment | 값을 대상에 대입합니다: inset = 4.5 |
| 1006 | if | 조건에 따라 분기합니다: if (focus) |
| 1007 | assignment | 값을 대상에 대입합니다: DashStyle = DashStyles.Dot |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(brush, outer) |
| 1007 | conditional-expression | 조건에 따라 결과식을 선택합니다: focus ? new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } : new Pen(brush, outer) |
| 1007 | local-declaration | 지역 변수를 선언합니다: var pen = focus ? new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } : new Pen(brush, outer); |
| 1007 | variable-initializer | 변수의 초기값을 지정합니다: pen = focus ? new Pen(brush, 1.2) { DashStyle = DashStyles.Dot } : new Pen(brush, outer) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(accent, inner) |
| 1008 | conditional-expression | 조건에 따라 결과식을 선택합니다: focus ? null : new Pen(accent, inner) |
| 1008 | local-declaration | 지역 변수를 선언합니다: var accentPen = focus ? null : new Pen(accent, inner); |
| 1008 | variable-initializer | 변수의 초기값을 지정합니다: accentPen = focus ? null : new Pen(accent, inner) |
| 1009 | if | 조건에 따라 분기합니다: if (polygon is not null) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(InsetPolygon(polygon, gap / 2), inset) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsetPolygon(polygon, gap / 2) |
| 1011 | local-declaration | 지역 변수를 선언합니다: var outline = InsetPolygon(InsetPolygon(polygon, gap / 2), inset); |
| 1011 | variable-initializer | 변수의 초기값을 지정합니다: outline = InsetPolygon(InsetPolygon(polygon, gap / 2), inset) |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outline, null, pen) |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, outline, null, accentPen) |
| 1013 | if | 조건에 따라 분기합니다: if (accentPen is not null) |
| 1015 | else | 앞 조건이 거짓인 경로입니다: else |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(Inset(bounds, gap / 2), inset) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Inset(bounds, gap / 2) |
| 1017 | local-declaration | 지역 변수를 선언합니다: var outline = Inset(Inset(bounds, gap / 2), inset); |
| 1017 | variable-initializer | 변수의 초기값을 지정합니다: outline = Inset(Inset(bounds, gap / 2), inset) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, pen, outline) |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, accentPen, outline) |
| 1019 | if | 조건에 따라 분기합니다: if (accentPen is not null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawHitOutline"]
 N0["L1002 if"]
 M -->|포함| N0
 N1["L1006 if"]
 M -->|포함| N1
 N2["L1009 if"]
 M -->|포함| N2
 N3["L1013 if"]
 N2 -->|포함| N3
 N4["L1015 else"]
 N2 -->|포함| N4
 N5["L1019 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompactFrameTitle` · L1023–1025

[Drilling.UI/Views/CManualInspectionMapControl.cs:1023–1025](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1023-L1025)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:833–833](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L833-L833) | CompactFrameTitle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1023 | title .Replace("CELL ", "C", StringComparison.Ordinal) .Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1023 | title .Replace | resolved | string string.Replace(string, string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1023 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: title .Replace("CELL ", "C", StringComparison.Ordinal) |
| 1023 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: title .Replace("CELL ", "C", StringComparison.Ordinal) .Replace(" · ", "-", StringComparison.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawTileValues` · L1027–1058

[Drilling.UI/Views/CManualInspectionMapControl.cs:1027–1058](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1027-L1058)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:914–914](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L914-L914) | DrawTileValues | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1029 | MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1078 |
| 1044 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1065 |
| 1045 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1065 |
| 1047 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1047 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1048 | TileValueFontSize | candidate | OverloadResolutionFailure |
| 1050 | Math.Max | candidate | OverloadResolutionFailure |
| 1051 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1052 | Math.Max | candidate | OverloadResolutionFailure |
| 1052 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1053 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1053 | new Point | unresolved | None |
| 1054 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1055 | new Point | unresolved | None |
| 1056 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 1057 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1029 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatrixShotName(point) |
| 1029 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.ShotNo > 0 ? MatrixShotName(point) : "" |
| 1029 | local-declaration | 지역 변수를 선언합니다: var shot = point.ShotNo > 0 ? MatrixShotName(point) : ""; |
| 1029 | variable-initializer | 변수의 초기값을 지정합니다: shot = point.ShotNo > 0 ? MatrixShotName(point) : "" |
| 1030 | local-declaration | 지역 변수를 선언합니다: double? x; |
| 1031 | local-declaration | 지역 변수를 선언합니다: double? y; |
| 1032 | if | 조건에 따라 분기합니다: if (IsOffsetMode) |
| 1034 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1034 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1035 | assignment | 값을 대상에 대입합니다: x = hasValue ? point.BaseXUm : null |
| 1035 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 1036 | assignment | 값을 대상에 대입합니다: y = hasValue ? point.BaseYUm : null |
| 1036 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 1038 | else | 앞 조건이 거짓인 경로입니다: else |
| 1040 | assignment | 값을 대상에 대입합니다: x = point.MeasurementXUm |
| 1041 | assignment | 값을 대상에 대입합니다: y = point.MeasurementYUm |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(x, true) |
| 1044 | local-declaration | 지역 변수를 선언합니다: var xText = "X " + DisplayNumber(x, true); |
| 1044 | variable-initializer | 변수의 초기값을 지정합니다: xText = "X " + DisplayNumber(x, true) |
| 1045 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(y, true) |
| 1045 | local-declaration | 지역 변수를 선언합니다: var yText = "Y " + DisplayNumber(y, true); |
| 1045 | variable-initializer | 변수의 초기값을 지정합니다: yText = "Y " + DisplayNumber(y, true) |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)) |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(xText.Length, yText.Length) |
| 1047 | local-declaration | 지역 변수를 선언합니다: var textLength = Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)); |
| 1047 | variable-initializer | 변수의 초기값을 지정합니다: textLength = Math.Max(shot.Length, Math.Max(xText.Length, yText.Length)) |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TileValueFontSize(tile.Size, textLength) |
| 1048 | local-declaration | 지역 변수를 선언합니다: var font = TileValueFontSize(tile.Size, textLength); |
| 1048 | variable-initializer | 변수의 초기값을 지정합니다: font = TileValueFontSize(tile.Size, textLength) |
| 1049 | local-declaration | 지역 변수를 선언합니다: var lineHeight = font * 1.10; |
| 1049 | variable-initializer | 변수의 초기값을 지정합니다: lineHeight = font * 1.10 |
| 1050 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (tile.Height - lineHeight * 3) / 2) |
| 1050 | local-declaration | 지역 변수를 선언합니다: var top = tile.Top + Math.Max(1, (tile.Height - lineHeight * 3) / 2); |
| 1050 | variable-initializer | 변수의 초기값을 지정합니다: top = tile.Top + Math.Max(1, (tile.Height - lineHeight * 3) / 2) |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1.5, font * .25) |
| 1051 | local-declaration | 지역 변수를 선언합니다: var left = tile.Left + Math.Max(1.5, font * .25); |
| 1051 | variable-initializer | 변수의 초기값을 지정합니다: left = tile.Left + Math.Max(1.5, font * .25) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, tile.Width - Math.Max(3, font * .5)) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(3, font * .5) |
| 1052 | local-declaration | 지역 변수를 선언합니다: var width = Math.Max(1, tile.Width - Math.Max(3, font * .5)); |
| 1052 | variable-initializer | 변수의 초기값을 지정합니다: width = Math.Max(1, tile.Width - Math.Max(3, font * .5)) |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, shot, new Point(left, top), font, brush, true, width, singleLine: true) |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top) |
| 1054 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, xText, new Point(left, top + lineHeight), font, brush, emphasized, width, singleLine: true) |
| 1055 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top + lineHeight) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, yText, new Point(left, top + lineHeight * 2), font, brush, emphasized, width, singleLine: true) |
| 1057 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(left, top + lineHeight * 2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawTileValues"]
 N0["L1032 if"]
 M -->|포함| N0
 N1["L1038 else"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TileValueFontSize` · L1060–1061

[Drilling.UI/Views/CManualInspectionMapControl.cs:1060–1061](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1060-L1061)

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
| 1061 | Math.Clamp | candidate | OverloadResolutionFailure |
| 1061 | Math.Min | candidate | OverloadResolutionFailure |
| 1061 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1061 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(Math.Min((tile.Height - 2) / 3.6, (tile.Width - 3) / (Math.Max(9, textLength) * .55)), 5.5, 13) |
| 1061 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((tile.Height - 2) / 3.6, (tile.Width - 3) / (Math.Max(9, textLength) * .55)) |
| 1061 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(9, textLength) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOffsetMode` · L1063–1063

[Drilling.UI/Views/CManualInspectionMapControl.cs:1063–1063](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1063-L1063)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.IsOffsetMode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayNumber` · L1065–1073

[Drilling.UI/Views/CManualInspectionMapControl.cs:1065–1073](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1065-L1073)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1044–1044](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1044-L1044) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1045–1045](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1045-L1045) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1075–1075](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1075-L1075) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1075–1075](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1075-L1075) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1496–1496](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1496-L1496) | DisplayNumber | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1496–1496](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1496-L1496) | DisplayNumber | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1067 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 1072 | displayed.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1067 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(value) |
| 1067 | if | 조건에 따라 분기합니다: if (!CManualInspectionUiPoint.Finite(value)) |
| 1067 | return | 호출자에게 값 또는 제어를 반환합니다: return "—"; |
| 1068 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? value!.Value / 1000.0 : value!.Value |
| 1068 | local-declaration | 지역 변수를 선언합니다: var displayed = _displayValuesInMm ? value!.Value / 1000.0 : value!.Value; |
| 1068 | variable-initializer | 변수의 초기값을 지정합니다: displayed = _displayValuesInMm ? value!.Value / 1000.0 : value!.Value |
| 1069 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1069 | local-declaration | 지역 변수를 선언합니다: var format = _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000"; |
| 1069 | variable-initializer | 변수의 초기값을 지정합니다: format = _displayValuesInMm ? sign ? "+0.0000;-0.0000;0.0000" : "0.0000" : sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1070 | conditional-expression | 조건에 따라 결과식을 선택합니다: sign ? "+0.0000;-0.0000;0.0000" : "0.0000" |
| 1071 | conditional-expression | 조건에 따라 결과식을 선택합니다: sign ? "+0.000;-0.000;0.000" : "0.000" |
| 1072 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayed.ToString(format, CultureInfo.InvariantCulture) |
| 1072 | return | 호출자에게 값 또는 제어를 반환합니다: return displayed.ToString(format, CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DisplayNumber"]
 N0["L1067 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayPair` · L1075–1075

[Drilling.UI/Views/CManualInspectionMapControl.cs:1075–1075](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1075-L1075)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1490–1490](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1490-L1490) | DisplayPair | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1492–1492](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1492-L1492) | DisplayPair | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1075 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1065 |
| 1075 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1065 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1075 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(x, true) |
| 1075 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(y, true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayUnit` · L1076–1076

[Drilling.UI/Views/CManualInspectionMapControl.cs:1076–1076](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1076-L1076)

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
| 1076 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? "mm" : "µm" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MatrixShotName` · L1078–1090

[Drilling.UI/Views/CManualInspectionMapControl.cs:1078–1090](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1078-L1090)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1029–1029](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1029-L1029) | MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1094–1094](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1094-L1094) | MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L52-L52) | CManualInspectionMapControl.MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L69-L69) | CManualInspectionMapControl.MatrixShotName | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:178–178](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L178-L178) | CManualInspectionMapControl.MatrixShotName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1080 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1081 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1089 | row.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.Column) |
| 1080 | local-declaration | 지역 변수를 선언합니다: var column = Math.Max(0, point.Column) + 1; |
| 1080 | variable-initializer | 변수의 초기값을 지정합니다: column = Math.Max(0, point.Column) + 1 |
| 1081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.Row) |
| 1081 | local-declaration | 지역 변수를 선언합니다: var row = Math.Max(0, point.Row) + 1; |
| 1081 | variable-initializer | 변수의 초기값을 지정합니다: row = Math.Max(0, point.Row) + 1 |
| 1082 | local-declaration | 지역 변수를 선언합니다: var letters = ""; |
| 1082 | variable-initializer | 변수의 초기값을 지정합니다: letters = "" |
| 1083 | while | 조건을 먼저 확인하며 반복합니다: while (column > 0) |
| 1086 | assignment | 값을 대상에 대입합니다: letters = (char)('A' + column % 26) + letters |
| 1087 | assignment | 값을 대상에 대입합니다: column /= 26 |
| 1089 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ToString(CultureInfo.InvariantCulture) |
| 1089 | return | 호출자에게 값 또는 제어를 반환합니다: return letters + row.ToString(CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MatrixShotName"]
 N0["L1083 while"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PointDisplayIdentity` · L1092–1096

[Drilling.UI/Views/CManualInspectionMapControl.cs:1092–1096](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1092-L1096)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1487–1487](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1487-L1487) | PointDisplayIdentity | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1094 | MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1078 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1094 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatrixShotName(point) |
| 1094 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.ShotNo > 0 ? MatrixShotName(point) : "-" |
| 1094 | local-declaration | 지역 변수를 선언합니다: var shot = point.ShotNo > 0 ? MatrixShotName(point) : "-"; |
| 1094 | variable-initializer | 변수의 초기값을 지정합니다: shot = point.ShotNo > 0 ? MatrixShotName(point) : "-" |
| 1095 | return | 호출자에게 값 또는 제어를 반환합니다: return $"CELL {point.CellNo:00} / H{point.HeadNo:00} / {shot} / B{point.BeamNo}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCellLabels` · L1098–1140

[Drilling.UI/Views/CManualInspectionMapControl.cs:1098–1140](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1098-L1140)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:938–938](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L938-L938) | BuildCellLabels | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1100 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 1103 | _cellLabels.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Clear() |
| 1105 | _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>> System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>.GroupBy<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), int>(System.Func<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), int>) |
| 1105 | _cellHeaders.Select | resolved | System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)> System.Collections.Generic.IEnumerable<(int CellNo, Rect Header, Rect AllCells)>.Select<(int CellNo, Rect Header, Rect AllCells), ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>(System.Func<(int CellNo, Rect Header, Rect AllCells), int, ((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>) |
| 1107 | group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray | resolved | Rect[] System.Collections.Generic.IEnumerable<Rect>.ToArray<Rect>() |
| 1107 | group.Select(item => Screen(item.Frame.Bounds)).Where | resolved | System.Collections.Generic.IEnumerable<Rect> System.Collections.Generic.IEnumerable<Rect>.Where<Rect>(System.Func<Rect, bool>) |
| 1107 | group.Select | resolved | System.Collections.Generic.IEnumerable<Rect> System.Collections.Generic.IEnumerable<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame)>.Select<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), Rect>(System.Func<((int CellNo, Rect Header, Rect AllCells) Header, (Rect Bounds, Rect Grid, string Title, string Extents) Frame), Rect>) |
| 1107 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |
| 1107 | rect.IntersectsWith | unresolved | None |
| 1109 | displayed.Aggregate | candidate | OverloadResolutionFailure |
| 1110 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1112 | _cellHeaders.FindIndex | resolved | int System.Collections.Generic.List<(int CellNo, Rect Header, Rect AllCells)>.FindIndex(System.Predicate<(int CellNo, Rect Header, Rect AllCells)>) |
| 1113 | _overviewFrames[index].Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 1113 | _overviewFrames[index].Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 1116 | new Point | unresolved | None |
| 1120 | Math.Max | candidate | OverloadResolutionFailure |
| 1120 | Math.Min | candidate | OverloadResolutionFailure |
| 1120 | Math.Min | candidate | OverloadResolutionFailure |
| 1121 | Math.Min | candidate | OverloadResolutionFailure |
| 1121 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1124 | At | candidate | OverloadResolutionFailure |
| 1125 | viewport.Contains | unresolved | None |
| 1127 | ClipToViewport | candidate | OverloadResolutionFailure |
| 1129 | new | unresolved | None |
| 1129 | visibleShape.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 1129 | visibleShape.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 1130 | At | candidate | OverloadResolutionFailure |
| 1134 | InsideCell | resolved | bool InsideCell(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1132 |
| 1136 | At | candidate | OverloadResolutionFailure |
| 1138 | _cellLabels.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionMapControl.CellLabel>.Add(Drilling.UI.Views.CManualInspectionMapControl.CellLabel) |
| 1138 | new | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}") |
| 1100 | local-declaration | 지역 변수를 선언합니다: var key = FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}"); |
| 1100 | variable-initializer | 변수의 초기값을 지정합니다: key = FormattableString.Invariant($"{_layoutSignature}&#124;{_zoom:R}&#124;{_pan.X:R}&#124;{_pan.Y:R}&#124;{ActualWidth:R}&#124;{ActualHeight:R}") |
| 1101 | if | 조건에 따라 분기합니다: if (_cellLabelLayoutKey == key) |
| 1101 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1102 | assignment | 값을 대상에 대입합니다: _cellLabelLayoutKey = key |
| 1103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Clear() |
| 1104 | if | 조건에 따라 분기합니다: if (ActualWidth < 45 &#124;&#124; ActualHeight < 48) |
| 1104 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy(item => item.Header.CellNo) |
| 1105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])) |
| 1105 | foreach | 컬렉션 요소를 순회합니다: foreach (var group in _cellHeaders.Select((header, index) => (Header: header, Frame: _frames[index])).GroupBy(item => item.Header.CellNo)) |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray() |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)) |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(item => Screen(item.Frame.Bounds)) |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(item.Frame.Bounds) |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rect.IntersectsWith(viewport) |
| 1107 | local-declaration | 지역 변수를 선언합니다: var displayed = group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray(); |
| 1107 | variable-initializer | 변수의 초기값을 지정합니다: displayed = group.Select(item => Screen(item.Frame.Bounds)).Where(rect => rect.IntersectsWith(viewport)).ToArray() |
| 1108 | continue | 다음 반복으로 진행합니다: continue; |
| 1108 | if | 조건에 따라 분기합니다: if (displayed.Length == 0) |
| 1109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayed.Aggregate(Rect.Union) |
| 1109 | local-declaration | 지역 변수를 선언합니다: var frame = displayed.Aggregate(Rect.Union); |
| 1109 | variable-initializer | 변수의 초기값을 지정합니다: frame = displayed.Aggregate(Rect.Union) |
| 1110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key) |
| 1110 | local-declaration | 지역 변수를 선언합니다: var enabled = _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key)?.Enabled != false; |
| 1110 | variable-initializer | 변수의 초기값을 지정합니다: enabled = _snapshot.CellLayouts.FirstOrDefault(cell => cell.CellNo == group.Key)?.Enabled != false |
| 1111 | conditional-expression | 조건에 따라 결과식을 선택합니다: enabled ? "" : " · 미사용" |
| 1111 | local-declaration | 지역 변수를 선언합니다: var text = $"CELL {group.Key}" + (enabled ? "" : " · 미사용"); |
| 1111 | variable-initializer | 변수의 초기값을 지정합니다: text = $"CELL {group.Key}" + (enabled ? "" : " · 미사용") |
| 1112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.FindIndex(header => header.CellNo == group.Key) |
| 1112 | local-declaration | 지역 변수를 선언합니다: var index = _cellHeaders.FindIndex(header => header.CellNo == group.Key); |
| 1112 | variable-initializer | 변수의 초기값을 지정합니다: index = _cellHeaders.FindIndex(header => header.CellNo == group.Key) |
| 1113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[index].Select(Screen).ToArray() |
| 1113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewFrames[index].Select(Screen) |
| 1113 | conditional-expression | 조건에 따라 결과식을 선택합니다: _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null |
| 1113 | local-declaration | 지역 변수를 선언합니다: var polygon = _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null; |
| 1113 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _hasRecipeLayout ? _overviewFrames[index].Select(Screen).ToArray() : null |
| 1114 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length |
| 1114 | local-declaration | 지역 변수를 선언합니다: var edgeWidth = polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length; |
| 1114 | variable-initializer | 변수의 초기값을 지정합니다: edgeWidth = polygon is null ? frame.Width : (polygon[1] - polygon[0]).Length |
| 1115 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length |
| 1115 | local-declaration | 지역 변수를 선언합니다: var edgeHeight = polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length; |
| 1115 | variable-initializer | 변수의 초기값을 지정합니다: edgeHeight = polygon is null ? frame.Height : (polygon[3] - polygon[0]).Length |
| 1116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) |
| 1116 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16 |
| 1116 | local-declaration | 지역 변수를 선언합니다: var center = polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16; |
| 1116 | variable-initializer | 변수의 초기값을 지정합니다: center = polygon is null ? new Point(frame.Left + frame.Width / 2, frame.Top + frame.Height * .16) : polygon[0] + (polygon[1] - polygon[0]) * .5 + (polygon[3] - polygon[0]) * .16 |
| 1120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))) |
| 1120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18))) |
| 1120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)) |
| 1120 | local-declaration | 지역 변수를 선언합니다: var font = Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))); |
| 1120 | variable-initializer | 변수의 초기값을 지정합니다: font = Math.Max(.05, Math.Min(22, Math.Min(14 * _zoom, Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18)))) |
| 1121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(edgeWidth * .82 / Math.Max(1, text.Length * .7), edgeHeight * .18) |
| 1121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, text.Length * .7) |
| 1124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1124 | local-declaration | 지역 변수를 선언합니다: var bounds = At(font); |
| 1124 | variable-initializer | 변수의 초기값을 지정합니다: bounds = At(font) |
| 1125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewport.Contains(bounds) |
| 1125 | if | 조건에 따라 분기합니다: if (!viewport.Contains(bounds)) |
| 1127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport) |
| 1127 | local-declaration | 지역 변수를 선언합니다: var visibleShape = ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport); |
| 1127 | variable-initializer | 변수의 초기값을 지정합니다: visibleShape = ClipToViewport(polygon ?? [frame.TopLeft, frame.TopRight, frame.BottomRight, frame.BottomLeft], viewport) |
| 1128 | continue | 다음 반복으로 진행합니다: continue; |
| 1128 | if | 조건에 따라 분기합니다: if (visibleShape.Count < 3) |
| 1129 | assignment | 값을 대상에 대입합니다: center = new(visibleShape.Average(at => at.X), visibleShape.Average(at => at.Y)) |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(visibleShape.Average(at => at.X), visibleShape.Average(at => at.Y)) |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visibleShape.Average(at => at.X) |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visibleShape.Average(at => at.Y) |
| 1130 | assignment | 값을 대상에 대입합니다: bounds = At(font) |
| 1130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InsideCell(bounds) |
| 1134 | variable-initializer | 변수의 초기값을 지정합니다: attempt = 0 |
| 1134 | for | 초기화·조건·증감이 있는 반복입니다: for (var attempt = 0; attempt < 24 && !InsideCell(bounds); attempt++) |
| 1136 | assignment | 값을 대상에 대입합니다: font *= .8 |
| 1136 | assignment | 값을 대상에 대입합니다: bounds = At(font) |
| 1136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(font) |
| 1138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels.Add(new(group.Key, bounds, text, enabled, font, polygon)) |
| 1138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(group.Key, bounds, text, enabled, font, polygon) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCellLabels"]
 N0["L1101 if"]
 M -->|포함| N0
 N1["L1104 if"]
 M -->|포함| N1
 N2["L1105 foreach"]
 M -->|포함| N2
 N3["L1108 if"]
 N2 -->|포함| N3
 N4["L1125 if"]
 N2 -->|포함| N4
 N5["L1128 if"]
 N4 -->|포함| N5
 N6["L1134 for"]
 N2 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `At` · L1122–1123

[Drilling.UI/Views/CManualInspectionMapControl.cs:1122–1123](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1122-L1123)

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
| 1122 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(center.X - size * (text.Length * .7 + .32) / 2, center.Y - size * .72, size * (text.Length * .7 + .32), size * 1.44) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `InsideCell` · L1132–1133

[Drilling.UI/Views/CManualInspectionMapControl.cs:1132–1133](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1132-L1133)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1134–1134](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1134-L1134) | InsideCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1132 | viewport.Contains | unresolved | None |
| 1132 | frame.Contains | unresolved | None |
| 1133 | new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All | resolved | bool System.Collections.Generic.IEnumerable<>.All<>(System.Func<, bool>) |
| 1133 | ContainsPolygon | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewport.Contains(rect) |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Contains(rect) |
| 1132 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? frame.Contains(rect) : new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All(at => ContainsPolygon(polygon, at)) |
| 1133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { rect.TopLeft, rect.TopRight, rect.BottomRight, rect.BottomLeft }.All(at => ContainsPolygon(polygon, at)) |
| 1133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, at) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClipToViewport` · L1142–1164

[Drilling.UI/Views/CManualInspectionMapControl.cs:1142–1164](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1142-L1164)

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
| 1160 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1144 |
| 1160 | AtX | candidate | OverloadResolutionFailure |
| 1161 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1144 |
| 1161 | AtX | candidate | OverloadResolutionFailure |
| 1162 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1144 |
| 1162 | AtY | candidate | OverloadResolutionFailure |
| 1163 | Clip | resolved | System.Collections.Generic.List<Point> Clip(System.Collections.Generic.IReadOnlyList<Point>, System.Func<Point, bool>, System.Func<Point, Point, Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:1144 |
| 1163 | AtY | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)) |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtX(a, b, viewport.Left) |
| 1160 | local-declaration | 지역 변수를 선언합니다: var clipped = Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)); |
| 1160 | variable-initializer | 변수의 초기값을 지정합니다: clipped = Clip(polygon, p => p.X >= viewport.Left, (a, b) => AtX(a, b, viewport.Left)) |
| 1161 | assignment | 값을 대상에 대입합니다: clipped = Clip(clipped, p => p.X <= viewport.Right, (a, b) => AtX(a, b, viewport.Right)) |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.X <= viewport.Right, (a, b) => AtX(a, b, viewport.Right)) |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtX(a, b, viewport.Right) |
| 1162 | assignment | 값을 대상에 대입합니다: clipped = Clip(clipped, p => p.Y >= viewport.Top, (a, b) => AtY(a, b, viewport.Top)) |
| 1162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.Y >= viewport.Top, (a, b) => AtY(a, b, viewport.Top)) |
| 1162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtY(a, b, viewport.Top) |
| 1163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clip(clipped, p => p.Y <= viewport.Bottom, (a, b) => AtY(a, b, viewport.Bottom)) |
| 1163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AtY(a, b, viewport.Bottom) |
| 1163 | return | 호출자에게 값 또는 제어를 반환합니다: return Clip(clipped, p => p.Y <= viewport.Bottom, (a, b) => AtY(a, b, viewport.Bottom)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Clip` · L1144–1157

[Drilling.UI/Views/CManualInspectionMapControl.cs:1144–1157](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1144-L1157)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1160–1160](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1160-L1160) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1161–1161](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1161-L1161) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1162–1162](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1162-L1162) | Clip | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1163–1163](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1163-L1163) | Clip | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1146 | new List<Point> | resolved | System.Collections.Generic.List<Point>.List() |
| 1151 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1152 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1152 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1152 | crossing | resolved · 동적 구현 선택 가능 | Point System.Func<Point, Point, Point>.Invoke(Point, Point) |
| 1152 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1153 | inside | resolved · 동적 구현 선택 가능 | bool System.Func<Point, bool>.Invoke(Point) |
| 1153 | output.Add | resolved | void System.Collections.Generic.List<Point>.Add(Point) |
| 1153 | crossing | resolved · 동적 구현 선택 가능 | Point System.Func<Point, Point, Point>.Invoke(Point, Point) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Point>() |
| 1146 | local-declaration | 지역 변수를 선언합니다: var output = new List<Point>(); |
| 1146 | variable-initializer | 변수의 초기값을 지정합니다: output = new List<Point>() |
| 1147 | if | 조건에 따라 분기합니다: if (input.Count == 0) |
| 1147 | return | 호출자에게 값 또는 제어를 반환합니다: return output; |
| 1148 | local-declaration | 지역 변수를 선언합니다: var previous = input[^1]; |
| 1148 | variable-initializer | 변수의 초기값을 지정합니다: previous = input[^1] |
| 1149 | foreach | 컬렉션 요소를 순회합니다: foreach (var current in input) |
| 1151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(current) |
| 1151 | if | 조건에 따라 분기합니다: if (inside(current)) |
| 1152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(previous) |
| 1152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(crossing(previous, current)) |
| 1152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: crossing(previous, current) |
| 1152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(current) |
| 1152 | if | 조건에 따라 분기합니다: if (!inside(previous)) |
| 1153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inside(previous) |
| 1153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Add(crossing(previous, current)) |
| 1153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: crossing(previous, current) |
| 1153 | else | 앞 조건이 거짓인 경로입니다: else |
| 1153 | if | 조건에 따라 분기합니다: if (inside(previous)) |
| 1154 | assignment | 값을 대상에 대입합니다: previous = current |
| 1156 | return | 호출자에게 값 또는 제어를 반환합니다: return output; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Clip"]
 N0["L1147 if"]
 M -->|포함| N0
 N1["L1149 foreach"]
 M -->|포함| N1
 N2["L1151 if"]
 N1 -->|포함| N2
 N3["L1152 if"]
 N2 -->|포함| N3
 N4["L1153 else"]
 N2 -->|포함| N4
 N5["L1153 if"]
 N2 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AtX` · L1158–1158

[Drilling.UI/Views/CManualInspectionMapControl.cs:1158–1158](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1158-L1158)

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
| 1158 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(x, a.Y + (b.Y - a.Y) * (x - a.X) / (b.X - a.X)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AtY` · L1159–1159

[Drilling.UI/Views/CManualInspectionMapControl.cs:1159–1159](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1159-L1159)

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
| 1159 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(a.X + (b.X - a.X) * (y - a.Y) / (b.Y - a.Y), y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateMeasurementBlink` · L1166–1187

[Drilling.UI/Views/CManualInspectionMapControl.cs:1166–1187](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1166-L1187)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L216-L216) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L217-L217) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:312–312](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L312-L312) | UpdateMeasurementBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1192–1192](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1192-L1192) | UpdateMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1170 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1170 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 1170 | _snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1172 | keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1172 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1172 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1172 | _pointByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1173 | disabledCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1174 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 1175 | _measurementBlinkKeys.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1179 | _measurementBlinkTimer.Stop | unresolved | None |
| 1185 | _measurementBlinkTimer.Start | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1168 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1168 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<string> keys = _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : []; |
| 1168 | variable-initializer | 변수의 초기값을 지정합니다: keys = _snapshot.ActiveMeasurementPointKeys.Count > 0 ? _snapshot.ActiveMeasurementPointKeys : _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1169 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.ActiveMeasurementPointKey is { } active ? [active] : [] |
| 1170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo) |
| 1170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled) |
| 1170 | local-declaration | 지역 변수를 선언합니다: var disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet(); |
| 1170 | variable-initializer | 변수의 초기값을 지정합니다: disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1171 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(StringComp |
| 1171 | local-declaration | 지역 변수를 선언합니다: var next = _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet |
| 1171 | variable-initializer | 변수의 초기값을 지정합니다: next = _snapshot.IsBusy && _snapshot.IsMeasurementInProgress ? keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(Str |
| 1172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.TryGetValue(key, out var point) |
| 1172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) |
| 1172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(key => _visibleKeys.Contains(key) && _pointByKey.TryGetValue(key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) .ToHashSet(StringComparer.Ordinal) |
| 1173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: disabledCells.Contains(point.CellNo) |
| 1174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.SetEquals(next) |
| 1175 | local-declaration | 지역 변수를 선언합니다: var changed = !_measurementBlinkKeys.SetEquals(next); |
| 1175 | variable-initializer | 변수의 초기값을 지정합니다: changed = !_measurementBlinkKeys.SetEquals(next) |
| 1176 | assignment | 값을 대상에 대입합니다: _measurementBlinkKeys = next |
| 1177 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; next.Count == 0) |
| 1179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Stop() |
| 1180 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = false |
| 1182 | else | 앞 조건이 거짓인 경로입니다: else |
| 1184 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = true |
| 1184 | if | 조건에 따라 분기합니다: if (changed &#124;&#124; !_measurementBlinkTimer.IsEnabled) |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkTimer.Start() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateMeasurementBlink"]
 N0["L1177 if"]
 M -->|포함| N0
 N1["L1182 else"]
 N0 -->|포함| N1
 N2["L1184 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AdvanceMeasurementBlink` · L1189–1195

[Drilling.UI/Views/CManualInspectionMapControl.cs:1189–1195](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1189-L1195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceMeasurementBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L196-L196) | AdvanceMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1192 | UpdateMeasurementBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdateMeasurementBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1166 |
| 1194 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1191 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; !_snapshot.IsBusy &#124;&#124; !_snapshot.IsMeasurementInProgress &#124;&#124; _measurementBlinkKeys.Count == 0) |
| 1192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMeasurementBlink() |
| 1192 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1193 | assignment | 값을 대상에 대입합니다: _measurementBlinkVisible = !_measurementBlinkVisible |
| 1194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AdvanceMeasurementBlink"]
 N0["L1191 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LocatePoint` · L1198–1205

[Drilling.UI/Views/CManualInspectionMapControl.cs:1198–1205](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1198-L1205)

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
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L77-L77) | map.LocatePoint | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L80-L80) | map.LocatePoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1200 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1200 | _pointByKey.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.ContainsKey(string) |
| 1201 | RevealPoint | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1778 |
| 1201 | Focus | unresolved | None |
| 1203 | _locationBlinkTimer.Start | unresolved | None |
| 1204 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.ContainsKey(key) |
| 1200 | if | 조건에 따라 분기합니다: if (!_visibleKeys.Contains(key) &#124;&#124; !_pointByKey.ContainsKey(key) &#124;&#124; _snapshot.CurrentPositionPointKey!=key) |
| 1200 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RevealPoint(key) |
| 1201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1202 | assignment | 값을 대상에 대입합니다: _locatedPointKey=key |
| 1202 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=true |
| 1202 | assignment | 값을 대상에 대입합니다: _locationBlinkTicks=8 |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _locationBlinkTimer.Start() |
| 1203 | if | 조건에 따라 분기합니다: if (IsLoaded && IsVisible) |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1204 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LocatePoint"]
 N0["L1200 if"]
 M -->|포함| N0
 N1["L1203 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearLocationBlink` · L1207–1211

[Drilling.UI/Views/CManualInspectionMapControl.cs:1207–1211](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1207-L1211)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L217-L217) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:222–222](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L222-L222) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:239–239](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L239-L239) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:306–306](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L306-L306) | ClearLocationBlink | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1216–1216](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1216-L1216) | ClearLocationBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1209 | _locationBlinkTimer.Stop | unresolved | None |
| 1210 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1209 | assignment | 값을 대상에 대입합니다: _locatedPointKey=null |
| 1209 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=false |
| 1209 | assignment | 값을 대상에 대입합니다: _locationBlinkTicks=0 |
| 1209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _locationBlinkTimer.Stop() |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AdvanceLocationBlink` · L1213–1218

[Drilling.UI/Views/CManualInspectionMapControl.cs:1213–1218](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1213-L1218)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.AdvanceLocationBlink() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L199-L199) | AdvanceLocationBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1216 | ClearLocationBlink | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ClearLocationBlink() · Drilling.UI/Views/CManualInspectionMapControl.cs:1207 |
| 1217 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1215 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible &#124;&#124; _locatedPointKey is null &#124;&#124; --_locationBlinkTicks<=0) |
| 1216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLocationBlink() |
| 1216 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1217 | assignment | 값을 대상에 대입합니다: _locationBlinkVisible=!_locationBlinkVisible |
| 1217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AdvanceLocationBlink"]
 N0["L1215 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawMeasurementBlink` · L1220–1244

[Drilling.UI/Views/CManualInspectionMapControl.cs:1220–1244](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1220-L1244)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:962–962](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L962-L962) | DrawMeasurementBlink | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1225 | _measurementBlinkKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1227 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |
| 1228 | bounds.IntersectsWith | unresolved | None |
| 1229 | _overviewPolygons.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Point[]>.TryGetValue(string, out Point[]) |
| 1229 | shape.Select(Screen).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 1229 | shape.Select | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Select<Point, Point>(System.Func<Point, Point>) |
| 1231 | Math.Min | candidate | OverloadResolutionFailure |
| 1232 | Math.Min | candidate | OverloadResolutionFailure |
| 1233 | new Pen | unresolved | None |
| 1233 | Math.Min | candidate | OverloadResolutionFailure |
| 1234 | new Pen | unresolved | None |
| 1234 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1234 | Math.Min | candidate | OverloadResolutionFailure |
| 1236 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1236 | DrawPolygon | candidate | OverloadResolutionFailure |
| 1238 | context.DrawRectangle | unresolved | None |
| 1238 | context.DrawRectangle | unresolved | None |
| 1239 | new Point | unresolved | None |
| 1240 | Math.Min | candidate | OverloadResolutionFailure |
| 1241 | context.DrawLine | unresolved | None |
| 1241 | new Vector | unresolved | None |
| 1241 | new Vector | unresolved | None |
| 1242 | context.DrawLine | unresolved | None |
| 1242 | new Vector | unresolved | None |
| 1242 | new Vector | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1222 | if | 조건에 따라 분기합니다: if (!_measurementBlinkVisible && !_locationBlinkVisible) |
| 1222 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1223 | foreach | 컬렉션 요소를 순회합니다: foreach (var slot in _slots) |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _measurementBlinkKeys.Contains(slot.Point.Key) |
| 1225 | local-declaration | 지역 변수를 선언합니다: var measuring=_measurementBlinkVisible && _measurementBlinkKeys.Contains(slot.Point.Key); |
| 1225 | variable-initializer | 변수의 초기값을 지정합니다: measuring=_measurementBlinkVisible && _measurementBlinkKeys.Contains(slot.Point.Key) |
| 1226 | continue | 다음 반복으로 진행합니다: continue; |
| 1226 | if | 조건에 따라 분기합니다: if (!measuring && !(_locationBlinkVisible && slot.Point.Key==_locatedPointKey)) |
| 1227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 1227 | local-declaration | 지역 변수를 선언합니다: var bounds = Screen(slot.Bounds); |
| 1227 | variable-initializer | 변수의 초기값을 지정합니다: bounds = Screen(slot.Bounds) |
| 1228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.IntersectsWith(viewport) |
| 1228 | continue | 다음 반복으로 진행합니다: continue; |
| 1228 | if | 조건에 따라 분기합니다: if (!bounds.IntersectsWith(viewport)) |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shape.Select(Screen).ToArray() |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shape.Select(Screen) |
| 1229 | conditional-expression | 조건에 따라 결과식을 선택합니다: _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null |
| 1229 | local-declaration | 지역 변수를 선언합니다: var polygon = _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null; |
| 1229 | variable-initializer | 변수의 초기값을 지정합니다: polygon = _overviewPolygons.TryGetValue(slot.Point.Key, out var shape) ? shape.Select(Screen).ToArray() : null |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(bounds.Width, bounds.Height) |
| 1231 | conditional-expression | 조건에 따라 결과식을 선택합니다: polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1231 | local-declaration | 지역 변수를 선언합니다: var extent = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length); |
| 1231 | variable-initializer | 변수의 초기값을 지정합니다: extent = polygon is null ? Math.Min(bounds.Width, bounds.Height) : Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min((polygon[1] - polygon[0]).Length, (polygon[3] - polygon[0]).Length) |
| 1233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(Brushes.Black, Math.Min(4, extent * .12)) |
| 1233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(4, extent * .12) |
| 1233 | local-declaration | 지역 변수를 선언합니다: var dark = new Pen(Brushes.Black, Math.Min(4, extent * .12)); |
| 1233 | variable-initializer | 변수의 초기값을 지정합니다: dark = new Pen(Brushes.Black, Math.Min(4, extent * .12)) |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)) |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5") |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(2, extent * .06) |
| 1234 | conditional-expression | 조건에 따라 결과식을 선택합니다: measuring?"#FFFFD54F":"#FF27C9D5" |
| 1234 | local-declaration | 지역 변수를 선언합니다: var bright = new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)); |
| 1234 | variable-initializer | 변수의 초기값을 지정합니다: bright = new Pen(CManualInspectionDrawing.Color(measuring?"#FFFFD54F":"#FF27C9D5"), Math.Min(2, extent * .06)) |
| 1235 | if | 조건에 따라 분기합니다: if (polygon is not null) |
| 1236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, polygon, null, dark) |
| 1236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPolygon(context, polygon, null, bright) |
| 1237 | else | 앞 조건이 거짓인 경로입니다: else |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, dark, bounds) |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, bright, bounds) |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2) |
| 1239 | local-declaration | 지역 변수를 선언합니다: var centre = new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2); |
| 1239 | variable-initializer | 변수의 초기값을 지정합니다: centre = new Point(bounds.Left + bounds.Width / 2, bounds.Top + bounds.Height / 2) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(12, extent * .15) |
| 1240 | local-declaration | 지역 변수를 선언합니다: var length = Math.Min(12, extent * .15); |
| 1240 | variable-initializer | 변수의 초기값을 지정합니다: length = Math.Min(12, extent * .15) |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(bright, centre - new Vector(length, 0), centre + new Vector(length, 0)) |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(length, 0) |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(length, 0) |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(bright, centre - new Vector(0, length), centre + new Vector(0, length)) |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, length) |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, length) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawMeasurementBlink"]
 N0["L1222 if"]
 M -->|포함| N0
 N1["L1223 foreach"]
 M -->|포함| N1
 N2["L1226 if"]
 N1 -->|포함| N2
 N3["L1228 if"]
 N1 -->|포함| N3
 N4["L1235 if"]
 N1 -->|포함| N4
 N5["L1237 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Screen` · L1246–1246

[Drilling.UI/Views/CManualInspectionMapControl.cs:1246–1246](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1246-L1246)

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
| 1246 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.X * _zoom + _pan.X, point.Y * _zoom + _pan.Y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Screen` · L1247–1247

[Drilling.UI/Views/CManualInspectionMapControl.cs:1247–1247](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1247-L1247)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:802–802](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L802-L802) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:806–806](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L806-L806) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:826–826](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L826-L826) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:845–845](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L845-L845) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1107–1107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1107-L1107) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1227–1227](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1227-L1227) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1340–1340](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1340-L1340) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1365–1365](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1365-L1365) | Screen | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1783–1783](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1783-L1783) | Screen | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1247 | new | unresolved | None |
| 1247 | Screen | candidate | OverloadResolutionFailure |
| 1247 | new Size | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Screen(rect.TopLeft), new Size(rect.Width * _zoom, rect.Height * _zoom)) |
| 1247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(rect.TopLeft) |
| 1247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(rect.Width * _zoom, rect.Height * _zoom) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Inset` · L1248–1252

[Drilling.UI/Views/CManualInspectionMapControl.cs:1248–1252](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1248-L1252)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:880–880](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L880-L880) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:909–909](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L909-L909) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:909–909](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L909-L909) | Inset | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1017–1017](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1017-L1017) | Inset | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1250 | Math.Min | candidate | OverloadResolutionFailure |
| 1250 | Math.Max | candidate | OverloadResolutionFailure |
| 1250 | Math.Min | candidate | OverloadResolutionFailure |
| 1251 | new Rect | unresolved | None |
| 1251 | Math.Max | candidate | OverloadResolutionFailure |
| 1251 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)) |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1) |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(rect.Width, rect.Height) |
| 1250 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)); |
| 1250 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(value, Math.Max(0, Math.Min(rect.Width, rect.Height) / 2 - .1)) |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(rect.Left + inset, rect.Top + inset, Math.Max(.1, rect.Width - inset * 2), Math.Max(.1, rect.Height - inset * 2)) |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, rect.Width - inset * 2) |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.1, rect.Height - inset * 2) |
| 1251 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(rect.Left + inset, rect.Top + inset, Math.Max(.1, rect.Width - inset * 2), Math.Max(.1, rect.Height - inset * 2)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectionOutlineMetrics` · L1254–1265

[Drilling.UI/Views/CManualInspectionMapControl.cs:1254–1265](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1254-L1265)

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
| 1257 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1257 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1259 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1259 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1260 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1260 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1262 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1262 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1263 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1263 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.4, Math.Max(.05, minimum * .18)) |
| 1257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.05, minimum * .18) |
| 1257 | local-declaration | 지역 변수를 선언합니다: var inset = Math.Min(1.4, Math.Max(.05, minimum * .18)); |
| 1257 | variable-initializer | 변수의 초기값을 지정합니다: inset = Math.Min(1.4, Math.Max(.05, minimum * .18)) |
| 1258 | conditional-expression | 조건에 따라 결과식을 선택합니다: strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1258 | local-declaration | 지역 변수를 선언합니다: var outer = strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)); |
| 1258 | variable-initializer | 변수의 초기값을 지정합니다: outer = strongOutline ? Math.Min(3.8, Math.Max(.7, minimum * .62)) : Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(3.8, Math.Max(.7, minimum * .62)) |
| 1259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.7, minimum * .62) |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(2.2, Math.Max(.6, minimum * .42)) |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.6, minimum * .42) |
| 1261 | conditional-expression | 조건에 따라 결과식을 선택합니다: strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1261 | local-declaration | 지역 변수를 선언합니다: var accent = strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)); |
| 1261 | variable-initializer | 변수의 초기값을 지정합니다: accent = strongOutline ? Math.Min(1.8, Math.Max(.55, minimum * .3)) : Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1.8, Math.Max(.55, minimum * .3)) |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.55, minimum * .3) |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(1, Math.Max(.45, minimum * .22)) |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.45, minimum * .22) |
| 1264 | return | 호출자에게 값 또는 제어를 반환합니다: return (inset, outer, accent); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InsetPolygon` · L1266–1273

[Drilling.UI/Views/CManualInspectionMapControl.cs:1266–1273](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1266-L1273)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:886–886](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L886-L886) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:892–892](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L892-L892) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:906–906](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L906-L906) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:907–907](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L907-L907) | InsetPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1011–1011](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1011-L1011) | InsetPolygon | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1269 | Math.Min | candidate | OverloadResolutionFailure |
| 1269 | Math.Max | candidate | OverloadResolutionFailure |
| 1269 | Math.Max | candidate | OverloadResolutionFailure |
| 1270 | Math.Min | candidate | OverloadResolutionFailure |
| 1270 | Math.Max | candidate | OverloadResolutionFailure |
| 1270 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1268 | local-declaration | 지역 변수를 선언합니다: var a = polygon[0]; |
| 1268 | local-declaration | 지역 변수를 선언합니다: var u = polygon[1] - a; |
| 1268 | local-declaration | 지역 변수를 선언합니다: var v = polygon[3] - a; |
| 1268 | variable-initializer | 변수의 초기값을 지정합니다: a = polygon[0] |
| 1268 | variable-initializer | 변수의 초기값을 지정합니다: u = polygon[1] - a |
| 1268 | variable-initializer | 변수의 초기값을 지정합니다: v = polygon[3] - a |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))) |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, inset / Math.Max(.000001, u.Length)) |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, u.Length) |
| 1269 | local-declaration | 지역 변수를 선언합니다: var du = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))); |
| 1269 | variable-initializer | 변수의 초기값을 지정합니다: du = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, u.Length))) |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))) |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, inset / Math.Max(.000001, v.Length)) |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(.000001, v.Length) |
| 1270 | local-declaration | 지역 변수를 선언합니다: var dv = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))); |
| 1270 | variable-initializer | 변수의 초기값을 지정합니다: dv = Math.Min(.49, Math.Max(0, inset / Math.Max(.000001, v.Length))) |
| 1271 | return | 호출자에게 값 또는 제어를 반환합니다: return [a + u * du + v * dv, a + u * (1 - du) + v * dv, a + u * (1 - du) + v * (1 - dv), a + u * du + v * (1 - dv)]; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PolygonGeometry` · L1274–1280

[Drilling.UI/Views/CManualInspectionMapControl.cs:1274–1280](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1274-L1280)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:863–863](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L863-L863) | PolygonGeometry | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:943–943](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L943-L943) | PolygonGeometry | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1285–1285](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1285-L1285) | PolygonGeometry | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1276 | new StreamGeometry | unresolved | None |
| 1277 | geometry.Open | unresolved | None |
| 1278 | drawing.BeginFigure | unresolved | None |
| 1278 | drawing.LineTo | unresolved | None |
| 1279 | geometry.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 1276 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 1276 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 1277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 1277 | variable-initializer | 변수의 초기값을 지정합니다: drawing = geometry.Open() |
| 1277 | using | 자원 사용과 정리 범위를 지정합니다: using (var drawing = geometry.Open()) |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.BeginFigure(polygon[0], true, true) |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(polygon[i], true, false) |
| 1278 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 1; i < polygon.Length; i++) |
| 1278 | variable-initializer | 변수의 초기값을 지정합니다: i = 1 |
| 1279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 1279 | return | 호출자에게 값 또는 제어를 반환합니다: return geometry; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PolygonGeometry"]
 N0["L1277 using"]
 M -->|포함| N0
 N1["L1278 for"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawPolygon` · L1281–1286

[Drilling.UI/Views/CManualInspectionMapControl.cs:1281–1286](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1281-L1286)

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
| 1283 | AxisAligned | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.AxisAligned(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1287 |
| 1284 | context.DrawRectangle | unresolved | None |
| 1284 | Bounds | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Bounds(System.Collections.Generic.IEnumerable<Point>) · Drilling.UI/Views/CManualInspectionMapControl.cs:784 |
| 1285 | context.DrawGeometry | unresolved | None |
| 1285 | PolygonGeometry | resolved | StreamGeometry Drilling.UI.Views.CManualInspectionMapControl.PolygonGeometry(Point[]) · Drilling.UI/Views/CManualInspectionMapControl.cs:1274 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisAligned(polygon) |
| 1283 | if | 조건에 따라 분기합니다: if (AxisAligned(polygon)) |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(fill, outline, Bounds(polygon)) |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds(polygon) |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(fill, outline, PolygonGeometry(polygon)) |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PolygonGeometry(polygon) |
| 1285 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawPolygon"]
 N0["L1283 if"]
 M -->|포함| N0
 N1["L1285 else"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisAligned` · L1287–1288

[Drilling.UI/Views/CManualInspectionMapControl.cs:1287–1288](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1287-L1288)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:850–850](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L850-L850) | AxisAligned | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1283–1283](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1283-L1283) | AxisAligned | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1287 | Math.Abs | candidate | OverloadResolutionFailure |
| 1287 | Math.Abs | candidate | OverloadResolutionFailure |
| 1288 | Math.Abs | candidate | OverloadResolutionFailure |
| 1288 | Math.Abs | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].Y - polygon[1].Y) |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].X - polygon[3].X) |
| 1288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].X - polygon[1].X) |
| 1288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[0].Y - polygon[3].Y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ContainsPolygon` · L1289–1299

[Drilling.UI/Views/CManualInspectionMapControl.cs:1289–1299](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1289-L1299)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1329–1329](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1329-L1329) | ContainsPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1339–1339](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1339-L1339) | ContainsPolygon | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1357–1357](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1357-L1357) | ContainsPolygon | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1291 | local-declaration | 지역 변수를 선언합니다: var positive = false; |
| 1291 | local-declaration | 지역 변수를 선언합니다: var negative = false; |
| 1291 | variable-initializer | 변수의 초기값을 지정합니다: positive = false |
| 1291 | variable-initializer | 변수의 초기값을 지정합니다: negative = false |
| 1292 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 1292 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < polygon.Length; i++) |
| 1294 | local-declaration | 지역 변수를 선언합니다: var a = polygon[i]; |
| 1294 | local-declaration | 지역 변수를 선언합니다: var b = polygon[(i + 1) % polygon.Length]; |
| 1294 | variable-initializer | 변수의 초기값을 지정합니다: a = polygon[i] |
| 1294 | variable-initializer | 변수의 초기값을 지정합니다: b = polygon[(i + 1) % polygon.Length] |
| 1295 | local-declaration | 지역 변수를 선언합니다: var cross = (b.X - a.X) * (at.Y - a.Y) - (b.Y - a.Y) * (at.X - a.X); |
| 1295 | variable-initializer | 변수의 초기값을 지정합니다: cross = (b.X - a.X) * (at.Y - a.Y) - (b.Y - a.Y) * (at.X - a.X) |
| 1296 | assignment | 값을 대상에 대입합니다: positive &#124;= cross > .000001 |
| 1296 | assignment | 값을 대상에 대입합니다: negative &#124;= cross < -.000001 |
| 1298 | return | 호출자에게 값 또는 제어를 반환합니다: return !(positive && negative); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ContainsPolygon"]
 N0["L1292 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TileTextBrush` · L1300–1306

[Drilling.UI/Views/CManualInspectionMapControl.cs:1300–1306](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1300-L1306)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:860–860](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L860-L860) | TileTextBrush | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1005–1005](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1005-L1005) | TileTextBrush | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1304 | Linear | candidate | OverloadResolutionFailure |
| 1304 | Linear | candidate | OverloadResolutionFailure |
| 1304 | Linear | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1302 | if | 조건에 따라 분기합니다: if (fill is not SolidColorBrush solid) |
| 1302 | return | 호출자에게 값 또는 제어를 반환합니다: return Brushes.Black; |
| 1304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.R) |
| 1304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.G) |
| 1304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Linear(solid.Color.B) |
| 1304 | local-declaration | 지역 변수를 선언합니다: var luminance = .2126 * Linear(solid.Color.R) + .7152 * Linear(solid.Color.G) + .0722 * Linear(solid.Color.B); |
| 1304 | variable-initializer | 변수의 초기값을 지정합니다: luminance = .2126 * Linear(solid.Color.R) + .7152 * Linear(solid.Color.G) + .0722 * Linear(solid.Color.B) |
| 1305 | conditional-expression | 조건에 따라 결과식을 선택합니다: (luminance + .05) / .05 >= 1.05 / (luminance + .05) ? Brushes.Black : Brushes.White |
| 1305 | return | 호출자에게 값 또는 제어를 반환합니다: return (luminance + .05) / .05 >= 1.05 / (luminance + .05) ? Brushes.Black : Brushes.White; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TileTextBrush"]
 N0["L1302 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Linear` · L1303–1303

[Drilling.UI/Views/CManualInspectionMapControl.cs:1303–1303](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1303-L1303)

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
| 1303 | Math.Pow | resolved | double System.Math.Pow(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Pow((value + .055) / 1.055, 2.4) |
| 1303 | conditional-expression | 조건에 따라 결과식을 선택합니다: value <= .04045 ? value / 12.92 : Math.Pow((value + .055) / 1.055, 2.4) |
| 1303 | local-declaration | 지역 변수를 선언합니다: var value = channel / 255d; |
| 1303 | return | 호출자에게 값 또는 제어를 반환합니다: return value <= .04045 ? value / 12.92 : Math.Pow((value + .055) / 1.055, 2.4); |
| 1303 | variable-initializer | 변수의 초기값을 지정합니다: value = channel / 255d |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddHit` · L1307–1320

[Drilling.UI/Views/CManualInspectionMapControl.cs:1307–1320](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1307-L1320)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:934–934](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L934-L934) | AddHit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1309 | _hits.Add | resolved | void System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)>.Add((Drilling.UI.Views.CManualInspectionUiPoint Point, Rect Bounds)) |
| 1311 | _hitPolygons.Add | resolved | void System.Collections.Generic.List<Point[]?>.Add(Point[]?) |
| 1312 | Rect.Intersect | unresolved | None |
| 1317 | _hitBuckets.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.TryGetValue((int X, int Y), out System.Collections.Generic.List<int>) |
| 1318 | bucket.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Add((point, rect)) |
| 1309 | local-declaration | 지역 변수를 선언합니다: var index = _hits.Count; |
| 1309 | variable-initializer | 변수의 초기값을 지정합니다: index = _hits.Count |
| 1310 | assignment | 값을 대상에 대입합니다: _hitByKey[point.Key] = index |
| 1311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitPolygons.Add(polygon) |
| 1312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rect.Intersect(rect, viewport) |
| 1312 | local-declaration | 지역 변수를 선언합니다: var clipped = Rect.Intersect(rect, viewport); |
| 1312 | variable-initializer | 변수의 초기값을 지정합니다: clipped = Rect.Intersect(rect, viewport) |
| 1313 | if | 조건에 따라 분기합니다: if (clipped.IsEmpty) |
| 1313 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1314 | variable-initializer | 변수의 초기값을 지정합니다: y = (int)(clipped.Top / 32) |
| 1314 | for | 초기화·조건·증감이 있는 반복입니다: for (var y = (int)(clipped.Top / 32); y <= (int)(clipped.Bottom / 32); y++) |
| 1315 | variable-initializer | 변수의 초기값을 지정합니다: x = (int)(clipped.Left / 32) |
| 1315 | for | 초기화·조건·증감이 있는 반복입니다: for (var x = (int)(clipped.Left / 32); x <= (int)(clipped.Right / 32); x++) |
| 1317 | assignment | 값을 대상에 대입합니다: _hitBuckets[(x, y)] = bucket = [] |
| 1317 | assignment | 값을 대상에 대입합니다: bucket = [] |
| 1317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.TryGetValue((x, y), out var bucket) |
| 1317 | if | 조건에 따라 분기합니다: if (!_hitBuckets.TryGetValue((x, y), out var bucket)) |
| 1318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.Add(index) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddHit"]
 N0["L1313 if"]
 M -->|포함| N0
 N1["L1314 for"]
 M -->|포함| N1
 N2["L1315 for"]
 N1 -->|포함| N2
 N3["L1317 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Hit` · L1321–1332

[Drilling.UI/Views/CManualInspectionMapControl.cs:1321–1332](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1321-L1332)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1402–1402](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1402-L1402) | Hit | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1547–1547](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1547-L1547) | Hit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1323 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1323 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1324 | HitAllCells | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1363 |
| 1325 | _hitBuckets.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.TryGetValue((int X, int Y), out System.Collections.Generic.List<int>) |
| 1329 | _hits[index].Bounds.Contains | unresolved | None |
| 1329 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1289 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.X) |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.Y) |
| 1323 | if | 조건에 따라 분기합니다: if (!double.IsFinite(point.X) &#124;&#124; !double.IsFinite(point.Y) &#124;&#124; point.X < 0 &#124;&#124; point.Y < 0 &#124;&#124; point.X > ActualWidth &#124;&#124; point.Y > ActualHeight) |
| 1323 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(point) |
| 1324 | if | 조건에 따라 분기합니다: if (HitAllCells(point)) |
| 1324 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.TryGetValue(((int)(point.X / 32), (int)(point.Y / 32)), out var bucket) |
| 1325 | if | 조건에 따라 분기합니다: if (!_hitBuckets.TryGetValue(((int)(point.X / 32), (int)(point.Y / 32)), out var bucket)) |
| 1325 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1326 | variable-initializer | 변수의 초기값을 지정합니다: i = bucket.Count - 1 |
| 1326 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = bucket.Count - 1; i >= 0; i--) |
| 1328 | local-declaration | 지역 변수를 선언합니다: var index = bucket[i]; |
| 1328 | variable-initializer | 변수의 초기값을 지정합니다: index = bucket[i] |
| 1329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits[index].Bounds.Contains(point) |
| 1329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, point) |
| 1329 | if | 조건에 따라 분기합니다: if (_hits[index].Bounds.Contains(point) && (_hitPolygons[index] is not { } polygon &#124;&#124; ContainsPolygon(polygon, point))) |
| 1329 | return | 호출자에게 값 또는 제어를 반환합니다: return _hits[index].Point; |
| 1331 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Hit"]
 N0["L1323 if"]
 M -->|포함| N0
 N1["L1324 if"]
 M -->|포함| N1
 N2["L1325 if"]
 M -->|포함| N2
 N3["L1326 for"]
 M -->|포함| N3
 N4["L1329 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitCell` · L1334–1342

[Drilling.UI/Views/CManualInspectionMapControl.cs:1334–1342](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1334-L1342)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1350–1350](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1350-L1350) | HitCell | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1370–1370](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1370-L1370) | HitCell | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1398–1398](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1398-L1398) | HitCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1338 | _cellLabels[i].Bounds.Contains | unresolved | None |
| 1339 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1289 |
| 1340 | Screen(_cellHeaders[i].Header).Contains | unresolved | None |
| 1340 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1336 | if | 조건에 따라 분기합니다: if (_showCellOverview) |
| 1337 | variable-initializer | 변수의 초기값을 지정합니다: i = _cellLabels.Count - 1 |
| 1337 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = _cellLabels.Count - 1; i >= 0; i--) |
| 1338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellLabels[i].Bounds.Contains(at) |
| 1338 | if | 조건에 따라 분기합니다: if (_cellLabels[i].Bounds.Contains(at) && (_cellLabels[i].CellPolygon is not { } polygon &#124;&#124; ContainsPolygon(polygon, at))) |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(polygon, at) |
| 1339 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellLabels[i].CellNo; |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_cellHeaders[i].Header).Contains(at) |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(_cellHeaders[i].Header) |
| 1340 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = _cellHeaders.Count - 1; i >= 0; i--) |
| 1340 | if | 조건에 따라 분기합니다: if (Screen(_cellHeaders[i].Header).Contains(at)) |
| 1340 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellHeaders[i].CellNo; |
| 1340 | variable-initializer | 변수의 초기값을 지정합니다: i = _cellHeaders.Count - 1 |
| 1341 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HitCell"]
 N0["L1336 if"]
 M -->|포함| N0
 N1["L1337 for"]
 N0 -->|포함| N1
 N2["L1338 if"]
 N1 -->|포함| N2
 N3["L1340 for"]
 M -->|포함| N3
 N4["L1340 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitOverviewCell` · L1343–1362

[Drilling.UI/Views/CManualInspectionMapControl.cs:1343–1362](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1343-L1362)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1422–1422](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1422-L1422) | HitOverviewCell | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1543–1543](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1543-L1543) | HitOverviewCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1345 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1345 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1347 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:379 |
| 1350 | HitCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1334 |
| 1353 | new Point | unresolved | None |
| 1357 | ContainsPolygon | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.ContainsPolygon(Point[], Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1289 |
| 1358 | _frames[i].Bounds.Contains | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1345 | if | 조건에 따라 분기합니다: if ((!_showCellOverview && !NavigateCellHeadersOnClick) &#124;&#124; !double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y) &#124;&#124; at.X<0 &#124;&#124; at.Y<0 &#124;&#124; at.X>ActualWidth &#124;&#124; at.Y>ActualHeight) |
| 1346 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1350 | if | 조건에 따라 분기합니다: if (HitCell(at) is int headerCell) |
| 1350 | return | 호출자에게 값 또는 제어를 반환합니다: return headerCell; |
| 1352 | if | 조건에 따라 분기합니다: if (!_showCellOverview) |
| 1352 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom) |
| 1353 | local-declaration | 지역 변수를 선언합니다: var modelAt=new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom); |
| 1353 | variable-initializer | 변수의 초기값을 지정합니다: modelAt=new Point((at.X-_pan.X)/_zoom,(at.Y-_pan.Y)/_zoom) |
| 1354 | variable-initializer | 변수의 초기값을 지정합니다: i=_frames.Count-1 |
| 1354 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=_frames.Count-1; i>=0; i--) |
| 1356 | conditional-expression | 조건에 따라 결과식을 선택합니다: _showCellOverview && _hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt) |
| 1356 | local-declaration | 지역 변수를 선언합니다: var inside=_showCellOverview && _hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt); |
| 1356 | variable-initializer | 변수의 초기값을 지정합니다: inside=_showCellOverview && _hasRecipeLayout ?ContainsPolygon(_overviewFrames[i],modelAt) :_frames[i].Bounds.Contains(modelAt) |
| 1357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContainsPolygon(_overviewFrames[i],modelAt) |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _frames[i].Bounds.Contains(modelAt) |
| 1359 | if | 조건에 따라 분기합니다: if (inside) |
| 1359 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellHeaders[i].CellNo; |
| 1361 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HitOverviewCell"]
 N0["L1345 if"]
 M -->|포함| N0
 N1["L1350 if"]
 M -->|포함| N1
 N2["L1352 if"]
 M -->|포함| N2
 N3["L1354 for"]
 M -->|포함| N3
 N4["L1359 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitAllCells` · L1363–1365

[Drilling.UI/Views/CManualInspectionMapControl.cs:1363–1365](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1363-L1365)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1324–1324](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1324-L1324) | HitAllCells | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1368–1368](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1368-L1368) | HitAllCells | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1364 | _allCellsButton.Contains | unresolved | None |
| 1365 | _cellHeaders.Any | resolved | bool System.Collections.Generic.IEnumerable<(int CellNo, Rect Header, Rect AllCells)>.Any<(int CellNo, Rect Header, Rect AllCells)>(System.Func<(int CellNo, Rect Header, Rect AllCells), bool>) |
| 1365 | Screen(header.AllCells).Contains | unresolved | None |
| 1365 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _allCellsButton.Contains(at) |
| 1365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellHeaders.Any(header => !header.AllCells.IsEmpty && Screen(header.AllCells).Contains(at)) |
| 1365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(header.AllCells).Contains(at) |
| 1365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(header.AllCells) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ActivateCellHeader` · L1366–1382

[Drilling.UI/Views/CManualInspectionMapControl.cs:1366–1382](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1366-L1382)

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
| 1368 | HitAllCells | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.HitAllCells(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1363 |
| 1369 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |
| 1369 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 1370 | HitCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1334 |
| 1371 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |
| 1372 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<int>.Invoke(object?, int) |
| 1375 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1376 | _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1376 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1377 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1377 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1377 | points.Select(point => point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1377 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1378 | points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1378 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1379 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(at) |
| 1368 | if | 조건에 따라 분기합니다: if (HitAllCells(at)) |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 1369 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1370 | if | 조건에 따라 분기합니다: if (cell is null) |
| 1370 | local-declaration | 지역 변수를 선언합니다: var cell = HitCell(at); |
| 1370 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1370 | variable-initializer | 변수의 초기값을 지정합니다: cell = HitCell(at) |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, cell.Value) |
| 1372 | if | 조건에 따라 분기합니다: if (_showCellOverview &#124;&#124; !control) |
| 1373 | else | 앞 조건이 거짓인 경로입니다: else |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value) |
| 1375 | local-declaration | 지역 변수를 선언합니다: var enabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value)?.Enabled != false; |
| 1375 | variable-initializer | 변수의 초기값을 지정합니다: enabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell.Value)?.Enabled != false |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray() |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled) |
| 1376 | local-declaration | 지역 변수를 선언합니다: var points = _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray(); |
| 1376 | variable-initializer | 변수의 초기값을 지정합니다: points = _snapshot.Points.Where(point => point.CellNo == cell.Value && !point.IsMasked && enabled).ToArray() |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToArray() |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(points.Select(point => point.Key).ToArray(), points[0].Key, additive: true, toggle: points.All(point => _selected.Contains(point.Key)))) |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points.Select(point => point.Key).ToArray(), points[0].Key, additive: true, toggle: points.All(point => _selected.Contains(point.Key))) |
| 1377 | if | 조건에 따라 분기합니다: if (points.Length > 0) |
| 1378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.All(point => _selected.Contains(point.Key)) |
| 1378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke($"셀 {cell.Value}에는 선택할 측정 대상이 없습니다.") |
| 1379 | else | 앞 조건이 거짓인 경로입니다: else |
| 1381 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ActivateCellHeader"]
 N0["L1368 if"]
 M -->|포함| N0
 N1["L1370 if"]
 M -->|포함| N1
 N2["L1372 if"]
 M -->|포함| N2
 N3["L1373 else"]
 N2 -->|포함| N3
 N4["L1377 if"]
 N3 -->|포함| N4
 N5["L1379 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeftButtonDown` · L1384–1392

[Drilling.UI/Views/CManualInspectionMapControl.cs:1384–1392](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1384-L1392)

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
| 1386 | base.OnMouseLeftButtonDown | unresolved | None |
| 1388 | Focus | unresolved | None |
| 1389 | BeginPointerGesture | candidate | OverloadResolutionFailure |
| 1389 | e.GetPosition | unresolved | None |
| 1390 | CaptureMouse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeftButtonDown(e) |
| 1387 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1387 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1387 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1388 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginPointerGesture(e.GetPosition(this),Keyboard.Modifiers,e.ClickCount) |
| 1389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CaptureMouse() |
| 1390 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1391 | assignment | 값을 대상에 대입합니다: e.Handled=true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeftButtonDown"]
 N0["L1387 if"]
 M -->|포함| N0
 N1["L1390 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginPointerGesture` · L1394–1425

[Drilling.UI/Views/CManualInspectionMapControl.cs:1394–1425](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1394-L1425)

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
| 1396 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1396 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1397 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |
| 1398 | HitCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1334 |
| 1402 | Hit | resolved | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1321 |
| 1404 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1450 |
| 1407 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1407 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1408 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1408 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1412 | TryResetOnDoubleClick | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryResetOnDoubleClick(int) · Drilling.UI/Views/CManualInspectionMapControl.cs:1427 |
| 1413 | modifiers.HasFlag | unresolved | None |
| 1416 | ActivateCellHeader | candidate | OverloadResolutionFailure |
| 1416 | modifiers.HasFlag | unresolved | None |
| 1417 | RememberSelectionBeforeClick | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() · Drilling.UI/Views/CManualInspectionMapControl.cs:1438 |
| 1420 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1450 |
| 1421 | modifiers.HasFlag | unresolved | None |
| 1422 | HitOverviewCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1343 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1396 | if | 조건에 따라 분기합니다: if (!double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y)) |
| 1396 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1397 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1398 | local-declaration | 지역 변수를 선언합니다: var navigateCells = _showCellOverview &#124;&#124; (NavigateCellHeadersOnClick && HitCell(at) is not null); |
| 1398 | variable-initializer | 변수의 초기값을 지정합니다: navigateCells = _showCellOverview &#124;&#124; (NavigateCellHeadersOnClick && HitCell(at) is not null) |
| 1399 | local-declaration | 지역 변수를 선언합니다: var followedOverviewClick = clickCount >= 2 && _previousPressWasOverview; |
| 1399 | variable-initializer | 변수의 초기값을 지정합니다: followedOverviewClick = clickCount >= 2 && _previousPressWasOverview |
| 1400 | assignment | 값을 대상에 대입합니다: _previousPressWasOverview = navigateCells |
| 1401 | if | 조건에 따라 분기합니다: if (clickCount == 2 && !followedOverviewClick && !navigateCells && !IsPanTool && modifiers == ModifierKeys.None && Hit(at) is { IsMasked: false } inputPoint) |
| 1402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(at) |
| 1404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1405 | if | 조건에 따라 분기합니다: if (!_snapshot.IsBusy && !_snapshot.IsOffsetEditPending) |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([inputPoint.Key], inputPoint.Key)) |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([inputPoint.Key], inputPoint.Key) |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [inputPoint.Key], _snapshot.Version)) |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [inputPoint.Key], _snapshot.Version) |
| 1410 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryResetOnDoubleClick(clickCount) |
| 1412 | if | 조건에 따라 분기합니다: if (TryResetOnDoubleClick(clickCount)) |
| 1412 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Alt) |
| 1413 | local-declaration | 지역 변수를 선언합니다: var pan=IsPanTool &#124;&#124; modifiers.HasFlag(ModifierKeys.Alt); |
| 1413 | variable-initializer | 변수의 초기값을 지정합니다: pan=IsPanTool &#124;&#124; modifiers.HasFlag(ModifierKeys.Alt) |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActivateCellHeader(at,modifiers.HasFlag(ModifierKeys.Control)) |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1416 | if | 조건에 따라 분기합니다: if (!pan && !navigateCells && ActivateCellHeader(at,modifiers.HasFlag(ModifierKeys.Control))) |
| 1416 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RememberSelectionBeforeClick() |
| 1418 | assignment | 값을 대상에 대입합니다: _gesture = true |
| 1418 | assignment | 값을 대상에 대입합니다: _moved = false |
| 1419 | assignment | 값을 대상에 대입합니다: _panning = pan |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1420 | if | 조건에 따라 분기합니다: if (_panning) |
| 1421 | assignment | 값을 대상에 대입합니다: _additive = modifiers.HasFlag(ModifierKeys.Control) |
| 1421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1422 | assignment | 값을 대상에 대입합니다: _overviewClickCell=!pan?HitOverviewCell(at):null |
| 1422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(at) |
| 1422 | conditional-expression | 조건에 따라 결과식을 선택합니다: !pan?HitOverviewCell(at):null |
| 1423 | assignment | 값을 대상에 대입합니다: _start = _last = at |
| 1423 | assignment | 값을 대상에 대입합니다: _last = at |
| 1423 | assignment | 값을 대상에 대입합니다: _startPan = _pan |
| 1424 | assignment | 값을 대상에 대입합니다: Cursor = _panning ? Cursors.ScrollAll : Cursors.Cross |
| 1424 | conditional-expression | 조건에 따라 결과식을 선택합니다: _panning ? Cursors.ScrollAll : Cursors.Cross |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BeginPointerGesture"]
 N0["L1396 if"]
 M -->|포함| N0
 N1["L1397 if"]
 M -->|포함| N1
 N2["L1401 if"]
 M -->|포함| N2
 N3["L1405 if"]
 N2 -->|포함| N3
 N4["L1412 if"]
 M -->|포함| N4
 N5["L1416 if"]
 M -->|포함| N5
 N6["L1420 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryResetOnDoubleClick` · L1427–1436

[Drilling.UI/Views/CManualInspectionMapControl.cs:1427–1436](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1427-L1436)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1412–1412](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1412-L1412) | TryResetOnDoubleClick | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1432 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1450 |
| 1433 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1434 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1434 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1435 | ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:336 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1429 | if | 조건에 따라 분기합니다: if (clickCount < 2) |
| 1429 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1430 | conditional-expression | 조건에 따라 결과식을 선택합니다: _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null |
| 1430 | local-declaration | 지역 변수를 선언합니다: var before = _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null; |
| 1430 | variable-initializer | 변수의 초기값을 지정합니다: before = _canRestoreClickSelection && _selectionBeforeClick is { } captured && captured.Version == _snapshot.Version && captured.Scope == _layoutSignature ? captured : null |
| 1432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(before.Keys) |
| 1433 | if | 조건에 따라 분기합니다: if (before is not null && (!_selected.SetEquals(before.Keys) &#124;&#124; _focusKey != before.FocusKey)) |
| 1434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(before.Keys, before.FocusKey, clearFocus: before.FocusKey is null)) |
| 1434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(before.Keys, before.FocusKey, clearFocus: before.FocusKey is null) |
| 1435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetView() |
| 1435 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryResetOnDoubleClick"]
 N0["L1429 if"]
 M -->|포함| N0
 N1["L1433 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RememberSelectionBeforeClick` · L1438–1442

[Drilling.UI/Views/CManualInspectionMapControl.cs:1438–1442](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1438-L1442)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.RememberSelectionBeforeClick() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1417–1417](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1417-L1417) | RememberSelectionBeforeClick | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1440 | new | resolved | Drilling.UI.Views.CManualInspectionMapControl.ClickSelection.ClickSelection(string[], string?, long, string) · Drilling.UI/Views/CManualInspectionMapControl.cs:89 |
| 1440 | _selected.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1440 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = new(_selected.ToArray(), _focusKey, _snapshot.Version, _layoutSignature) |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_selected.ToArray(), _focusKey, _snapshot.Version, _layoutSignature) |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.ToArray() |
| 1441 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompleteClickSelectionTracking` · L1444–1448

[Drilling.UI/Views/CManualInspectionMapControl.cs:1444–1448](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1444-L1448)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1534–1534](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1534-L1534) | CompleteClickSelectionTracking | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1446 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1450 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1446 | if | 조건에 따라 분기합니다: if (panning &#124;&#124; moved) |
| 1446 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1447 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = _selectionBeforeClick is not null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompleteClickSelectionTracking"]
 N0["L1446 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InvalidateClickSelection` · L1450–1450

[Drilling.UI/Views/CManualInspectionMapControl.cs:1450–1450](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1450-L1450)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L287-L287) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:290–290](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L290-L290) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1404–1404](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1404-L1404) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1420–1420](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1420-L1420) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1432–1432](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1432-L1432) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1446–1446](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1446-L1446) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1521–1521](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1521-L1521) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1725–1725](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1725-L1725) | InvalidateClickSelection | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1796–1796](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1796-L1796) | InvalidateClickSelection | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1450 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = null |
| 1450 | assignment | 값을 대상에 대입합니다: _canRestoreClickSelection = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseMove` · L1452–1483

[Drilling.UI/Views/CManualInspectionMapControl.cs:1452–1483](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1452-L1483)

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
| 1454 | base.OnMouseMove | unresolved | None |
| 1455 | e.GetPosition | unresolved | None |
| 1458 | UpdatePointerGesture | candidate | OverloadResolutionFailure |
| 1460 | HitOverviewCell | candidate | OverloadResolutionFailure |
| 1461 | HitCell | candidate | OverloadResolutionFailure |
| 1462 | HitAllCells | candidate | OverloadResolutionFailure |
| 1466 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1467 | _snapshot.CellLayouts.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1471 | Equals | candidate | OverloadResolutionFailure |
| 1473 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:973 |
| 1477 | Hit | candidate | OverloadResolutionFailure |
| 1480 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:973 |
| 1481 | BuildShotToolTip | resolved | string Drilling.UI.Views.CManualInspectionMapControl.BuildShotToolTip(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1485 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseMove(e) |
| 1455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1455 | local-declaration | 지역 변수를 선언합니다: var at = e.GetPosition(this); |
| 1455 | variable-initializer | 변수의 초기값을 지정합니다: at = e.GetPosition(this) |
| 1456 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1458 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdatePointerGesture(at) |
| 1458 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(at) |
| 1460 | local-declaration | 지역 변수를 선언합니다: var overviewCell=HitOverviewCell(at); |
| 1460 | variable-initializer | 변수의 초기값을 지정합니다: overviewCell=HitOverviewCell(at) |
| 1461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitCell(at) |
| 1461 | local-declaration | 지역 변수를 선언합니다: var cell = overviewCell ?? HitCell(at); |
| 1461 | variable-initializer | 변수의 초기값을 지정합니다: cell = overviewCell ?? HitCell(at) |
| 1462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitAllCells(at) |
| 1462 | local-declaration | 지역 변수를 선언합니다: var allCells = HitAllCells(at); |
| 1462 | variable-initializer | 변수의 초기값을 지정합니다: allCells = HitAllCells(at) |
| 1463 | if | 조건에 따라 분기합니다: if (cell.HasValue &#124;&#124; allCells) |
| 1465 | local-declaration | 지역 변수를 선언합니다: var hadHover = _hoverKey is not null; |
| 1465 | variable-initializer | 변수의 초기값을 지정합니다: hadHover = _hoverKey is not null |
| 1466 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 1466 | assignment | 값을 대상에 대입합니다: Cursor = IsReadOnly ? Cursors.Arrow : IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Alt) |
| 1466 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? Cursors.Arrow : IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1466 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool &#124;&#124; Keyboard.Modifiers.HasFlag(ModifierKeys.Alt)?Cursors.ScrollAll:Cursors.Hand |
| 1467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell) |
| 1467 | local-declaration | 지역 변수를 선언합니다: var disabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell)?.Enabled == false; |
| 1467 | variable-initializer | 변수의 초기값을 지정합니다: disabled = _snapshot.CellLayouts.FirstOrDefault(layout => layout.CellNo == cell)?.Enabled == false |
| 1468 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? $"셀 {cell}" + (disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset") : allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview &#124;&#124; NavigateCellHeadersO |
| 1468 | local-declaration | 지역 변수를 선언합니다: var tip = IsReadOnly ? $"셀 {cell}" + (disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset") : allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview &#124;&#124; NavigateCe |
| 1468 | variable-initializer | 변수의 초기값을 지정합니다: tip = IsReadOnly ? $"셀 {cell}" + (disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset") : allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview &#124;&#124; NavigateCellHe |
| 1469 | conditional-expression | 조건에 따라 결과식을 선택합니다: disabled ? " · 미사용 셀" : UseCompactShotToolTips ? "" : " · 현재 Review Offset" |
| 1469 | conditional-expression | 조건에 따라 결과식을 선택합니다: UseCompactShotToolTips ? "" : " · 현재 Review Offset" |
| 1470 | conditional-expression | 조건에 따라 결과식을 선택합니다: allCells ? "전체 셀의 레시피 배치 보기" : $"셀 {cell}" + (disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview &#124;&#124; NavigateCellHeadersOnClick ? " 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택" : " 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제") |
| 1470 | conditional-expression | 조건에 따라 결과식을 선택합니다: disabled ? " · 미사용 셀 · 활성 측정점 없음" : _showCellOverview &#124;&#124; NavigateCellHeadersOnClick ? " 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택" : " 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제" |
| 1470 | conditional-expression | 조건에 따라 결과식을 선택합니다: _showCellOverview &#124;&#124; NavigateCellHeadersOnClick ? " 열기 · 드래그: 측정점 선택 · Ctrl+드래그: 추가 선택" : " 열기 · Ctrl+클릭: 셀 전체 측정점 선택 추가/해제" |
| 1471 | assignment | 값을 대상에 대입합니다: _tip.Content = tip |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(_tip.Content, tip) |
| 1471 | if | 조건에 따라 분기합니다: if (!Equals(_tip.Content, tip)) |
| 1472 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = true |
| 1473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1473 | if | 조건에 따라 분기합니다: if (hadHover) |
| 1474 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1476 | assignment | 값을 대상에 대입합니다: Cursor = IsReadOnly ? Cursors.Arrow : IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1476 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsReadOnly ? Cursors.Arrow : IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1476 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(at) |
| 1477 | local-declaration | 지역 변수를 선언합니다: var point = Hit(at); |
| 1477 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(at) |
| 1478 | if | 조건에 따라 분기합니다: if (_hoverKey == point?.Key && (point is not null &#124;&#124; !_tip.IsOpen)) |
| 1478 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1479 | assignment | 값을 대상에 대입합니다: _hoverKey = point?.Key |
| 1480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1481 | assignment | 값을 대상에 대입합니다: _tip.Content = point is null ? null : BuildShotToolTip(point) |
| 1481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildShotToolTip(point) |
| 1481 | conditional-expression | 조건에 따라 결과식을 선택합니다: point is null ? null : BuildShotToolTip(point) |
| 1482 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = point is not null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseMove"]
 N0["L1456 if"]
 M -->|포함| N0
 N1["L1463 if"]
 M -->|포함| N1
 N2["L1471 if"]
 N1 -->|포함| N2
 N3["L1473 if"]
 N1 -->|포함| N3
 N4["L1478 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildShotToolTip` · L1485–1509

[Drilling.UI/Views/CManualInspectionMapControl.cs:1485–1509](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1485-L1509)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1481–1481](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1481-L1481) | BuildShotToolTip | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1487 | PointDisplayIdentity | resolved | string Drilling.UI.Views.CManualInspectionMapControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1092 |
| 1490 | DisplayPair | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1075 |
| 1492 | DisplayPair | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayPair(double?, double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1075 |
| 1492 | CManualInspectionDrawing.MeasurementOrigin | resolved | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1918 |
| 1498 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1495 |
| 1498 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1495 |
| 1502 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1495 |
| 1502 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1495 |
| 1508 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1495 |
| 1508 | Axis | resolved | string Axis(double?) · Drilling.UI/Views/CManualInspectionMapControl.cs:1495 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PointDisplayIdentity(point) |
| 1487 | local-declaration | 지역 변수를 선언합니다: var identity = PointDisplayIdentity(point); |
| 1487 | variable-initializer | 변수의 초기값을 지정합니다: identity = PointDisplayIdentity(point) |
| 1488 | if | 조건에 따라 분기합니다: if (!UseCompactShotToolTips) |
| 1489 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetMode ? $"{identity}\n현재 Review Offset X/Y {DisplayPair(point.BaseXUm, point.BaseYUm)} {DisplayUnit}\n" + (point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음") : $"{ide |
| 1489 | return | 호출자에게 값 또는 제어를 반환합니다: return IsOffsetMode ? $"{identity}\n현재 Review Offset X/Y {DisplayPair(point.BaseXUm, point.BaseYUm)} {DisplayUnit}\n" + (point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음") : |
| 1490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayPair(point.BaseXUm, point.BaseYUm) |
| 1491 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMeasurementOffsetInitialized ? "초기화 · 값 없음" : point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음" |
| 1491 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.HasAppliedOffset ? "저장된 현재값" : "저장된 Offset 없음" |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayPair(point.MeasurementXUm, point.MeasurementYUm) |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.MeasurementOrigin(point) |
| 1493 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "\nMasking · 측정 제외" : point.Key == _representative ? "\n대표값으로 선택됨" : "" |
| 1493 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Key == _representative ? "\n대표값으로 선택됨" : "" |
| 1497 | if | 조건에 따라 분기합니다: if (_colorMode == "offsetpreview") |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementXUm) |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementYUm) |
| 1498 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(point.MeasurementXUm)}\nY: {Axis(point.MeasurementYUm)}"; |
| 1499 | if | 조건에 따라 분기합니다: if (IsOffsetMode) |
| 1501 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1501 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(hasValue ? point.BaseXUm : null) |
| 1502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(hasValue ? point.BaseYUm : null) |
| 1502 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 1502 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 1502 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(hasValue ? point.BaseXUm : null)}\nY: {Axis(hasValue ? point.BaseYUm : null)}"; |
| 1505 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1505 | local-declaration | 지역 변수를 선언합니다: var result = point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정"; |
| 1505 | variable-initializer | 변수의 초기값을 지정합니다: result = point.IsMasked ? "MASKING" : !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1506 | conditional-expression | 조건에 따라 결과식을 선택합니다: !point.IsMeasurementOffsetInitialized && point.WorkingJudge is ("OK" or "NG" or "ERROR") ? point.WorkingJudge : "미측정" |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementXUm) |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Axis(point.MeasurementYUm) |
| 1508 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{identity}\nX: {Axis(point.MeasurementXUm)}\nY: {Axis(point.MeasurementYUm)}\nRESULT: {result}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildShotToolTip"]
 N0["L1488 if"]
 M -->|포함| N0
 N1["L1497 if"]
 M -->|포함| N1
 N2["L1499 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Axis` · L1495–1496

[Drilling.UI/Views/CManualInspectionMapControl.cs:1495–1496](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1495-L1496)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1498–1498](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1498-L1498) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1498–1498](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1498-L1498) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1502–1502](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1502-L1502) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1502–1502](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1502-L1502) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1508–1508](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1508-L1508) | Axis | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1508–1508](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1508-L1508) | Axis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1495 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 1496 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1065 |
| 1496 | DisplayNumber | resolved | string Drilling.UI.Views.CManualInspectionMapControl.DisplayNumber(double?, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1065 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(value) |
| 1495 | conditional-expression | 조건에 따라 결과식을 선택합니다: CManualInspectionUiPoint.Finite(value) ? $"{DisplayNumber(value, true)} {DisplayUnit}" : DisplayNumber(null) |
| 1496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(value, true) |
| 1496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayNumber(null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeftButtonUp` · L1511–1515

[Drilling.UI/Views/CManualInspectionMapControl.cs:1511–1515](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1511-L1515)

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
| 1513 | base.OnMouseLeftButtonUp | unresolved | None |
| 1514 | CompletePointerGesture | candidate | OverloadResolutionFailure |
| 1514 | e.GetPosition | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeftButtonUp(e) |
| 1514 | assignment | 값을 대상에 대입합니다: e.Handled=true |
| 1514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompletePointerGesture(e.GetPosition(this)) |
| 1514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1514 | if | 조건에 따라 분기합니다: if (CompletePointerGesture(e.GetPosition(this))) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeftButtonUp"]
 N0["L1514 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdatePointerGesture` · L1517–1524

[Drilling.UI/Views/CManualInspectionMapControl.cs:1517–1524](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1517-L1524)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1530–1530](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1530-L1530) | UpdatePointerGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1519 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1519 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1521 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1450 |
| 1522 | InvalidateVisual | unresolved | None |
| 1523 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:973 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.X) |
| 1519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(at.Y) |
| 1519 | if | 조건에 따라 분기합니다: if (!_gesture &#124;&#124; !double.IsFinite(at.X) &#124;&#124; !double.IsFinite(at.Y)) |
| 1519 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1520 | assignment | 값을 대상에 대입합니다: _last=at |
| 1520 | assignment | 값을 대상에 대입합니다: _moved&#124;=(at-_start).Length>4 |
| 1521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1521 | if | 조건에 따라 분기합니다: if (_moved) |
| 1522 | assignment | 값을 대상에 대입합니다: _pan = _startPan + at - _start |
| 1522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1522 | if | 조건에 따라 분기합니다: if (_panning) |
| 1523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1523 | else | 앞 조건이 거짓인 경로입니다: else |
| 1523 | if | 조건에 따라 분기합니다: if (_moved) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdatePointerGesture"]
 N0["L1519 if"]
 M -->|포함| N0
 N1["L1521 if"]
 M -->|포함| N1
 N2["L1522 if"]
 M -->|포함| N2
 N3["L1523 else"]
 N2 -->|포함| N3
 N4["L1523 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompletePointerGesture` · L1526–1558

[Drilling.UI/Views/CManualInspectionMapControl.cs:1526–1558](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1526-L1558)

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
| 1529 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1529 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1529 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |
| 1530 | UpdatePointerGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.UpdatePointerGesture(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1517 |
| 1533 | ReleaseMouseCapture | unresolved | None |
| 1534 | CompleteClickSelectionTracking | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CompleteClickSelectionTracking(bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1444 |
| 1539 | SelectRectangle | resolved | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1560 |
| 1539 | new Rect | unresolved | None |
| 1543 | HitOverviewCell | resolved | int? Drilling.UI.Views.CManualInspectionMapControl.HitOverviewCell(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1343 |
| 1543 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<int>.Invoke(object?, int) |
| 1547 | Hit | resolved | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionMapControl.Hit(Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:1321 |
| 1550 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1550 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1551 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1553 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1553 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1554 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1554 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1557 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:973 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1528 | if | 조건에 따라 분기합니다: if (!_gesture) |
| 1528 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(end.X) |
| 1529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(end.Y) |
| 1529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1529 | if | 조건에 따라 분기합니다: if (!double.IsFinite(end.X) &#124;&#124; !double.IsFinite(end.Y)) |
| 1529 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdatePointerGesture(end) |
| 1531 | local-declaration | 지역 변수를 선언합니다: var panning = _panning; |
| 1531 | local-declaration | 지역 변수를 선언합니다: var moved = _moved; |
| 1531 | local-declaration | 지역 변수를 선언합니다: var additive = _additive; |
| 1531 | variable-initializer | 변수의 초기값을 지정합니다: panning = _panning |
| 1531 | variable-initializer | 변수의 초기값을 지정합니다: moved = _moved |
| 1531 | variable-initializer | 변수의 초기값을 지정합니다: additive = _additive |
| 1532 | assignment | 값을 대상에 대입합니다: _overviewClickCell=null |
| 1532 | assignment | 값을 대상에 대입합니다: _gesture = false |
| 1532 | local-declaration | 지역 변수를 선언합니다: var overviewCell=_overviewClickCell; |
| 1532 | variable-initializer | 변수의 초기값을 지정합니다: overviewCell=_overviewClickCell |
| 1533 | assignment | 값을 대상에 대입합니다: Cursor = IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseMouseCapture() |
| 1533 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompleteClickSelectionTracking(panning, moved) |
| 1535 | if | 조건에 따라 분기합니다: if (!panning) |
| 1537 | if | 조건에 따라 분기합니다: if (moved) |
| 1539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectRectangle(new Rect(_start, end), additive) |
| 1539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(_start, end) |
| 1541 | else | 앞 조건이 거짓인 경로입니다: else |
| 1541 | if | 조건에 따라 분기합니다: if (overviewCell is int cell) |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitOverviewCell(end) |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this,cell) |
| 1543 | if | 조건에 따라 분기합니다: if (HitOverviewCell(end)==cell) |
| 1545 | else | 앞 조건이 거짓인 경로입니다: else |
| 1545 | if | 조건에 따라 분기합니다: if (!_showCellOverview) |
| 1547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(end) |
| 1547 | local-declaration | 지역 변수를 선언합니다: var point = Hit(end); |
| 1547 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(end) |
| 1548 | if | 조건에 따라 분기합니다: if (point?.IsMasked == true) |
| 1550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("Masking 위치는 대표점으로 지정할 수 있으며 이동·측정 대상에서는 제외됩니다.") |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([point.Key], point.Key, additive, additive)) |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([point.Key], point.Key, additive, additive) |
| 1553 | else | 앞 조건이 거짓인 경로입니다: else |
| 1553 | if | 조건에 따라 분기합니다: if (point is not null) |
| 1554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], null)) |
| 1554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], null) |
| 1554 | else | 앞 조건이 거짓인 경로입니다: else |
| 1554 | if | 조건에 따라 분기합니다: if (!additive) |
| 1557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1557 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompletePointerGesture"]
 N0["L1528 if"]
 M -->|포함| N0
 N1["L1529 if"]
 M -->|포함| N1
 N2["L1535 if"]
 M -->|포함| N2
 N3["L1537 if"]
 N2 -->|포함| N3
 N4["L1541 else"]
 N3 -->|포함| N4
 N5["L1541 if"]
 N3 -->|포함| N5
 N6["L1543 if"]
 N4 -->|포함| N6
 N7["L1545 else"]
 N4 -->|포함| N7
 N8["L1545 if"]
 N4 -->|포함| N8
 N9["L1548 if"]
 N7 -->|포함| N9
 N10["L1553 else"]
 N9 -->|포함| N10
 N11["L1553 if"]
 N9 -->|포함| N11
 N12["L1554 else"]
 N10 -->|포함| N12
 N13["L1554 if"]
 N10 -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectRectangle` · L1560–1565

[Drilling.UI/Views/CManualInspectionMapControl.cs:1560–1565](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1560-L1565)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1539–1539](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1539-L1539) | SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L89-L89) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L91-L91) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/Program.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L127-L127) | map.SelectRectangle | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L117-L117) | map.SelectRectangle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1562 | _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray | unresolved | None |
| 1562 | _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select | unresolved | None |
| 1562 | _hits.Where | candidate | OverloadResolutionFailure |
| 1562 | rectangle.Contains | unresolved | None |
| 1563 | new Point | unresolved | None |
| 1564 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1564 | new | candidate | OverloadResolutionFailure |
| 1564 | points.Select(x => x.Key).ToArray | unresolved | None |
| 1564 | points.Select | unresolved | None |
| 1564 | points.LastOrDefault | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray() |
| 1562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point) |
| 1562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))) |
| 1562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2)) |
| 1562 | local-declaration | 지역 변수를 선언합니다: var points = _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray(); |
| 1562 | variable-initializer | 변수의 초기값을 지정합니다: points = _hits.Where(x => !x.Point.IsMasked && rectangle.Contains( new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2))).Select(x => x.Point).ToArray() |
| 1563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x.Bounds.Left + x.Bounds.Width / 2, x.Bounds.Top + x.Bounds.Height / 2) |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(points.Select(x => x.Key).ToArray(), points.LastOrDefault()?.Key, additive)) |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points.Select(x => x.Key).ToArray(), points.LastOrDefault()?.Key, additive) |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(x => x.Key).ToArray() |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(x => x.Key) |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.LastOrDefault() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnLostMouseCapture` · L1567–1571

[Drilling.UI/Views/CManualInspectionMapControl.cs:1567–1571](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1567-L1571)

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
| 1569 | base.OnLostMouseCapture | unresolved | None |
| 1570 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnLostMouseCapture(e) |
| 1570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1570 | if | 조건에 따라 분기합니다: if (_gesture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnLostMouseCapture"]
 N0["L1570 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeave` · L1573–1577

[Drilling.UI/Views/CManualInspectionMapControl.cs:1573–1577](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1573-L1577)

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
| 1575 | base.OnMouseLeave | unresolved | None |
| 1576 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:973 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeave(e) |
| 1576 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1576 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 1576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |
| 1576 | if | 조건에 따라 분기합니다: if (!_gesture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeave"]
 N0["L1576 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseWheel` · L1579–1585

[Drilling.UI/Views/CManualInspectionMapControl.cs:1579–1585](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1579-L1585)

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
| 1581 | base.OnMouseWheel | unresolved | None |
| 1582 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1582 | base.OnMouseWheel | unresolved | None |
| 1583 | ZoomAt | candidate | OverloadResolutionFailure |
| 1583 | Math.Exp | candidate | OverloadResolutionFailure |
| 1583 | Math.Sign | candidate | OverloadResolutionFailure |
| 1583 | e.GetPosition | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseWheel(e) |
| 1581 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1581 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Control) |
| 1582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseWheel(e) |
| 1582 | if | 조건에 따라 분기합니다: if (!Keyboard.Modifiers.HasFlag(ModifierKeys.Control)) |
| 1582 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ZoomAt(Math.Exp(Math.Sign(e.Delta) * 0.14), e.GetPosition(this)) |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Exp(Math.Sign(e.Delta) * 0.14) |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(e.Delta) |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1584 | assignment | 값을 대상에 대입합니다: e.Handled = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseWheel"]
 N0["L1581 if"]
 M -->|포함| N0
 N1["L1582 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseRightButtonDown` · L1587–1610

[Drilling.UI/Views/CManualInspectionMapControl.cs:1587–1610](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1587-L1610)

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
| 1589 | base.OnMouseRightButtonDown | unresolved | None |
| 1594 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |
| 1595 | Hit | candidate | OverloadResolutionFailure |
| 1595 | e.GetPosition | unresolved | None |
| 1597 | Focus | unresolved | None |
| 1600 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1600 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1601 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1605 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1605 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1605 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1606 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1606 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1607 | ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1612 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseRightButtonDown(e) |
| 1591 | assignment | 값을 대상에 대입합니다: previousMenu.IsOpen = false |
| 1591 | if | 조건에 따라 분기합니다: if (ContextMenu is { } previousMenu) |
| 1592 | assignment | 값을 대상에 대입합니다: ContextMenu = null |
| 1593 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1593 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1593 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hit(e.GetPosition(this)) |
| 1595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 1595 | local-declaration | 지역 변수를 선언합니다: var point = Hit(e.GetPosition(this)); |
| 1595 | variable-initializer | 변수의 초기값을 지정합니다: point = Hit(e.GetPosition(this)) |
| 1596 | if | 조건에 따라 분기합니다: if (point is null) |
| 1596 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1598 | if | 조건에 따라 분기합니다: if (point.IsMasked) |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("Masking 위치는 대표점으로 지정할 수 있으며 이동·측정·보정 대상에서는 제외됩니다.") |
| 1603 | else | 앞 조건이 거짓인 경로입니다: else |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([point.Key], point.Key)) |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([point.Key], point.Key) |
| 1605 | if | 조건에 따라 분기합니다: if (!_selected.Contains(point.Key)) |
| 1606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([], point.Key, true)) |
| 1606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], point.Key, true) |
| 1606 | else | 앞 조건이 거짓인 경로입니다: else |
| 1607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowOperationMenu() |
| 1609 | assignment | 값을 대상에 대입합니다: e.Handled = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseRightButtonDown"]
 N0["L1591 if"]
 M -->|포함| N0
 N1["L1593 if"]
 M -->|포함| N1
 N2["L1596 if"]
 M -->|포함| N2
 N3["L1598 if"]
 M -->|포함| N3
 N4["L1603 else"]
 N3 -->|포함| N4
 N5["L1605 if"]
 N4 -->|포함| N5
 N6["L1606 else"]
 N5 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowOperationMenu` · L1612–1683

[Drilling.UI/Views/CManualInspectionMapControl.cs:1612–1683](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1612-L1683)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1607–1607](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1607-L1607) | ShowOperationMenu | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1709–1709](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1709-L1709) | ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L24-L24) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L373-L373) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:393–393](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L393-L393) | initialMap.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L157-L157) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L167-L167) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L171-L171) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L175-L175) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L94-L94) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L97-L97) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L99-L99) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L193-L193) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L198-L198) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/Program.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L289-L289) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L161-L161) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L207-L207) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L46-L46) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L53-L53) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L63-L63) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L85-L85) | map.ShowOperationMenu | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L287-L287) | map.ShowOperationMenu | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1616 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |
| 1618 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1618 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1619 | _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1619 | _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1619 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1619 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1620 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 1623 | createMenu | resolved · 동적 구현 선택 가능 | ContextMenu? System.Func<System.Collections.Generic.IReadOnlyList<string>, string?, ContextMenu?>.Invoke(System.Collections.Generic.IReadOnlyList<string>, string?) |
| 1631 | CManualInspectionDrawing.CreateContextMenu | candidate | OverloadResolutionFailure |
| 1632 | keys.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 1632 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1633 | menu.Items.Add | unresolved | None |
| 1633 | new MenuItem | unresolved | None |
| 1636 | menu.Items.Add | unresolved | None |
| 1636 | new Separator | unresolved | None |
| 1643 | new MenuItem | unresolved | None |
| 1645 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1646 | item.SetResourceReference | unresolved | None |
| 1647 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1647 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1648 | menu.Items.Add | unresolved | None |
| 1650 | menu.Items.Add | unresolved | None |
| 1650 | new Separator | unresolved | None |
| 1651 | new MenuItem | unresolved | None |
| 1654 | force.SetResourceReference | unresolved | None |
| 1655 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1656 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1656 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1657 | menu.Items.Add | unresolved | None |
| 1658 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1659 | _snapshot.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1660 | new MenuItem | unresolved | None |
| 1663 | edit.SetResourceReference | unresolved | None |
| 1664 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1665 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1665 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1666 | menu.Items.Add | unresolved | None |
| 1673 | new MenuItem | unresolved | None |
| 1677 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1678 | item.SetResourceReference | unresolved | None |
| 1679 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionOperationEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 1679 | new | resolved | Drilling.UI.Views.CManualInspectionOperationEventArgs.CManualInspectionOperationEventArgs(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>, long) · Drilling.UI/Views/CManualInspectionMapControl.cs:22 |
| 1680 | menu.Items.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1614 | if | 조건에 따라 분기합니다: if (IsReadOnly &#124;&#124; ContextMenu?.IsOpen == true) |
| 1614 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1615 | assignment | 값을 대상에 대입합니다: ContextMenu = null |
| 1616 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1617 | if | 조건에 따라 분기합니다: if (_selected.Count == 0 && _focusKey is not null) |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new([_focusKey], _focusKey)) |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([_focusKey], _focusKey) |
| 1619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray() |
| 1619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key) |
| 1619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked) |
| 1619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(p.Key) |
| 1619 | local-declaration | 지역 변수를 선언합니다: var keys = _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray(); |
| 1619 | variable-initializer | 변수의 초기값을 지정합니다: keys = _snapshot.Points.Where(p => _selected.Contains(p.Key) && !p.IsMasked).Select(p => p.Key).ToArray() |
| 1620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke("먼저 작업할 위치를 선택하세요.") |
| 1620 | if | 조건에 따라 분기합니다: if (keys.Length == 0) |
| 1620 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1621 | if | 조건에 따라 분기합니다: if (OperationMenuFactory is { } createMenu) |
| 1623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: createMenu(keys, _focusKey) |
| 1623 | if | 조건에 따라 분기합니다: if (createMenu(keys, _focusKey) is { } custom) |
| 1625 | assignment | 값을 대상에 대입합니다: ContextMenu = custom |
| 1626 | assignment | 값을 대상에 대입합니다: custom.IsOpen = true |
| 1628 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1630 | local-declaration | 지역 변수를 선언합니다: var version = _snapshot.Version; |
| 1630 | variable-initializer | 변수의 초기값을 지정합니다: version = _snapshot.Version |
| 1631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.CreateContextMenu(this) |
| 1631 | local-declaration | 지역 변수를 선언합니다: var menu = CManualInspectionDrawing.CreateContextMenu(this); |
| 1631 | variable-initializer | 변수의 초기값을 지정합니다: menu = CManualInspectionDrawing.CreateContextMenu(this) |
| 1632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Count(key => !_visibleKeys.Contains(key)) |
| 1632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(key) |
| 1632 | local-declaration | 지역 변수를 선언합니다: var hidden = keys.Count(key => !_visibleKeys.Contains(key)); |
| 1632 | variable-initializer | 변수의 초기값을 지정합니다: hidden = keys.Count(key => !_visibleKeys.Contains(key)) |
| 1633 | conditional-expression | 조건에 따라 결과식을 선택합니다: hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "" |
| 1633 | assignment | 값을 대상에 대입합니다: Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}" |
| 1633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new MenuItem { Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}", IsEnabled = false }) |
| 1633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = $"선택 {keys.Length}점" + (hidden > 0 ? $" · 현재 화면 숨김 {hidden}점 포함" : "") + $"\n{_focusKey ?? keys[0]}", IsEnabled = false } |
| 1634 | assignment | 값을 대상에 대입합니다: IsEnabled = false |
| 1635 | assignment | 값을 대상에 대입합니다: menu.ToolTip = "숨김 선택도 대상에 포함됩니다. 이동 동작은 대상 확인 후 실행합니다." |
| 1636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 1636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 1637 | foreach | 컬렉션 요소를 순회합니다: foreach (var (title, action) in new[] { ("이동만", EN_MANUAL_INSPECTION_UI_ACTION.Move), ("이동 후 측정", EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure) }) { var item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapsh |
| 1643 | assignment | 값을 대상에 대입합니다: Header = title |
| 1643 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title } |
| 1643 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title }; |
| 1643 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = title, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title } |
| 1644 | assignment | 값을 대상에 대입합니다: ToolTip = _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title |
| 1644 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 이동·측정하세요." : title |
| 1645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(item, true) |
| 1646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(action, keys, version)) |
| 1647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(action, keys, version) |
| 1647 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += (_, _) => OperationRequested?.Invoke(this, new(action, keys, version)) |
| 1648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |
| 1650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 1650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 1651 | assignment | 값을 대상에 대입합니다: Header = $"측정 완료 · OK로 변경 · {keys.Length}점" |
| 1651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." } |
| 1651 | local-declaration | 지역 변수를 선언합니다: var force = new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." }; |
| 1651 | variable-initializer | 변수의 초기값을 지정합니다: force = new MenuItem { Header = $"측정 완료 · OK로 변경 · {keys.Length}점", IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." } |
| 1652 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1653 | assignment | 값을 대상에 대입합니다: ToolTip = "기존 유효 편차 또는 최종값을 수동 OK로 확정합니다. 원측정은 보존하며, 값이 없으면 편차를 직접 입력하세요. 보정 저장은 별도입니다." |
| 1654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: force.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(force, true) |
| 1656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version)) |
| 1656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version) |
| 1656 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: force.Click += (_, _) => OperationRequested?.Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, keys, version)) |
| 1657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(force) |
| 1658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) |
| 1658 | local-declaration | 지역 변수를 선언합니다: var focus = _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) ?? _snapshot.Points.First(p => p.Key == keys[0]); |
| 1658 | variable-initializer | 변수의 초기값을 지정합니다: focus = _snapshot.Points.FirstOrDefault(p => p.Key == _focusKey && !p.IsMasked) ?? _snapshot.Points.First(p => p.Key == keys[0]) |
| 1659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.First(p => p.Key == keys[0]) |
| 1660 | assignment | 값을 대상에 대입합니다: Header = "편차 직접 입력 · " + focus.Key |
| 1660 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." } |
| 1660 | local-declaration | 지역 변수를 선언합니다: var edit = new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." }; |
| 1660 | variable-initializer | 변수의 초기값을 지정합니다: edit = new MenuItem { Header = "편차 직접 입력 · " + focus.Key, IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending, ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." } |
| 1661 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && !_snapshot.IsOffsetEditPending |
| 1662 | assignment | 값을 대상에 대입합니다: ToolTip = "숫자 키패드에서 X/Y 편차(µm)를 입력하고 수동 OK로 기록합니다. 측정점 더블클릭도 같은 동작입니다." |
| 1663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edit.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(edit, true) |
| 1665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version)) |
| 1665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version) |
| 1665 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: edit.Click += (_, _) => ValueInputRequested?.Invoke(this, new(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, [focus.Key], version)) |
| 1666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(edit) |
| 1667 | foreach | 컬렉션 요소를 순회합니다: foreach (var (title, action) in new[] { ("현재 위치 한 점 측정", EN_MANUAL_INSPECTION_UI_ACTION.Measure), ("측정 · 출처 상세", EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint) }) { var item = new MenuItem { Header = title + " · " + focus.Key, IsEnable |
| 1673 | assignment | 값을 대상에 대입합니다: Header = title + " · " + focus.Key |
| 1673 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTI… |
| 1673 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACT |
| 1673 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = title + " · " + focus.Key, IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending), ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTION. |
| 1674 | assignment | 값을 대상에 대입합니다: IsEnabled = !_snapshot.IsBusy && (action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint &#124;&#124; !_snapshot.IsOffsetEditPending) |
| 1675 | assignment | 값을 대상에 대입합니다: ToolTip = action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 측정하세요." : title |
| 1675 | conditional-expression | 조건에 따라 결과식을 선택합니다: action == EN_MANUAL_INSPECTION_UI_ACTION.Measure && _snapshot.IsOffsetEditPending ? "통합 보정값을 모델에 저장하거나 편집을 취소한 뒤 측정하세요." : title |
| 1677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(item, true) |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 1679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(action, [focus.Key], version)) |
| 1679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(action, [focus.Key], version) |
| 1679 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += (_, _) => OperationRequested?.Invoke(this, new(action, [focus.Key], version)) |
| 1680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |
| 1682 | assignment | 값을 대상에 대입합니다: ContextMenu = menu |
| 1682 | assignment | 값을 대상에 대입합니다: menu.IsOpen = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowOperationMenu"]
 N0["L1614 if"]
 M -->|포함| N0
 N1["L1617 if"]
 M -->|포함| N1
 N2["L1620 if"]
 M -->|포함| N2
 N3["L1621 if"]
 M -->|포함| N3
 N4["L1623 if"]
 N3 -->|포함| N4
 N5["L1637 foreach"]
 M -->|포함| N5
 N6["L1667 foreach"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnPreviewKeyDown` · L1685–1692

[Drilling.UI/Views/CManualInspectionMapControl.cs:1685–1692](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1685-L1692)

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
| 1687 | base.OnPreviewKeyDown | unresolved | None |
| 1689 | HandleMapKey | candidate | OverloadResolutionFailure |
| 1691 | base.OnPreviewKeyDown | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnPreviewKeyDown(e) |
| 1687 | if | 조건에 따라 분기합니다: if (IsReadOnly) |
| 1687 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1688 | conditional-expression | 조건에 따라 결과식을 선택합니다: e.Key == Key.System ? e.SystemKey : e.Key |
| 1688 | local-declaration | 지역 변수를 선언합니다: var key = e.Key == Key.System ? e.SystemKey : e.Key; |
| 1688 | variable-initializer | 변수의 초기값을 지정합니다: key = e.Key == Key.System ? e.SystemKey : e.Key |
| 1689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HandleMapKey(key, Keyboard.Modifiers, e.IsRepeat) |
| 1689 | if | 조건에 따라 분기합니다: if (HandleMapKey(key, Keyboard.Modifiers, e.IsRepeat)) |
| 1690 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1690 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnPreviewKeyDown(e) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnPreviewKeyDown"]
 N0["L1687 if"]
 M -->|포함| N0
 N1["L1689 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HandleMapKey` · L1694–1712

[Drilling.UI/Views/CManualInspectionMapControl.cs:1694–1712](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1694-L1712)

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
| 1699 | TryCloseOperationMenu | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1714 |
| 1700 | modifiers.HasFlag | unresolved | None |
| 1702 | modifiers.HasFlag | unresolved | None |
| 1703 | PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:353 |
| 1703 | new Vector | unresolved | None |
| 1703 | new Vector | unresolved | None |
| 1703 | new Vector | unresolved | None |
| 1703 | new Vector | unresolved | None |
| 1707 | SelectDirectionalPoint | candidate | OverloadResolutionFailure |
| 1707 | modifiers.HasFlag | unresolved | None |
| 1707 | modifiers.HasFlag | unresolved | None |
| 1708 | modifiers.HasFlag | unresolved | None |
| 1709 | ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1612 |
| 1710 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1698 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen == true) |
| 1699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryCloseOperationMenu() |
| 1699 | return | 호출자에게 값 또는 제어를 반환합니다: return key == Key.Escape && TryCloseOperationMenu(); |
| 1700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Alt) |
| 1700 | if | 조건에 따라 분기합니다: if (modifiers.HasFlag(ModifierKeys.Alt) && key is Key.Left or Key.Right or Key.Up or Key.Down) |
| 1702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1702 | conditional-expression | 조건에 따라 결과식을 선택합니다: modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40 |
| 1702 | local-declaration | 지역 변수를 선언합니다: var step = modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40; |
| 1702 | variable-initializer | 변수의 초기값을 지정합니다: step = modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40 |
| 1703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PanBy(key switch { Key.Left => new Vector(-step, 0), Key.Right => new Vector(step, 0), Key.Up => new Vector(0, -step), _ => new Vector(0, step) }) |
| 1703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-step, 0) |
| 1703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(step, 0) |
| 1703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, -step) |
| 1703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, step) |
| 1703 | switch-expression | 값별 결과식을 선택합니다: key switch { Key.Left => new Vector(-step, 0), Key.Right => new Vector(step, 0), Key.Up => new Vector(0, -step), _ => new Vector(0, step) } |
| 1704 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1706 | if | 조건에 따라 분기합니다: if (key is Key.Left or Key.Right or Key.Up or Key.Down) |
| 1707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectDirectionalPoint(key, modifiers.HasFlag(ModifierKeys.Control), modifiers.HasFlag(ModifierKeys.Shift)) |
| 1707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Control) |
| 1707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1707 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: modifiers.HasFlag(ModifierKeys.Shift) |
| 1708 | if | 조건에 따라 분기합니다: if (key == Key.Space &#124;&#124; key == Key.Apps &#124;&#124; key == Key.F10 && modifiers.HasFlag(ModifierKeys.Shift)) |
| 1709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowOperationMenu() |
| 1709 | if | 조건에 따라 분기합니다: if (!isRepeat) |
| 1709 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(true) |
| 1710 | if | 조건에 따라 분기합니다: if (key == Key.Escape && _gesture) |
| 1710 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1711 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HandleMapKey"]
 N0["L1698 if"]
 M -->|포함| N0
 N1["L1700 if"]
 M -->|포함| N1
 N2["L1703 switch-expression"]
 N1 -->|포함| N2
 N3["L1706 if"]
 M -->|포함| N3
 N4["L1708 if"]
 M -->|포함| N4
 N5["L1709 if"]
 N4 -->|포함| N5
 N6["L1710 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryCloseOperationMenu` · L1714–1720

[Drilling.UI/Views/CManualInspectionMapControl.cs:1714–1720](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1714-L1720)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionMapControl.TryCloseOperationMenu() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:1383:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L361-L361) | TryCloseOperationMenu | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1699–1699](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1699-L1699) | TryCloseOperationMenu | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1718 | Focus | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1716 | if | 조건에 따라 분기합니다: if (ContextMenu?.IsOpen != true) |
| 1716 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1717 | assignment | 값을 대상에 대입합니다: ContextMenu.IsOpen = false |
| 1718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 1719 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryCloseOperationMenu"]
 N0["L1716 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectDirectionalPoint` · L1722–1776

[Drilling.UI/Views/CManualInspectionMapControl.cs:1722–1776](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1722-L1776)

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
| 1724 | CancelGesture | resolved | void Drilling.UI.Views.CManualInspectionMapControl.CancelGesture(bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1794 |
| 1725 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1450 |
| 1726 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:379 |
| 1727 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1727 | _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 1727 | _snapshot.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1730 | _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ToArray<Drilling.UI.Views.CManualInspectionMapControl.Slot>() |
| 1730 | _slots.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1730 | _visibleKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1731 | _pointByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1732 | disabledCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1735 | eligible.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1738 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.First<Drilling.UI.Views.CManualInspectionMapControl.Slot>() |
| 1738 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ThenBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>, System.Collections.Generic.IComparer<string>?) |
| 1738 | eligible.OrderBy(slot => Centre(slot).Y).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.ThenBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, >(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, >) |
| 1738 | eligible.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.OrderBy<Drilling.UI.Views.CManualInspectionMapControl.Slot, >(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, >) |
| 1738 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1738 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1742 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1743 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); return (Slot: slot, Forward: forward, Cross: cr… | unresolved | None |
| 1743 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); return (Slot: slot, Forward: forward, Cross: cr… | unresolved | None |
| 1743 | eligible.Where(slot => slot.Point.Key != current.Point.Key).Select | candidate | OverloadResolutionFailure |
| 1743 | eligible.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1745 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1747 | Math.Abs | candidate | OverloadResolutionFailure |
| 1753 | candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray | unresolved | None |
| 1753 | candidates.Where | unresolved | None |
| 1755 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault | unresolved | None |
| 1755 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select | unresolved | None |
| 1755 | line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy | unresolved | None |
| 1755 | line.OrderByDescending(candidate => candidate.Forward).ThenBy | unresolved | None |
| 1755 | line.OrderByDescending | unresolved | None |
| 1757 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidat… | unresolved | None |
| 1757 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select | unresolved | None |
| 1757 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate.Cross / candidate.Forward)) .ThenBy | unresolved | None |
| 1757 | (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy | unresolved | None |
| 1757 | candidates.Where | unresolved | None |
| 1758 | Math.Sqrt | candidate | OverloadResolutionFailure |
| 1764 | eligible.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1766 | new Rect | unresolved | None |
| 1766 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1766 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1767 | range.Inflate | unresolved | None |
| 1768 | eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1768 | eligible.Where(slot => range.Contains(Centre(slot))).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Select<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, string>) |
| 1768 | eligible.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.Where<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1768 | range.Contains | unresolved | None |
| 1768 | Centre | resolved | Point Centre(Drilling.UI.Views.CManualInspectionMapControl.Slot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1734 |
| 1769 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 1772 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 1772 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 1775 | RevealPoint | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RevealPoint(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1778 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelGesture(false) |
| 1724 | if | 조건에 따라 분기합니다: if (_gesture) |
| 1725 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 1725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo) |
| 1727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Where(cell => !cell.Enabled) |
| 1727 | local-declaration | 지역 변수를 선언합니다: var disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet(); |
| 1727 | variable-initializer | 변수의 초기값을 지정합니다: disabledCells = _snapshot.CellLayouts.Where(cell => !cell.Enabled).Select(cell => cell.CellNo).ToHashSet() |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _visibleKeys.Contains(slot.Point.Key) |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray() |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)) |
| 1730 | local-declaration | 지역 변수를 선언합니다: var eligible = _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray(); |
| 1730 | variable-initializer | 변수의 초기값을 지정합니다: eligible = _slots.Where(slot => _visibleKeys.Contains(slot.Point.Key) && _pointByKey.TryGetValue(slot.Point.Key, out var point) && !point.IsMasked && !disabledCells.Contains(point.CellNo)).ToArray() |
| 1731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.TryGetValue(slot.Point.Key, out var point) |
| 1732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: disabledCells.Contains(point.CellNo) |
| 1733 | if | 조건에 따라 분기합니다: if (eligible.Length == 0) |
| 1733 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey) |
| 1735 | local-declaration | 지역 변수를 선언합니다: var current = eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey); |
| 1735 | variable-initializer | 변수의 초기값을 지정합니다: current = eligible.FirstOrDefault(slot => slot.Point.Key == _focusKey) |
| 1736 | local-declaration | 지역 변수를 선언합니다: Slot? next; |
| 1737 | if | 조건에 따라 분기합니다: if (current is null) |
| 1738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) |
| 1738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y) |
| 1738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1738 | assignment | 값을 대상에 대입합니다: next = eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First() |
| 1738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal).First() |
| 1738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.OrderBy(slot => Centre(slot).Y).ThenBy(slot => Centre(slot).X) .ThenBy(slot => slot.Point.Key, StringComparer.Ordinal) |
| 1740 | else | 앞 조건이 거짓인 경로입니다: else |
| 1742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(current) |
| 1742 | local-declaration | 지역 변수를 선언합니다: var origin = Centre(current); |
| 1742 | variable-initializer | 변수의 초기값을 지정합니다: origin = Centre(current) |
| 1743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key) |
| 1743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.… |
| 1743 | local-declaration | 지역 변수를 선언합니다: var candidates = eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => |
| 1743 | variable-initializer | 변수의 초기값을 지정합니다: candidates = eligible.Where(slot => slot.Point.Key != current.Point.Key).Select(slot => { var delta = Centre(slot) - origin; var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => del |
| 1745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1745 | local-declaration | 지역 변수를 선언합니다: var delta = Centre(slot) - origin; |
| 1745 | variable-initializer | 변수의 초기값을 지정합니다: delta = Centre(slot) - origin |
| 1746 | local-declaration | 지역 변수를 선언합니다: var forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y }; |
| 1746 | switch-expression | 값별 결과식을 선택합니다: direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y } |
| 1746 | variable-initializer | 변수의 초기값을 지정합니다: forward = direction switch { Key.Left => -delta.X, Key.Right => delta.X, Key.Up => -delta.Y, _ => delta.Y } |
| 1747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X) |
| 1747 | conditional-expression | 조건에 따라 결과식을 선택합니다: direction is Key.Left or Key.Right ? delta.Y : delta.X |
| 1747 | local-declaration | 지역 변수를 선언합니다: var cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X); |
| 1747 | variable-initializer | 변수의 초기값을 지정합니다: cross = Math.Abs(direction is Key.Left or Key.Right ? delta.Y : delta.X) |
| 1748 | return | 호출자에게 값 또는 제어를 반환합니다: return (Slot: slot, Forward: forward, Cross: cross); |
| 1752 | conditional-expression | 조건에 따라 결과식을 선택합니다: direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width |
| 1752 | local-declaration | 지역 변수를 선언합니다: var halfBand = (direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width) / 2; |
| 1752 | variable-initializer | 변수의 초기값을 지정합니다: halfBand = (direction is Key.Left or Key.Right ? current.Bounds.Height : current.Bounds.Width) / 2 |
| 1753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray() |
| 1753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7) |
| 1753 | local-declaration | 지역 변수를 선언합니다: var line = candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray(); |
| 1753 | variable-initializer | 변수의 초기값을 지정합니다: line = candidates.Where(candidate => candidate.Cross < halfBand - 1e-7 &#124;&#124; candidate.Cross < 1e-7).ToArray() |
| 1754 | if | 조건에 따라 분기합니다: if (toEnd) |
| 1755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) |
| 1755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward) |
| 1755 | assignment | 값을 대상에 대입합니다: next = line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault() |
| 1755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot).FirstOrDefault() |
| 1755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal).Select(candidate => candidate.Slot) |
| 1755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.OrderByDescending(candidate => candidate.Forward).ThenBy(candidate => candidate.Cross) .ThenBy(candidate => candidate.Slot.Point.Key, StringComparer.Ordinal) |
| 1757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(candidate => candidate.Cross <= candidate.Forward) |
| 1757 | conditional-expression | 조건에 따라 결과식을 선택합니다: line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward) |
| 1757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1757 | assignment | 값을 대상에 대입합니다: next = (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candidate. |
| 1757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (line.Length > 0 ? line : candidates.Where(candidate => candidate.Cross <= candidate.Forward)) .OrderBy(candidate => Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) * (1 + 2 * candida… |
| 1757 | else | 앞 조건이 거짓인 경로입니다: else |
| 1758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(candidate.Forward * candidate.Forward + candidate.Cross * candidate.Cross) |
| 1762 | assignment | 값을 대상에 대입합니다: next ??= current |
| 1763 | if | 조건에 따라 분기합니다: if (next is null) |
| 1763 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) |
| 1764 | conditional-expression | 조건에 따라 결과식을 선택합니다: extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next |
| 1764 | local-declaration | 지역 변수를 선언합니다: var anchor = extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next; |
| 1764 | variable-initializer | 변수의 초기값을 지정합니다: anchor = extend ? eligible.FirstOrDefault(slot => slot.Point.Key == _keyboardAnchorKey) ?? current ?? next : next |
| 1765 | assignment | 값을 대상에 대입합니다: _keyboardAnchorKey = anchor.Point.Key |
| 1766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(Centre(anchor), Centre(next)) |
| 1766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(anchor) |
| 1766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(next) |
| 1766 | local-declaration | 지역 변수를 선언합니다: var range = new Rect(Centre(anchor), Centre(next)); |
| 1766 | variable-initializer | 변수의 초기값을 지정합니다: range = new Rect(Centre(anchor), Centre(next)) |
| 1767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.Inflate(1e-7, 1e-7) |
| 1768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() |
| 1768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key) |
| 1768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: eligible.Where(slot => range.Contains(Centre(slot))) |
| 1768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.Contains(Centre(slot)) |
| 1768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(slot) |
| 1768 | conditional-expression | 조건에 따라 결과식을 선택합니다: extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key] |
| 1768 | local-declaration | 지역 변수를 선언합니다: var keys = extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key]; |
| 1768 | variable-initializer | 변수의 초기값을 지정합니다: keys = extend ? eligible.Where(slot => range.Contains(Centre(slot))).Select(slot => slot.Point.Key).ToArray() : [next.Point.Key] |
| 1769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(keys) |
| 1769 | if | 조건에 따라 분기합니다: if (!_selected.SetEquals(keys) &#124;&#124; _focusKey != next.Point.Key) |
| 1771 | assignment | 값을 대상에 대입합니다: _publishingKeyboardSelection = true |
| 1772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(keys, next.Point.Key)) |
| 1772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(keys, next.Point.Key) |
| 1772 | try | 예외 처리 범위입니다: try |
| 1773 | assignment | 값을 대상에 대입합니다: _publishingKeyboardSelection = false |
| 1773 | finally | 종료 정리 구간입니다: finally |
| 1775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RevealPoint(next.Point.Key) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectDirectionalPoint"]
 N0["L1724 if"]
 M -->|포함| N0
 N1["L1733 if"]
 M -->|포함| N1
 N2["L1737 if"]
 M -->|포함| N2
 N3["L1740 else"]
 N2 -->|포함| N3
 N4["L1746 switch-expression"]
 N3 -->|포함| N4
 N5["L1754 if"]
 N3 -->|포함| N5
 N6["L1757 else"]
 N5 -->|포함| N6
 N7["L1763 if"]
 M -->|포함| N7
 N8["L1769 if"]
 M -->|포함| N8
 N9["L1772 try"]
 N8 -->|포함| N9
 N10["L1773 finally"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Centre` · L1734–1734

[Drilling.UI/Views/CManualInspectionMapControl.cs:1734–1734](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1734-L1734)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1738–1738](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1738-L1738) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1738–1738](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1738-L1738) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1742–1742](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1742-L1742) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1745–1745](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1745-L1745) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1766–1766](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1766-L1766) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1766–1766](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1766-L1766) | Centre | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1768–1768](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1768-L1768) | Centre | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1734 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(slot.Bounds.Left + slot.Bounds.Width / 2, slot.Bounds.Top + slot.Bounds.Height / 2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RevealPoint` · L1778–1792

[Drilling.UI/Views/CManualInspectionMapControl.cs:1778–1792](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1778-L1792)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1201–1201](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1201-L1201) | RevealPoint | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1775–1775](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1775-L1775) | RevealPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1780 | BuildLayout | resolved | void Drilling.UI.Views.CManualInspectionMapControl.BuildLayout() · Drilling.UI/Views/CManualInspectionMapControl.cs:379 |
| 1781 | _slots.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionMapControl.Slot? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionMapControl.Slot>.FirstOrDefault<Drilling.UI.Views.CManualInspectionMapControl.Slot>(System.Func<Drilling.UI.Views.CManualInspectionMapControl.Slot, bool>) |
| 1783 | Screen | resolved | Rect Drilling.UI.Views.CManualInspectionMapControl.Screen(Rect) · Drilling.UI/Views/CManualInspectionMapControl.cs:1247 |
| 1790 | PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:353 |
| 1790 | new | unresolved | None |
| 1791 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildLayout() |
| 1781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _slots.FirstOrDefault(item => item.Point.Key == key) |
| 1781 | local-declaration | 지역 변수를 선언합니다: var slot = _slots.FirstOrDefault(item => item.Point.Key == key); |
| 1781 | variable-initializer | 변수의 초기값을 지정합니다: slot = _slots.FirstOrDefault(item => item.Point.Key == key) |
| 1782 | if | 조건에 따라 분기합니다: if (slot is null &#124;&#124; ActualWidth <= 0 &#124;&#124; ActualHeight <= 0) |
| 1782 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(slot.Bounds) |
| 1783 | local-declaration | 지역 변수를 선언합니다: var rect = Screen(slot.Bounds); |
| 1783 | variable-initializer | 변수의 초기값을 지정합니다: rect = Screen(slot.Bounds) |
| 1784 | local-declaration | 지역 변수를 선언합니다: const double margin = 12; |
| 1784 | variable-initializer | 변수의 초기값을 지정합니다: margin = 12 |
| 1785 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1785 | local-declaration | 지역 변수를 선언합니다: var dx = rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0; |
| 1785 | variable-initializer | 변수의 초기값을 지정합니다: dx = rect.Width > ActualWidth - margin * 2 ? ActualWidth / 2 - (rect.Left + rect.Width / 2) : rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1786 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Left < margin ? margin - rect.Left : rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1786 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Right > ActualWidth - margin ? ActualWidth - margin - rect.Right : 0 |
| 1787 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1787 | local-declaration | 지역 변수를 선언합니다: var dy = rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0; |
| 1787 | variable-initializer | 변수의 초기값을 지정합니다: dy = rect.Height > ActualHeight - margin * 2 ? ActualHeight / 2 - (rect.Top + rect.Height / 2) : rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1788 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Top < margin ? margin - rect.Top : rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1788 | conditional-expression | 조건에 따라 결과식을 선택합니다: rect.Bottom > ActualHeight - margin ? ActualHeight - margin - rect.Bottom : 0 |
| 1789 | if | 조건에 따라 분기합니다: if (dx == 0 && dy == 0) |
| 1789 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PanBy(new(dx, dy)) |
| 1790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(dx, dy) |
| 1791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RevealPoint"]
 N0["L1782 if"]
 M -->|포함| N0
 N1["L1789 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelGesture` · L1794–1805

[Drilling.UI/Views/CManualInspectionMapControl.cs:1794–1805](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1794-L1805)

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
| [Drilling.UI/Views/CManualInspectionMapControl.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L220-L220) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:293–293](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L293-L293) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:338–338](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L338-L338) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:348–348](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L348-L348) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:363–363](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L363-L363) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1369–1369](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1369-L1369) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1371–1371](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1371-L1371) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1397–1397](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1397-L1397) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1529–1529](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1529-L1529) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1570–1570](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1570-L1570) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1594–1594](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1594-L1594) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1616–1616](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1616-L1616) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1710–1710](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1710-L1710) | CancelGesture | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1724–1724](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1724-L1724) | CancelGesture | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1796 | InvalidateClickSelection | resolved | void Drilling.UI.Views.CManualInspectionMapControl.InvalidateClickSelection() · Drilling.UI/Views/CManualInspectionMapControl.cs:1450 |
| 1801 | ReleaseMouseCapture | unresolved | None |
| 1803 | InvalidateVisual | unresolved | None |
| 1804 | RedrawPointerOverlay | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RedrawPointerOverlay() · Drilling.UI/Views/CManualInspectionMapControl.cs:973 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1796 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateClickSelection() |
| 1797 | local-declaration | 지역 변수를 선언합니다: var panChanged = restorePan && _gesture && _panning && _pan != _startPan; |
| 1797 | variable-initializer | 변수의 초기값을 지정합니다: panChanged = restorePan && _gesture && _panning && _pan != _startPan |
| 1798 | assignment | 값을 대상에 대입합니다: _pan = _startPan |
| 1798 | if | 조건에 따라 분기합니다: if (panChanged) |
| 1799 | assignment | 값을 대상에 대입합니다: _gesture = false |
| 1800 | assignment | 값을 대상에 대입합니다: _panning = false |
| 1800 | assignment | 값을 대상에 대입합니다: _moved = false |
| 1800 | assignment | 값을 대상에 대입합니다: _overviewClickCell=null |
| 1801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseMouseCapture() |
| 1801 | if | 조건에 따라 분기합니다: if (IsMouseCaptured) |
| 1802 | assignment | 값을 대상에 대입합니다: Cursor = IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1802 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsPanTool ? Cursors.ScrollAll : Cursors.Cross |
| 1803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 1803 | if | 조건에 따라 분기합니다: if (panChanged) |
| 1804 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RedrawPointerOverlay() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CancelGesture"]
 N0["L1798 if"]
 M -->|포함| N0
 N1["L1801 if"]
 M -->|포함| N1
 N2["L1803 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `BrushesByColor` · L1810–1810

[Drilling.UI/Views/CManualInspectionMapControl.cs:1810–1810](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1810-L1810)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Brush> Drilling.UI.Views.CManualInspectionDrawing.BrushesByColor |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Brush> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1810 | new | resolved | System.Collections.Generic.Dictionary<string, Brush>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 1810 | variable-initializer | 변수의 초기값을 지정합니다: BrushesByColor = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FlatMenuStyles` · L1813–1872

[Drilling.UI/Views/CManualInspectionMapControl.cs:1813–1872](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1813-L1872)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ResourceDictionary Drilling.UI.Views.CManualInspectionDrawing.FlatMenuStyles |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | ResourceDictionary |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1813 | System.Windows.Markup.XamlReader.Parse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1813 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Windows.Markup.XamlReader.Parse(""" <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"> <Style TargetType="ContextMenu"> <Setter Property="OverridesDefaultStyle" Value="True" /> … |
| 1813 | variable-initializer | 변수의 초기값을 지정합니다: FlatMenuStyles = (ResourceDictionary)System.Windows.Markup.XamlReader.Parse(""" <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"> <Style TargetType="ContextMenu"> <Setter Property="OverridesDef |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateContextMenu` · L1874–1880

[Drilling.UI/Views/CManualInspectionMapControl.cs:1874–1880](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1874-L1880)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ContextMenu Drilling.UI.Views.CManualInspectionDrawing.CreateContextMenu(UIElement) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | ContextMenu |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | UIElement | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1876 | new ContextMenu | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1876 | assignment | 값을 대상에 대입합니다: PlacementTarget = owner |
| 1876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ContextMenu { PlacementTarget = owner } |
| 1876 | local-declaration | 지역 변수를 선언합니다: var menu = new ContextMenu { PlacementTarget = owner }; |
| 1876 | variable-initializer | 변수의 초기값을 지정합니다: menu = new ContextMenu { PlacementTarget = owner } |
| 1877 | assignment | 값을 대상에 대입합니다: menu.Resources[key] = FlatMenuStyles[key] |
| 1877 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in FlatMenuStyles.Keys) |
| 1878 | assignment | 값을 대상에 대입합니다: menu.Style = (Style)FlatMenuStyles[typeof(ContextMenu)] |
| 1879 | return | 호출자에게 값 또는 제어를 반환합니다: return menu; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateContextMenu"]
 N0["L1877 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `HeadColors` · L1881–1881

[Drilling.UI/Views/CManualInspectionMapControl.cs:1881–1881](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1881-L1881)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Views.CManualInspectionDrawing.HeadColors |
| 접근/수식자 | Internal / internal, static, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1881 | variable-initializer | 변수의 초기값을 지정합니다: HeadColors = ["#2B7AA7", "#5A9A76", "#A36A9D", "#B38649", "#697DB5", "#B66575", "#5A9BA2", "#8C9454"] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Color` · L1882–1887

[Drilling.UI/Views/CManualInspectionMapControl.cs:1882–1887](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1882-L1887)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:907–907](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L907-L907) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:909–909](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L909-L909) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:981–981](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L981-L981) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1234–1234](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1234-L1234) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1898–1898](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1898-L1898) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1899–1899](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1899-L1899) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1902–1902](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1902-L1902) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1903–1903](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1903-L1903) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1904–1904](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1904-L1904) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1909–1909](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1909-L1909) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1910–1910](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1910-L1910) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1910–1910](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1910-L1910) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1912–1912](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1912-L1912) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1914–1914](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1914-L1914) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1914–1914](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1914-L1914) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1914–1914](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1914-L1914) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1914–1914](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1914-L1914) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1914–1914](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1914-L1914) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1915–1915](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1915-L1915) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1916–1916](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1916-L1916) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1916–1916](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1916-L1916) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1916–1916](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1916-L1916) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1916–1916](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1916-L1916) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1927–1927](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1927-L1927) | Color | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1928–1928](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1928-L1928) | Color | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1674–1674](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1674-L1674) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L308-L308) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L317-L317) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L343-L343) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:344–344](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L344-L344) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L345-L345) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L385-L385) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L638-L638) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:640–640](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L640-L640) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:641–641](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L641-L641) | CManualInspectionDrawing.Color | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:690–690](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L690-L690) | CManualInspectionDrawing.Color | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1884 | BrushesByColor.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Brush>.TryGetValue(string, out Brush) |
| 1885 | new BrushConverter().ConvertFromString | unresolved | None |
| 1885 | new BrushConverter | unresolved | None |
| 1885 | brush.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BrushesByColor.TryGetValue(value, out var existing) |
| 1884 | if | 조건에 따라 분기합니다: if (BrushesByColor.TryGetValue(value, out var existing)) |
| 1884 | return | 호출자에게 값 또는 제어를 반환합니다: return existing; |
| 1885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new BrushConverter().ConvertFromString(value) |
| 1885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new BrushConverter() |
| 1885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: brush.Freeze() |
| 1885 | local-declaration | 지역 변수를 선언합니다: var brush = (SolidColorBrush)new BrushConverter().ConvertFromString(value)!; |
| 1885 | variable-initializer | 변수의 초기값을 지정합니다: brush = (SolidColorBrush)new BrushConverter().ConvertFromString(value)! |
| 1886 | assignment | 값을 대상에 대입합니다: BrushesByColor[value] = brush |
| 1886 | return | 호출자에게 값 또는 제어를 반환합니다: return brush; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Color"]
 N0["L1884 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Resource` · L1888–1888

[Drilling.UI/Views/CManualInspectionMapControl.cs:1888–1888](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1888-L1888)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | FrameworkElement | None | False /  |
| key | string | None | False /  |
| fallback | Brush | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1899–1899](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1899-L1899) | Resource | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1888 | owner.TryFindResource | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1888 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.TryFindResource(key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Level` · L1889–1893

[Drilling.UI/Views/CManualInspectionMapControl.cs:1889–1893](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1889-L1893)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1913–1913](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1913-L1913) | Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:459–459](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L459-L459) | CManualInspectionDrawing.Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:533–533](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L533-L533) | CManualInspectionDrawing.Level | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:550–550](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml.cs#L550-L550) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L94-L94) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L61-L61) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L63-L63) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L66-L66) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L69-L69) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L71-L71) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L75-L75) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L76-L76) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L146-L146) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L35-L35) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L36-L36) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/OffsetInitCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L24-L24) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L59-L59) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L48-L48) | CManualInspectionDrawing.Level | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L58-L58) | CManualInspectionDrawing.Level | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1892 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1891 | if | 조건에 따라 분기합니다: if (point.IsMeasurementOffsetInitialized &#124;&#124; !point.HasMeasurementHistory) |
| 1891 | return | 호출자에게 값 또는 제어를 반환합니다: return -1; |
| 1892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(point.MeasurementXUm, point.MeasurementYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) |
| 1892 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionLevels.Evaluate(point.MeasurementXUm, point.MeasurementYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) ?? -1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Level"]
 N0["L1891 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppliedLevel` · L1894–1895

[Drilling.UI/Views/CManualInspectionMapControl.cs:1894–1895](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1894-L1895)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1900–1900](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1900-L1900) | AppliedLevel | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L66-L66) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L264-L264) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L302-L302) | CManualInspectionDrawing.AppliedLevel | False |
| [tests/ManualInspection/UiHarness/Program.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L303-L303) | CManualInspectionDrawing.AppliedLevel | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1895 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1894 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked &#124;&#124; point.IsMeasurementOffsetInitialized &#124;&#124; !point.HasAppliedOffset ? -1 : CManualInspectionLevels.Evaluate(point.BaseXUm, point.BaseYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) ?? -1 |
| 1895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(point.BaseXUm, point.BaseYUm, snapshot.LevelMetric, snapshot.LevelBoundsUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PointBrush` · L1896–1917

[Drilling.UI/Views/CManualInspectionMapControl.cs:1896–1917](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1896-L1917)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.PointBrush(FrameworkElement, Drilling.UI.Views.CManualInspectionUiPoint, string, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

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
| 1898 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1899 | Resource | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Resource(FrameworkElement, string, Brush) · Drilling.UI/Views/CManualInspectionMapControl.cs:1888 |
| 1899 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1900 | LevelBrush | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1925 |
| 1900 | AppliedLevel | resolved | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1894 |
| 1902 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1903 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1904 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1907 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1907 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1908 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1908 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1908 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1908 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1909 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1910 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1910 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1912 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1912 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1913 | LevelBrush | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1925 |
| 1913 | Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1889 |
| 1914 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1914 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1914 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1914 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1914 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1915 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1916 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1916 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1916 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1916 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1898 | if | 조건에 따라 분기합니다: if (mode == "offsetplain") |
| 1898 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#DBE4EA"); |
| 1899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Resource(owner, "ReviewMaskBackgroundBrush", Color("#EFF2F5")) |
| 1899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#EFF2F5") |
| 1899 | if | 조건에 따라 분기합니다: if (point.IsMasked) |
| 1899 | return | 호출자에게 값 또는 제어를 반환합니다: return Resource(owner, "ReviewMaskBackgroundBrush", Color("#EFF2F5")); |
| 1900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelBrush(AppliedLevel(point, snapshot), snapshot) |
| 1900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppliedLevel(point, snapshot) |
| 1900 | if | 조건에 따라 분기합니다: if (mode == "applied") |
| 1900 | return | 호출자에게 값 또는 제어를 반환합니다: return LevelBrush(AppliedLevel(point, snapshot), snapshot); |
| 1902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1902 | if | 조건에 따라 분기합니다: if (point.WorkingJudge == "NG") |
| 1902 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D16776"); |
| 1903 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D39A45") |
| 1903 | if | 조건에 따라 분기합니다: if (point.WorkingJudge == "ERROR") |
| 1903 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D39A45"); |
| 1904 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1904 | if | 조건에 따라 분기합니다: if (point.IsMeasurementOffsetInitialized) |
| 1904 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#DBE4EA"); |
| 1905 | if | 조건에 따라 분기합니다: if (mode == "offsetdiff") |
| 1907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateDeltaXUm ?? 0) |
| 1907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateDeltaYUm ?? 0) |
| 1907 | local-declaration | 지역 변수를 선언합니다: var dx=Math.Abs(point.CandidateDeltaXUm ?? 0); |
| 1907 | local-declaration | 지역 변수를 선언합니다: var dy=Math.Abs(point.CandidateDeltaYUm ?? 0); |
| 1907 | variable-initializer | 변수의 초기값을 지정합니다: dx=Math.Abs(point.CandidateDeltaXUm ?? 0) |
| 1907 | variable-initializer | 변수의 초기값을 지정합니다: dy=Math.Abs(point.CandidateDeltaYUm ?? 0) |
| 1908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(dx,dy) |
| 1908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)) |
| 1908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateXUm ?? point.BaseXUm) |
| 1908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.CandidateYUm ?? point.BaseYUm) |
| 1908 | local-declaration | 지역 변수를 선언합니다: var change=Math.Max(dx,dy); |
| 1908 | local-declaration | 지역 변수를 선언합니다: var total=Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)); |
| 1908 | variable-initializer | 변수의 초기값을 지정합니다: change=Math.Max(dx,dy) |
| 1908 | variable-initializer | 변수의 초기값을 지정합니다: total=Math.Max(Math.Abs(point.CandidateXUm ?? point.BaseXUm),Math.Abs(point.CandidateYUm ?? point.BaseYUm)) |
| 1909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1909 | if | 조건에 따라 분기합니다: if (change>snapshot.DeltaLimitUm+1e-9&#124;&#124;total>snapshot.TotalLimitUm+1e-9) |
| 1909 | return | 호출자에게 값 또는 제어를 반환합니다: return Color("#D16776"); |
| 1910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#4A8FD8") |
| 1910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#AAB7C4") |
| 1910 | conditional-expression | 조건에 따라 결과식을 선택합니다: change>5e-4?Color("#4A8FD8"):Color("#AAB7C4") |
| 1910 | return | 호출자에게 값 또는 제어를 반환합니다: return change>5e-4?Color("#4A8FD8"):Color("#AAB7C4"); |
| 1912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(HeadColors[Math.Max(0, point.HeadNo - 1) % HeadColors.Length]) |
| 1912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.HeadNo - 1) |
| 1912 | if | 조건에 따라 분기합니다: if (mode == "head") |
| 1912 | return | 호출자에게 값 또는 제어를 반환합니다: return Color(HeadColors[Math.Max(0, point.HeadNo - 1) % HeadColors.Length]); |
| 1913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelBrush(Level(point, snapshot), snapshot) |
| 1913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Level(point, snapshot) |
| 1913 | if | 조건에 따라 분기합니다: if (mode is "level" or "offsetpreview") |
| 1913 | return | 호출자에게 값 또는 제어를 반환합니다: return LevelBrush(Level(point, snapshot), snapshot); |
| 1914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#3B9870") |
| 1914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#7899A8") |
| 1914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#77A6CD") |
| 1914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#A482BE") |
| 1914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1914 | if | 조건에 따라 분기합니다: if (mode == "source") |
| 1914 | return | 호출자에게 값 또는 제어를 반환합니다: return point.Source switch { "MEASURED" => Color("#3B9870"), "IMPORTED" => Color("#7899A8"), "INTERPOLATED" => Color("#77A6CD"), "MANUAL" => Color("#A482BE"), _ => Color("#DBE4EA") }; |
| 1914 | switch-expression | 값별 결과식을 선택합니다: point.Source switch { "MEASURED" => Color("#3B9870"), "IMPORTED" => Color("#7899A8"), "INTERPOLATED" => Color("#77A6CD"), "MANUAL" => Color("#A482BE"), _ => Color("#DBE4EA") } |
| 1915 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#638CA8") |
| 1915 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.UsesAppliedMeasurement ? Color("#638CA8") : point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") } |
| 1915 | return | 호출자에게 값 또는 제어를 반환합니다: return point.UsesAppliedMeasurement ? Color("#638CA8") : point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") }; |
| 1916 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#3B9870") |
| 1916 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D16776") |
| 1916 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#D39A45") |
| 1916 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |
| 1916 | switch-expression | 값별 결과식을 선택합니다: point.WorkingJudge switch { "OK" => Color("#3B9870"), "NG" => Color("#D16776"), "ERROR" => Color("#D39A45"), _ => Color("#DBE4EA") } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PointBrush"]
 N0["L1898 if"]
 M -->|포함| N0
 N1["L1899 if"]
 M -->|포함| N1
 N2["L1900 if"]
 M -->|포함| N2
 N3["L1902 if"]
 M -->|포함| N3
 N4["L1903 if"]
 M -->|포함| N4
 N5["L1904 if"]
 M -->|포함| N5
 N6["L1905 if"]
 M -->|포함| N6
 N7["L1909 if"]
 N6 -->|포함| N7
 N8["L1912 if"]
 M -->|포함| N8
 N9["L1913 if"]
 M -->|포함| N9
 N10["L1914 if"]
 M -->|포함| N10
 N11["L1914 switch-expression"]
 M -->|포함| N11
 N12["L1916 switch-expression"]
 M -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MeasurementOrigin` · L1918–1924

[Drilling.UI/Views/CManualInspectionMapControl.cs:1918–1924](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1918-L1924)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1492–1492](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1492-L1492) | CManualInspectionDrawing.MeasurementOrigin | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:498–498](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L498-L498) | CManualInspectionDrawing.MeasurementOrigin | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1918 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? "사용 제외" : point.IsMeasurementOffsetInitialized ? "측정 보정 초기화 · 새 측정 전" : point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" :  |
| 1919 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMeasurementOffsetInitialized ? "측정 보정 초기화 · 새 측정 전" : point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED"  |
| 1920 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsProxy ? "대표값 복사 · " + point.ReferenceKey : point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1921 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.UsesAppliedMeasurement ? "기존 측정 보정 기반" : point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1922 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Source == "IMPORTED" ? "불러온 측정 결과" : point.Source == "MEASURED" ? "실측" : "측정 전" |
| 1923 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Source == "MEASURED" ? "실측" : "측정 전" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LevelBrush` · L1925–1928

[Drilling.UI/Views/CManualInspectionMapControl.cs:1925–1928](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1925-L1928)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Views.CManualInspectionDrawing.LevelBrush(int, Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| level | int | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1900–1900](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1900-L1900) | LevelBrush | False |
| [Drilling.UI/Views/CManualInspectionMapControl.cs:1913–1913](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1913-L1913) | LevelBrush | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1927 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1928 | Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1926 | conditional-expression | 조건에 따라 결과식을 선택합니다: level >= 0 && level < snapshot.LevelColors.Count ? Color(snapshot.LevelColors[level]) : Color("#DBE4EA") |
| 1927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color(snapshot.LevelColors[level]) |
| 1928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color("#DBE4EA") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Marker` · L1929–1947

[Drilling.UI/Views/CManualInspectionMapControl.cs:1929–1947](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1929-L1947)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionDrawing.Marker(DrawingContext, Point, double, Brush, string, bool) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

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
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:347–348](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L347-L348) | CManualInspectionDrawing.Marker | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionScatterControl.cs#L386-L386) | CManualInspectionDrawing.Marker | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1931 | new Pen | unresolved | None |
| 1933 | dc.DrawRectangle | unresolved | None |
| 1933 | new Rect | unresolved | None |
| 1936 | new StreamGeometry | unresolved | None |
| 1937 | geometry.Open | unresolved | None |
| 1939 | drawing.BeginFigure | unresolved | None |
| 1939 | new Point | unresolved | None |
| 1940 | drawing.LineTo | unresolved | None |
| 1940 | new Point | unresolved | None |
| 1941 | drawing.LineTo | unresolved | None |
| 1941 | new Point | unresolved | None |
| 1942 | drawing.LineTo | unresolved | None |
| 1942 | new Point | unresolved | None |
| 1944 | geometry.Freeze | unresolved | None |
| 1944 | dc.DrawGeometry | unresolved | None |
| 1946 | dc.DrawEllipse | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1931 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(color, 1.5) |
| 1931 | conditional-expression | 조건에 따라 결과식을 선택합니다: hollow ? new Pen(color, 1.5) : null |
| 1931 | local-declaration | 지역 변수를 선언합니다: var pen = hollow ? new Pen(color, 1.5) : null; |
| 1931 | variable-initializer | 변수의 초기값을 지정합니다: pen = hollow ? new Pen(color, 1.5) : null |
| 1932 | conditional-expression | 조건에 따라 결과식을 선택합니다: hollow ? null : color |
| 1932 | local-declaration | 지역 변수를 선언합니다: var fill = hollow ? null : color; |
| 1932 | variable-initializer | 변수의 초기값을 지정합니다: fill = hollow ? null : color |
| 1933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawRectangle(fill, pen, new Rect(at.X - radius, at.Y - radius, radius * 2, radius * 2)) |
| 1933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(at.X - radius, at.Y - radius, radius * 2, radius * 2) |
| 1933 | if | 조건에 따라 분기합니다: if (shape == "square") |
| 1934 | else | 앞 조건이 거짓인 경로입니다: else |
| 1934 | if | 조건에 따라 분기합니다: if (shape == "diamond") |
| 1936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 1936 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 1936 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 1937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 1937 | variable-initializer | 변수의 초기값을 지정합니다: drawing = geometry.Open() |
| 1937 | using | 자원 사용과 정리 범위를 지정합니다: using (var drawing = geometry.Open()) |
| 1939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.BeginFigure(new Point(at.X, at.Y - radius), !hollow, true) |
| 1939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X, at.Y - radius) |
| 1940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X + radius, at.Y), true, false) |
| 1940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X + radius, at.Y) |
| 1941 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X, at.Y + radius), true, false) |
| 1941 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X, at.Y + radius) |
| 1942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.LineTo(new Point(at.X - radius, at.Y), true, false) |
| 1942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(at.X - radius, at.Y) |
| 1944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 1944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawGeometry(fill, pen, geometry) |
| 1946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawEllipse(fill, pen, at, radius, radius) |
| 1946 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Marker"]
 N0["L1933 if"]
 M -->|포함| N0
 N1["L1934 else"]
 N0 -->|포함| N1
 N2["L1934 if"]
 N0 -->|포함| N2
 N3["L1937 using"]
 N1 -->|포함| N3
 N4["L1946 else"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Text` · L1948–1957

[Drilling.UI/Views/CManualInspectionMapControl.cs:1948–1957](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1948-L1957)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionDrawing.Text(DrawingContext, FrameworkElement, string, Point, double, Brush?, bool, double, bool) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:102944:ClassDeclaration |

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
| 1951 | new FormattedText | unresolved | None |
| 1952 | new Typeface | unresolved | None |
| 1952 | new FontFamily | unresolved | None |
| 1953 | VisualTreeHelper.GetDpi | unresolved | None |
| 1954 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1954 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1956 | drawing.DrawText | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, … |
| 1951 | local-declaration | 지역 변수를 선언합니다: var ft = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, c |
| 1951 | variable-initializer | 변수의 초기값을 지정합니다: ft = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal), size, color |
| 1952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Typeface(new FontFamily("Segoe UI"), FontStyles.Normal, bold ? FontWeights.SemiBold : FontWeights.Normal, FontStretches.Normal) |
| 1952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FontFamily("Segoe UI") |
| 1952 | conditional-expression | 조건에 따라 결과식을 선택합니다: bold ? FontWeights.SemiBold : FontWeights.Normal |
| 1953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualTreeHelper.GetDpi(owner) |
| 1954 | assignment | 값을 대상에 대입합니다: ft.MaxTextWidth = Math.Max(1, maxWidth) |
| 1954 | assignment | 값을 대상에 대입합니다: ft.Trimming = TextTrimming.CharacterEllipsis |
| 1954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(maxWidth) |
| 1954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, maxWidth) |
| 1954 | if | 조건에 따라 분기합니다: if (double.IsFinite(maxWidth)) |
| 1955 | assignment | 값을 대상에 대입합니다: ft.MaxLineCount = 1 |
| 1955 | if | 조건에 따라 분기합니다: if (singleLine) |
| 1956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.DrawText(ft, origin) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Text"]
 N0["L1954 if"]
 M -->|포함| N0
 N1["L1955 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetClassNameCore` · L1963–1963

[Drilling.UI/Views/CManualInspectionMapControl.cs:1963–1963](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1963-L1963)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSurfacePeer.GetClassNameCore() |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:113755:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1963 | Owner.GetType | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Owner.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAutomationControlTypeCore` · L1964–1964

[Drilling.UI/Views/CManualInspectionMapControl.cs:1964–1964](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionMapControl.cs#L1964-L1964)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | AutomationControlType Drilling.UI.Views.CManualInspectionSurfacePeer.GetAutomationControlTypeCore() |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | AutomationControlType |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionMapControl.cs:113755:ClassDeclaration |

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
