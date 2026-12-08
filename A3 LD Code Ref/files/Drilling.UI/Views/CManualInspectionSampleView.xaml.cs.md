# Drilling.UI/Views/CManualInspectionSampleView.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 5619eea2e9a9dcbdec98ed95efa516e3a32857408dc22fe81251b1ab7ccc05b0 |
| 파일 분류 | code |
| 원본 크기/행 | 82,020 bytes / 1,667 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/0dc04d7fccc2837cafd5.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSampleView | ClassDeclaration | 12–1667 | CManualInspectionSampleView: UserControl |
| ViewChoice | RecordDeclaration | 26–35 | ViewChoice |
| InspectionHeadChoice | ClassDeclaration | 37–42 | InspectionHeadChoice |
| InspectionProjection | RecordDeclaration | 44–47 | InspectionProjection |
| PreviewPointIndex | RecordDeclaration | 49–51 | PreviewPointIndex |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| InspectionPreviewProviderProperty | FieldDeclaration | L14–18 | DependencyProperty Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProviderProperty |
| InspectionPreviewProvider | PropertyDeclaration | L20–24 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProvider |
| get_InspectionPreviewProvider | GetAccessorDeclaration | L22–22 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProvider.get |
| set_InspectionPreviewProvider | SetAccessorDeclaration | L23–23 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProvider.set |
| Label | PropertyDeclaration | L28–33 | string Drilling.UI.Views.CManualInspectionSampleView.ViewChoice.Label |
| ToString | MethodDeclaration | L34–34 | string Drilling.UI.Views.CManualInspectionSampleView.ViewChoice.ToString() |
| Number | PropertyDeclaration | L39–39 | int Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Number |
| get_Number | GetAccessorDeclaration | L39–39 | int Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Number.get |
| Label | PropertyDeclaration | L40–40 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Label |
| IsSelected | PropertyDeclaration | L41–41 | bool Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected |
| get_IsSelected | GetAccessorDeclaration | L41–41 | bool Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected.get |
| set_IsSelected | SetAccessorDeclaration | L41–41 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected.set |
| ResultEditMode | FieldDeclaration | L53–53 | string Drilling.UI.Views.CManualInspectionSampleView.ResultEditMode |
| InspectionModes | FieldDeclaration | L54–54 | string[] Drilling.UI.Views.CManualInspectionSampleView.InspectionModes |
| GlassLineToleranceMm | FieldDeclaration | L55–55 | double Drilling.UI.Views.CManualInspectionSampleView.GlassLineToleranceMm |
| _controller | FieldDeclaration | L57–57 | Drilling.UI.Views.IManualInspectionController? Drilling.UI.Views.CManualInspectionSampleView._controller |
| _snapshot | FieldDeclaration | L58–58 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.CManualInspectionSampleView._snapshot |
| _selected | FieldDeclaration | L59–59 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView._selected |
| _inspectionHeads | FieldDeclaration | L60–60 | System.Collections.Generic.HashSet<int> Drilling.UI.Views.CManualInspectionSampleView._inspectionHeads |
| _focusKey | FieldDeclaration | L61–61 | string? Drilling.UI.Views.CManualInspectionSampleView._focusKey |
| _workspaceIdentity | FieldDeclaration | L62–62 | string Drilling.UI.Views.CManualInspectionSampleView._workspaceIdentity |
| _viewChoiceSignature | FieldDeclaration | L63–63 | string Drilling.UI.Views.CManualInspectionSampleView._viewChoiceSignature |
| _inspectionHeadSignature | FieldDeclaration | L64–64 | string Drilling.UI.Views.CManualInspectionSampleView._inspectionHeadSignature |
| _viewBasis | FieldDeclaration | L65–65 | string Drilling.UI.Views.CManualInspectionSampleView._viewBasis |
| _inspectionMode | FieldDeclaration | L66–66 | string Drilling.UI.Views.CManualInspectionSampleView._inspectionMode |
| _selectionScope | FieldDeclaration | L67–67 | string Drilling.UI.Views.CManualInspectionSampleView._selectionScope |
| _selectedCell | FieldDeclaration | L68–68 | int Drilling.UI.Views.CManualInspectionSampleView._selectedCell |
| _selectedHead | FieldDeclaration | L69–69 | int Drilling.UI.Views.CManualInspectionSampleView._selectedHead |
| _inspectionFilterEnabled | FieldDeclaration | L70–70 | bool Drilling.UI.Views.CManualInspectionSampleView._inspectionFilterEnabled |
| _refreshPending | FieldDeclaration | L71–71 | int Drilling.UI.Views.CManualInspectionSampleView._refreshPending |
| _attached | FieldDeclaration | L72–72 | bool Drilling.UI.Views.CManualInspectionSampleView._attached |
| _updating | FieldDeclaration | L73–73 | bool Drilling.UI.Views.CManualInspectionSampleView._updating |
| _resultDispersion | FieldDeclaration | L74–74 | bool Drilling.UI.Views.CManualInspectionSampleView._resultDispersion |
| _offsetDispersion | FieldDeclaration | L75–75 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetDispersion |
| _offsetCollapsed | FieldDeclaration | L76–76 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetCollapsed |
| _levelLegendSignature | FieldDeclaration | L77–77 | string Drilling.UI.Views.CManualInspectionSampleView._levelLegendSignature |
| _offsetScatterSource | FieldDeclaration | L78–78 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._offsetScatterSource |
| _offsetScatterPoints | FieldDeclaration | L79–79 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._offsetScatterPoints |
| _offsetScatterScope | FieldDeclaration | L80–80 | string Drilling.UI.Views.CManualInspectionSampleView._offsetScatterScope |
| _resultAxisInitialized | FieldDeclaration | L81–81 | bool Drilling.UI.Views.CManualInspectionSampleView._resultAxisInitialized |
| _offsetAxisInitialized | FieldDeclaration | L82–82 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetAxisInitialized |
| _syncingMapScroll | FieldDeclaration | L83–83 | bool Drilling.UI.Views.CManualInspectionSampleView._syncingMapScroll |
| _resetMapScrollPending | FieldDeclaration | L84–84 | bool Drilling.UI.Views.CManualInspectionSampleView._resetMapScrollPending |
| _mapCanvasUpdatePending | FieldDeclaration | L85–85 | int Drilling.UI.Views.CManualInspectionSampleView._mapCanvasUpdatePending |
| _mapCanvasScope | FieldDeclaration | L86–86 | string Drilling.UI.Views.CManualInspectionSampleView._mapCanvasScope |
| _inspectionPreviewPreparationCancellation | FieldDeclaration | L87–87 | System.Threading.CancellationTokenSource? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewPreparationCancellation |
| _inspectionPreview | FieldDeclaration | L88–88 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CManualInspectionSampleView._inspectionPreview |
| _inspectionPreviewCacheProvider | FieldDeclaration | L89–89 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheProvider |
| _inspectionPreviewCacheSource | FieldDeclaration | L90–90 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheSource |
| _inspectionPreviewRequestSignature | FieldDeclaration | L91–91 | string Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewRequestSignature |
| _roughRepresentativeOverrides | FieldDeclaration | L92–92 | System.Collections.Generic.Dictionary<(string Scope, int HeadNo, int CellNo), string> Drilling.UI.Views.CManualInspectionSampleView._roughRepresentativeOverrides |
| _basisPointSource | FieldDeclaration | L93–93 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._basisPointSource |
| _basisPointCacheKey | FieldDeclaration | L94–94 | string Drilling.UI.Views.CManualInspectionSampleView._basisPointCacheKey |
| _basisPointCache | FieldDeclaration | L95–95 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView._basisPointCache |
| _inspectionProjectionSource | FieldDeclaration | L96–96 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionSource |
| _inspectionProjectionPreview | FieldDeclaration | L97–97 | Drilling.UI.Views.CSampleInspectionPreview? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionPreview |
| _inspectionProjectionMode | FieldDeclaration | L98–98 | string Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionMode |
| _inspectionProjectionBeam | FieldDeclaration | L99–99 | int Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionBeam |
| _inspectionProjectionSelection | FieldDeclaration | L100–100 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionSelection |
| _inspectionProjection | FieldDeclaration | L101–101 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView._inspectionProjection |
| _resultPointBasisSource | FieldDeclaration | L102–102 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._resultPointBasisSource |
| _resultPointProjection | FieldDeclaration | L103–103 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection? Drilling.UI.Views.CManualInspectionSampleView._resultPointProjection |
| _filteredResultPointCache | FieldDeclaration | L104–104 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView._filteredResultPointCache |
| _renderedResultPoints | FieldDeclaration | L105–105 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._renderedResultPoints |
| _renderedOffsetPoints | FieldDeclaration | L106–106 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._renderedOffsetPoints |
| _reviewViewerWindow | FieldDeclaration | L107–107 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow? Drilling.UI.Views.CManualInspectionSampleView._reviewViewerWindow |
| _sampleStartClickInProgress | FieldDeclaration | L108–108 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleStartClickInProgress |
| _sampleResultPending | FieldDeclaration | L109–109 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleResultPending |
| _loadedSampleResult | FieldDeclaration | L110–110 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._loadedSampleResult |
| _sampleDisplayFrame | FieldDeclaration | L111–111 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._sampleDisplayFrame |
| _sampleDisplayPoints | FieldDeclaration | L112–112 | System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)> Drilling.UI.Views.CManualInspectionSampleView._sampleDisplayPoints |
| RoughReferenceConfirmation | PropertyDeclaration | L114–115 | System.Func<string, string, bool> Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation |
| get_RoughReferenceConfirmation | GetAccessorDeclaration | L114–114 | System.Func<string, string, bool> Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation.get |
| set_RoughReferenceConfirmation | SetAccessorDeclaration | L114–114 | void Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation.set |
| FineSelectionBlockedNotice | PropertyDeclaration | L116–117 | System.Action<string, string> Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice |
| get_FineSelectionBlockedNotice | GetAccessorDeclaration | L116–116 | System.Action<string, string> Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice.get |
| set_FineSelectionBlockedNotice | SetAccessorDeclaration | L116–116 | void Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice.set |
| .ctor | ConstructorDeclaration | L119–133 | Drilling.UI.Views.CManualInspectionSampleView.CManualInspectionSampleView() |
| InspectionPreviewProviderChanged | MethodDeclaration | L135–148 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProviderChanged(DependencyObject, DependencyPropertyChangedEventArgs) |
| View_Loaded | MethodDeclaration | L150–158 | void Drilling.UI.Views.CManualInspectionSampleView.View_Loaded(object, RoutedEventArgs) |
| View_Unloaded | MethodDeclaration | L160–171 | void Drilling.UI.Views.CManualInspectionSampleView.View_Unloaded(object, RoutedEventArgs) |
| PrepareInspectionPreviewAsync | MethodDeclaration | L173–199 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() |
| View_DataContextChanged | MethodDeclaration | L201–207 | void Drilling.UI.Views.CManualInspectionSampleView.View_DataContextChanged(object, DependencyPropertyChangedEventArgs) |
| AttachController | MethodDeclaration | L209–215 | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() |
| DetachController | MethodDeclaration | L217–221 | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() |
| Controller_Changed | MethodDeclaration | L223–232 | void Drilling.UI.Views.CManualInspectionSampleView.Controller_Changed(object?, System.EventArgs) |
| Refresh | MethodDeclaration | L234–303 | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() |
| CellSelector_SelectionChanged | MethodDeclaration | L305–321 | void Drilling.UI.Views.CManualInspectionSampleView.CellSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| GlassCellPreviewLabel_Click | MethodDeclaration | L323–331 | void Drilling.UI.Views.CManualInspectionSampleView.GlassCellPreviewLabel_Click(object, RoutedEventArgs) |
| CellBasisMode_Click | MethodDeclaration | L333–333 | void Drilling.UI.Views.CManualInspectionSampleView.CellBasisMode_Click(object, RoutedEventArgs) |
| HeadBasisMode_Click | MethodDeclaration | L334–334 | void Drilling.UI.Views.CManualInspectionSampleView.HeadBasisMode_Click(object, RoutedEventArgs) |
| InspectionBasisMode_Click | MethodDeclaration | L335–347 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionBasisMode_Click(object, RoutedEventArgs) |
| ResultEditOnlyNg | PropertyDeclaration | L349–349 | bool Drilling.UI.Views.CManualInspectionSampleView.ResultEditOnlyNg |
| ResultEditLevel | PropertyDeclaration | L350–351 | int Drilling.UI.Views.CManualInspectionSampleView.ResultEditLevel |
| HasResultViewFilter | PropertyDeclaration | L352–353 | bool Drilling.UI.Views.CManualInspectionSampleView.HasResultViewFilter |
| ResultEditViewFilter_Click | MethodDeclaration | L355–355 | void Drilling.UI.Views.CManualInspectionSampleView.ResultEditViewFilter_Click(object, RoutedEventArgs) |
| ResultLevelSelector_SelectionChanged | MethodDeclaration | L357–360 | void Drilling.UI.Views.CManualInspectionSampleView.ResultLevelSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| RefreshResultEditViewFilters | MethodDeclaration | L362–368 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() |
| ResetResultEditViewFilters | MethodDeclaration | L370–377 | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() |
| SetViewBasis | MethodDeclaration | L379–387 | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) |
| InspectionModeSelector_SelectionChanged | MethodDeclaration | L389–415 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionModeSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| UsesModeDefinedInspectionTargets | MethodDeclaration | L417–418 | bool Drilling.UI.Views.CManualInspectionSampleView.UsesModeDefinedInspectionTargets(string) |
| ClearTransientMapSelection | MethodDeclaration | L420–426 | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() |
| InspectionHeadToggle_Click | MethodDeclaration | L428–435 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadToggle_Click(object, RoutedEventArgs) |
| UpdateInspectionHeadSelectionText | MethodDeclaration | L437–447 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() |
| RoughScope_Click | MethodDeclaration | L449–453 | void Drilling.UI.Views.CManualInspectionSampleView.RoughScope_Click(object, RoutedEventArgs) |
| InspectionOption_Click | MethodDeclaration | L455–455 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionOption_Click(object, RoutedEventArgs) |
| BeamSelector_SelectionChanged | MethodDeclaration | L456–456 | void Drilling.UI.Views.CManualInspectionSampleView.BeamSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| SelectionScope_Click | MethodDeclaration | L458–472 | void Drilling.UI.Views.CManualInspectionSampleView.SelectionScope_Click(object, RoutedEventArgs) |
| RefreshInspectionView | MethodDeclaration | L474–485 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() |
| UpdateInspectionOptions | MethodDeclaration | L487–501 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() |
| ResultMap_SelectionRequested | MethodDeclaration | L503–528 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMap_SelectionRequested(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| SampleReviewResultsChanged | MethodDeclaration | L530–533 | void Drilling.UI.Views.CManualInspectionSampleView.SampleReviewResultsChanged(object?, System.EventArgs) |
| ApplyScopedSelection | MethodDeclaration | L535–547 | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScopedSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| ExpandScopedSelectionKeys | MethodDeclaration | L549–608 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ExpandScopedSelectionKeys(System.Collections.Generic.IReadOnlyList<string>) |
| IsSelectedGlassLine | LocalFunctionStatement | L597–604 | bool IsSelectedGlassLine(double) |
| BuildCellModelIdentities | MethodDeclaration | L610–626 | System.Collections.Generic.Dictionary<int, string> Drilling.UI.Views.CManualInspectionSampleView.BuildCellModelIdentities(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) |
| TryBlockFineSelectionChange | MethodDeclaration | L628–651 | bool Drilling.UI.Views.CManualInspectionSampleView.TryBlockFineSelectionChange(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| TryChangeRoughRepresentative | MethodDeclaration | L653–685 | bool Drilling.UI.Views.CManualInspectionSampleView.TryChangeRoughRepresentative(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| ResultMapMode_Click | MethodDeclaration | L687–687 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMapMode_Click(object, RoutedEventArgs) |
| ResultDispersionMode_Click | MethodDeclaration | L688–688 | void Drilling.UI.Views.CManualInspectionSampleView.ResultDispersionMode_Click(object, RoutedEventArgs) |
| OffsetMapMode_Click | MethodDeclaration | L689–689 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetMapMode_Click(object, RoutedEventArgs) |
| OffsetDispersionMode_Click | MethodDeclaration | L690–690 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetDispersionMode_Click(object, RoutedEventArgs) |
| OffsetCollapse_Click | MethodDeclaration | L691–691 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetCollapse_Click(object, RoutedEventArgs) |
| OffsetExpand_Click | MethodDeclaration | L692–692 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetExpand_Click(object, RoutedEventArgs) |
| ResultScatterAxisApply_Click | MethodDeclaration | L693–694 | void Drilling.UI.Views.CManualInspectionSampleView.ResultScatterAxisApply_Click(object, RoutedEventArgs) |
| OffsetScatterAxisApply_Click | MethodDeclaration | L695–696 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterAxisApply_Click(object, RoutedEventArgs) |
| SetResultMode | MethodDeclaration | L698–704 | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) |
| SetOffsetMode | MethodDeclaration | L706–712 | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) |
| SetOffsetCollapsed | MethodDeclaration | L714–720 | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) |
| UpdateViewModes | MethodDeclaration | L722–741 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() |
| UpdateOffsetCollapse | MethodDeclaration | L743–748 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() |
| GetScopedPoints | MethodDeclaration | L750–756 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetScopedPoints() |
| GetBasisPoints | MethodDeclaration | L758–769 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() |
| IsAllCellScope | MethodDeclaration | L771–771 | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() |
| UpdateGlassCellPreviewVisibility | MethodDeclaration | L773–783 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) |
| GetInspectionProjection | MethodDeclaration | L785–843 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() |
| BuildPreviewPointIndex | MethodDeclaration | L845–855 | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex Drilling.UI.Views.CManualInspectionSampleView.BuildPreviewPointIndex(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| ResolvePreviewPointKeys | MethodDeclaration | L857–875 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex, int) |
| PreviewTargetMatchesPoint | MethodDeclaration | L877–881 | bool Drilling.UI.Views.CManualInspectionSampleView.PreviewTargetMatchesPoint(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CManualInspectionUiPoint) |
| SamePreviewTarget | MethodDeclaration | L883–884 | bool Drilling.UI.Views.CManualInspectionSampleView.SamePreviewTarget(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CSampleInspectionTarget) |
| PlanShotKey | MethodDeclaration | L886–887 | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) |
| SelectedFineLineCount | MethodDeclaration | L889–892 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() |
| SelectedBeamNo | MethodDeclaration | L894–894 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() |
| SelectedInspectionMethod | MethodDeclaration | L895–895 | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() |
| IsInspectionCandidate | MethodDeclaration | L896–897 | bool Drilling.UI.Views.CManualInspectionSampleView.IsInspectionCandidate(Drilling.UI.Views.CManualInspectionUiPoint) |
| RefreshInspectionPreview | MethodDeclaration | L899–945 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() |
| BuildInspectionPreviewRequest | MethodDeclaration | L947–975 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() |
| ReviewStartButton_Click | MethodDeclaration | L977–999 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewStartButton_Click(object, RoutedEventArgs) |
| ReviewStopButton_Click | MethodDeclaration | L1001–1006 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewStopButton_Click(object, RoutedEventArgs) |
| SampleResultFile_Click | MethodDeclaration | L1008–1014 | void Drilling.UI.Views.CManualInspectionSampleView.SampleResultFile_Click(object, RoutedEventArgs) |
| SampleLastResult_Click | MethodDeclaration | L1016–1019 | void Drilling.UI.Views.CManualInspectionSampleView.SampleLastResult_Click(object, RoutedEventArgs) |
| OpenSampleResult | MethodDeclaration | L1021–1041 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) |
| ShowLoadedSampleResult | MethodDeclaration | L1043–1060 | void Drilling.UI.Views.CManualInspectionSampleView.ShowLoadedSampleResult(Drilling.UI.Views.CSampleReviewResultFrame) |
| SamplePointId | MethodDeclaration | L1062–1063 | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) |
| CurrentLoadedSampleResult | MethodDeclaration | L1065–1066 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() |
| IsLoadedResultShot | MethodDeclaration | L1068–1069 | bool Drilling.UI.Views.CManualInspectionSampleView.IsLoadedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) |
| ReviewViewerButton_Click | MethodDeclaration | L1071–1109 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewViewerButton_Click(object, RoutedEventArgs) |
| BuildReviewViewerRequest | MethodDeclaration | L1111–1120 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() |
| RefreshOpenReviewViewerRequest | MethodDeclaration | L1122–1126 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() |
| InvalidateInspectionPreviewCache | MethodDeclaration | L1128–1133 | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() |
| InspectionConditionSummary | MethodDeclaration | L1135–1146 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() |
| RefreshMaps | MethodDeclaration | L1148–1148 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() |
| RefreshMapsCore | MethodDeclaration | L1150–1315 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) |
| FormatReferenceAxis | MethodDeclaration | L1317–1319 | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) |
| SampleReviewMeasurementSource | FieldDeclaration | L1321–1321 | string Drilling.UI.Views.CManualInspectionSampleView.SampleReviewMeasurementSource |
| HasDisplayedResult | MethodDeclaration | L1323–1324 | bool Drilling.UI.Views.CManualInspectionSampleView.HasDisplayedResult(Drilling.UI.Views.CManualInspectionUiPoint) |
| FilterEditedResultPoints | MethodDeclaration | L1326–1338 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiSnapshot) |
| AddEditedFineLineMasks | MethodDeclaration | L1340–1349 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.AddEditedFineLineMasks(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiPoint[]) |
| OverlaySampleReviewResults | MethodDeclaration | L1351–1388 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleReviewResults(Drilling.UI.Views.CManualInspectionUiPoint[]) |
| GetResultPoints | MethodDeclaration | L1390–1407 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection) |
| MapViewport_SizeChanged | MethodDeclaration | L1409–1409 | void Drilling.UI.Views.CManualInspectionSampleView.MapViewport_SizeChanged(object, SizeChangedEventArgs) |
| ResultMapScrollViewer_ScrollChanged | MethodDeclaration | L1411–1412 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMapScrollViewer_ScrollChanged(object, ScrollChangedEventArgs) |
| OffsetMapScrollViewer_ScrollChanged | MethodDeclaration | L1414–1415 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetMapScrollViewer_ScrollChanged(object, ScrollChangedEventArgs) |
| SynchronizeMapScroll | MethodDeclaration | L1417–1427 | void Drilling.UI.Views.CManualInspectionSampleView.SynchronizeMapScroll(ScrollViewer, ScrollViewer) |
| QueueMapCanvasUpdate | MethodDeclaration | L1429–1441 | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) |
| UpdateMapCanvasSize | MethodDeclaration | L1443–1504 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateMapCanvasSize(bool) |
| HeadCardHeight | MethodDeclaration | L1506–1513 | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) |
| ViewportSize | MethodDeclaration | L1515–1520 | Size Drilling.UI.Views.CManualInspectionSampleView.ViewportSize(ScrollViewer) |
| SetMapCanvasSize | MethodDeclaration | L1522–1528 | void Drilling.UI.Views.CManualInspectionSampleView.SetMapCanvasSize(FrameworkElement, double, double) |
| TryGetHeadCellGrid | MethodDeclaration | L1530–1536 | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) |
| TryGetAllCellCardGrid | MethodDeclaration | L1538–1545 | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetAllCellCardGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) |
| OffsetScatterPoints | MethodDeclaration | L1547–1568 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterPoints(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, string) |
| RefreshLevelLegend | MethodDeclaration | L1570–1623 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() |
| SeedScatterAxis | MethodDeclaration | L1625–1634 | void Drilling.UI.Views.CManualInspectionSampleView.SeedScatterAxis(Drilling.UI.Views.CManualInspectionScatterControl, TextBox, TextBox, TextBox) |
| ApplyScatterAxis | MethodDeclaration | L1636–1651 | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScatterAxis(Drilling.UI.Views.CManualInspectionScatterControl, TextBox, TextBox, TextBox) |
| TryAxisValue | MethodDeclaration | L1653–1657 | bool Drilling.UI.Views.CManualInspectionSampleView.TryAxisValue(string, out double) |
| AxisText | MethodDeclaration | L1659–1659 | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) |
| ShowAxisError | MethodDeclaration | L1661–1666 | void Drilling.UI.Views.CManualInspectionSampleView.ShowAxisError(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `InspectionPreviewProviderProperty` · L14–18

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:14–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L14-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DependencyProperty Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProviderProperty |
| 접근/수식자 | Public / public, static, readonly |
| 반환/값 타입 | DependencyProperty |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | DependencyProperty.Register | unresolved | None |
| 15 | nameof | unresolved | None |
| 18 | new PropertyMetadata | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DependencyProperty.Register( nameof(InspectionPreviewProvider), typeof(ISampleInspectionPreviewProvider), typeof(CManualInspectionSampleView), new PropertyMetadata(null, InspectionPreviewProviderChanged)) |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: InspectionPreviewProviderProperty = DependencyProperty.Register( nameof(InspectionPreviewProvider), typeof(ISampleInspectionPreviewProvider), typeof(CManualInspectionSampleView), new PropertyMetadata(null, InspectionPreviewProvide |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(InspectionPreviewProvider) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new PropertyMetadata(null, InspectionPreviewProviderChanged) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InspectionPreviewProvider` · L20–24

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:20–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L20-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProvider |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.ISampleInspectionPreviewProvider? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InspectionPreviewProvider` · L22–22

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProvider.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.ISampleInspectionPreviewProvider? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | GetValue | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetValue(InspectionPreviewProviderProperty) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_InspectionPreviewProvider` · L23–23

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProvider.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.ISampleInspectionPreviewProvider? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | SetValue | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetValue(InspectionPreviewProviderProperty, value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Label` · L28–33

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:28–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L28-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.ViewChoice.Label |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:912:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | switch-expression | 값별 결과식을 선택합니다: Basis switch { "HEAD" => $"H{Number:00}", "CELL" when Number == 0 => "ALL", _ => $"CELL {Number:00}" } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Label"]
 N0["L28 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToString` · L34–34

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.ViewChoice.ToString() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:912:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Number` · L39–39

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Number |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Number` · L39–39

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Number.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Label` · L40–40

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Label |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ResultEditMode` · L53–53

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.ResultEditMode |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: ResultEditMode = "RESULT EDIT" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InspectionModes` · L54–54

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Views.CManualInspectionSampleView.InspectionModes |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: InspectionModes = ["ROUGH", "FINE", "ALL SHOT", "SELECT SHOT", "SELECT LINE", ResultEditMode] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `GlassLineToleranceMm` · L55–55

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionSampleView.GlassLineToleranceMm |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: GlassLineToleranceMm = 0.001 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_controller` · L57–57

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.IManualInspectionController? Drilling.UI.Views.CManualInspectionSampleView._controller |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.IManualInspectionController? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_snapshot` · L58–58

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.CManualInspectionSampleView._snapshot |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 58 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: _snapshot = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selected` · L59–59

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView._selected |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 59 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: _selected = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionHeads` · L60–60

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<int> Drilling.UI.Views.CManualInspectionSampleView._inspectionHeads |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.HashSet<int> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionHeads = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_focusKey` · L61–61

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSampleView._focusKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_workspaceIdentity` · L62–62

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._workspaceIdentity |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: _workspaceIdentity = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_viewChoiceSignature` · L63–63

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._viewChoiceSignature |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: _viewChoiceSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionHeadSignature` · L64–64

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._inspectionHeadSignature |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionHeadSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_viewBasis` · L65–65

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._viewBasis |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: _viewBasis = "CELL" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionMode` · L66–66

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._inspectionMode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionMode = "ROUGH" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectionScope` · L67–67

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._selectionScope |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: _selectionScope = "CELL" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectedCell` · L68–68

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._selectedCell |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectedHead` · L69–69

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._selectedHead |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionFilterEnabled` · L70–70

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._inspectionFilterEnabled |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_refreshPending` · L71–71

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._refreshPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_attached` · L72–72

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._attached |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_updating` · L73–73

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._updating |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultDispersion` · L74–74

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resultDispersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetDispersion` · L75–75

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetDispersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetCollapsed` · L76–76

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetCollapsed |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_levelLegendSignature` · L77–77

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._levelLegendSignature |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: _levelLegendSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetScatterSource` · L78–78

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._offsetScatterSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetScatterPoints` · L79–79

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._offsetScatterPoints |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: _offsetScatterPoints = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetScatterScope` · L80–80

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._offsetScatterScope |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: _offsetScatterScope = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultAxisInitialized` · L81–81

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resultAxisInitialized |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetAxisInitialized` · L82–82

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetAxisInitialized |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_syncingMapScroll` · L83–83

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._syncingMapScroll |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resetMapScrollPending` · L84–84

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resetMapScrollPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_mapCanvasUpdatePending` · L85–85

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._mapCanvasUpdatePending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_mapCanvasScope` · L86–86

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._mapCanvasScope |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: _mapCanvasScope = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewPreparationCancellation` · L87–87

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewPreparationCancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreview` · L88–88

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CManualInspectionSampleView._inspectionPreview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 88 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:79 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("") |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionPreview = CSampleInspectionPreview.Empty("") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewCacheProvider` · L89–89

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheProvider |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.ISampleInspectionPreviewProvider? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewCacheSource` · L90–90

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewRequestSignature` · L91–91

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewRequestSignature |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionPreviewRequestSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_roughRepresentativeOverrides` · L92–92

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<(string Scope, int HeadNo, int CellNo), string> Drilling.UI.Views.CManualInspectionSampleView._roughRepresentativeOverrides |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<(string Scope, int HeadNo, int CellNo), string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: _roughRepresentativeOverrides = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_basisPointSource` · L93–93

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._basisPointSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_basisPointCacheKey` · L94–94

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._basisPointCacheKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: _basisPointCacheKey = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_basisPointCache` · L95–95

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView._basisPointCache |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: _basisPointCache = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionSource` · L96–96

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionPreview` · L97–97

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionPreview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionMode` · L98–98

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionMode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionProjectionMode = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionBeam` · L99–99

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionBeam |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionSelection` · L100–100

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionSelection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 100 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionProjectionSelection = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjection` · L101–101

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView._inspectionProjection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 101 | new | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection.InspectionProjection(Drilling.UI.Views.CManualInspectionUiPoint[], System.Collections.Generic.HashSet<string>, System.Collections.Generic.HashSet<string>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:44 |
| 101 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 101 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], new(StringComparer.Ordinal), new(StringComparer.Ordinal)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionProjection = new([], new(StringComparer.Ordinal), new(StringComparer.Ordinal)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultPointBasisSource` · L102–102

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._resultPointBasisSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultPointProjection` · L103–103

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection? Drilling.UI.Views.CManualInspectionSampleView._resultPointProjection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_filteredResultPointCache` · L104–104

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView._filteredResultPointCache |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: _filteredResultPointCache = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_renderedResultPoints` · L105–105

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._renderedResultPoints |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: _renderedResultPoints = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_renderedOffsetPoints` · L106–106

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L106-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._renderedOffsetPoints |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: _renderedOffsetPoints = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_reviewViewerWindow` · L107–107

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow? Drilling.UI.Views.CManualInspectionSampleView._reviewViewerWindow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleStartClickInProgress` · L108–108

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleStartClickInProgress |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleResultPending` · L109–109

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleResultPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_loadedSampleResult` · L110–110

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._loadedSampleResult |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleDisplayFrame` · L111–111

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._sampleDisplayFrame |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleDisplayPoints` · L112–112

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)> Drilling.UI.Views.CManualInspectionSampleView._sampleDisplayPoints |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 112 | new | resolved | System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 112 | variable-initializer | 변수의 초기값을 지정합니다: _sampleDisplayPoints = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RoughReferenceConfirmation` · L114–115

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:114–115](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L114-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, string, bool> Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<string, string, bool> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 115 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation(title, message, "변경") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RoughReferenceConfirmation` · L114–114

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, string, bool> Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Func<string, string, bool> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_RoughReferenceConfirmation` · L114–114

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<string, string, bool> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FineSelectionBlockedNotice` · L116–117

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:116–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L116-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string, string> Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Action<string, string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 117 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning(title, message) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FineSelectionBlockedNotice` · L116–116

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string, string> Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Action<string, string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_FineSelectionBlockedNotice` · L116–116

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Action<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L119–133

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:119–133](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L119-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.CManualInspectionSampleView() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 121 | InitializeComponent | unresolved | None |
| 124 | Enumerable.Range(1, 16).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 124 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 131 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |
| 132 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:487 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 122 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.ItemsSource = InspectionModes |
| 123 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.SelectedItem = _inspectionMode |
| 124 | assignment | 값을 대상에 대입합니다: BeamSelector.ItemsSource = Enumerable.Range(1, 16).ToArray() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 16).ToArray() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 16) |
| 125 | assignment | 값을 대상에 대입합니다: BeamSelector.SelectedItem = 11 |
| 126 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.ItemsSource = new[] { "L1", "L2", "L3", "L4" } |
| 127 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.SelectedIndex = 0 |
| 128 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ResultMap.SelectionRequested += ResultMap_SelectionRequested |
| 129 | assignment | 값을 대상에 대입합니다: ResultMap.OperationMenuFactory = BuildSampleResultOperationMenu |
| 130 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ResultScatter.SelectionRequested += ResultMap_SelectionRequested |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 131 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: IsVisibleChanged += (_, _) => { if (IsLoaded && IsVisible) Refresh(); } |
| 131 | if | 조건에 따라 분기합니다: if (IsLoaded && IsVisible) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L131 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionPreviewProviderChanged` · L135–148

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:135–148](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L135-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProviderChanged(DependencyObject, DependencyPropertyChangedEventArgs) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | DependencyObject | None | False /  |
| e | DependencyPropertyChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 145 | view.InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1128 |
| 146 | view.Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |
| 147 | view.PrepareInspectionPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:173 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 137 | if | 조건에 따라 분기합니다: if (target is not CManualInspectionSampleView view &#124;&#124; !view.IsInitialized) |
| 137 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 138 | if | 조건에 따라 분기합니다: if (view.IsLoaded) |
| 140 | if | 조건에 따라 분기합니다: if (e.OldValue is ISampleInspectionPreviewProvider previous) |
| 141 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: previous.SampleReviewResultsChanged -= view.SampleReviewResultsChanged |
| 142 | if | 조건에 따라 분기합니다: if (e.NewValue is ISampleInspectionPreviewProvider next) |
| 143 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: next.SampleReviewResultsChanged += view.SampleReviewResultsChanged |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.InvalidateInspectionPreviewCache() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.Refresh() |
| 147 | assignment | 값을 대상에 대입합니다: _ = view.PrepareInspectionPreviewAsync() |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.PrepareInspectionPreviewAsync() |
| 147 | if | 조건에 따라 분기합니다: if (view.IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionPreviewProviderChanged"]
 N0["L137 if"]
 M -->|포함| N0
 N1["L138 if"]
 M -->|포함| N1
 N2["L140 if"]
 N1 -->|포함| N2
 N3["L142 if"]
 N1 -->|포함| N3
 N4["L147 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_Loaded` · L150–158

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:150–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L150-L158)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.View_Loaded(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 154 | AttachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:209 |
| 155 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:722 |
| 156 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |
| 157 | PrepareInspectionPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:173 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 152 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is { } provider) |
| 153 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: provider.SampleReviewResultsChanged += SampleReviewResultsChanged |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AttachController() |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 157 | await | 비동기 완료를 기다립니다: await PrepareInspectionPreviewAsync() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrepareInspectionPreviewAsync() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_Loaded"]
 N0["L152 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_Unloaded` · L160–171

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:160–171](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L160-L171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.View_Unloaded(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 162 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:100 |
| 165 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 166 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 168 | .Close | unresolved | None |
| 170 | DetachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:217 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 163 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is { } provider) |
| 164 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: provider.SampleReviewResultsChanged -= SampleReviewResultsChanged |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 167 | assignment | 값을 대상에 대입합니다: _inspectionPreviewPreparationCancellation = null |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Close() |
| 169 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = null |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DetachController() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_Unloaded"]
 N0["L163 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PrepareInspectionPreviewAsync` · L173–199

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:173–199](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L173-L199)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L147-L147) | view.PrepareInspectionPreviewAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L157-L157) | PrepareInspectionPreviewAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 175 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 176 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 177 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 183 | provider.PrepareSampleInspectionPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:101 |
| 185 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 187 | InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1128 |
| 188 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 177 | local-declaration | 지역 변수를 선언합니다: var cancellation = new CancellationTokenSource(); |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: cancellation = new CancellationTokenSource() |
| 178 | assignment | 값을 대상에 대입합니다: _inspectionPreviewPreparationCancellation = cancellation |
| 179 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 180 | if | 조건에 따라 분기합니다: if (provider is null) |
| 180 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 181 | try | 예외 처리 범위입니다: try |
| 183 | await | 비동기 완료를 기다립니다: await provider.PrepareSampleInspectionPreviewAsync(cancellation.Token) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.PrepareSampleInspectionPreviewAsync(cancellation.Token) |
| 184 | if | 조건에 따라 분기합니다: if (!cancellation.IsCancellationRequested && IsLoaded && ReferenceEquals(provider, InspectionPreviewProvider)) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateInspectionPreviewCache() |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 191 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellation.IsCancellationRequested) |
| 194 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 196 | if | 조건에 따라 분기합니다: if (!cancellation.IsCancellationRequested && IsLoaded) |
| 197 | assignment | 값을 대상에 대입합니다: GlassCellPreviewSummary.Text = $"INSPECTION 도면을 불러올 수 없습니다. {error.Message}" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PrepareInspectionPreviewAsync"]
 N0["L180 if"]
 M -->|포함| N0
 N1["L181 try"]
 M -->|포함| N1
 N2["L184 if"]
 N1 -->|포함| N2
 N3["L191 catch"]
 N1 -->|포함| N3
 N4["L194 catch"]
 N1 -->|포함| N4
 N5["L196 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_DataContextChanged` · L201–207

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:201–207](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L201-L207)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.View_DataContextChanged(object, DependencyPropertyChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | DependencyPropertyChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 203 | DetachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:217 |
| 205 | AttachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:209 |
| 206 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DetachController() |
| 204 | assignment | 값을 대상에 대입합니다: _controller = DataContext as IManualInspectionController |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AttachController() |
| 205 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 206 | if | 조건에 따라 분기합니다: if (IsInitialized) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_DataContextChanged"]
 N0["L205 if"]
 M -->|포함| N0
 N1["L206 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AttachController` · L209–215

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:209–215](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L209-L215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L154-L154) | AttachController | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L205-L205) | AttachController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 211 | assignment | 값을 대상에 대입합니다: _controller = DataContext as IManualInspectionController |
| 212 | if | 조건에 따라 분기합니다: if (_controller is null &#124;&#124; _attached) |
| 212 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 213 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _controller.Changed += Controller_Changed |
| 214 | assignment | 값을 대상에 대입합니다: _attached = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AttachController"]
 N0["L212 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DetachController` · L217–221

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:217–221](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L217-L221)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L170-L170) | DetachController | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:203–203](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L203-L203) | DetachController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 219 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _controller.Changed -= Controller_Changed |
| 219 | if | 조건에 따라 분기합니다: if (_controller is not null && _attached) |
| 220 | assignment | 값을 대상에 대입합니다: _attached = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DetachController"]
 N0["L219 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Controller_Changed` · L223–232

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:223–232](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L223-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.Controller_Changed(object?, System.EventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| e | System.EventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 225 | Dispatcher.CheckAccess | unresolved | None |
| 225 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |
| 226 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 227 | Dispatcher.BeginInvoke | unresolved | None |
| 227 | new Action | unresolved | None |
| 229 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 230 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.CheckAccess() |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 225 | if | 조건에 따라 분기합니다: if (Dispatcher.CheckAccess()) |
| 225 | if | 조건에 따라 분기합니다: if (IsVisible) |
| 225 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _refreshPending, 1) |
| 226 | if | 조건에 따라 분기합니다: if (Interlocked.Exchange(ref _refreshPending, 1) != 0) |
| 226 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Background, new Action(() => { Interlocked.Exchange(ref _refreshPending, 0); if (IsVisible) Refresh(); })) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(() => { Interlocked.Exchange(ref _refreshPending, 0); if (IsVisible) Refresh(); }) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _refreshPending, 0) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 230 | if | 조건에 따라 분기합니다: if (IsVisible) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Controller_Changed"]
 N0["L225 if"]
 M -->|포함| N0
 N1["L225 if"]
 M -->|포함| N1
 N2["L226 if"]
 M -->|포함| N2
 N3["L230 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Refresh` · L234–303

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234–303](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L234-L303)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:176–176](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L176-L176) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L206-L206) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L131-L131) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L146-L146) | view.Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L156-L156) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L188-L188) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L206-L206) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:225–225](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L225-L225) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:230–230](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L230-L230) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:330–330](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L330-L330) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:346–346](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L346-L346) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L386-L386) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L409-L409) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1056–1056](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1056-L1056) | Refresh | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 240 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |
| 242 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 242 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 242 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 242 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 242 | _snapshot.Points.Select(point => point.CellNo) .Concat | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Concat<int>(System.Collections.Generic.IEnumerable<int>) |
| 242 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 243 | _snapshot.CellLayouts.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 245 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 245 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 245 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 245 | _snapshot.Points.Select(point => point.HeadNo) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 245 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 249 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:100 |
| 251 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 252 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 253 | _inspectionHeads.Clear | resolved | void System.Collections.Generic.HashSet<int>.Clear() |
| 254 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 255 | _inspectionHeads.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 257 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 259 | _roughRepresentativeOverrides.Clear | resolved | void System.Collections.Generic.Dictionary<(string Scope, int HeadNo, int CellNo), string>.Clear() |
| 260 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:79 |
| 262 | cells.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 262 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 263 | heads.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 263 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 264 | _inspectionHeads.RemoveWhere | resolved | int System.Collections.Generic.HashSet<int>.RemoveWhere(System.Predicate<int>) |
| 264 | heads.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 268 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 271 | new[] { 0 }.Concat(cells).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 271 | new[] { 0 }.Concat | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Concat<int>(System.Collections.Generic.IEnumerable<int>) |
| 273 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 277 | viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.ToArray<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>() |
| 277 | viewValues.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<int, Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>) |
| 277 | new ViewChoice | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice.ViewChoice(string, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:26 |
| 279 | choices.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.FirstOrDefault<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice, bool>) |
| 284 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.FirstOrDefault<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice, bool>) |
| 287 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 291 | heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>.ToArray<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>() |
| 291 | heads .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>(System.Func<int, Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>) |
| 292 | new InspectionHeadChoice | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.InspectionHeadChoice(int, bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:37 |
| 292 | _inspectionHeads.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 294 | UpdateInspectionHeadSelectionText | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:437 |
| 299 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:487 |
| 300 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 236 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; _updating) |
| 236 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 237 | assignment | 값을 대상에 대입합니다: _updating = true |
| 238 | try | 예외 처리 범위입니다: try |
| 240 | assignment | 값을 대상에 대입합니다: _snapshot = _controller?.Snapshot ?? new() |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 241 | local-declaration | 지역 변수를 선언합니다: var identity = _snapshot.RecipeId + "&#124;" + _snapshot.RunId + "&#124;" + _snapshot.CoordinateSignature; |
| 241 | variable-initializer | 변수의 초기값을 지정합니다: identity = _snapshot.RecipeId + "&#124;" + _snapshot.RunId + "&#124;" + _snapshot.CoordinateSignature |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray() |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct() |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0) |
| 242 | local-declaration | 지역 변수를 선언합니다: var cells = _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray(); |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: cells = _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray() |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Select(cell => cell.CellNo) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray() |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct() |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0) |
| 245 | local-declaration | 지역 변수를 선언합니다: var heads = _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray(); |
| 245 | variable-initializer | 변수의 초기값을 지정합니다: heads = _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray() |
| 247 | if | 조건에 따라 분기합니다: if (_workspaceIdentity != identity) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 250 | assignment | 값을 대상에 대입합니다: _workspaceIdentity = identity |
| 251 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 252 | assignment | 값을 대상에 대입합니다: _selectedHead = heads.FirstOrDefault() |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Clear() |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 254 | local-declaration | 지역 변수를 선언합니다: var firstHead = heads.FirstOrDefault(); |
| 254 | variable-initializer | 변수의 초기값을 지정합니다: firstHead = heads.FirstOrDefault() |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Add(firstHead) |
| 255 | if | 조건에 따라 분기합니다: if (firstHead > 0) |
| 256 | assignment | 값을 대상에 대입합니다: _inspectionHeadSignature = "" |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 258 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides.Clear() |
| 260 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty("") |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("") |
| 262 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(_selectedCell) |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 262 | if | 조건에 따라 분기합니다: if (_selectedCell < 0 &#124;&#124; (_selectedCell > 0 && !cells.Contains(_selectedCell))) |
| 263 | assignment | 값을 대상에 대입합니다: _selectedHead = heads.FirstOrDefault() |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Contains(_selectedHead) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 263 | if | 조건에 따라 분기합니다: if (_selectedHead <= 0 &#124;&#124; !heads.Contains(_selectedHead)) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.RemoveWhere(head => !heads.Contains(head)) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Contains(head) |
| 266 | local-declaration | 지역 변수를 선언합니다: var allowAllCells = _inspectionFilterEnabled &#124;&#124; _inspectionMode == ResultEditMode; |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: allowAllCells = _inspectionFilterEnabled &#124;&#124; _inspectionMode == ResultEditMode |
| 267 | if | 조건에 따라 분기합니다: if (_viewBasis == "CELL" && !allowAllCells && _selectedCell == 0) |
| 268 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 269 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 269 | local-declaration | 지역 변수를 선언합니다: var viewValues = _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells; |
| 269 | variable-initializer | 변수의 초기값을 지정합니다: viewValues = _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { 0 }.Concat(cells).ToArray() |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { 0 }.Concat(cells) |
| 271 | conditional-expression | 조건에 따라 결과식을 선택합니다: allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 272 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? _selectedHead : _selectedCell |
| 272 | local-declaration | 지역 변수를 선언합니다: var selectedViewNumber = _viewBasis == "HEAD" ? _selectedHead : _selectedCell; |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: selectedViewNumber = _viewBasis == "HEAD" ? _selectedHead : _selectedCell |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", viewValues) |
| 273 | local-declaration | 지역 변수를 선언합니다: var signature = _viewBasis + "&#124;" + string.Join(",", viewValues); |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: signature = _viewBasis + "&#124;" + string.Join(",", viewValues) |
| 274 | if | 조건에 따라 분기합니다: if (_viewChoiceSignature != signature) |
| 276 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = signature |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray() |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewValues.Select(number => new ViewChoice(_viewBasis, number)) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ViewChoice(_viewBasis, number) |
| 277 | local-declaration | 지역 변수를 선언합니다: var choices = viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray(); |
| 277 | variable-initializer | 변수의 초기값을 지정합니다: choices = viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray() |
| 278 | assignment | 값을 대상에 대입합니다: CellSelector.ItemsSource = choices |
| 279 | assignment | 값을 대상에 대입합니다: CellSelector.SelectedItem = choices.FirstOrDefault(choice => choice.Number == selectedViewNumber) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choices.FirstOrDefault(choice => choice.Number == selectedViewNumber) |
| 281 | else | 앞 조건이 거짓인 경로입니다: else |
| 281 | if | 조건에 따라 분기합니다: if (CellSelector.SelectedItem is not ViewChoice choice &#124;&#124; choice.Number != selectedViewNumber &#124;&#124; choice.Basis != _viewBasis) |
| 283 | assignment | 값을 대상에 대입합니다: CellSelector.SelectedItem = (CellSelector.ItemsSource as IEnumerable<ViewChoice>)? .FirstOrDefault(item => item.Number == selectedViewNumber && item.Basis == _viewBasis) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault(item => item.Number == selectedViewNumber && item.Basis == _viewBasis) |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", heads) |
| 287 | local-declaration | 지역 변수를 선언합니다: var inspectionHeadSignature = string.Join(",", heads); |
| 287 | variable-initializer | 변수의 초기값을 지정합니다: inspectionHeadSignature = string.Join(",", heads) |
| 288 | if | 조건에 따라 분기합니다: if (_inspectionHeadSignature != inspectionHeadSignature) |
| 290 | assignment | 값을 대상에 대입합니다: _inspectionHeadSignature = inspectionHeadSignature |
| 291 | assignment | 값을 대상에 대입합니다: InspectionHeadItems.ItemsSource = heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray() |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray() |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InspectionHeadChoice(head, _inspectionHeads.Contains(head)) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Contains(head) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionHeadSelectionText() |
| 296 | assignment | 값을 대상에 대입합니다: CellBasisMode.IsChecked = _viewBasis == "CELL" |
| 297 | assignment | 값을 대상에 대입합니다: HeadBasisMode.IsChecked = _viewBasis == "HEAD" |
| 298 | assignment | 값을 대상에 대입합니다: InspectionBasisMode.IsChecked = _inspectionFilterEnabled |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 302 | assignment | 값을 대상에 대입합니다: _updating = false |
| 302 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Refresh"]
 N0["L236 if"]
 M -->|포함| N0
 N1["L238 try"]
 M -->|포함| N1
 N2["L247 if"]
 N1 -->|포함| N2
 N3["L255 if"]
 N2 -->|포함| N3
 N4["L262 if"]
 N1 -->|포함| N4
 N5["L263 if"]
 N1 -->|포함| N5
 N6["L267 if"]
 N1 -->|포함| N6
 N7["L274 if"]
 N1 -->|포함| N7
 N8["L281 else"]
 N7 -->|포함| N8
 N9["L281 if"]
 N7 -->|포함| N9
 N10["L288 if"]
 N1 -->|포함| N10
 N11["L302 finally"]
 N1 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellSelector_SelectionChanged` · L305–321

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:305–321](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L305-L321)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.CellSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 318 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:420 |
| 320 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 307 | if | 조건에 따라 분기합니다: if (_updating &#124;&#124; CellSelector.SelectedItem is not ViewChoice choice &#124;&#124; choice.Basis != _viewBasis) |
| 307 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 308 | if | 조건에 따라 분기합니다: if (_viewBasis == "HEAD") |
| 310 | if | 조건에 따라 분기합니다: if (choice.Number == _selectedHead) |
| 310 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 311 | assignment | 값을 대상에 대입합니다: _selectedHead = choice.Number |
| 313 | else | 앞 조건이 거짓인 경로입니다: else |
| 315 | if | 조건에 따라 분기합니다: if (choice.Number == _selectedCell) |
| 315 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 316 | assignment | 값을 대상에 대입합니다: _selectedCell = choice.Number |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 319 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CellSelector_SelectionChanged"]
 N0["L307 if"]
 M -->|포함| N0
 N1["L308 if"]
 M -->|포함| N1
 N2["L310 if"]
 N1 -->|포함| N2
 N3["L313 else"]
 N1 -->|포함| N3
 N4["L315 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GlassCellPreviewLabel_Click` · L323–331

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:323–331](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L323-L331)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.GlassCellPreviewLabel_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 326 | _snapshot.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 328 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:420 |
| 330 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 325 | if | 조건에 따라 분기합니다: if (sender is not Button { Tag: int cellNo }) |
| 325 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Any(point => point.CellNo == cellNo) |
| 326 | if | 조건에 따라 분기합니다: if (cellNo <= 0 &#124;&#124; !_snapshot.Points.Any(point => point.CellNo == cellNo)) |
| 326 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 327 | assignment | 값을 대상에 대입합니다: _selectedCell = cellNo |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 329 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GlassCellPreviewLabel_Click"]
 N0["L325 if"]
 M -->|포함| N0
 N1["L326 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellBasisMode_Click` · L333–333

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L333-L333)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.CellBasisMode_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 333 | SetViewBasis | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:379 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetViewBasis("CELL") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HeadBasisMode_Click` · L334–334

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:334–334](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L334-L334)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.HeadBasisMode_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 334 | SetViewBasis | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:379 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetViewBasis("HEAD") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionBasisMode_Click` · L335–347

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:335–347](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L335-L347)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionBasisMode_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 340 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:362 |
| 344 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 344 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 344 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 344 | _snapshot.Points.Select(point => point.CellNo).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 344 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 346 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 337 | assignment | 값을 대상에 대입합니다: _inspectionFilterEnabled = InspectionBasisMode.IsChecked == true |
| 338 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |
| 341 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 343 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled && _viewBasis == "CELL" && _selectedCell == 0) |
| 344 | assignment | 값을 대상에 대입합니다: _selectedCell = _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault() |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault() |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order() |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct() |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) |
| 345 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = "" |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionBasisMode_Click"]
 N0["L338 if"]
 M -->|포함| N0
 N1["L343 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultEditOnlyNg` · L349–349

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:349–349](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L349-L349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.ResultEditOnlyNg |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultEditLevel` · L350–351

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:350–351](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L350-L351)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.ResultEditLevel |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 350 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == ResultEditMode && ResultLevelBasisMode.IsChecked == true ? ResultLevelSelector.SelectedIndex : -1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasResultViewFilter` · L352–353

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:352–353](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L352-L353)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.HasResultViewFilter |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 352 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultEditViewFilter_Click` · L355–355

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L355-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResultEditViewFilter_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 355 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultLevelSelector_SelectionChanged` · L357–360

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:357–360](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L357-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResultLevelSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 359 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |
| 359 | if | 조건에 따라 분기합니다: if (ResultEditLevel >= 0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultLevelSelector_SelectionChanged"]
 N0["L359 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshResultEditViewFilters` · L362–368

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:362–368](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L362-L368)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:340–340](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L340-L340) | RefreshResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L355-L355) | RefreshResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L359-L359) | RefreshResultEditViewFilters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 366 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1150 |
| 367 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1122 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 364 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode) |
| 364 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 365 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.Visibility = ResultLevelBasisMode.IsChecked == true ? Visibility.Visible : Visibility.Collapsed |
| 365 | conditional-expression | 조건에 따라 결과식을 선택합니다: ResultLevelBasisMode.IsChecked == true ? Visibility.Visible : Visibility.Collapsed |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshResultEditViewFilters"]
 N0["L364 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetResultEditViewFilters` · L370–377

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:370–377](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L370-L377)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:402–402](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L402-L402) | ResetResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1047–1047](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1047-L1047) | ResetResultEditViewFilters | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 372 | assignment | 값을 대상에 대입합니다: _inspectionFilterEnabled = false |
| 373 | assignment | 값을 대상에 대입합니다: OnlyNgBasisMode.IsChecked = false |
| 374 | assignment | 값을 대상에 대입합니다: ResultLevelBasisMode.IsChecked = false |
| 375 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.SelectedIndex = 0 |
| 376 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.Visibility = Visibility.Collapsed |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetViewBasis` · L379–387

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:379–387](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L379-L387)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| basis | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L333-L333) | SetViewBasis | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:334–334](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L334-L334) | SetViewBasis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 384 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:420 |
| 386 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 381 | if | 조건에 따라 분기합니다: if (_viewBasis == basis) |
| 381 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 382 | assignment | 값을 대상에 대입합니다: _viewBasis = basis |
| 383 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = "" |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 385 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetViewBasis"]
 N0["L381 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionModeSelector_SelectionChanged` · L389–415

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:389–415](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L389-L415)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionModeSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 395 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:100 |
| 396 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 402 | ResetResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:370 |
| 408 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:487 |
| 409 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |
| 410 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1122 |
| 413 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:487 |
| 414 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:474 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 391 | if | 조건에 따라 분기합니다: if (InspectionModeSelector.SelectedItem is not string mode) |
| 391 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 392 | local-declaration | 지역 변수를 선언합니다: var previousMode = _inspectionMode; |
| 392 | variable-initializer | 변수의 초기값을 지정합니다: previousMode = _inspectionMode |
| 393 | if | 조건에 따라 분기합니다: if (previousMode != mode) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 397 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 399 | assignment | 값을 대상에 대입합니다: _inspectionMode = mode |
| 400 | if | 조건에 따라 분기합니다: if (mode == ResultEditMode &#124;&#124; previousMode == ResultEditMode) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetResultEditViewFilters() |
| 403 | if | 조건에 따라 분기합니다: if (mode == ResultEditMode) |
| 405 | assignment | 값을 대상에 대입합니다: _viewBasis = "CELL" |
| 406 | assignment | 값을 대상에 대입합니다: _selectedCell = 0 |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 411 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionModeSelector_SelectionChanged"]
 N0["L391 if"]
 M -->|포함| N0
 N1["L393 if"]
 M -->|포함| N1
 N2["L400 if"]
 M -->|포함| N2
 N3["L403 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UsesModeDefinedInspectionTargets` · L417–418

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:417–418](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L417-L418)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.UsesModeDefinedInspectionTargets(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| mode | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:477–477](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L477-L477) | UsesModeDefinedInspectionTargets | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearTransientMapSelection` · L420–426

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:420–426](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L420-L426)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:318–318](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L318-L318) | ClearTransientMapSelection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L328-L328) | ClearTransientMapSelection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:384–384](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L384-L384) | ClearTransientMapSelection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 425 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 424 | if | 조건에 따라 분기합니다: if (_inspectionMode is not ("SELECT SHOT" or "SELECT LINE")) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ClearTransientMapSelection"]
 N0["L424 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionHeadToggle_Click` · L428–435

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:428–435](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L428-L435)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadToggle_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 431 | _inspectionHeads.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 432 | _inspectionHeads.Remove | resolved | bool System.Collections.Generic.HashSet<int>.Remove(int) |
| 433 | UpdateInspectionHeadSelectionText | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:437 |
| 434 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:474 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 430 | if | 조건에 따라 분기합니다: if (sender is not ToggleButton { Tag: int head } toggle) |
| 430 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Add(head) |
| 431 | if | 조건에 따라 분기합니다: if (toggle.IsChecked == true) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Remove(head) |
| 432 | else | 앞 조건이 거짓인 경로입니다: else |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionHeadSelectionText() |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionHeadToggle_Click"]
 N0["L430 if"]
 M -->|포함| N0
 N1["L431 if"]
 M -->|포함| N1
 N2["L432 else"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateInspectionHeadSelectionText` · L437–447

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:437–447](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L437-L447)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L294-L294) | UpdateInspectionHeadSelectionText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:433–433](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L433-L433) | UpdateInspectionHeadSelectionText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 440 | _inspectionHeads.Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 440 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 444 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 444 | heads.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 439 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 439 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().ToArray() |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 440 | local-declaration | 지역 변수를 선언합니다: var heads = _inspectionHeads.Order().ToArray(); |
| 440 | variable-initializer | 변수의 초기값을 지정합니다: heads = _inspectionHeads.Order().ToArray() |
| 441 | assignment | 값을 대상에 대입합니다: InspectionHeadSelectionText.Text = heads.Length switch { 0 => "선택 없음", <= 3 => string.Join(", ", heads.Select(head => $"H{head:00}")), _ => $"H{heads[0]:00} 외 {heads.Length - 1}" } |
| 441 | switch-expression | 값별 결과식을 선택합니다: heads.Length switch { 0 => "선택 없음", <= 3 => string.Join(", ", heads.Select(head => $"H{head:00}")), _ => $"H{heads[0]:00} 외 {heads.Length - 1}" } |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", heads.Select(head => $"H{head:00}")) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(head => $"H{head:00}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateInspectionHeadSelectionText"]
 N0["L439 if"]
 M -->|포함| N0
 N1["L441 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RoughScope_Click` · L449–453

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:449–453](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L449-L453)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RoughScope_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 451 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:487 |
| 452 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:474 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionOption_Click` · L455–455

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:455–455](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L455-L455)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionOption_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 455 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:474 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeamSelector_SelectionChanged` · L456–456

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:456–456](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L456-L456)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.BeamSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 456 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:474 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectionScope_Click` · L458–472

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:458–472](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L458-L472)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SelectionScope_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 463 | nameof | unresolved | None |
| 464 | nameof | unresolved | None |
| 469 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 471 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 460 | if | 조건에 따라 분기합니다: if (sender is not RadioButton button) |
| 460 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 461 | local-declaration | 지역 변수를 선언합니다: var scope = button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" }; |
| 461 | switch-expression | 값별 결과식을 선택합니다: button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" } |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: scope = button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" } |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(SelectionGlassScope) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(SelectionHeadScope) |
| 467 | if | 조건에 따라 분기합니다: if (_selectionScope == scope) |
| 467 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 468 | assignment | 값을 대상에 대입합니다: _selectionScope = scope |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 470 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectionScope_Click"]
 N0["L460 if"]
 M -->|포함| N0
 N1["L461 switch-expression"]
 M -->|포함| N1
 N2["L467 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshInspectionView` · L474–485

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:474–485](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L474-L485)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:414–414](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L414-L414) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:434–434](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L434-L434) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:452–452](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L452-L452) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:455–455](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L455-L455) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:456–456](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L456-L456) | RefreshInspectionView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 477 | UsesModeDefinedInspectionTargets | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.UsesModeDefinedInspectionTargets(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:417 |
| 481 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 484 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 476 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; _updating) |
| 476 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UsesModeDefinedInspectionTargets(_inspectionMode) |
| 477 | if | 조건에 따라 분기합니다: if (UsesModeDefinedInspectionTargets(_inspectionMode)) |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 482 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshInspectionView"]
 N0["L476 if"]
 M -->|포함| N0
 N1["L477 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateInspectionOptions` · L487–501

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:487–501](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L487-L501)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L132-L132) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:299–299](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L299-L299) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:408–408](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L408-L408) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:413–413](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L413-L413) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:451–451](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L451-L451) | UpdateInspectionOptions | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 489 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 489 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 490 | assignment | 값을 대상에 대입합니다: RoughOptionsPanel.Visibility = _inspectionMode == "ROUGH" ? Visibility.Visible : Visibility.Collapsed |
| 490 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == "ROUGH" ? Visibility.Visible : Visibility.Collapsed |
| 491 | assignment | 값을 대상에 대입합니다: FineOptionsPanel.Visibility = _inspectionMode == "FINE" ? Visibility.Visible : Visibility.Collapsed |
| 491 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == "FINE" ? Visibility.Visible : Visibility.Collapsed |
| 492 | assignment | 값을 대상에 대입합니다: SelectionOptionsPanel.Visibility = _inspectionMode is "SELECT SHOT" or "SELECT LINE" ? Visibility.Visible : Visibility.Collapsed |
| 492 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode is "SELECT SHOT" or "SELECT LINE" ? Visibility.Visible : Visibility.Collapsed |
| 495 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 495 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 496 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 496 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 497 | assignment | 값을 대상에 대입합니다: ResultEditDetailsPanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 497 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 498 | assignment | 값을 대상에 대입합니다: ResultEditCopyReferencePanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 498 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 499 | assignment | 값을 대상에 대입합니다: InspectionMethodPanel.Visibility = editing ? Visibility.Collapsed : Visibility.Visible |
| 499 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Collapsed : Visibility.Visible |
| 500 | assignment | 값을 대상에 대입합니다: ResultEditViewFilters.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 500 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateInspectionOptions"]
 N0["L489 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMap_SelectionRequested` · L503–528

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:503–528](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L503-L528)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMap_SelectionRequested(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| e | Drilling.UI.Views.CManualInspectionSelectionEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 507 | TryBlockFineSelectionChange | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryBlockFineSelectionChange(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:628 |
| 508 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 508 | TryChangeRoughRepresentative | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryChangeRoughRepresentative(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:653 |
| 511 | ApplyScopedSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScopedSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:535 |
| 514 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 516 | _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 516 | _renderedResultPoints.Where(IsLoadedResultShot).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 516 | _renderedResultPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 520 | resultKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 521 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 521 | _selected.Remove | resolved | bool System.Collections.Generic.HashSet<string>.Remove(string) |
| 522 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 525 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 526 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148 |
| 527 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1122 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 505 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider?.IsSampleReviewActive == true) |
| 505 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 506 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode && _sampleResultPending) |
| 506 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryBlockFineSelectionChange(e) |
| 507 | if | 조건에 따라 분기합니다: if (TryBlockFineSelectionChange(e)) |
| 507 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(sender, ResultMap) |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryChangeRoughRepresentative(e) |
| 508 | if | 조건에 따라 분기합니다: if (ReferenceEquals(sender, ResultMap) && TryChangeRoughRepresentative(e)) |
| 508 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 509 | if | 조건에 따라 분기합니다: if (_inspectionMode is "SELECT SHOT" or "SELECT LINE") |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScopedSelection(e) |
| 512 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 514 | if | 조건에 따라 분기합니다: if (!e.Additive) |
| 515 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null |
| 515 | local-declaration | 지역 변수를 선언합니다: var resultKeys = _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null; |
| 515 | variable-initializer | 변수의 초기값을 지정합니다: resultKeys = _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null |
| 516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key) |
| 516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsLoadedResultShot) |
| 518 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in e.Keys) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: resultKeys.Contains(key) |
| 520 | continue | 다음 반복으로 진행합니다: continue; |
| 520 | if | 조건에 따라 분기합니다: if (resultKeys is not null && !resultKeys.Contains(key)) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(key) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Remove(key) |
| 521 | if | 조건에 따라 분기합니다: if (e.Toggle && !_selected.Add(key)) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(key) |
| 522 | else | 앞 조건이 거짓인 경로입니다: else |
| 522 | if | 조건에 따라 분기합니다: if (!e.Toggle) |
| 524 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 524 | if | 조건에 따라 분기합니다: if (e.ClearFocus) |
| 525 | assignment | 값을 대상에 대입합니다: _focusKey = e.FocusKey |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(e.FocusKey) |
| 525 | else | 앞 조건이 거짓인 경로입니다: else |
| 525 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(e.FocusKey)) |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 527 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultMap_SelectionRequested"]
 N0["L505 if"]
 M -->|포함| N0
 N1["L506 if"]
 M -->|포함| N1
 N2["L507 if"]
 M -->|포함| N2
 N3["L508 if"]
 M -->|포함| N3
 N4["L509 if"]
 M -->|포함| N4
 N5["L514 if"]
 M -->|포함| N5
 N6["L518 foreach"]
 M -->|포함| N6
 N7["L520 if"]
 N6 -->|포함| N7
 N8["L521 if"]
 N6 -->|포함| N8
 N9["L522 else"]
 N8 -->|포함| N9
 N10["L522 if"]
 N8 -->|포함| N10
 N11["L524 if"]
 M -->|포함| N11
 N12["L525 else"]
 N11 -->|포함| N12
 N13["L525 if"]
 N11 -->|포함| N13
 N14["L527 if"]
 M -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleReviewResultsChanged` · L530–533

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:530–533](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L530-L533)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SampleReviewResultsChanged(object?, System.EventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| e | System.EventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 532 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1150 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |
| 532 | if | 조건에 따라 분기합니다: if (IsVisible) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleReviewResultsChanged"]
 N0["L532 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyScopedSelection` · L535–547

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:535–547](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L535-L547)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScopedSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | Drilling.UI.Views.CManualInspectionSelectionEventArgs | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:511–511](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L511-L511) | ApplyScopedSelection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 537 | ExpandScopedSelectionKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ExpandScopedSelectionKeys(System.Collections.Generic.IReadOnlyList<string>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:549 |
| 538 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 539 | expanded.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 540 | _selected.ExceptWith | resolved | void System.Collections.Generic.HashSet<string>.ExceptWith(System.Collections.Generic.IEnumerable<string>) |
| 542 | _selected.UnionWith | resolved | void System.Collections.Generic.HashSet<string>.UnionWith(System.Collections.Generic.IEnumerable<string>) |
| 545 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 546 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandScopedSelectionKeys(e.Keys) |
| 537 | local-declaration | 지역 변수를 선언합니다: var expanded = ExpandScopedSelectionKeys(e.Keys); |
| 537 | variable-initializer | 변수의 초기값을 지정합니다: expanded = ExpandScopedSelectionKeys(e.Keys) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 538 | if | 조건에 따라 분기합니다: if (!e.Additive) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: expanded.All(_selected.Contains) |
| 539 | if | 조건에 따라 분기합니다: if (e.Toggle && expanded.Count > 0 && expanded.All(_selected.Contains)) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.ExceptWith(expanded) |
| 541 | else | 앞 조건이 거짓인 경로입니다: else |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.UnionWith(expanded) |
| 544 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 544 | if | 조건에 따라 분기합니다: if (e.ClearFocus) |
| 545 | assignment | 값을 대상에 대입합니다: _focusKey = e.FocusKey |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(e.FocusKey) |
| 545 | else | 앞 조건이 거짓인 경로입니다: else |
| 545 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(e.FocusKey)) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyScopedSelection"]
 N0["L538 if"]
 M -->|포함| N0
 N1["L539 if"]
 M -->|포함| N1
 N2["L541 else"]
 N1 -->|포함| N2
 N3["L544 if"]
 M -->|포함| N3
 N4["L545 else"]
 N3 -->|포함| N4
 N5["L545 if"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExpandScopedSelectionKeys` · L549–608

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:549–608](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L549-L608)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ExpandScopedSelectionKeys(System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| requestedKeys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:537–537](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L537-L537) | ExpandScopedSelectionKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 551 | requestedKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 552 | _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 552 | _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 552 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 553 | IsInspectionCandidate | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsInspectionCandidate(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:896 |
| 556 | candidates.Where(point => requested.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 556 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 556 | requested.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 557 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 559 | BuildCellModelIdentities | resolved | System.Collections.Generic.Dictionary<int, string> Drilling.UI.Views.CManualInspectionSampleView.BuildCellModelIdentities(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:610 |
| 563 | anchors.Select(point => point.Key) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 563 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 567 | anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<(string? Model, int Row, int Column, int BeamNo)>.ToHashSet<(string? Model, int Row, int Column, int BeamNo)>() |
| 567 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (string? Model, int Row, int Column, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (string? Model, int Row, int Column, int BeamNo)>) |
| 568 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 569 | candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 569 | candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 569 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 569 | locations.Contains | resolved | bool System.Collections.Generic.HashSet<(string? Model, int Row, int Column, int BeamNo)>.Contains((string? Model, int Row, int Column, int BeamNo)) |
| 570 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 574 | anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>.ToHashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>() |
| 574 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int Column, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int Column, int BeamNo)>) |
| 575 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 576 | candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 576 | candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 576 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 576 | headLocations.Contains | resolved | bool System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>.Contains((int HeadNo, string? Model, int Row, int Column, int BeamNo)) |
| 577 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 583 | anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int CellNo, int Row, int BeamNo)>.ToHashSet<(int CellNo, int Row, int BeamNo)>() |
| 583 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int Row, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int Row, int BeamNo)>) |
| 584 | candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 584 | candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 584 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 584 | cellLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int Row, int BeamNo)>.Contains((int CellNo, int Row, int BeamNo)) |
| 589 | anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int BeamNo)>.ToHashSet<(int HeadNo, string? Model, int Row, int BeamNo)>() |
| 589 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int BeamNo)>) |
| 590 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 591 | candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 591 | candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 591 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 591 | headLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int BeamNo)>.Contains((int HeadNo, string? Model, int Row, int BeamNo)) |
| 592 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 596 | anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 596 | anchors.Select(point => point.DesignYmm).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.Order<double>() |
| 596 | anchors.Select(point => point.DesignYmm).Distinct | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Distinct<double>() |
| 596 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double>) |
| 605 | anchors.Select(point => point.BeamNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 605 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 606 | candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 606 | candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 606 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 606 | selectedBeams.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 606 | IsSelectedGlassLine | resolved | bool IsSelectedGlassLine(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:597 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 551 | local-declaration | 지역 변수를 선언합니다: var requested = requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 551 | variable-initializer | 변수의 초기값을 지정합니다: requested = requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 552 | local-declaration | 지역 변수를 선언합니다: var candidates = _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 552 | variable-initializer | 변수의 초기값을 지정합니다: candidates = _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsInspectionCandidate(point) |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => requested.Contains(point.Key)).ToArray() |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => requested.Contains(point.Key)) |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.Contains(point.Key) |
| 556 | local-declaration | 지역 변수를 선언합니다: var anchors = candidates.Where(point => requested.Contains(point.Key)).ToArray(); |
| 556 | variable-initializer | 변수의 초기값을 지정합니다: anchors = candidates.Where(point => requested.Contains(point.Key)).ToArray() |
| 557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 557 | if | 조건에 따라 분기합니다: if (anchors.Length == 0) |
| 557 | return | 호출자에게 값 또는 제어를 반환합니다: return new(StringComparer.OrdinalIgnoreCase); |
| 559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCellModelIdentities(candidates) |
| 559 | local-declaration | 지역 변수를 선언합니다: var models = BuildCellModelIdentities(candidates); |
| 559 | variable-initializer | 변수의 초기값을 지정합니다: models = BuildCellModelIdentities(candidates) |
| 560 | if | 조건에 따라 분기합니다: if (_inspectionMode == "SELECT SHOT") |
| 562 | if | 조건에 따라 분기합니다: if (_selectionScope == "CELL") |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.Key) |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 563 | return | 호출자에게 값 또는 제어를 반환합니다: return anchors.Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 565 | if | 조건에 따라 분기합니다: if (_selectionScope == "GLASS") |
| 567 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 567 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 567 | local-declaration | 지역 변수를 선언합니다: var locations = anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet(); |
| 567 | variable-initializer | 변수의 초기값을 지정합니다: locations = anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key) |
| 569 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 574 | local-declaration | 지역 변수를 선언합니다: var headLocations = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet(); |
| 574 | variable-initializer | 변수의 초기값을 지정합니다: headLocations = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key) |
| 576 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 581 | if | 조건에 따라 분기합니다: if (_selectionScope == "CELL") |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet() |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)) |
| 583 | local-declaration | 지역 변수를 선언합니다: var cellLines = anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet(); |
| 583 | variable-initializer | 변수의 초기값을 지정합니다: cellLines = anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet() |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellLines.Contains((point.CellNo, point.Row, point.BeamNo)) |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key) |
| 584 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 587 | if | 조건에 따라 분기합니다: if (_selectionScope == "HEAD") |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet() |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)) |
| 589 | local-declaration | 지역 변수를 선언합니다: var headLines = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet(); |
| 589 | variable-initializer | 변수의 초기값을 지정합니다: headLines = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet() |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key) |
| 591 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray() |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct().Order() |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct() |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm) |
| 596 | local-declaration | 지역 변수를 선언합니다: var glassLineYs = anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray(); |
| 596 | variable-initializer | 변수의 초기값을 지정합니다: glassLineYs = anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray() |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.BeamNo).ToHashSet() |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.BeamNo) |
| 605 | local-declaration | 지역 변수를 선언합니다: var selectedBeams = anchors.Select(point => point.BeamNo).ToHashSet(); |
| 605 | variable-initializer | 변수의 초기값을 지정합니다: selectedBeams = anchors.Select(point => point.BeamNo).ToHashSet() |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedBeams.Contains(point.BeamNo) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSelectedGlassLine(point.DesignYmm) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key) |
| 606 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExpandScopedSelectionKeys"]
 N0["L557 if"]
 M -->|포함| N0
 N1["L560 if"]
 M -->|포함| N1
 N2["L562 if"]
 N1 -->|포함| N2
 N3["L565 if"]
 N1 -->|포함| N3
 N4["L581 if"]
 M -->|포함| N4
 N5["L587 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsSelectedGlassLine` · L597–604

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:597–604](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L597-L604)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool IsSelectedGlassLine(double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| designY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:606–606](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L606-L606) | IsSelectedGlassLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 599 | Array.BinarySearch | resolved | int System.Array.BinarySearch<double>(double[], double) |
| 602 | Math.Abs | resolved | double System.Math.Abs(double) |
| 603 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.BinarySearch(glassLineYs, designY) |
| 599 | local-declaration | 지역 변수를 선언합니다: var index = Array.BinarySearch(glassLineYs, designY); |
| 599 | variable-initializer | 변수의 초기값을 지정합니다: index = Array.BinarySearch(glassLineYs, designY) |
| 600 | if | 조건에 따라 분기합니다: if (index >= 0) |
| 600 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 601 | assignment | 값을 대상에 대입합니다: index = ~index |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(glassLineYs[index] - designY) |
| 602 | return | 호출자에게 값 또는 제어를 반환합니다: return index < glassLineYs.Length && Math.Abs(glassLineYs[index] - designY) <= GlassLineToleranceMm &#124;&#124; index > 0 && Math.Abs(glassLineYs[index - 1] - designY) <= GlassLineToleranceMm; |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(glassLineYs[index - 1] - designY) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsSelectedGlassLine"]
 N0["L600 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCellModelIdentities` · L610–626

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:610–626](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L610-L626)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, string> Drilling.UI.Views.CManualInspectionSampleView.BuildCellModelIdentities(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:559–559](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L559-L559) | BuildCellModelIdentities | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 613 | _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary | resolved | System.Collections.Generic.Dictionary<int, string> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, int, string>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, string>) |
| 613 | _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.GroupBy<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 613 | _snapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 616 | group.First | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.First<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 617 | new Dictionary<int, string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary(System.Collections.Generic.IDictionary<int, string>) |
| 618 | points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 620 | result.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<int, string>.ContainsKey(int) |
| 621 | cell.Max | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Max<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 622 | cell.Max | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Max<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}") |
| 613 | local-declaration | 지역 변수를 선언합니다: var explicitModels = _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}"); |
| 613 | variable-initializer | 변수의 초기값을 지정합니다: explicitModels = _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}") |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, string>(explicitModels) |
| 617 | local-declaration | 지역 변수를 선언합니다: var result = new Dictionary<int, string>(explicitModels); |
| 617 | variable-initializer | 변수의 초기값을 지정합니다: result = new Dictionary<int, string>(explicitModels) |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => point.CellNo) |
| 618 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in points.GroupBy(point => point.CellNo)) |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.ContainsKey(cell.Key) |
| 620 | continue | 다음 반복으로 진행합니다: continue; |
| 620 | if | 조건에 따라 분기합니다: if (result.ContainsKey(cell.Key)) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.Max(point => point.Row) |
| 621 | local-declaration | 지역 변수를 선언합니다: var rows = cell.Max(point => point.Row) + 1; |
| 621 | variable-initializer | 변수의 초기값을 지정합니다: rows = cell.Max(point => point.Row) + 1 |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.Max(point => point.Column) |
| 622 | local-declaration | 지역 변수를 선언합니다: var columns = cell.Max(point => point.Column) + 1; |
| 622 | variable-initializer | 변수의 초기값을 지정합니다: columns = cell.Max(point => point.Column) + 1 |
| 623 | assignment | 값을 대상에 대입합니다: result[cell.Key] = $"GRID:{rows}x{columns}" |
| 625 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCellModelIdentities"]
 N0["L618 foreach"]
 M -->|포함| N0
 N1["L620 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryBlockFineSelectionChange` · L628–651

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:628–651](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L628-L651)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.TryBlockFineSelectionChange(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | Drilling.UI.Views.CManualInspectionSelectionEventArgs | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:507–507](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L507-L507) | TryBlockFineSelectionChange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 633 | e.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 634 | _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 634 | _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 634 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 634 | requestedKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 640 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:785 |
| 641 | candidates.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 641 | fineTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 642 | candidates.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 642 | fineTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 646 | FineSelectionBlockedNotice | resolved · 동적 구현 선택 가능 | void System.Action<string, string>.Invoke(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 630 | if | 조건에 따라 분기합니다: if (_inspectionMode != "FINE" &#124;&#124; e.Keys.Count == 0) |
| 631 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 633 | local-declaration | 지역 변수를 선언합니다: var requestedKeys = e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 633 | variable-initializer | 변수의 초기값을 지정합니다: requestedKeys = e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedKeys.Contains(point.Key) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 634 | local-declaration | 지역 변수를 선언합니다: var candidates = _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 634 | variable-initializer | 변수의 초기값을 지정합니다: candidates = _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 637 | if | 조건에 따라 분기합니다: if (candidates.Length == 0) |
| 638 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 640 | local-declaration | 지역 변수를 선언합니다: var fineTargets = GetInspectionProjection().TargetKeys; |
| 640 | variable-initializer | 변수의 초기값을 지정합니다: fineTargets = GetInspectionProjection().TargetKeys |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Count(candidate => !fineTargets.Contains(candidate.Key)) |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fineTargets.Contains(candidate.Key) |
| 641 | local-declaration | 지역 변수를 선언합니다: var additions = candidates.Count(candidate => !fineTargets.Contains(candidate.Key)); |
| 641 | variable-initializer | 변수의 초기값을 지정합니다: additions = candidates.Count(candidate => !fineTargets.Contains(candidate.Key)) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Count(candidate => fineTargets.Contains(candidate.Key)) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fineTargets.Contains(candidate.Key) |
| 642 | conditional-expression | 조건에 따라 결과식을 선택합니다: e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0 |
| 642 | local-declaration | 지역 변수를 선언합니다: var removals = e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0; |
| 642 | variable-initializer | 변수의 초기값을 지정합니다: removals = e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0 |
| 643 | if | 조건에 따라 분기합니다: if (additions == 0 && removals == 0) |
| 644 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FineSelectionBlockedNotice( "FINE 검사 대상 변경 불가", "FINE MODE에서는 검사 대상 SHOT을 추가하거나 해제할 수 없습니다.\n\n" + "검사 대상을 직접 변경하려면 MODE를 SELECT SHOT 또는 SELECT LINE으로 변경해 주세요.") |
| 650 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryBlockFineSelectionChange"]
 N0["L630 if"]
 M -->|포함| N0
 N1["L637 if"]
 M -->|포함| N1
 N2["L643 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryChangeRoughRepresentative` · L653–685

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:653–685](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L653-L685)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.TryChangeRoughRepresentative(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | Drilling.UI.Views.CManualInspectionSelectionEventArgs | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:508–508](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L508-L508) | TryChangeRoughRepresentative | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 658 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 659 | point.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 662 | _inspectionPreview.SelectableShots.FirstOrDefault | resolved | Drilling.UI.Views.CSampleInspectionTarget? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.FirstOrDefault<Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, bool>) |
| 663 | PreviewTargetMatchesPoint | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.PreviewTargetMatchesPoint(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:877 |
| 668 | _inspectionPreview.Targets.FirstOrDefault | resolved | Drilling.UI.Views.CSampleInspectionTarget? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.FirstOrDefault<Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, bool>) |
| 670 | SamePreviewTarget | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.SamePreviewTarget(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CSampleInspectionTarget) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:883 |
| 676 | RoughReferenceConfirmation | resolved · 동적 구현 선택 가능 | bool System.Func<string, string, bool>.Invoke(string, string) |
| 681 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 683 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 655 | if | 조건에 따라 분기합니다: if (_inspectionMode != "ROUGH" &#124;&#124; e.Keys.Count != 1 &#124;&#124; e.Additive &#124;&#124; e.Toggle) |
| 656 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)) |
| 658 | local-declaration | 지역 변수를 선언합니다: var requestedPoint = _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)); |
| 658 | variable-initializer | 변수의 초기값을 지정합니다: requestedPoint = _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)) |
| 659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase) |
| 660 | if | 조건에 따라 분기합니다: if (requestedPoint is null) |
| 661 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)) |
| 662 | local-declaration | 지역 변수를 선언합니다: var candidate = _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)); |
| 662 | variable-initializer | 변수의 초기값을 지정합니다: candidate = _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)) |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PreviewTargetMatchesPoint(shot, requestedPoint) |
| 664 | if | 조건에 따라 분기합니다: if (candidate is null) |
| 665 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 667 | local-declaration | 지역 변수를 선언합니다: var headCellScope = RoughHeadCellScope.IsChecked == true; |
| 667 | variable-initializer | 변수의 초기값을 지정합니다: headCellScope = RoughHeadCellScope.IsChecked == true |
| 668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)) |
| 668 | local-declaration | 지역 변수를 선언합니다: var current = _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)); |
| 668 | variable-initializer | 변수의 초기값을 지정합니다: current = _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamePreviewTarget(current, candidate) |
| 670 | if | 조건에 따라 분기합니다: if (current is null &#124;&#124; SamePreviewTarget(current, candidate)) |
| 671 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 673 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00} {current.Sho |
| 673 | local-declaration | 지역 변수를 선언합니다: var message = headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00 |
| 673 | variable-initializer | 변수의 초기값을 지정합니다: message = headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00} {c |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoughReferenceConfirmation("ROUGH 기준 SHOT 변경", message) |
| 676 | if | 조건에 따라 분기합니다: if (!RoughReferenceConfirmation("ROUGH 기준 SHOT 변경", message)) |
| 677 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 679 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? "HEAD_CELL" : "HEAD" |
| 679 | local-declaration | 지역 변수를 선언합니다: var scope = headCellScope ? "HEAD_CELL" : "HEAD"; |
| 679 | variable-initializer | 변수의 초기값을 지정합니다: scope = headCellScope ? "HEAD_CELL" : "HEAD" |
| 680 | assignment | 값을 대상에 대입합니다: _roughRepresentativeOverrides[(scope, candidate.HeadNo, headCellScope ? candidate.CellNo : 0)] = candidate.ShotKey |
| 680 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? candidate.CellNo : 0 |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 682 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 684 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryChangeRoughRepresentative"]
 N0["L655 if"]
 M -->|포함| N0
 N1["L660 if"]
 M -->|포함| N1
 N2["L664 if"]
 M -->|포함| N2
 N3["L670 if"]
 M -->|포함| N3
 N4["L676 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMapMode_Click` · L687–687

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:687–687](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L687-L687)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMapMode_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 687 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:698 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultDispersionMode_Click` · L688–688

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:688–688](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L688-L688)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResultDispersionMode_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 688 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:698 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetMapMode_Click` · L689–689

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:689–689](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L689-L689)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetMapMode_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 689 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:706 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetDispersionMode_Click` · L690–690

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:690–690](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L690-L690)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetDispersionMode_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 690 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:706 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetCollapse_Click` · L691–691

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:691–691](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L691-L691)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetCollapse_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 691 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:714 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetExpand_Click` · L692–692

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:692–692](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L692-L692)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetExpand_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 692 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:714 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultScatterAxisApply_Click` · L693–694

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:693–694](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L693-L694)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResultScatterAxisApply_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 693 | ApplyScatterAxis | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScatterAxis( ResultScatter, ResultScatterMinInput, ResultScatterMaxInput, ResultScatterUnitInput) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetScatterAxisApply_Click` · L695–696

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:695–696](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L695-L696)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterAxisApply_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 695 | ApplyScatterAxis | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScatterAxis( OffsetScatter, OffsetScatterMinInput, OffsetScatterMaxInput, OffsetScatterUnitInput) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetResultMode` · L698–704

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:698–704](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L698-L704)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| dispersion | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L72-L72) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:687–687](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L687-L687) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:688–688](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L688-L688) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1053–1053](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1053-L1053) | SetResultMode | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 702 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:722 |
| 703 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1150 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 700 | if | 조건에 따라 분기합니다: if (_resultDispersion == dispersion) |
| 700 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 701 | assignment | 값을 대상에 대입합니다: _resultDispersion = dispersion |
| 702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetResultMode"]
 N0["L700 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOffsetMode` · L706–712

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:706–712](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L706-L712)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| dispersion | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L133-L133) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L195-L195) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:689–689](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L689-L689) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:690–690](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L690-L690) | SetOffsetMode | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 710 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:722 |
| 711 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 708 | if | 조건에 따라 분기합니다: if (_offsetDispersion == dispersion) |
| 708 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 709 | assignment | 값을 대상에 대입합니다: _offsetDispersion = dispersion |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetOffsetMode"]
 N0["L708 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOffsetCollapsed` · L714–720

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:714–720](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L714-L720)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| collapsed | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L132-L132) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L194-L194) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:691–691](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L691-L691) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:692–692](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L692-L692) | SetOffsetCollapsed | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 718 | UpdateOffsetCollapse | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:743 |
| 719 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 716 | if | 조건에 따라 분기합니다: if (_offsetCollapsed == collapsed) |
| 716 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 717 | assignment | 값을 대상에 대입합니다: _offsetCollapsed = collapsed |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateOffsetCollapse() |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 719 | if | 조건에 따라 분기합니다: if (!collapsed) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetOffsetCollapsed"]
 N0["L716 if"]
 M -->|포함| N0
 N1["L719 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateViewModes` · L722–741

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:722–741](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L722-L741)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L155-L155) | UpdateViewModes | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:702–702](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L702-L702) | UpdateViewModes | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:710–710](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L710-L710) | UpdateViewModes | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 725 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:773 |
| 739 | UpdateOffsetCollapse | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:743 |
| 740 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1429 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 724 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 724 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 726 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.Visibility = _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 726 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 727 | assignment | 값을 대상에 대입합니다: ResultScatter.Visibility = _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 727 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 728 | assignment | 값을 대상에 대입합니다: OffsetMapScrollViewer.Visibility = _offsetDispersion ? Visibility.Collapsed : Visibility.Visible |
| 728 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Collapsed : Visibility.Visible |
| 729 | assignment | 값을 대상에 대입합니다: OffsetScatter.Visibility = _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 729 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 730 | assignment | 값을 대상에 대입합니다: ResultMapMode.IsChecked = !_resultDispersion |
| 731 | assignment | 값을 대상에 대입합니다: ResultDispersionMode.IsChecked = _resultDispersion |
| 732 | assignment | 값을 대상에 대입합니다: OffsetMapMode.IsChecked = !_offsetDispersion |
| 733 | assignment | 값을 대상에 대입합니다: OffsetDispersionMode.IsChecked = _offsetDispersion |
| 734 | assignment | 값을 대상에 대입합니다: ResultMapHeaderInfo.Visibility = _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 734 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 735 | assignment | 값을 대상에 대입합니다: ResultScatterAxisPanel.Visibility = _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 735 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 736 | assignment | 값을 대상에 대입합니다: ResultSummaryText.Visibility = Visibility.Visible |
| 737 | assignment | 값을 대상에 대입합니다: OffsetSummaryText.Visibility = Visibility.Visible |
| 738 | assignment | 값을 대상에 대입합니다: OffsetScatterAxisPanel.Visibility = _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 738 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateOffsetCollapse() |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateViewModes"]
 N0["L724 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateOffsetCollapse` · L743–748

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:743–748](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L743-L748)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:718–718](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L718-L718) | UpdateOffsetCollapse | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:739–739](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L739-L739) | UpdateOffsetCollapse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 746 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:773 |
| 747 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1429 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 745 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 745 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateOffsetCollapse"]
 N0["L745 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetScopedPoints` · L750–756

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:750–756](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L750-L756)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetScopedPoints() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 752 | GetBasisPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:758 |
| 754 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:785 |
| 755 | basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 755 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 755 | inspectionKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetBasisPoints() |
| 752 | local-declaration | 지역 변수를 선언합니다: var basisPoints = GetBasisPoints(); |
| 752 | variable-initializer | 변수의 초기값을 지정합니다: basisPoints = GetBasisPoints() |
| 753 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled) |
| 753 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 754 | local-declaration | 지역 변수를 선언합니다: var inspectionKeys = GetInspectionProjection().PointKeys; |
| 754 | variable-initializer | 변수의 초기값을 지정합니다: inspectionKeys = GetInspectionProjection().PointKeys |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray() |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => inspectionKeys.Contains(point.Key)) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionKeys.Contains(point.Key) |
| 755 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetScopedPoints"]
 N0["L753 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetBasisPoints` · L758–769

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:758–769](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L758-L769)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:752–752](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L752-L752) | GetBasisPoints | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1156–1156](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1156-L1156) | GetBasisPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 761 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 765 | (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 766 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 767 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 760 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 760 | local-declaration | 지역 변수를 선언합니다: var key = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}"; |
| 760 | variable-initializer | 변수의 초기값을 지정합니다: key = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_basisPointSource, _snapshot.Points) |
| 761 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_basisPointSource, _snapshot.Points) && _basisPointCacheKey == key) |
| 762 | return | 호출자에게 값 또는 제어를 반환합니다: return _basisPointCache; |
| 763 | assignment | 값을 대상에 대입합니다: _basisPointSource = _snapshot.Points |
| 764 | assignment | 값을 대상에 대입합니다: _basisPointCacheKey = key |
| 765 | assignment | 값을 대상에 대입합니다: _basisPointCache = (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray() |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray() |
| 765 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.HeadNo == _selectedHead) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 767 | conditional-expression | 조건에 따라 결과식을 선택합니다: _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 768 | return | 호출자에게 값 또는 제어를 반환합니다: return _basisPointCache; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetBasisPoints"]
 N0["L761 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsAllCellScope` · L771–771

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:771–771](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L771-L771)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1174–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1174-L1174) | IsAllCellScope | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1455–1455](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1455-L1455) | IsAllCellScope | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateGlassCellPreviewVisibility` · L773–783

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:773–783](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L773-L783)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| visible | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:725–725](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L725-L725) | UpdateGlassCellPreviewVisibility | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:746–746](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L746-L746) | UpdateGlassCellPreviewVisibility | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1175–1175](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1175-L1175) | UpdateGlassCellPreviewVisibility | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 779 | new GridLength | unresolved | None |
| 779 | new GridLength | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 775 | assignment | 값을 대상에 대입합니다: GlassCellPreviewHeaderPanel.Visibility = visible ? Visibility.Visible : Visibility.Collapsed |
| 775 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Visible : Visibility.Collapsed |
| 776 | assignment | 값을 대상에 대입합니다: GlassCellPreviewPanel.Visibility = visible ? Visibility.Visible : Visibility.Collapsed |
| 776 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Visible : Visibility.Collapsed |
| 777 | assignment | 값을 대상에 대입합니다: ResultHeaderPanel.Visibility = visible ? Visibility.Collapsed : Visibility.Visible |
| 777 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Collapsed : Visibility.Visible |
| 778 | assignment | 값을 대상에 대입합니다: ResultMapPanel.Visibility = visible ? Visibility.Collapsed : Visibility.Visible |
| 778 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Collapsed : Visibility.Visible |
| 779 | assignment | 값을 대상에 대입합니다: OffsetAreaColumn.Width = _offsetCollapsed ? new GridLength(58) : new GridLength(1, GridUnitType.Star) |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(58) |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(1, GridUnitType.Star) |
| 779 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? new GridLength(58) : new GridLength(1, GridUnitType.Star) |
| 780 | assignment | 값을 대상에 대입합니다: OffsetHeaderPanel.Visibility = _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 780 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 781 | assignment | 값을 대상에 대입합니다: OffsetMapPanel.Visibility = _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 781 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 782 | assignment | 값을 대상에 대입합니다: OffsetCollapsedRail.Visibility = _offsetCollapsed ? Visibility.Visible : Visibility.Collapsed |
| 782 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Visible : Visibility.Collapsed |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetInspectionProjection` · L785–843

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:785–843](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L785-L843)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:640–640](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L640-L640) | GetInspectionProjection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:754–754](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L754-L754) | GetInspectionProjection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1155–1155](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1155-L1155) | GetInspectionProjection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 789 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:894 |
| 790 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 793 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 794 | _inspectionProjectionSelection.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 799 | _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 799 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 800 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 800 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 802 | layoutPoints.Where(IsInspectionCandidate).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 802 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 807 | BuildPreviewPointIndex | resolved | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex Drilling.UI.Views.CManualInspectionSampleView.BuildPreviewPointIndex(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:845 |
| 808 | ResolvePreviewPointKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:857 |
| 809 | targetKeys.RemoveWhere | resolved | int System.Collections.Generic.HashSet<string>.RemoveWhere(System.Predicate<string>) |
| 809 | index.ByUiKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 812 | layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 812 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 812 | targetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 816 | ResolvePreviewPointKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:857 |
| 817 | layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 817 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 817 | targetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 818 | displayKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 825 | candidates.Where(point => _selected.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 825 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 825 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 828 | points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 828 | points.Where(point => !point.IsMasked).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 828 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 837 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 838 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 839 | new | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection.InspectionProjection(Drilling.UI.Views.CManualInspectionUiPoint[], System.Collections.Generic.HashSet<string>, System.Collections.Generic.HashSet<string>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:44 |
| 840 | points.Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 840 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 787 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 787 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 788 | local-declaration | 지역 변수를 선언합니다: var previewSensitive = _inspectionMode is "ROUGH" or "FINE"; |
| 788 | variable-initializer | 변수의 초기값을 지정합니다: previewSensitive = _inspectionMode is "ROUGH" or "FINE" |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 789 | local-declaration | 지역 변수를 선언합니다: var beam = SelectedBeamNo(); |
| 789 | variable-initializer | 변수의 초기값을 지정합니다: beam = SelectedBeamNo() |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionProjectionSource, _snapshot.Points) |
| 790 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_inspectionProjectionSource, _snapshot.Points) && _inspectionProjectionMode == _inspectionMode && _inspectionProjectionBeam == beam && (!previewSensitive &#124;&#124; ReferenceEquals(_inspectionProjectionPreview, _…) |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionProjectionPreview, _inspectionPreview) |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionProjectionSelection.SetEquals(_selected) |
| 796 | return | 호출자에게 값 또는 제어를 반환합니다: return _inspectionProjection; |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray() |
| 799 | local-declaration | 지역 변수를 선언합니다: var layoutPoints = _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray(); |
| 799 | variable-initializer | 변수의 초기값을 지정합니다: layoutPoints = _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray() |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignXmm) |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignYmm) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(IsInspectionCandidate).ToArray() |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(IsInspectionCandidate) |
| 802 | local-declaration | 지역 변수를 선언합니다: var candidates = layoutPoints.Where(IsInspectionCandidate).ToArray(); |
| 802 | variable-initializer | 변수의 초기값을 지정합니다: candidates = layoutPoints.Where(IsInspectionCandidate).ToArray() |
| 803 | local-declaration | 지역 변수를 선언합니다: HashSet<string> targetKeys; |
| 804 | local-declaration | 지역 변수를 선언합니다: CManualInspectionUiPoint[] points; |
| 805 | if | 조건에 따라 분기합니다: if (_inspectionMode is "ROUGH" or "FINE") |
| 807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildPreviewPointIndex(layoutPoints) |
| 807 | local-declaration | 지역 변수를 선언합니다: var index = BuildPreviewPointIndex(layoutPoints); |
| 807 | variable-initializer | 변수의 초기값을 지정합니다: index = BuildPreviewPointIndex(layoutPoints) |
| 808 | assignment | 값을 대상에 대입합니다: targetKeys = ResolvePreviewPointKeys(_inspectionPreview.Targets, index, beam) |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolvePreviewPointKeys(_inspectionPreview.Targets, index, beam) |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.RemoveWhere(key => index.ByUiKey.TryGetValue(key, out var point) && point.IsMasked) |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByUiKey.TryGetValue(key, out var point) |
| 810 | if | 조건에 따라 분기합니다: if (_inspectionMode == "ROUGH") |
| 812 | assignment | 값을 대상에 대입합니다: points = layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray() |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray() |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)) |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.Contains(point.Key) |
| 814 | else | 앞 조건이 거짓인 경로입니다: else |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index, beam) |
| 816 | local-declaration | 지역 변수를 선언합니다: var displayKeys = ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index, beam); |
| 816 | variable-initializer | 변수의 초기값을 지정합니다: displayKeys = ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index, beam) |
| 817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.Contains(point.Key) |
| 817 | assignment | 값을 대상에 대입합니다: points = layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray() |
| 817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray() |
| 817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)) |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayKeys.Contains(point.Key) |
| 821 | else | 앞 조건이 거짓인 경로입니다: else |
| 823 | assignment | 값을 대상에 대입합니다: points = _inspectionMode switch { "SELECT SHOT" or "SELECT LINE" => candidates.Where(point => _selected.Contains(point.Key)).ToArray(), _ => candidates } |
| 823 | switch-expression | 값별 결과식을 선택합니다: _inspectionMode switch { "SELECT SHOT" or "SELECT LINE" => candidates.Where(point => _selected.Contains(point.Key)).ToArray(), _ => candidates } |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => _selected.Contains(point.Key)).ToArray() |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => _selected.Contains(point.Key)) |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked).Select(point => point.Key) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked) |
| 828 | assignment | 값을 대상에 대입합니다: targetKeys = points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 832 | assignment | 값을 대상에 대입합니다: _inspectionProjectionSource = _snapshot.Points |
| 833 | assignment | 값을 대상에 대입합니다: _inspectionProjectionPreview = _inspectionPreview |
| 834 | assignment | 값을 대상에 대입합니다: _inspectionProjectionMode = _inspectionMode |
| 835 | assignment | 값을 대상에 대입합니다: _inspectionProjectionBeam = beam |
| 836 | assignment | 값을 대상에 대입합니다: _inspectionProjectionSelection = selectionSensitive ? new HashSet<string>(_selected, StringComparer.Ordinal) : new HashSet<string>(StringComparer.Ordinal) |
| 836 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive ? new HashSet<string>(_selected, StringComparer.Ordinal) : new HashSet<string>(StringComparer.Ordinal) |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(_selected, StringComparer.Ordinal) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 839 | assignment | 값을 대상에 대입합니다: _inspectionProjection = new(points, points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase), targetKeys) |
| 839 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points, points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase), targetKeys) |
| 840 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 840 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 842 | return | 호출자에게 값 또는 제어를 반환합니다: return _inspectionProjection; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetInspectionProjection"]
 N0["L790 if"]
 M -->|포함| N0
 N1["L805 if"]
 M -->|포함| N1
 N2["L810 if"]
 N1 -->|포함| N2
 N3["L814 else"]
 N2 -->|포함| N3
 N4["L821 else"]
 N1 -->|포함| N4
 N5["L823 switch-expression"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildPreviewPointIndex` · L845–855

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:845–855](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L845-L855)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex Drilling.UI.Views.CManualInspectionSampleView.BuildPreviewPointIndex(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:807–807](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L807-L807) | BuildPreviewPointIndex | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 847 | points.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 848 | available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 848 | available .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 851 | available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint[]> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, string, Drilling.UI.Views.CManualInspectionUiPoint[]>(System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, string>, System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CManualInspectionUiPoint[]>, System.Collections.Generic.IEqualityComparer<string>?) |
| 851 | available .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 852 | PlanShotKey | resolved | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:886 |
| 853 | group.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 854 | new | resolved | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex.PreviewPointIndex(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint[]>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:49 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToArray() |
| 847 | local-declaration | 지역 변수를 선언합니다: var available = points.ToArray(); |
| 847 | variable-initializer | 변수의 초기값을 지정합니다: available = points.ToArray() |
| 848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 848 | local-declaration | 지역 변수를 선언합니다: var byUiKey = available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(point => point.Key, StringComparer.OrdinalIgnoreCase); |
| 848 | variable-initializer | 변수의 초기값을 지정합니다: byUiKey = available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary(group => group.Key, group => group.ToArray(), StringComparer.OrdinalIgnoreCase) |
| 851 | local-declaration | 지역 변수를 선언합니다: var byPlanKey = available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary(group => group.Key, group => group.ToArray(), StringComparer.OrdinalIgnoreCase); |
| 851 | variable-initializer | 변수의 초기값을 지정합니다: byPlanKey = available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary(group => group.Key, group => group.ToArray(), StringComparer.OrdinalIgnoreCase) |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PlanShotKey(point.CellNo, point.ShotNo) |
| 853 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToArray() |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(byUiKey, byPlanKey) |
| 854 | return | 호출자에게 값 또는 제어를 반환합니다: return new(byUiKey, byPlanKey); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolvePreviewPointKeys` · L857–875

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:857–875](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L857-L875)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| targets | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> | None | False /  |
| index | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex | None | False /  |
| beamNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:808–808](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L808-L808) | ResolvePreviewPointKeys | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:816–816](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L816-L816) | ResolvePreviewPointKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 862 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 865 | index.ByUiKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 866 | index.ByPlanKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint[]>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint[]) |
| 868 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 869 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 870 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 872 | result.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 862 | local-declaration | 지역 변수를 선언합니다: var result = new HashSet<string>(StringComparer.OrdinalIgnoreCase); |
| 862 | variable-initializer | 변수의 초기값을 지정합니다: result = new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 863 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in targets) |
| 865 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByUiKey.TryGetValue(target.ShotKey, out var exact) |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByPlanKey.TryGetValue(target.ShotKey, out var physicalMatches) |
| 867 | local-declaration | 지역 변수를 선언합니다: var matched = exact ?? physicalMatches? .FirstOrDefault(point => point.BeamNo == beamNo) ?? physicalMatches?.FirstOrDefault(point => point.BeamNo == 11) ?? physicalMatches?.FirstOrDefault(); |
| 867 | variable-initializer | 변수의 초기값을 지정합니다: matched = exact ?? physicalMatches? .FirstOrDefault(point => point.BeamNo == beamNo) ?? physicalMatches?.FirstOrDefault(point => point.BeamNo == 11) ?? physicalMatches?.FirstOrDefault() |
| 868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault(point => point.BeamNo == beamNo) |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault(point => point.BeamNo == 11) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault() |
| 871 | if | 조건에 따라 분기합니다: if (matched is not null) |
| 872 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Add(matched.Key) |
| 874 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolvePreviewPointKeys"]
 N0["L863 foreach"]
 M -->|포함| N0
 N1["L871 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PreviewTargetMatchesPoint` · L877–881

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:877–881](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L877-L881)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.PreviewTargetMatchesPoint(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.UI.Views.CSampleInspectionTarget | None | False /  |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:663–663](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L663-L663) | PreviewTargetMatchesPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 880 | point.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 881 | target.ShotKey.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 881 | PlanShotKey | resolved | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:886 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.Key.Equals(target.ShotKey, StringComparison.OrdinalIgnoreCase) |
| 881 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ShotKey.Equals(PlanShotKey(point.CellNo, point.ShotNo), StringComparison.OrdinalIgnoreCase) |
| 881 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PlanShotKey(point.CellNo, point.ShotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SamePreviewTarget` · L883–884

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:883–884](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L883-L884)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.SamePreviewTarget(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CSampleInspectionTarget) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| left | Drilling.UI.Views.CSampleInspectionTarget | None | False /  |
| right | Drilling.UI.Views.CSampleInspectionTarget | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:670–670](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L670-L670) | SamePreviewTarget | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 884 | left.ShotKey.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: left.ShotKey.Equals(right.ShotKey, StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PlanShotKey` · L886–887

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:886–887](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L886-L887)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cellNo | int | None | False /  |
| shotNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:852–852](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L852-L852) | PlanShotKey | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:881–881](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L881-L881) | PlanShotKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 887 | Math.Max | resolved | int System.Math.Max(int, int) |
| 887 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, cellNo) |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedFineLineCount` · L889–892

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:889–892](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L889-L892)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:920–920](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L920-L920) | SelectedFineLineCount | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:968–968](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L968-L968) | SelectedFineLineCount | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1140–1140](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1140-L1140) | SelectedFineLineCount | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 889 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine7.IsChecked == true ? 7 : FineLine5.IsChecked == true ? 5 : FineLine3.IsChecked == true ? 3 : 1 |
| 890 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine5.IsChecked == true ? 5 : FineLine3.IsChecked == true ? 3 : 1 |
| 891 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine3.IsChecked == true ? 3 : 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedBeamNo` · L894–894

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:894–894](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L894-L894)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:789–789](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L789-L789) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:922–922](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L922-L922) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:970–970](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L970-L970) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1119–1119](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1119-L1119) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1145–1145](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1145-L1145) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1361–1361](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1361-L1361) | SelectedBeamNo | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 894 | conditional-expression | 조건에 따라 결과식을 선택합니다: BeamSelector.SelectedItem is int beam ? beam : 11 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedInspectionMethod` · L895–895

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:895–895](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L895-L895)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:921–921](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L921-L921) | SelectedInspectionMethod | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:969–969](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L969-L969) | SelectedInspectionMethod | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1145–1145](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1145-L1145) | SelectedInspectionMethod | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 895 | conditional-expression | 조건에 따라 결과식을 선택합니다: FlyingMethod.IsChecked == true ? "FLYING" : "PtoP" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsInspectionCandidate` · L896–897

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:896–897](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L896-L897)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.IsInspectionCandidate(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:553–553](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L553-L553) | IsInspectionCandidate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 897 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 897 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 897 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignXmm) |
| 897 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignYmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshInspectionPreview` · L899–945

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:899–945](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L899-L945)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1153–1153](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1153-L1153) | RefreshInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 905 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:79 |
| 906 | InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1128 |
| 910 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:947 |
| 915 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<object?>) |
| 918 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 918 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 920 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:889 |
| 921 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:895 |
| 922 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:894 |
| 923 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 924 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 924 | selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Select<Drilling.UI.Views.CSampleInspectionShot, string>(System.Func<Drilling.UI.Views.CSampleInspectionShot, string>) |
| 924 | selectedShots .OrderBy(shot => shot.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ThenBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |
| 924 | selectedShots .OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.OrderBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |
| 927 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 928 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 936 | provider.BuildSampleInspectionPreview | resolved · 동적 구현 선택 가능 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:102 |
| 940 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:79 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 901 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 901 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 902 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 902 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 903 | if | 조건에 따라 분기합니다: if (provider is null) |
| 905 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty("INSPECTION 계산기를 찾을 수 없습니다.") |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("INSPECTION 계산기를 찾을 수 없습니다.") |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateInspectionPreviewCache() |
| 907 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 910 | local-declaration | 지역 변수를 선언합니다: var request = BuildInspectionPreviewRequest(); |
| 910 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildInspectionPreviewRequest() |
| 911 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 911 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 912 | local-declaration | 지역 변수를 선언합니다: var selectedShots = request.SelectedShots; |
| 912 | variable-initializer | 변수의 초기값을 지정합니다: selectedShots = request.SelectedShots |
| 913 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? "HEAD_CELL" : "HEAD" |
| 913 | local-declaration | 지역 변수를 선언합니다: var scope = request.UseHeadCellScope ? "HEAD_CELL" : "HEAD"; |
| 913 | variable-initializer | 변수의 초기값을 지정합니다: scope = request.UseHeadCellScope ? "HEAD_CELL" : "HEAD" |
| 914 | local-declaration | 지역 변수를 선언합니다: var representativeKeys = request.RoughRepresentativeShotKeys; |
| 914 | variable-initializer | 변수의 초기값을 지정합니다: representativeKeys = request.RoughRepresentativeShotKeys |
| 915 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeKeys), selecti… |
| 915 | local-declaration | 지역 변수를 선언합니다: var requestSignature = string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeK |
| 915 | variable-initializer | 변수의 초기값을 지정합니다: requestSignature = string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeKeys) |
| 918 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", _inspectionHeads.Order()) |
| 918 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 922 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", representativeKeys) |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo) |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}")) |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}") |
| 924 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive ? string.Join(",", selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}")) : "" |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionPreviewCacheProvider, provider) |
| 927 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_inspectionPreviewCacheProvider, provider) && ReferenceEquals(_inspectionPreviewCacheSource, _snapshot.Points) && _inspectionPreviewRequestSignature == requestSignature) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionPreviewCacheSource, _snapshot.Points) |
| 931 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 934 | try | 예외 처리 범위입니다: try |
| 936 | assignment | 값을 대상에 대입합니다: _inspectionPreview = provider.BuildSampleInspectionPreview(request) |
| 936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.BuildSampleInspectionPreview(request) |
| 938 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 940 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty($"INSPECTION 대상을 계산할 수 없습니다. {error.Message}") |
| 940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty($"INSPECTION 대상을 계산할 수 없습니다. {error.Message}") |
| 942 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheProvider = provider |
| 943 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheSource = _snapshot.Points |
| 944 | assignment | 값을 대상에 대입합니다: _inspectionPreviewRequestSignature = requestSignature |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshInspectionPreview"]
 N0["L901 if"]
 M -->|포함| N0
 N1["L903 if"]
 M -->|포함| N1
 N2["L927 if"]
 M -->|포함| N2
 N3["L934 try"]
 M -->|포함| N3
 N4["L938 catch"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildInspectionPreviewRequest` · L947–975

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:947–975](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L947-L975)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreviewRequest |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:910–910](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L910-L910) | BuildInspectionPreviewRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:985–985](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L985-L985) | BuildInspectionPreviewRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1113–1113](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1113-L1113) | BuildInspectionPreviewRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 952 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToArray | resolved | Drilling.UI.Views.CSampleInspectionShot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ToArray<Drilling.UI.Views.CSampleInspectionShot>() |
| 952 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Distinct<Drilling.UI.Views.CSampleInspectionShot>() |
| 952 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>) |
| 952 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 953 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 954 | new CSampleInspectionShot | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:17 |
| 959 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 959 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.Order<string>(System.Collections.Generic.IComparer<string>?) |
| 959 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>.Select<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, string>(System.Func<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, string>) |
| 959 | _roughRepresentativeOverrides .Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>.Where<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>(System.Func<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, bool>) |
| 960 | _inspectionHeads.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 964 | new | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest.CSampleInspectionPreviewRequest(string, System.Collections.Generic.IReadOnlyCollection<int>, bool, int, string, int, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleInspectionShot>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:57 |
| 966 | _inspectionHeads.Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 966 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 968 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:889 |
| 969 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:895 |
| 970 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:894 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 950 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 950 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 951 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToArray() : [] |
| 951 | local-declaration | 지역 변수를 선언합니다: var selectedShots = selectionSensitive ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() . |
| 951 | variable-initializer | 변수의 초기값을 지정합니다: selectedShots = selectionSensitive ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToAr |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToArray() |
| 953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleInspectionShot(point.CellNo, point.ShotNo) |
| 958 | conditional-expression | 조건에 따라 결과식을 선택합니다: RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD" |
| 958 | local-declaration | 지역 변수를 선언합니다: var scope = RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD"; |
| 958 | variable-initializer | 변수의 초기값을 지정합니다: scope = RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD" |
| 959 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) |
| 959 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) |
| 959 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) |
| 959 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray() |
| 959 | local-declaration | 지역 변수를 선언합니다: var representativeKeys = _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 959 | variable-initializer | 변수의 초기값을 지정합니다: representativeKeys = _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray() |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Contains(item.Key.HeadNo) |
| 964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( _inspectionMode, _inspectionHeads.Order().ToArray(), RoughHeadCellScope.IsChecked == true, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), selectedShots) { RoughRepresentativeShotKeys = repres… |
| 964 | return | 호출자에게 값 또는 제어를 반환합니다: return new( _inspectionMode, _inspectionHeads.Order().ToArray(), RoughHeadCellScope.IsChecked == true, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), selectedShots) { RoughRepresentativeShotKeys = represent |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().ToArray() |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 968 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 970 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 973 | assignment | 값을 대상에 대입합니다: RoughRepresentativeShotKeys = representativeKeys |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewStartButton_Click` · L977–999

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:977–999](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L977-L999)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewStartButton_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 985 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:947 |
| 987 | provider.StartSampleReviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.StartSampleReviewAsync(Drilling.UI.Views.CSampleInspectionPreviewRequest, string, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:113 |
| 988 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 989 | OpenSampleResult | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1021 |
| 993 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 979 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 979 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 980 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode &#124;&#124; _sampleStartClickInProgress &#124;&#124; _sampleResultPending &#124;&#124; provider is null &#124;&#124; provider.IsSampleReviewActive) |
| 981 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 982 | assignment | 값을 대상에 대입합니다: _sampleStartClickInProgress = true |
| 983 | try | 예외 처리 범위입니다: try |
| 985 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 985 | local-declaration | 지역 변수를 선언합니다: var request = BuildInspectionPreviewRequest(); |
| 985 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildInspectionPreviewRequest() |
| 986 | assignment | 값을 대상에 대입합니다: var (recipeId, runId) = (_snapshot.RecipeId, _snapshot.RunId) |
| 987 | await | 비동기 완료를 기다립니다: await provider.StartSampleReviewAsync(request, recipeId, runId) |
| 987 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.StartSampleReviewAsync(request, recipeId, runId) |
| 987 | local-declaration | 지역 변수를 선언합니다: var path = await provider.StartSampleReviewAsync(request, recipeId, runId); |
| 987 | variable-initializer | 변수의 초기값을 지정합니다: path = await provider.StartSampleReviewAsync(request, recipeId, runId) |
| 988 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 988 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(path) && IsLoaded) |
| 989 | await | 비동기 완료를 기다립니다: await OpenSampleResult(path, recipeId, runId) |
| 989 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(path, recipeId, runId) |
| 991 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 993 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("SAMPLE 검사 확인", error.Message) |
| 995 | finally | 종료 정리 구간입니다: finally |
| 997 | assignment | 값을 대상에 대입합니다: _sampleStartClickInProgress = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReviewStartButton_Click"]
 N0["L980 if"]
 M -->|포함| N0
 N1["L983 try"]
 M -->|포함| N1
 N2["L988 if"]
 N1 -->|포함| N2
 N3["L991 catch"]
 N1 -->|포함| N3
 N4["L995 finally"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewStopButton_Click` · L1001–1006

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1001–1006](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1001-L1006)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewStopButton_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1004 | provider.StopSampleReview | resolved · 동적 구현 선택 가능 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.StopSampleReview() · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:114 |
| 1005 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1003 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is not { CanStopSampleReview: true } provider) |
| 1003 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.StopSampleReview() |
| 1004 | try | 예외 처리 범위입니다: try |
| 1005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("SAMPLE 검사 중지 확인", error.Message) |
| 1005 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReviewStopButton_Click"]
 N0["L1003 if"]
 M -->|포함| N0
 N1["L1004 try"]
 M -->|포함| N1
 N2["L1005 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleResultFile_Click` · L1008–1014

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1008–1014](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1008-L1014)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SampleResultFile_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1011 | new OpenFileDialog | unresolved | None |
| 1012 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 1013 | dialog.ShowDialog | unresolved | None |
| 1013 | Window.GetWindow | unresolved | None |
| 1013 | OpenSampleResult | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1010 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; _sampleStartClickInProgress &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { } provider) |
| 1010 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1011 | assignment | 값을 대상에 대입합니다: Filter = "Review Result (*.csv)&#124;*.csv" |
| 1011 | assignment | 값을 대상에 대입합니다: CheckFileExists = true |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true } |
| 1011 | local-declaration | 지역 변수를 선언합니다: var dialog = new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true }; |
| 1011 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true } |
| 1012 | assignment | 값을 대상에 대입합니다: dialog.InitialDirectory = provider.SampleResultDirectory |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(provider.SampleResultDirectory) |
| 1012 | if | 조건에 따라 분기합니다: if (Directory.Exists(provider.SampleResultDirectory)) |
| 1013 | await | 비동기 완료를 기다립니다: await OpenSampleResult(dialog.FileName, _snapshot.RecipeId, _snapshot.RunId) |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog(Window.GetWindow(this)) |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(dialog.FileName, _snapshot.RecipeId, _snapshot.RunId) |
| 1013 | if | 조건에 따라 분기합니다: if (dialog.ShowDialog(Window.GetWindow(this)) == true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleResultFile_Click"]
 N0["L1010 if"]
 M -->|포함| N0
 N1["L1012 if"]
 M -->|포함| N1
 N2["L1013 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleLastResult_Click` · L1016–1019

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1016–1019](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1016-L1019)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SampleLastResult_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1018 | OpenSampleResult | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1021 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1018 | await | 비동기 완료를 기다립니다: await OpenSampleResult(null, _snapshot.RecipeId, _snapshot.RunId) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(null, _snapshot.RecipeId, _snapshot.RunId) |
| 1018 | if | 조건에 따라 분기합니다: if (!_sampleStartClickInProgress) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleLastResult_Click"]
 N0["L1018 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenSampleResult` · L1021–1041

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1021–1041](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1021-L1041)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string? | None | False /  |
| recipeId | string | None | False /  |
| runId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:989–989](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L989-L989) | OpenSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1018–1018](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1018-L1018) | OpenSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1028 | provider.OpenSampleResultAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:115 |
| 1030 | ShowLoadedSampleResult | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ShowLoadedSampleResult(Drilling.UI.Views.CSampleReviewResultFrame) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1043 |
| 1034 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1023 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { } provider) |
| 1023 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1024 | assignment | 값을 대상에 대입합니다: _sampleResultPending = true |
| 1025 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = false |
| 1026 | try | 예외 처리 범위입니다: try |
| 1028 | await | 비동기 완료를 기다립니다: await provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1028 | local-declaration | 지역 변수를 선언합니다: var frame = await provider.OpenSampleResultAsync(path, recipeId, runId); |
| 1028 | variable-initializer | 변수의 초기값을 지정합니다: frame = await provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1029 | if | 조건에 따라 분기합니다: if (IsLoaded && recipeId == _snapshot.RecipeId && runId == _snapshot.RunId) |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowLoadedSampleResult(frame) |
| 1032 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1034 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("검사 결과 열기 실패", error.Message) |
| 1036 | finally | 종료 정리 구간입니다: finally |
| 1038 | assignment | 값을 대상에 대입합니다: _sampleResultPending = false |
| 1039 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenSampleResult"]
 N0["L1023 if"]
 M -->|포함| N0
 N1["L1026 try"]
 M -->|포함| N1
 N2["L1029 if"]
 N1 -->|포함| N2
 N3["L1032 catch"]
 N1 -->|포함| N3
 N4["L1036 finally"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowLoadedSampleResult` · L1043–1060

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1043–1060](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1043-L1060)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ShowLoadedSampleResult(Drilling.UI.Views.CSampleReviewResultFrame) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1030–1030](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1030-L1030) | ShowLoadedSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1045 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:100 |
| 1047 | ResetResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:370 |
| 1051 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 1053 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:698 |
| 1056 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234 |
| 1057 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1122 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1045 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 1046 | assignment | 값을 대상에 대입합니다: _loadedSampleResult = frame |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetResultEditViewFilters() |
| 1047 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 1048 | assignment | 값을 대상에 대입합니다: _sampleCopyReference = null |
| 1049 | assignment | 값을 대상에 대입합니다: _viewBasis = "CELL" |
| 1050 | assignment | 값을 대상에 대입합니다: _selectedCell = 0 |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 1052 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(false) |
| 1054 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 1057 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 1059 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.SelectedItem = ResultEditMode |
| 1059 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowLoadedSampleResult"]
 N0["L1047 if"]
 M -->|포함| N0
 N1["L1054 if"]
 M -->|포함| N1
 N2["L1059 else"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SamplePointId` · L1062–1063

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062–1063](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1062-L1063)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewPointId |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L213-L213) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L226-L226) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L20-L20) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L27-L27) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L37-L37) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L47-L47) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L82-L82) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L111-L111) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1069–1069](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1069-L1069) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1116–1116](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1116-L1116) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1311–1311](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1311-L1311) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1334–1334](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1334-L1334) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1366–1366](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1366-L1366) | SamplePointId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1063 | new | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:21 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1063 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo, point.ShotNo, point.HeadNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentLoadedSampleResult` · L1065–1066

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065–1066](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1065-L1066)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L21-L21) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L59-L59) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L69-L69) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L117-L117) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L130-L130) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L150-L150) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L162-L162) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L188-L188) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L16-L16) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L49-L49) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L117-L117) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L130-L130) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L136-L136) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1069–1069](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1069-L1069) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1114–1114](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1114-L1114) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1304–1304](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1304-L1304) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1330–1330](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1330-L1330) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1344–1344](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1344-L1344) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1354–1354](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1354-L1354) | CurrentLoadedSampleResult | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1065 | conditional-expression | 조건에 따라 결과식을 선택합니다: _loadedSampleResult is { } frame && frame.RecipeId == _snapshot.RecipeId && frame.RunId == _snapshot.RunId ? frame : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsLoadedResultShot` · L1068–1069

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1068–1069](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1068-L1069)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.IsLoadedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1069 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065 |
| 1069 | .Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 1069 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1069 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1069 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.ContainsKey(SamplePointId(point)) |
| 1069 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewViewerButton_Click` · L1071–1109

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1071–1109](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1071-L1109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewViewerButton_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1076 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1082 | provider.PrepareSampleInspectionPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:101 |
| 1083 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1084 | BuildReviewViewerRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1111 |
| 1087 | _reviewViewerWindow.UpdateRequest | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.UpdateRequest(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:65 |
| 1090 | _reviewViewerWindow.Activate | unresolved | None |
| 1094 | new CManualInspectionReviewViewerWindow | resolved | Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CManualInspectionReviewViewerWindow(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:30 |
| 1096 | Window.GetWindow | unresolved | None |
| 1101 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1103 | viewer.Show | unresolved | None |
| 1107 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1073 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 1073 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 1074 | if | 조건에 따라 분기합니다: if (provider is null) |
| 1076 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("REVIEW VIEWER", "INSPECTION 도면을 준비할 수 없습니다.") |
| 1077 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1080 | try | 예외 처리 범위입니다: try |
| 1082 | await | 비동기 완료를 기다립니다: await provider.PrepareSampleInspectionPreviewAsync() |
| 1082 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.PrepareSampleInspectionPreviewAsync() |
| 1083 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(InspectionPreviewProvider, provider) |
| 1083 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !ReferenceEquals(InspectionPreviewProvider, provider)) |
| 1083 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1084 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildReviewViewerRequest() |
| 1084 | local-declaration | 지역 변수를 선언합니다: var request = BuildReviewViewerRequest(); |
| 1084 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildReviewViewerRequest() |
| 1085 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow is { IsLoaded: true }) |
| 1087 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewViewerWindow.UpdateRequest(request, _selectedCell) |
| 1088 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow.WindowState == WindowState.Minimized) |
| 1089 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow.WindowState = WindowState.Normal |
| 1090 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewViewerWindow.Activate() |
| 1091 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1094 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) } |
| 1094 | local-declaration | 지역 변수를 선언합니다: var viewer = new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) }; |
| 1094 | variable-initializer | 변수의 초기값을 지정합니다: viewer = new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) } |
| 1096 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 1096 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1098 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = viewer |
| 1099 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: viewer.Closed += (_, _) => { if (ReferenceEquals(_reviewViewerWindow, viewer)) _reviewViewerWindow = null; } |
| 1101 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = null |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_reviewViewerWindow, viewer) |
| 1101 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_reviewViewerWindow, viewer)) |
| 1103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewer.Show() |
| 1105 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("REVIEW VIEWER", $"Viewer를 열 수 없습니다.\n{error.Message}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReviewViewerButton_Click"]
 N0["L1074 if"]
 M -->|포함| N0
 N1["L1080 try"]
 M -->|포함| N1
 N2["L1083 if"]
 N1 -->|포함| N2
 N3["L1085 if"]
 N1 -->|포함| N3
 N4["L1088 if"]
 N3 -->|포함| N4
 N5["L1101 if"]
 N1 -->|포함| N5
 N6["L1105 catch"]
 N1 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildReviewViewerRequest` · L1111–1120

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1111–1120](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1111-L1120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreviewRequest |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1084–1084](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1084-L1084) | BuildReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1125–1125](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1125-L1125) | BuildReviewViewerRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1113 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:947 |
| 1114 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065 |
| 1115 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray | resolved | Drilling.UI.Views.CSampleInspectionShot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ToArray<Drilling.UI.Views.CSampleInspectionShot>() |
| 1115 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Distinct<Drilling.UI.Views.CSampleInspectionShot>() |
| 1115 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>) |
| 1115 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderByDescending<Drilling.UI.Views.CManualInspectionUiPoint, bool>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1115 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1116 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1116 | frame.Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 1116 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062 |
| 1118 | new CSampleInspectionShot | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:17 |
| 1119 | new | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest.CSampleInspectionPreviewRequest(string, System.Collections.Generic.IReadOnlyCollection<int>, bool, int, string, int, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleInspectionShot>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:57 |
| 1119 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:894 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 1113 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode) |
| 1113 | return | 호출자에게 값 또는 제어를 반환합니다: return BuildInspectionPreviewRequest(); |
| 1114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1114 | local-declaration | 지역 변수를 선언합니다: var frame = CurrentLoadedSampleResult(); |
| 1114 | variable-initializer | 변수의 초기값을 지정합니다: frame = CurrentLoadedSampleResult() |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1115 | conditional-expression | 조건에 따라 결과식을 선택합니다: frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) . |
| 1115 | local-declaration | 지역 변수를 선언합니다: var points = frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == |
| 1115 | variable-initializer | 변수의 초기값을 지정합니다: points = frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _fo |
| 1116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.ContainsKey(SamplePointId(point)) |
| 1116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleInspectionShot(point.CellNo, point.ShotNo) |
| 1119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ResultEditMode, [], false, 1, "PtoP", frame?.BeamNo ?? SelectedBeamNo(), points) |
| 1119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1119 | return | 호출자에게 값 또는 제어를 반환합니다: return new(ResultEditMode, [], false, 1, "PtoP", frame?.BeamNo ?? SelectedBeamNo(), points); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildReviewViewerRequest"]
 N0["L1113 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshOpenReviewViewerRequest` · L1122–1126

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1122–1126](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1122-L1126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L367-L367) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:410–410](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L410-L410) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:527–527](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L527-L527) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1057–1057](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1057-L1057) | RefreshOpenReviewViewerRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1125 | viewer.UpdateRequest | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.UpdateRequest(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:65 |
| 1125 | BuildReviewViewerRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1111 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1124 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow is { IsLoaded: true } viewer) |
| 1125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewer.UpdateRequest(BuildReviewViewerRequest(), _selectedCell) |
| 1125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildReviewViewerRequest() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshOpenReviewViewerRequest"]
 N0["L1124 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InvalidateInspectionPreviewCache` · L1128–1133

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1128–1133](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1128-L1133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L145-L145) | view.InvalidateInspectionPreviewCache | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L187-L187) | InvalidateInspectionPreviewCache | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:906–906](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L906-L906) | InvalidateInspectionPreviewCache | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1130 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheProvider = null |
| 1131 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheSource = null |
| 1132 | assignment | 값을 대상에 대입합니다: _inspectionPreviewRequestSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionConditionSummary` · L1135–1146

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1135–1146](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1135-L1146)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1179–1179](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1179-L1179) | InspectionConditionSummary | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1277–1277](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1277-L1277) | InspectionConditionSummary | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1139 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1139 | _inspectionHeads.Order().Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 1139 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 1140 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:889 |
| 1145 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:895 |
| 1145 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:894 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1137 | local-declaration | 지역 변수를 선언합니다: var option = _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL"  |
| 1137 | switch-expression | 값별 결과식을 선택합니다: _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "HEAD")}",  |
| 1137 | variable-initializer | 변수의 초기값을 지정합니다: option = _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "H |
| 1139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")) |
| 1139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().Select(head => $"H{head:00}") |
| 1139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 1139 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")) |
| 1139 | conditional-expression | 조건에 따라 결과식을 선택합니다: RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "HEAD" |
| 1140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 1145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 1145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1145 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{_inspectionMode} · {option} · {SelectedInspectionMethod()} · Beam{SelectedBeamNo()}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionConditionSummary"]
 N0["L1137 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMaps` · L1148–1148

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148–1148](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1148-L1148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L85-L85) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L97-L97) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L122-L122) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L142-L142) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L52-L52) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L139-L139) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:300–300](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L300-L300) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:320–320](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L320-L320) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:471–471](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L471-L471) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:484–484](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L484-L484) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:526–526](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L526-L526) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:546–546](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L546-L546) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:683–683](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L683-L683) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:711–711](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L711-L711) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:719–719](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L719-L719) | RefreshMaps | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1148 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1150 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMapsCore` · L1150–1315

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1150–1315](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1150-L1315)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| resultOnly | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L366-L366) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:532–532](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L532-L532) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:703–703](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L703-L703) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148–1148](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1148-L1148) | RefreshMapsCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1153 | RefreshInspectionPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:899 |
| 1155 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:785 |
| 1156 | GetBasisPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:758 |
| 1157 | CurrentSampleOffsetWritePreview | resolved | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:24 |
| 1158 | OverlaySampleOffsetWritePreview | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetWritePreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CSampleOffsetApplyPreview) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:210 |
| 1165 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20 |
| 1167 | OverlaySampleReviewResults | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleReviewResults(Drilling.UI.Views.CManualInspectionUiPoint[]) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1351 |
| 1167 | FilterEditedResultPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1326 |
| 1168 | GetResultPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1390 |
| 1169 | OverlaySampleOffsetPreview | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetPreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:223 |
| 1171 | AddEditedFineLineMasks | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.AddEditedFineLineMasks(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiPoint[]) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1340 |
| 1174 | IsAllCellScope | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:771 |
| 1175 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:773 |
| 1179 | InspectionConditionSummary | resolved | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1135 |
| 1184 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1530 |
| 1185 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1530 |
| 1186 | points.Select(point => point.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1186 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1187 | offsetPoints.Select(point => point.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1187 | offsetPoints.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1191 | displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 1191 | displaySnapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1192 | headCellNumbers.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1199 | displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 1199 | displaySnapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1200 | offsetHeadCellNumbers.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1204 | points.Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1204 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1206 | _selected.RemoveWhere | resolved | int System.Collections.Generic.HashSet<string>.RemoveWhere(System.Predicate<string>) |
| 1206 | keys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1207 | keys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1218 | OffsetMap.Configure | unresolved | None |
| 1227 | OffsetScatter.Configure | unresolved | None |
| 1227 | OffsetScatterPoints | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterPoints(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1547 |
| 1232 | SeedScatterAxis | candidate | OverloadResolutionFailure |
| 1239 | Enumerable.Empty<string> | resolved | System.Collections.Generic.IEnumerable<string> System.Linq.Enumerable.Empty<string>() |
| 1240 | points.Where(point => projection.TargetKeys.Contains(point.Key)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1240 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1240 | projection.TargetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1243 | ResultMap.Configure | unresolved | None |
| 1252 | ResultScatter.Configure | unresolved | None |
| 1257 | SeedScatterAxis | candidate | OverloadResolutionFailure |
| 1265 | RefreshLevelLegend | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1570 |
| 1268 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1429 |
| 1270 | points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)>.Count<(int CellNo, int ShotNo)>() |
| 1270 | points.Select(point => (point.CellNo, point.ShotNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)> System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)>.Distinct<(int CellNo, int ShotNo)>() |
| 1270 | points.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int ShotNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int ShotNo)>) |
| 1271 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1272 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1273 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1273 | HasDisplayedResult | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.HasDisplayedResult(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1323 |
| 1274 | offsetPoints.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1275 | offsetPoints.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1277 | InspectionConditionSummary | resolved | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1135 |
| 1281 | points.Select(point => point.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1281 | points.Select(point => point.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1281 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1283 | points.Select(point => point.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1283 | points.Select(point => point.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1283 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1284 | points.Select(point => point.HeadNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1284 | points.Select(point => point.HeadNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1284 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1289 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1290 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1299 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1301 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1303 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1304 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065 |
| 1305 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:27 |
| 1307 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1308 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1308 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 1311 | .Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1311 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062 |
| 1312 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:101 |
| 1313 | FormatReferenceAxis | resolved | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1317 |
| 1314 | FormatReferenceAxis | resolved | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1317 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1152 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 1152 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionPreview() |
| 1153 | if | 조건에 따라 분기합니다: if (!resultOnly) |
| 1154 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 1154 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 1155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 1155 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? null : GetInspectionProjection() |
| 1155 | local-declaration | 지역 변수를 선언합니다: var projection = editing ? null : GetInspectionProjection(); |
| 1155 | variable-initializer | 변수의 초기값을 지정합니다: projection = editing ? null : GetInspectionProjection() |
| 1156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetBasisPoints() |
| 1156 | local-declaration | 지역 변수를 선언합니다: var basisPoints = GetBasisPoints(); |
| 1156 | variable-initializer | 변수의 초기값을 지정합니다: basisPoints = GetBasisPoints() |
| 1157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetWritePreview() |
| 1157 | local-declaration | 지역 변수를 선언합니다: var writePreview = CurrentSampleOffsetWritePreview(); |
| 1157 | variable-initializer | 변수의 초기값을 지정합니다: writePreview = CurrentSampleOffsetWritePreview() |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1158 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1158 | local-declaration | 지역 변수를 선언합니다: var offsetPoints = writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview); |
| 1158 | variable-initializer | 변수의 초기값을 지정합니다: offsetPoints = writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1159 | local-declaration | 지역 변수를 선언합니다: var displaySnapshot = _snapshot with { LevelMetric = "MAX_AXIS", LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm, LevelColors = _snapshot.CommonReviewLevelColors }; |
| 1159 | variable-initializer | 변수의 초기값을 지정합니다: displaySnapshot = _snapshot with { LevelMetric = "MAX_AXIS", LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm, LevelColors = _snapshot.CommonReviewLevelColors } |
| 1161 | assignment | 값을 대상에 대입합니다: LevelMetric = "MAX_AXIS" |
| 1162 | assignment | 값을 대상에 대입합니다: LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm |
| 1163 | assignment | 값을 대상에 대입합니다: LevelColors = _snapshot.CommonReviewLevelColors |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 1165 | local-declaration | 지역 변수를 선언합니다: var preview = CurrentSampleOffsetPreview(); |
| 1165 | variable-initializer | 변수의 초기값을 지정합니다: preview = CurrentSampleOffsetPreview() |
| 1166 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints, displaySnapshot) : GetResultPoints(basisPoints, projection)) : OverlaySampleOffsetPreview(basisPoints, preview) |
| 1166 | local-declaration | 지역 변수를 선언합니다: var points = preview is null ? OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints, displaySnapshot) : GetResultPoints(basisPoints, projection)) : OverlaySampleOffsetPreview(basisPoints, preview); |
| 1166 | variable-initializer | 변수의 초기값을 지정합니다: points = preview is null ? OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints, displaySnapshot) : GetResultPoints(basisPoints, projection)) : OverlaySampleOffsetPreview(basisPoints, preview) |
| 1167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FilterEditedResultPoints(basisPoints, displaySnapshot) |
| 1167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints, displaySnapshot) : GetResultPoints(basisPoints, projection)) |
| 1167 | conditional-expression | 조건에 따라 결과식을 선택합니다: projection is null ? FilterEditedResultPoints(basisPoints, displaySnapshot) : GetResultPoints(basisPoints, projection) |
| 1168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetResultPoints(basisPoints, projection) |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleOffsetPreview(basisPoints, preview) |
| 1170 | local-declaration | 지역 변수를 선언합니다: var fitResultTiles = editing && HasResultViewFilter; |
| 1170 | variable-initializer | 변수의 초기값을 지정합니다: fitResultTiles = editing && HasResultViewFilter |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddEditedFineLineMasks(offsetPoints, points) |
| 1171 | conditional-expression | 조건에 따라 결과식을 선택합니다: !_resultDispersion && fitResultTiles ? AddEditedFineLineMasks(offsetPoints, points) : points |
| 1171 | local-declaration | 지역 변수를 선언합니다: var resultMapPoints = !_resultDispersion && fitResultTiles ? AddEditedFineLineMasks(offsetPoints, points) : points; |
| 1171 | variable-initializer | 변수의 초기값을 지정합니다: resultMapPoints = !_resultDispersion && fitResultTiles ? AddEditedFineLineMasks(offsetPoints, points) : points |
| 1172 | assignment | 값을 대상에 대입합니다: _renderedResultPoints = points |
| 1173 | assignment | 값을 대상에 대입합니다: _renderedOffsetPoints = offsetPoints |
| 1174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAllCellScope() |
| 1174 | local-declaration | 지역 변수를 선언합니다: var allCellScope = IsAllCellScope(); |
| 1174 | variable-initializer | 변수의 초기값을 지정합니다: allCellScope = IsAllCellScope() |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 1176 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 1176 | local-declaration | 지역 변수를 선언합니다: var basisScope = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}"; |
| 1176 | variable-initializer | 변수의 초기값을 지정합니다: basisScope = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 1177 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}:{ResultEditLevel}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1177 | local-declaration | 지역 변수를 선언합니다: var scope = editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}:{ResultEditLevel}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope; |
| 1177 | variable-initializer | 변수의 초기값을 지정합니다: scope = editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}:{ResultEditLevel}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1178 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InspectionConditionSummary() |
| 1181 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1181 | conditional-expression | 조건에 따라 결과식을 선택합니다: allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1181 | local-declaration | 지역 변수를 선언합니다: var scopeLabel = _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}"; |
| 1181 | variable-initializer | 변수의 초기값을 지정합니다: scopeLabel = _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1182 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? "ALL" : "ALL INSPECTION" |
| 1184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(points, out _, out _) |
| 1184 | local-declaration | 지역 변수를 선언합니다: var preserveHeadCellPlacement = TryGetHeadCellGrid(points, out _, out _); |
| 1184 | variable-initializer | 변수의 초기값을 지정합니다: preserveHeadCellPlacement = TryGetHeadCellGrid(points, out _, out _) |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(offsetPoints, out _, out _) |
| 1185 | local-declaration | 지역 변수를 선언합니다: var preserveOffsetHeadCellPlacement = TryGetHeadCellGrid(offsetPoints, out _, out _); |
| 1185 | variable-initializer | 변수의 초기값을 지정합니다: preserveOffsetHeadCellPlacement = TryGetHeadCellGrid(offsetPoints, out _, out _) |
| 1186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).ToHashSet() |
| 1186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1186 | local-declaration | 지역 변수를 선언합니다: var headCellNumbers = points.Select(point => point.CellNo).ToHashSet(); |
| 1186 | variable-initializer | 변수의 초기값을 지정합니다: headCellNumbers = points.Select(point => point.CellNo).ToHashSet() |
| 1187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Select(point => point.CellNo).ToHashSet() |
| 1187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Select(point => point.CellNo) |
| 1187 | local-declaration | 지역 변수를 선언합니다: var offsetHeadCellNumbers = offsetPoints.Select(point => point.CellNo).ToHashSet(); |
| 1187 | variable-initializer | 변수의 초기값을 지정합니다: offsetHeadCellNumbers = offsetPoints.Select(point => point.CellNo).ToHashSet() |
| 1188 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1188 | local-declaration | 지역 변수를 선언합니다: var mapSnapshot = preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot; |
| 1188 | variable-initializer | 변수의 초기값을 지정합니다: mapSnapshot = preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) |
| 1191 | assignment | 값을 대상에 대입합니다: CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headCellNumbers.Contains(layout.CellNo) |
| 1196 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1196 | local-declaration | 지역 변수를 선언합니다: var offsetMapSnapshot = preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot; |
| 1196 | variable-initializer | 변수의 초기값을 지정합니다: offsetMapSnapshot = preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) |
| 1199 | assignment | 값을 대상에 대입합니다: CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetHeadCellNumbers.Contains(layout.CellNo) |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 1204 | local-declaration | 지역 변수를 선언합니다: var keys = points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal); |
| 1204 | variable-initializer | 변수의 초기값을 지정합니다: keys = points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 1205 | if | 조건에 따라 분기합니다: if (_inspectionMode is not ("SELECT SHOT" or "SELECT LINE")) |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.RemoveWhere(key => !keys.Contains(key)) |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(key) |
| 1207 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 1207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(_focusKey) |
| 1207 | if | 조건에 따라 분기합니다: if (_focusKey is not null && !keys.Contains(_focusKey)) |
| 1209 | local-declaration | 지역 변수를 선언합니다: var arrangeHeadGroupsHorizontally = _viewBasis == "CELL"; |
| 1209 | variable-initializer | 변수의 초기값을 지정합니다: arrangeHeadGroupsHorizontally = _viewBasis == "CELL" |
| 1210 | local-declaration | 지역 변수를 선언합니다: var singleCellScope = _viewBasis == "CELL" && _selectedCell > 0; |
| 1210 | variable-initializer | 변수의 초기값을 지정합니다: singleCellScope = _viewBasis == "CELL" && _selectedCell > 0 |
| 1211 | assignment | 값을 대상에 대입합니다: ResultMap.ShowTileValues = preview is not null &#124;&#124; fitResultTiles &#124;&#124; !allCellScope &#124;&#124; _inspectionMode is "ROUGH" or "ALL SHOT" |
| 1212 | assignment | 값을 대상에 대입합니다: ResultMap.ShowMeasuredTileValues = editing &#124;&#124; InspectionPreviewProvider?.IsSampleReviewActive == true |
| 1213 | assignment | 값을 대상에 대입합니다: ResultMap.LimitShotTileSize = fitResultTiles |
| 1214 | assignment | 값을 대상에 대입합니다: ResultMap.MaximumTileHeight = HasResultViewFilter ? 64 : double.PositiveInfinity |
| 1214 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasResultViewFilter ? 64 : double.PositiveInfinity |
| 1215 | assignment | 값을 대상에 대입합니다: OffsetMap.MaximumTileHeight = double.PositiveInfinity |
| 1216 | if | 조건에 따라 분기합니다: if (!resultOnly && !_offsetCollapsed && !_offsetDispersion) |
| 1218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMap.Configure(offsetMapSnapshot, offsetPoints, offsetPoints, [], null, null, "offsetplain", $"SAMPLE&#124;OFFSET&#124;{basisScope}", preserveCellPlacement: preserveOffsetHeadCellPlacement, arrangeHeadGroupsHorizontally: arra… |
| 1225 | if | 조건에 따라 분기합니다: if (!resultOnly && !_offsetCollapsed && _offsetDispersion) |
| 1227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetScatterPoints(offsetPoints, basisScope) |
| 1227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetScatter.Configure(OffsetScatterPoints(offsetPoints, basisScope), [], singleCellScope, _snapshot.ToleranceXUm, _snapshot.ToleranceYUm, $"{scopeLabel}에 저장된 Review Offset이 없습니다.", null, $"{_snapshot.RecipeId}&#124;{_snapsh… |
| 1230 | if | 조건에 따라 분기합니다: if (!_offsetAxisInitialized) |
| 1232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SeedScatterAxis(OffsetScatter, OffsetScatterMinInput, OffsetScatterMaxInput, OffsetScatterUnitInput) |
| 1233 | assignment | 값을 대상에 대입합니다: _offsetAxisInitialized = true |
| 1238 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key) |
| 1238 | local-declaration | 지역 변수를 선언합니다: var inspectionOutlineKeys = _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key); |
| 1238 | variable-initializer | 변수의 초기값을 지정합니다: inspectionOutlineKeys = _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key) |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Empty<string>() |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => projection.TargetKeys.Contains(point.Key)) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projection.TargetKeys.Contains(point.Key) |
| 1241 | if | 조건에 따라 분기합니다: if (!_resultDispersion) |
| 1243 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? _sampleCopyReference?.Key : null |
| 1243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMap.Configure(mapSnapshot, resultMapPoints, resultMapPoints, _selected, _focusKey, editing ? _sampleCopyReference?.Key : null, preview is null ? "level" : "offsetpreview", $"SAMPLE&#124;RESULT&#124;{scope}", preserveCellPlac… |
| 1244 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? "level" : "offsetpreview" |
| 1250 | else | 앞 조건이 거짓인 경로입니다: else |
| 1252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultScatter.Configure(points, _selected, singleCellScope, _snapshot.ToleranceXUm, _snapshot.ToleranceYUm, $"{scopeLabel}에 유효한 검사 결과가 없습니다.", _focusKey, $"{_snapshot.RecipeId}&#124;{_snapshot.RunId}", $"SAMPLE&#124;RESULT&#124;{scope}… |
| 1255 | if | 조건에 따라 분기합니다: if (!_resultAxisInitialized) |
| 1257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SeedScatterAxis(ResultScatter, ResultScatterMinInput, ResultScatterMaxInput, ResultScatterUnitInput) |
| 1258 | assignment | 값을 대상에 대입합니다: _resultAxisInitialized = true |
| 1261 | assignment | 값을 대상에 대입합니다: GlassCellPreviewImage.Source = null |
| 1262 | assignment | 값을 대상에 대입합니다: GlassCellPreviewOverlayImage.Source = null |
| 1263 | assignment | 값을 대상에 대입합니다: GlassCellPreviewLabels.ItemsSource = null |
| 1264 | assignment | 값을 대상에 대입합니다: GlassCellPreviewSummary.Text = "" |
| 1265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshLevelLegend() |
| 1266 | local-declaration | 지역 변수를 선언합니다: var resetMapScroll = _mapCanvasScope != scope; |
| 1266 | variable-initializer | 변수의 초기값을 지정합니다: resetMapScroll = _mapCanvasScope != scope |
| 1267 | assignment | 값을 대상에 대입합니다: _mapCanvasScope = scope |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(resetMapScroll) |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count() |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)).Distinct() |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)) |
| 1270 | local-declaration | 지역 변수를 선언합니다: var shotCount = points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count(); |
| 1270 | variable-initializer | 변수의 초기값을 지정합니다: shotCount = points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count() |
| 1271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(HasDisplayedResult) |
| 1271 | local-declaration | 지역 변수를 선언합니다: var measured = points.Count(HasDisplayedResult); |
| 1271 | variable-initializer | 변수의 초기값을 지정합니다: measured = points.Count(HasDisplayedResult) |
| 1272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK") |
| 1272 | local-declaration | 지역 변수를 선언합니다: var ok = points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK"); |
| 1272 | variable-initializer | 변수의 초기값을 지정합니다: ok = points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK") |
| 1273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG") |
| 1273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasDisplayedResult(point) |
| 1273 | local-declaration | 지역 변수를 선언합니다: var ng = points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG"); |
| 1273 | variable-initializer | 변수의 초기값을 지정합니다: ng = points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG") |
| 1274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized) |
| 1274 | local-declaration | 지역 변수를 선언합니다: var offsets = offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized); |
| 1274 | variable-initializer | 변수의 초기값을 지정합니다: offsets = offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized) |
| 1275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Count(point => point.IsMeasurementOffsetInitialized) |
| 1275 | local-declaration | 지역 변수를 선언합니다: var initialized = offsetPoints.Count(point => point.IsMeasurementOffsetInitialized); |
| 1275 | variable-initializer | 변수의 초기값을 지정합니다: initialized = offsetPoints.Count(point => point.IsMeasurementOffsetInitialized) |
| 1277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InspectionConditionSummary() |
| 1277 | conditional-expression | 조건에 따라 결과식을 선택합니다: !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : "" |
| 1277 | local-declaration | 지역 변수를 선언합니다: var inspectionSummary = !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : ""; |
| 1277 | variable-initializer | 변수의 초기값을 지정합니다: inspectionSummary = !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : "" |
| 1278 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1278 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1278 | local-declaration | 지역 변수를 선언합니다: var allScopeMapName = preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP"; |
| 1278 | variable-initializer | 변수의 초기값을 지정합니다: allScopeMapName = preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1279 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? null : _inspectionPreview.ValidationMessage |
| 1279 | local-declaration | 지역 변수를 선언합니다: var planError = editing ? null : _inspectionPreview.ValidationMessage; |
| 1279 | variable-initializer | 변수의 초기값을 지정합니다: planError = editing ? null : _inspectionPreview.ValidationMessage |
| 1280 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"H{_selectedHead:00} 기준 · {(preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음")} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shotCount:N0}개" : allCellScope ? $"ALL · |
| 1280 | assignment | 값을 대상에 대입합니다: CellBasisText.Text = planError ?? ((_viewBasis == "HEAD" ? $"H{_selectedHead:00} 기준 · {(preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음")} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shot |
| 1281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct().Count() |
| 1281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct() |
| 1281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1281 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음" |
| 1282 | conditional-expression | 조건에 따라 결과식을 선택합니다: allCellScope ? $"ALL · {allScopeMapName} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shotCount:N0}개" : $"CELL {_selectedCell:00} 기준 · HEAD {points.Select(point => point.HeadNo).Distinct().Count():N |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct().Count() |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct() |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo).Distinct().Count() |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo).Distinct() |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo) |
| 1286 | assignment | 값을 대상에 대입합니다: CellBasisText.ToolTip = planError |
| 1287 | assignment | 값을 대상에 대입합니다: ResultMapTitle.Text = preview is null ? "검사 결과" : "계산된 OFFSET" |
| 1287 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? "검사 결과" : "계산된 OFFSET" |
| 1288 | assignment | 값을 대상에 대입합니다: ResultSummaryText.Text = preview is null ? $"측정 {measured:N0} · OK {ok:N0} · NG {ng:N0} · 미측정 {Math.Max(0, points.Length - measured):N0}" : $"계산 {measured:N0} · 값 없음 {Math.Max(0, points.Length - measured):N0}" |
| 1288 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? $"측정 {measured:N0} · OK {ok:N0} · NG {ng:N0} · 미측정 {Math.Max(0, points.Length - measured):N0}" : $"계산 {measured:N0} · 값 없음 {Math.Max(0, points.Length - measured):N0}" |
| 1289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, points.Length - measured) |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, points.Length - measured) |
| 1291 | local-declaration | 지역 변수를 선언합니다: var offsetTitle = writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" }; |
| 1291 | switch-expression | 값별 결과식을 선택합니다: writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" } |
| 1291 | variable-initializer | 변수의 초기값을 지정합니다: offsetTitle = writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" } |
| 1297 | assignment | 값을 대상에 대입합니다: OffsetMapTitle.Text = OffsetCollapsedTitle.Text = offsetTitle |
| 1297 | assignment | 값을 대상에 대입합니다: OffsetCollapsedTitle.Text = offsetTitle |
| 1298 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is null ? "현재값" : "미리보기" |
| 1298 | local-declaration | 지역 변수를 선언합니다: var offsetCountLabel = writePreview is null ? "현재값" : "미리보기"; |
| 1298 | variable-initializer | 변수의 초기값을 지정합니다: offsetCountLabel = writePreview is null ? "현재값" : "미리보기" |
| 1299 | assignment | 값을 대상에 대입합니다: OffsetSummaryText.Text = $"{offsetCountLabel} {offsets:N0} · 초기화 {initialized:N0} · 값 없음 {Math.Max(0, offsetPoints.Length - offsets - initialized):N0}" |
| 1299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, offsetPoints.Length - offsets - initialized) |
| 1300 | local-declaration | 지역 변수를 선언합니다: var offsetFileName = writePreview?.BasisFileName ?? _snapshot.FinalOffsetFileName; |
| 1300 | variable-initializer | 변수의 초기값을 지정합니다: offsetFileName = writePreview?.BasisFileName ?? _snapshot.FinalOffsetFileName |
| 1301 | assignment | 값을 대상에 대입합니다: OffsetFileNameText.Text = !string.IsNullOrWhiteSpace(offsetFileName) ? offsetFileName : "Review Offset 파일 없음" |
| 1301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(offsetFileName) |
| 1301 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(offsetFileName) ? offsetFileName : "Review Offset 파일 없음" |
| 1302 | assignment | 값을 대상에 대입합니다: OffsetFileNameText.ToolTip = writePreview is not null ? OffsetFileNameText.Text : !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1302 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is not null ? OffsetFileNameText.Text : !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) |
| 1303 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1304 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? CurrentLoadedSampleResult() : null |
| 1304 | local-declaration | 지역 변수를 선언합니다: var loadedResult = editing ? CurrentLoadedSampleResult() : null; |
| 1304 | variable-initializer | 변수의 초기값을 지정합니다: loadedResult = editing ? CurrentLoadedSampleResult() : null |
| 1305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(loadedResult, preview is not null) |
| 1306 | local-declaration | 지역 변수를 선언합니다: var resultPath = loadedResult?.FilePath; |
| 1306 | variable-initializer | 변수의 초기값을 지정합니다: resultPath = loadedResult?.FilePath |
| 1307 | assignment | 값을 대상에 대입합니다: SampleResultInspectionText.Text = string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) ? "-" : loadedResult.InspectionSummary |
| 1307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) |
| 1307 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) ? "-" : loadedResult.InspectionSummary |
| 1308 | assignment | 값을 대상에 대입합니다: SampleResultFileText.Text = string.IsNullOrWhiteSpace(resultPath) ? "-" : Path.GetFileName(resultPath) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(resultPath) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(resultPath) |
| 1308 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(resultPath) ? "-" : Path.GetFileName(resultPath) |
| 1309 | assignment | 값을 대상에 대입합니다: SampleResultFileText.ToolTip = resultPath |
| 1310 | conditional-expression | 조건에 따라 결과식을 선택합니다: loadedResult is not null ? _sampleCopyReference : null |
| 1310 | local-declaration | 지역 변수를 선언합니다: var reference = loadedResult is not null ? _sampleCopyReference : null; |
| 1310 | variable-initializer | 변수의 초기값을 지정합니다: reference = loadedResult is not null ? _sampleCopyReference : null |
| 1311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(reference) |
| 1311 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1311 | local-declaration | 지역 변수를 선언합니다: var referenceResult = reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)); |
| 1311 | variable-initializer | 변수의 초기값을 지정합니다: referenceResult = reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1312 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceText.Text = reference is null ? "-" : SampleResultShotLabel(reference) |
| 1312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(reference) |
| 1312 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference is null ? "-" : SampleResultShotLabel(reference) |
| 1313 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceXText.Text = FormatReferenceAxis(referenceResult?.XUm) |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatReferenceAxis(referenceResult?.XUm) |
| 1314 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceYText.Text = FormatReferenceAxis(referenceResult?.YUm) |
| 1314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatReferenceAxis(referenceResult?.YUm) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshMapsCore"]
 N0["L1152 if"]
 M -->|포함| N0
 N1["L1153 if"]
 M -->|포함| N1
 N2["L1205 if"]
 M -->|포함| N2
 N3["L1207 if"]
 M -->|포함| N3
 N4["L1216 if"]
 M -->|포함| N4
 N5["L1225 if"]
 M -->|포함| N5
 N6["L1230 if"]
 N5 -->|포함| N6
 N7["L1241 if"]
 M -->|포함| N7
 N8["L1250 else"]
 N7 -->|포함| N8
 N9["L1255 if"]
 N8 -->|포함| N9
 N10["L1291 switch-expression"]
 M -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatReferenceAxis` · L1317–1319

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1317–1319](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1317-L1319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| valueUm | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1313–1313](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1313-L1313) | FormatReferenceAxis | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1314–1314](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1314-L1314) | FormatReferenceAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1317 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1318 | (value / 1000.0).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1317 | conditional-expression | 조건에 따라 결과식을 선택합니다: valueUm is double value && double.IsFinite(value) ? (value / 1000.0).ToString("+0.0000;-0.0000;0.0000", CultureInfo.InvariantCulture) + " mm" : "-" |
| 1318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (value / 1000.0).ToString("+0.0000;-0.0000;0.0000", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SampleReviewMeasurementSource` · L1321–1321

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1321–1321](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1321-L1321)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.SampleReviewMeasurementSource |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1321 | variable-initializer | 변수의 초기값을 지정합니다: SampleReviewMeasurementSource = "SAMPLE_REVIEW" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasDisplayedResult` · L1323–1324

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1323–1324](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1323-L1324)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.HasDisplayedResult(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1273–1273](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1273-L1273) | HasDisplayedResult | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FilterEditedResultPoints` · L1326–1338

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1326–1338](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1326-L1338)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| basisPoints | Drilling.UI.Views.CManualInspectionUiPoint[] | None | False /  |
| displaySnapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1167–1167](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1167-L1167) | FilterEditedResultPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1330 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065 |
| 1333 | basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!onlyNg &#124;&#124; result.Judge == "NG") && (level < 0 &#124;&#124; CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric, displaySnapshot.LevelBoundsUm) == level)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1333 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1334 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1334 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062 |
| 1336 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1329 | if | 조건에 따라 분기합니다: if (!HasResultViewFilter) |
| 1329 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 1330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1330 | if | 조건에 따라 분기합니다: if (CurrentLoadedSampleResult() is not { } frame) |
| 1330 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 1331 | local-declaration | 지역 변수를 선언합니다: var onlyNg = ResultEditOnlyNg; |
| 1331 | variable-initializer | 변수의 초기값을 지정합니다: onlyNg = ResultEditOnlyNg |
| 1332 | local-declaration | 지역 변수를 선언합니다: var level = ResultEditLevel; |
| 1332 | variable-initializer | 변수의 초기값을 지정합니다: level = ResultEditLevel |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!onlyNg &#124;&#124; result.Judge == "NG") && (level < 0 &#124;&#124; CManualInspectionLevels.Evaluate(r… |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!onlyNg &#124;&#124; result.Judge == "NG") && (level < 0 &#124;&#124; CManualInspectionLevels.Evaluate(r… |
| 1333 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!onlyNg &#124;&#124; result.Judge == "NG") && (level < 0 &#124;&#124; CManualInspectionLevels.Evaluate(resu |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(point)) |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric, displaySnapshot.LevelBoundsUm) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FilterEditedResultPoints"]
 N0["L1329 if"]
 M -->|포함| N0
 N1["L1330 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddEditedFineLineMasks` · L1340–1349

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1340–1349](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1340-L1349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.AddEditedFineLineMasks(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiPoint[]) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| basisPoints | Drilling.UI.Views.CManualInspectionUiPoint[] | None | False /  |
| results | Drilling.UI.Views.CManualInspectionUiPoint[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1171–1171](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1171-L1171) | AddEditedFineLineMasks | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1344 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 1344 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065 |
| 1345 | results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row)>.ToHashSet<(int CellNo, int HeadNo, int Row)>() |
| 1345 | results.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo, int Row)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo, int Row)>) |
| 1346 | basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 1346 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1347 | measuredLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row)>.Contains((int CellNo, int HeadNo, int Row)) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1343 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled &#124;&#124; ResultEditOnlyNg &#124;&#124; ResultEditLevel >= 0 &#124;&#124; results.Length == 0 &#124;&#124; !string.Equals(CurrentLoadedSampleResult()?.Mode, "FINE", StringComparison.OrdinalIgnoreCase)) |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(CurrentLoadedSampleResult()?.Mode, "FINE", StringComparison.OrdinalIgnoreCase) |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1344 | return | 호출자에게 값 또는 제어를 반환합니다: return results; |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet() |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Select(point => (point.CellNo, point.HeadNo, point.Row)) |
| 1345 | local-declaration | 지역 변수를 선언합니다: var measuredLines = results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet(); |
| 1345 | variable-initializer | 변수의 초기값을 지정합니다: measuredLines = results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet() |
| 1346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) |
| 1346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select(point => point with { WorkingJudge = "UNMEASURED", WorkingXUm = null, WorkingYUm = null }) |
| 1346 | return | 호출자에게 값 또는 제어를 반환합니다: return [..results, ..basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select(point => point with { WorkingJudge = "UNMEASURED", WorkingXUm = null, WorkingYUm = null })] |
| 1347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measuredLines.Contains((point.CellNo, point.HeadNo, point.Row)) |
| 1348 | assignment | 값을 대상에 대입합니다: WorkingJudge = "UNMEASURED" |
| 1348 | assignment | 값을 대상에 대입합니다: WorkingXUm = null |
| 1348 | assignment | 값을 대상에 대입합니다: WorkingYUm = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddEditedFineLineMasks"]
 N0["L1343 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OverlaySampleReviewResults` · L1351–1388

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1351–1388](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1351-L1388)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleReviewResults(Drilling.UI.Views.CManualInspectionUiPoint[]) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | Drilling.UI.Views.CManualInspectionUiPoint[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1167–1168](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1167-L1168) | OverlaySampleReviewResults | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1354 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065 |
| 1355 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1358 | _sampleDisplayPoints.Clear | resolved | void System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.Clear() |
| 1360 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1361 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:894 |
| 1364 | points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.TryGetValue(point.Key, out var cached) && ReferenceEquals(point, cached.Source) && Equals(cached.Result, result)) return cached.Disp… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1364 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 1366 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062 |
| 1367 | .Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1368 | .Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 1369 | _sampleDisplayPoints.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.TryGetValue(string, out (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)) |
| 1370 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1370 | Equals | resolved | bool object.Equals(object?, object?) |
| 1377 | frame!.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47 |
| 1383 | frame.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1353 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 1353 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 1354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1354 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? CurrentLoadedSampleResult() : InspectionPreviewProvider?.SampleReviewResults |
| 1354 | local-declaration | 지역 변수를 선언합니다: var frame = editing ? CurrentLoadedSampleResult() : InspectionPreviewProvider?.SampleReviewResults; |
| 1354 | variable-initializer | 변수의 초기값을 지정합니다: frame = editing ? CurrentLoadedSampleResult() : InspectionPreviewProvider?.SampleReviewResults |
| 1355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, _sampleDisplayFrame) |
| 1355 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(frame, _sampleDisplayFrame)) |
| 1357 | assignment | 값을 대상에 대입합니다: _sampleDisplayFrame = frame |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleDisplayPoints.Clear() |
| 1360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_snapshot.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 1360 | if | 조건에 따라 분기합니다: if (!editing && (frame is null &#124;&#124; !frame.RecipeId.Equals(_snapshot.RecipeId, StringComparison.OrdinalIgnoreCase) &#124;&#124; frame.RunId != _snapshot.RunId &#124;&#124; frame.BeamNo != SelectedBeamNo())) |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1362 | return | 호출자에게 값 또는 제어를 반환합니다: return points; |
| 1364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.Tr… |
| 1364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.Tr… |
| 1364 | return | 호출자에게 값 또는 제어를 반환합니다: return points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.TryGe |
| 1366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1366 | local-declaration | 지역 변수를 선언합니다: var id = SamplePointId(point); |
| 1366 | variable-initializer | 변수의 초기값을 지정합니다: id = SamplePointId(point) |
| 1367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.GetValueOrDefault(id) |
| 1367 | local-declaration | 지역 변수를 선언합니다: var result = frame?.Shots.GetValueOrDefault(id); |
| 1367 | variable-initializer | 변수의 초기값을 지정합니다: result = frame?.Shots.GetValueOrDefault(id) |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.ContainsKey(id) |
| 1368 | if | 조건에 따라 분기합니다: if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) |
| 1368 | return | 호출자에게 값 또는 제어를 반환합니다: return point; |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleDisplayPoints.TryGetValue(point.Key, out var cached) |
| 1369 | if | 조건에 따라 분기합니다: if (_sampleDisplayPoints.TryGetValue(point.Key, out var cached) && ReferenceEquals(point, cached.Source) && Equals(cached.Result, result)) |
| 1370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(point, cached.Source) |
| 1370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(cached.Result, result) |
| 1371 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.Display; |
| 1372 | local-declaration | 지역 변수를 선언합니다: var display = point with { WorkingJudge = result?.Judge ?? "UNMEASURED", WorkingXUm = result?.XUm, WorkingYUm = result?.YUm, BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id), IsMeasurementOffsetInitialized = false,  |
| 1372 | variable-initializer | 변수의 초기값을 지정합니다: display = point with { WorkingJudge = result?.Judge ?? "UNMEASURED", WorkingXUm = result?.XUm, WorkingYUm = result?.YUm, BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id), IsMeasurementOffsetInitialized = false, IsMe |
| 1374 | assignment | 값을 대상에 대입합니다: WorkingJudge = result?.Judge ?? "UNMEASURED" |
| 1375 | assignment | 값을 대상에 대입합니다: WorkingXUm = result?.XUm |
| 1376 | assignment | 값을 대상에 대입합니다: WorkingYUm = result?.YUm |
| 1377 | assignment | 값을 대상에 대입합니다: BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id) |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame!.GetShotBeam(id) |
| 1377 | conditional-expression | 조건에 따라 결과식을 선택합니다: result is null ? point.BeamNo : frame!.GetShotBeam(id) |
| 1378 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 1379 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = result is { Judge: "NG", XUm: null } |
| 1380 | assignment | 값을 대상에 대입합니다: Source = SampleReviewMeasurementSource |
| 1381 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 1382 | assignment | 값을 대상에 대입합니다: ReferenceKey = "" |
| 1383 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin = result is null ? "" : $"SAMPLE {frame!.Mode} · Beam {frame.GetShotBeam(id)}" |
| 1383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.GetShotBeam(id) |
| 1383 | conditional-expression | 조건에 따라 결과식을 선택합니다: result is null ? "" : $"SAMPLE {frame!.Mode} · Beam {frame.GetShotBeam(id)}" |
| 1385 | assignment | 값을 대상에 대입합니다: _sampleDisplayPoints[point.Key] = (point, result, display) |
| 1386 | return | 호출자에게 값 또는 제어를 반환합니다: return display; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OverlaySampleReviewResults"]
 N0["L1355 if"]
 M -->|포함| N0
 N1["L1360 if"]
 M -->|포함| N1
 N2["L1368 if"]
 M -->|포함| N2
 N3["L1369 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetResultPoints` · L1390–1407

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1390–1407](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1390-L1407)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| basisPoints | Drilling.UI.Views.CManualInspectionUiPoint[] | None | False /  |
| projection | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1168–1168](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1168-L1168) | GetResultPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1395 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1396 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1403 | basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1403 | basisPoints .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1404 | projection.PointKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1394 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled) |
| 1394 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 1395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_resultPointBasisSource, basisPoints) |
| 1395 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_resultPointBasisSource, basisPoints) && ReferenceEquals(_resultPointProjection, projection)) |
| 1396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_resultPointProjection, projection) |
| 1398 | return | 호출자에게 값 또는 제어를 반환합니다: return _filteredResultPointCache; |
| 1401 | assignment | 값을 대상에 대입합니다: _resultPointBasisSource = basisPoints |
| 1402 | assignment | 값을 대상에 대입합니다: _resultPointProjection = projection |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) |
| 1403 | assignment | 값을 대상에 대입합니다: _filteredResultPointCache = basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray() |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray() |
| 1404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projection.PointKeys.Contains(point.Key) |
| 1406 | return | 호출자에게 값 또는 제어를 반환합니다: return _filteredResultPointCache; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetResultPoints"]
 N0["L1394 if"]
 M -->|포함| N0
 N1["L1395 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MapViewport_SizeChanged` · L1409–1409

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1409–1409](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1409-L1409)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.MapViewport_SizeChanged(object, SizeChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SizeChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1409 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1429 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMapScrollViewer_ScrollChanged` · L1411–1412

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1411–1412](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1411-L1412)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMapScrollViewer_ScrollChanged(object, ScrollChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | ScrollChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1412 | SynchronizeMapScroll | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeMapScroll(ResultMapScrollViewer, OffsetMapScrollViewer) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetMapScrollViewer_ScrollChanged` · L1414–1415

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1414–1415](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1414-L1415)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetMapScrollViewer_ScrollChanged(object, ScrollChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | ScrollChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1415 | SynchronizeMapScroll | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeMapScroll(OffsetMapScrollViewer, ResultMapScrollViewer) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SynchronizeMapScroll` · L1417–1427

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1417–1427](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1417-L1427)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SynchronizeMapScroll(ScrollViewer, ScrollViewer) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | ScrollViewer | None | False /  |
| target | ScrollViewer | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1423 | target.ScrollToHorizontalOffset | unresolved | None |
| 1424 | target.ScrollToVerticalOffset | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1419 | if | 조건에 따라 분기합니다: if (_syncingMapScroll &#124;&#124; _viewBasis != "HEAD" &#124;&#124; HasResultViewFilter) |
| 1419 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1420 | try | 예외 처리 범위입니다: try |
| 1422 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = true |
| 1423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ScrollToHorizontalOffset(source.HorizontalOffset) |
| 1424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ScrollToVerticalOffset(source.VerticalOffset) |
| 1426 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = false |
| 1426 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SynchronizeMapScroll"]
 N0["L1419 if"]
 M -->|포함| N0
 N1["L1420 try"]
 M -->|포함| N1
 N2["L1426 finally"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `QueueMapCanvasUpdate` · L1429–1441

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1429–1441](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1429-L1441)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| resetScroll | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:740–740](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L740-L740) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:747–747](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L747-L747) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1268–1268](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1268-L1268) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1409–1409](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1409-L1409) | QueueMapCanvasUpdate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1432 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 1433 | Dispatcher.BeginInvoke | unresolved | None |
| 1433 | new Action | unresolved | None |
| 1435 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 1439 | UpdateMapCanvasSize | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateMapCanvasSize(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1443 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1431 | assignment | 값을 대상에 대입합니다: _resetMapScrollPending &#124;= resetScroll |
| 1432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _mapCanvasUpdatePending, 1) |
| 1432 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; Interlocked.Exchange(ref _mapCanvasUpdatePending, 1) != 0) |
| 1432 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Loaded, new Action(() => { Interlocked.Exchange(ref _mapCanvasUpdatePending, 0); if (!IsLoaded) return; var reset = _resetMapScrollPending; _resetMapScrollPending = false; Update… |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(() => { Interlocked.Exchange(ref _mapCanvasUpdatePending, 0); if (!IsLoaded) return; var reset = _resetMapScrollPending; _resetMapScrollPending = false; UpdateMapCanvasSize(reset); }) |
| 1435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _mapCanvasUpdatePending, 0) |
| 1436 | if | 조건에 따라 분기합니다: if (!IsLoaded) |
| 1436 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1437 | local-declaration | 지역 변수를 선언합니다: var reset = _resetMapScrollPending; |
| 1437 | variable-initializer | 변수의 초기값을 지정합니다: reset = _resetMapScrollPending |
| 1438 | assignment | 값을 대상에 대입합니다: _resetMapScrollPending = false |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMapCanvasSize(reset) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["QueueMapCanvasUpdate"]
 N0["L1432 if"]
 M -->|포함| N0
 N1["L1436 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateMapCanvasSize` · L1443–1504

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1443–1504](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1443-L1504)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateMapCanvasSize(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| resetScroll | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1439–1439](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1439-L1439) | UpdateMapCanvasSize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1447 | ViewportSize | candidate | OverloadResolutionFailure |
| 1448 | ViewportSize | candidate | OverloadResolutionFailure |
| 1449 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1530 |
| 1450 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1530 |
| 1451 | TryGetAllCellCardGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetAllCellCardGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1538 |
| 1455 | IsAllCellScope | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:771 |
| 1464 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1468 | HeadCardHeight | resolved | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1506 |
| 1469 | Math.Max | candidate | OverloadResolutionFailure |
| 1470 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1471 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1474 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1480 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1484 | HeadCardHeight | resolved | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1506 |
| 1485 | Math.Max | candidate | OverloadResolutionFailure |
| 1486 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1487 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1490 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1492 | ResultMapScrollViewer.UpdateLayout | unresolved | None |
| 1493 | OffsetMapScrollViewer.UpdateLayout | unresolved | None |
| 1498 | ResultMapScrollViewer.ScrollToHorizontalOffset | unresolved | None |
| 1499 | ResultMapScrollViewer.ScrollToVerticalOffset | unresolved | None |
| 1500 | OffsetMapScrollViewer.ScrollToHorizontalOffset | unresolved | None |
| 1501 | OffsetMapScrollViewer.ScrollToVerticalOffset | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1445 | local-declaration | 지역 변수를 선언합니다: var resultLayoutPoints = _renderedResultPoints; |
| 1445 | variable-initializer | 변수의 초기값을 지정합니다: resultLayoutPoints = _renderedResultPoints |
| 1446 | local-declaration | 지역 변수를 선언합니다: var offsetPoints = _renderedOffsetPoints; |
| 1446 | variable-initializer | 변수의 초기값을 지정합니다: offsetPoints = _renderedOffsetPoints |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ViewportSize(ResultMapScrollViewer) |
| 1447 | local-declaration | 지역 변수를 선언합니다: var resultViewport = ViewportSize(ResultMapScrollViewer); |
| 1447 | variable-initializer | 변수의 초기값을 지정합니다: resultViewport = ViewportSize(ResultMapScrollViewer) |
| 1448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ViewportSize(OffsetMapScrollViewer) |
| 1448 | local-declaration | 지역 변수를 선언합니다: var offsetViewport = ViewportSize(OffsetMapScrollViewer); |
| 1448 | variable-initializer | 변수의 초기값을 지정합니다: offsetViewport = ViewportSize(OffsetMapScrollViewer) |
| 1449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows) |
| 1449 | local-declaration | 지역 변수를 선언합니다: var resultCompact = TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows); |
| 1449 | variable-initializer | 변수의 초기값을 지정합니다: resultCompact = TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows) |
| 1450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows) |
| 1450 | local-declaration | 지역 변수를 선언합니다: var offsetCompact = TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows); |
| 1450 | variable-initializer | 변수의 초기값을 지정합니다: offsetCompact = TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows) |
| 1451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAllCellCardGrid(offsetPoints, out _, out _) |
| 1451 | local-declaration | 지역 변수를 선언합니다: var offsetPhysical = TryGetAllCellCardGrid(offsetPoints, out _, out _); |
| 1451 | variable-initializer | 변수의 초기값을 지정합니다: offsetPhysical = TryGetAllCellCardGrid(offsetPoints, out _, out _) |
| 1452 | assignment | 값을 대상에 대입합니다: OffsetMapScrollViewer.VerticalScrollBarVisibility = offsetPhysical ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1452 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetPhysical ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAllCellScope() |
| 1455 | local-declaration | 지역 변수를 선언합니다: var allInspectionMap = IsAllCellScope() && HasResultViewFilter; |
| 1455 | variable-initializer | 변수의 초기값을 지정합니다: allInspectionMap = IsAllCellScope() && HasResultViewFilter |
| 1456 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.HorizontalScrollBarVisibility = ScrollBarVisibility.Disabled |
| 1457 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.VerticalScrollBarVisibility = allInspectionMap ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1457 | conditional-expression | 조건에 따라 결과식을 선택합니다: allInspectionMap ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1460 | if | 조건에 따라 분기합니다: if (allInspectionMap) |
| 1464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, resultViewport.Height) |
| 1466 | else | 앞 조건이 거짓인 경로입니다: else |
| 1466 | if | 조건에 따라 분기합니다: if (resultCompact) |
| 1468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HeadCardHeight(resultLayoutPoints) |
| 1468 | local-declaration | 지역 변수를 선언합니다: var cardHeight = HeadCardHeight(resultLayoutPoints); |
| 1468 | variable-initializer | 변수의 초기값을 지정합니다: cardHeight = HeadCardHeight(resultLayoutPoints) |
| 1469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16) |
| 1469 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16); |
| 1469 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16) |
| 1470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, resultRows - 1) |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, height) |
| 1473 | else | 앞 조건이 거짓인 경로입니다: else |
| 1474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, resultViewport.Height) |
| 1476 | if | 조건에 따라 분기합니다: if (offsetPhysical) |
| 1480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, offsetViewport.Height) |
| 1482 | else | 앞 조건이 거짓인 경로입니다: else |
| 1482 | if | 조건에 따라 분기합니다: if (offsetCompact) |
| 1484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HeadCardHeight(offsetPoints) |
| 1484 | local-declaration | 지역 변수를 선언합니다: var cardHeight = HeadCardHeight(offsetPoints); |
| 1484 | variable-initializer | 변수의 초기값을 지정합니다: cardHeight = HeadCardHeight(offsetPoints) |
| 1485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16) |
| 1485 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16); |
| 1485 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16) |
| 1486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, offsetRows - 1) |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, height) |
| 1489 | else | 앞 조건이 거짓인 경로입니다: else |
| 1490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, offsetViewport.Height) |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.UpdateLayout() |
| 1493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.UpdateLayout() |
| 1494 | if | 조건에 따라 분기합니다: if (!resetScroll) |
| 1494 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1495 | try | 예외 처리 범위입니다: try |
| 1497 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = true |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.ScrollToHorizontalOffset(0) |
| 1499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.ScrollToVerticalOffset(0) |
| 1500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.ScrollToHorizontalOffset(0) |
| 1501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.ScrollToVerticalOffset(0) |
| 1503 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = false |
| 1503 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateMapCanvasSize"]
 N0["L1460 if"]
 M -->|포함| N0
 N1["L1466 else"]
 N0 -->|포함| N1
 N2["L1466 if"]
 N0 -->|포함| N2
 N3["L1473 else"]
 N1 -->|포함| N3
 N4["L1476 if"]
 M -->|포함| N4
 N5["L1482 else"]
 N4 -->|포함| N5
 N6["L1482 if"]
 N4 -->|포함| N6
 N7["L1489 else"]
 N5 -->|포함| N7
 N8["L1494 if"]
 M -->|포함| N8
 N9["L1495 try"]
 M -->|포함| N9
 N10["L1503 finally"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HeadCardHeight` · L1506–1513

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1506–1513](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1506-L1513)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1468–1468](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1468-L1468) | HeadCardHeight | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1484–1484](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1484-L1484) | HeadCardHeight | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1508 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max | resolved | int System.Collections.Generic.IEnumerable<int>.Max() |
| 1508 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.DefaultIfEmpty<int>(int) |
| 1508 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 1508 | points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 1509 | group.Select(point => point.Row).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1509 | group.Select(point => point.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1509 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1512 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max() |
| 1508 | local-declaration | 지역 변수를 선언합니다: var maximumShotRows = points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max(); |
| 1508 | variable-initializer | 변수의 초기값을 지정합니다: maximumShotRows = points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max() |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row).Distinct().Count() |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row).Distinct() |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row) |
| 1512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(280, 24 + maximumShotRows * 20) |
| 1512 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Max(280, 24 + maximumShotRows * 20); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ViewportSize` · L1515–1520

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1515–1520](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1515-L1520)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Size Drilling.UI.Views.CManualInspectionSampleView.ViewportSize(ScrollViewer) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Size |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| viewer | ScrollViewer | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1519 | new Size | unresolved | None |
| 1519 | Math.Max | candidate | OverloadResolutionFailure |
| 1519 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1517 | conditional-expression | 조건에 따라 결과식을 선택합니다: viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth |
| 1517 | local-declaration | 지역 변수를 선언합니다: var width = viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth; |
| 1517 | variable-initializer | 변수의 초기값을 지정합니다: width = viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth |
| 1518 | conditional-expression | 조건에 따라 결과식을 선택합니다: viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight |
| 1518 | local-declaration | 지역 변수를 선언합니다: var height = viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight; |
| 1518 | variable-initializer | 변수의 초기값을 지정합니다: height = viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight |
| 1519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(Math.Max(80, width), Math.Max(160, height)) |
| 1519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, width) |
| 1519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(160, height) |
| 1519 | return | 호출자에게 값 또는 제어를 반환합니다: return new Size(Math.Max(80, width), Math.Max(160, height)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetMapCanvasSize` · L1522–1528

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1522–1528](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1522-L1528)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SetMapCanvasSize(FrameworkElement, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| map | FrameworkElement | None | False /  |
| width | double | None | False /  |
| height | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1524 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1524 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 1525 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1525 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 1526 | Math.Abs | candidate | OverloadResolutionFailure |
| 1526 | double.IsNaN | candidate | OverloadResolutionFailure |
| 1527 | Math.Abs | candidate | OverloadResolutionFailure |
| 1527 | double.IsNaN | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1524 | assignment | 값을 대상에 대입합니다: width = Math.Max(80, Math.Ceiling(width)) |
| 1524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, Math.Ceiling(width)) |
| 1524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(width) |
| 1525 | assignment | 값을 대상에 대입합니다: height = Math.Max(160, Math.Ceiling(height)) |
| 1525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(160, Math.Ceiling(height)) |
| 1525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(height) |
| 1526 | assignment | 값을 대상에 대입합니다: map.Width = width |
| 1526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(map.Width - width) |
| 1526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(map.Width) |
| 1526 | if | 조건에 따라 분기합니다: if (Math.Abs(map.Width - width) > .5 &#124;&#124; double.IsNaN(map.Width)) |
| 1527 | assignment | 값을 대상에 대입합니다: map.Height = height |
| 1527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(map.Height - height) |
| 1527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(map.Height) |
| 1527 | if | 조건에 따라 분기합니다: if (Math.Abs(map.Height - height) > .5 &#124;&#124; double.IsNaN(map.Height)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetMapCanvasSize"]
 N0["L1526 if"]
 M -->|포함| N0
 N1["L1527 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetHeadCellGrid` · L1530–1536

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1530–1536](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1530-L1536)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |
| columns | int | Out | False /  |
| rows | int | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1184–1184](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1184-L1184) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1185–1185](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1185-L1185) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1449–1449](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1449-L1449) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1450–1450](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1450-L1450) | TryGetHeadCellGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1534 | points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1534 | points.Select(point => point.CellNo).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 1534 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1535 | CManualInspectionMapControl.TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:612 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1532 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 1532 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 1533 | if | 조건에 따라 분기합니다: if (_viewBasis != "HEAD" &#124;&#124; points.Count == 0 &#124;&#124; _snapshot.CellLayouts.Count == 0) |
| 1533 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet() |
| 1534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Where(cell => cell > 0) |
| 1534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1534 | local-declaration | 지역 변수를 선언합니다: var cellNumbers = points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet(); |
| 1534 | variable-initializer | 변수의 초기값을 지정합니다: cellNumbers = points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet() |
| 1535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.TryGetCompactCellGrid(_snapshot, cellNumbers, out _, out columns, out rows) |
| 1535 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionMapControl.TryGetCompactCellGrid(_snapshot, cellNumbers, out _, out columns, out rows); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetHeadCellGrid"]
 N0["L1533 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetAllCellCardGrid` · L1538–1545

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1538–1545](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1538-L1545)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetAllCellCardGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |
| columns | int | Out | False /  |
| rows | int | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1451–1451](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1451-L1451) | TryGetAllCellCardGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1543 | points.Select(point => (point.CellNo, point.HeadNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Distinct<(int CellNo, int HeadNo)>() |
| 1543 | points.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 1544 | CManualInspectionMapControl.TryGetPhysicalCellGroupGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:647 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1540 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 1540 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 1541 | if | 조건에 따라 분기합니다: if (_viewBasis != "CELL" &#124;&#124; _selectedCell != 0 &#124;&#124; points.Count == 0 &#124;&#124; _snapshot.CellLayouts.Count == 0) |
| 1542 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.HeadNo)).Distinct() |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.HeadNo)) |
| 1543 | local-declaration | 지역 변수를 선언합니다: var groups = points.Select(point => (point.CellNo, point.HeadNo)).Distinct(); |
| 1543 | variable-initializer | 변수의 초기값을 지정합니다: groups = points.Select(point => (point.CellNo, point.HeadNo)).Distinct() |
| 1544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(_snapshot, groups, out _, out columns, out rows) |
| 1544 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(_snapshot, groups, out _, out columns, out rows); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetAllCellCardGrid"]
 N0["L1541 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetScatterPoints` · L1547–1568

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1547–1568](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1547-L1568)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterPoints(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |
| scope | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1227–1227](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1227-L1227) | OffsetScatterPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1549 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1553 | points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, WorkingYUm = hasValue ? point.BaseYUm : null, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = false, IsOperatorRe… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1553 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_offsetScatterSource, points) |
| 1549 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_offsetScatterSource, points) && _offsetScatterScope == scope) |
| 1550 | return | 호출자에게 값 또는 제어를 반환합니다: return _offsetScatterPoints; |
| 1551 | assignment | 값을 대상에 대입합니다: _offsetScatterSource = points |
| 1552 | assignment | 값을 대상에 대입합니다: _offsetScatterScope = scope |
| 1553 | assignment | 값을 대상에 대입합니다: _offsetScatterPoints = points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXU |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, Wor… |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, Wor… |
| 1555 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1555 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1556 | return | 호출자에게 값 또는 제어를 반환합니다: return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, WorkingYUm = hasValue ? point.BaseYUm : null, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = fal |
| 1558 | assignment | 값을 대상에 대입합니다: WorkingJudge = hasValue ? "OK" : "UNMEASURED" |
| 1558 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? "OK" : "UNMEASURED" |
| 1559 | assignment | 값을 대상에 대입합니다: WorkingXUm = hasValue ? point.BaseXUm : null |
| 1559 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 1560 | assignment | 값을 대상에 대입합니다: WorkingYUm = hasValue ? point.BaseYUm : null |
| 1560 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 1561 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 1562 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = false |
| 1563 | assignment | 값을 대상에 대입합니다: IsOperatorResult = false |
| 1564 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 1567 | return | 호출자에게 값 또는 제어를 반환합니다: return _offsetScatterPoints; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OffsetScatterPoints"]
 N0["L1549 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshLevelLegend` · L1570–1623

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1570–1623](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1570-L1623)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1265–1265](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1265-L1265) | RefreshLevelLegend | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1574 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1574 | bounds.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<double>.Select<double, string>(System.Func<double, string>) |
| 1574 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1575 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1578 | ResultLevelLegend.Children.Clear | unresolved | None |
| 1589 | new StackPanel | unresolved | None |
| 1595 | content.Children.Add | unresolved | None |
| 1595 | new Border | unresolved | None |
| 1599 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 1600 | new Thickness | unresolved | None |
| 1603 | new TextBlock | unresolved | None |
| 1610 | text.SetResourceReference | unresolved | None |
| 1611 | content.Children.Add | unresolved | None |
| 1612 | new Border | unresolved | None |
| 1614 | new Thickness | unresolved | None |
| 1615 | new Thickness | unresolved | None |
| 1616 | new Thickness | unresolved | None |
| 1619 | chip.SetResourceReference | unresolved | None |
| 1620 | chip.SetResourceReference | unresolved | None |
| 1621 | ResultLevelLegend.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1572 | local-declaration | 지역 변수를 선언합니다: var bounds = _snapshot.CommonReviewLevelBoundsUm; |
| 1572 | variable-initializer | 변수의 초기값을 지정합니다: bounds = _snapshot.CommonReviewLevelBoundsUm |
| 1573 | local-declaration | 지역 변수를 선언합니다: var colors = _snapshot.CommonReviewLevelColors; |
| 1573 | variable-initializer | 변수의 초기값을 지정합니다: colors = _snapshot.CommonReviewLevelColors |
| 1574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) |
| 1574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture)) |
| 1574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("R", CultureInfo.InvariantCulture) |
| 1574 | local-declaration | 지역 변수를 선언합니다: var signature = string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) + "&#124;" + string.Join("&#124;", colors); |
| 1574 | variable-initializer | 변수의 초기값을 지정합니다: signature = string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) + "&#124;" + string.Join("&#124;", colors) |
| 1575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", colors) |
| 1576 | if | 조건에 따라 분기합니다: if (_levelLegendSignature == signature) |
| 1576 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1577 | assignment | 값을 대상에 대입합니다: _levelLegendSignature = signature |
| 1578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultLevelLegend.Children.Clear() |
| 1579 | if | 조건에 따라 분기합니다: if (bounds.Count < 3 &#124;&#124; colors.Count < 4) |
| 1579 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1580 | local-declaration | 지역 변수를 선언합니다: var ranges = new[] { $"0.0000 ~ {bounds[0] / 1000.0:0.0000} mm", $"> {bounds[0] / 1000.0:0.0000} ~ {bounds[1] / 1000.0:0.0000} mm", $"> {bounds[1] / 1000.0:0.0000} ~ {bounds[2] / 1000.0:0.0000} mm", $"> {bounds[2] / 1000.0:0.0000} |
| 1580 | variable-initializer | 변수의 초기값을 지정합니다: ranges = new[] { $"0.0000 ~ {bounds[0] / 1000.0:0.0000} mm", $"> {bounds[0] / 1000.0:0.0000} ~ {bounds[1] / 1000.0:0.0000} mm", $"> {bounds[1] / 1000.0:0.0000} ~ {bounds[2] / 1000.0:0.0000} mm", $"> {bounds[2] / 1000.0:0.0000} mm" |
| 1587 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 1587 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < 4; i++) |
| 1589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center } |
| 1589 | local-declaration | 지역 변수를 선언합니다: var content = new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center }; |
| 1589 | variable-initializer | 변수의 초기값을 지정합니다: content = new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center } |
| 1591 | assignment | 값을 대상에 대입합니다: Orientation = Orientation.Horizontal |
| 1592 | assignment | 값을 대상에 대입합니다: HorizontalAlignment = HorizontalAlignment.Center |
| 1593 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: content.Children.Add(new Border { Width = 9, Height = 9, Background = CManualInspectionDrawing.Color(colors[i]), Margin = new Thickness(0, 0, 5, 0), VerticalAlignment = VerticalAlignment.Center }) |
| 1595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Border { Width = 9, Height = 9, Background = CManualInspectionDrawing.Color(colors[i]), Margin = new Thickness(0, 0, 5, 0), VerticalAlignment = VerticalAlignment.Center } |
| 1597 | assignment | 값을 대상에 대입합니다: Width = 9 |
| 1598 | assignment | 값을 대상에 대입합니다: Height = 9 |
| 1599 | assignment | 값을 대상에 대입합니다: Background = CManualInspectionDrawing.Color(colors[i]) |
| 1599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(colors[i]) |
| 1600 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(0, 0, 5, 0) |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 0, 5, 0) |
| 1601 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center } |
| 1603 | local-declaration | 지역 변수를 선언합니다: var text = new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center }; |
| 1603 | variable-initializer | 변수의 초기값을 지정합니다: text = new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center } |
| 1605 | assignment | 값을 대상에 대입합니다: Text = $"L{i + 1} {ranges[i]}" |
| 1606 | assignment | 값을 대상에 대입합니다: FontSize = 9 |
| 1607 | assignment | 값을 대상에 대입합니다: FontWeight = FontWeights.SemiBold |
| 1608 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.SetResourceReference(TextBlock.ForegroundProperty, "TextMutedBrush") |
| 1611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: content.Children.Add(text) |
| 1612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content } |
| 1612 | local-declaration | 지역 변수를 선언합니다: var chip = new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content }; |
| 1612 | variable-initializer | 변수의 초기값을 지정합니다: chip = new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content } |
| 1614 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(2, 0, 2, 0) |
| 1614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(2, 0, 2, 0) |
| 1615 | assignment | 값을 대상에 대입합니다: Padding = new Thickness(5, 2, 5, 2) |
| 1615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(5, 2, 5, 2) |
| 1616 | assignment | 값을 대상에 대입합니다: BorderThickness = new Thickness(1) |
| 1616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(1) |
| 1617 | assignment | 값을 대상에 대입합니다: Child = content |
| 1619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: chip.SetResourceReference(Border.BorderBrushProperty, "PanelBorderBrush") |
| 1620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: chip.SetResourceReference(Border.BackgroundProperty, "GridBackgroundBrush") |
| 1621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultLevelLegend.Children.Add(chip) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshLevelLegend"]
 N0["L1576 if"]
 M -->|포함| N0
 N1["L1579 if"]
 M -->|포함| N1
 N2["L1587 for"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SeedScatterAxis` · L1625–1634

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1625–1634](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1625-L1634)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SeedScatterAxis(Drilling.UI.Views.CManualInspectionScatterControl, TextBox, TextBox, TextBox) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| scatter | Drilling.UI.Views.CManualInspectionScatterControl | None | False /  |
| minimum | TextBox | None | False /  |
| maximum | TextBox | None | False /  |
| unit | TextBox | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1628 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1629 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1631 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1659 |
| 1632 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1659 |
| 1633 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1659 |
| 1633 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1627 | conditional-expression | 조건에 따라 결과식을 선택합니다: scatter.DisplayValuesInMm ? 0.001 : 1.0 |
| 1627 | local-declaration | 지역 변수를 선언합니다: var displayScale = scatter.DisplayValuesInMm ? 0.001 : 1.0; |
| 1627 | variable-initializer | 변수의 초기값을 지정합니다: displayScale = scatter.DisplayValuesInMm ? 0.001 : 1.0 |
| 1628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(scatter.MinXUm, scatter.MinYUm) |
| 1628 | local-declaration | 지역 변수를 선언합니다: var min = Math.Min(scatter.MinXUm, scatter.MinYUm) * displayScale; |
| 1628 | variable-initializer | 변수의 초기값을 지정합니다: min = Math.Min(scatter.MinXUm, scatter.MinYUm) * displayScale |
| 1629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(scatter.MaxXUm, scatter.MaxYUm) |
| 1629 | local-declaration | 지역 변수를 선언합니다: var max = Math.Max(scatter.MaxXUm, scatter.MaxYUm) * displayScale; |
| 1629 | variable-initializer | 변수의 초기값을 지정합니다: max = Math.Max(scatter.MaxXUm, scatter.MaxYUm) * displayScale |
| 1630 | local-declaration | 지역 변수를 선언합니다: var step = (max - min) / 4; |
| 1630 | variable-initializer | 변수의 초기값을 지정합니다: step = (max - min) / 4 |
| 1631 | assignment | 값을 대상에 대입합니다: minimum.Text = AxisText(min) |
| 1631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(min) |
| 1632 | assignment | 값을 대상에 대입합니다: maximum.Text = AxisText(max) |
| 1632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(max) |
| 1633 | assignment | 값을 대상에 대입합니다: unit.Text = AxisText(step > 0 && double.IsFinite(step) ? step : 1) |
| 1633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(step > 0 && double.IsFinite(step) ? step : 1) |
| 1633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(step) |
| 1633 | conditional-expression | 조건에 따라 결과식을 선택합니다: step > 0 && double.IsFinite(step) ? step : 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyScatterAxis` · L1636–1651

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1636–1651](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1636-L1651)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScatterAxis(Drilling.UI.Views.CManualInspectionScatterControl, TextBox, TextBox, TextBox) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| scatter | Drilling.UI.Views.CManualInspectionScatterControl | None | False /  |
| minimumBox | TextBox | None | False /  |
| maximumBox | TextBox | None | False /  |
| unitBox | TextBox | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1638 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1638 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1639 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1642 | ShowAxisError | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ShowAxisError(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1661 |
| 1646 | scatter.SetFixedRange | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedRange(double, double, double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:192 |
| 1647 | scatter.SetGridUnit | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetGridUnit(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:205 |
| 1648 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1659 |
| 1649 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1659 |
| 1650 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1659 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(minimumBox.Text, out var minimum) |
| 1638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(maximumBox.Text, out var maximum) |
| 1638 | if | 조건에 따라 분기합니다: if (!TryAxisValue(minimumBox.Text, out var minimum) &#124;&#124; !TryAxisValue(maximumBox.Text, out var maximum) &#124;&#124; !TryAxisValue(unitBox.Text, out var unit) &#124;&#124; minimum >= maximum &#124;&#124; unit <= 0 &#124;&#124; (maximum - minimum) / unit > 40) |
| 1639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(unitBox.Text, out var unit) |
| 1642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowAxisError("최소값은 최대값보다 작아야 하고, 한 칸 간격은 0보다 커야 합니다. 격자 수는 최대 40칸입니다. (단위: mm)") |
| 1643 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1645 | conditional-expression | 조건에 따라 결과식을 선택합니다: scatter.DisplayValuesInMm ? 1000.0 : 1.0 |
| 1645 | local-declaration | 지역 변수를 선언합니다: var internalScale = scatter.DisplayValuesInMm ? 1000.0 : 1.0; |
| 1645 | variable-initializer | 변수의 초기값을 지정합니다: internalScale = scatter.DisplayValuesInMm ? 1000.0 : 1.0 |
| 1646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.SetFixedRange(minimum * internalScale, maximum * internalScale, minimum * internalScale, maximum * internalScale) |
| 1647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.SetGridUnit(unit * internalScale) |
| 1648 | assignment | 값을 대상에 대입합니다: minimumBox.Text = AxisText(minimum) |
| 1648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(minimum) |
| 1649 | assignment | 값을 대상에 대입합니다: maximumBox.Text = AxisText(maximum) |
| 1649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(maximum) |
| 1650 | assignment | 값을 대상에 대입합니다: unitBox.Text = AxisText(unit) |
| 1650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(unit) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyScatterAxis"]
 N0["L1638 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryAxisValue` · L1653–1657

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1653–1657](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1653-L1657)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.TryAxisValue(string, out double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| text | string | None | False /  |
| value | double | Out | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1655 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1655 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1656 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1656 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.CurrentCulture, out value) |
| 1655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1655 | if | 조건에 따라 분기합니다: if (double.TryParse(text, NumberStyles.Float, CultureInfo.CurrentCulture, out value) && double.IsFinite(value)) |
| 1655 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) |
| 1656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1656 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) && double.IsFinite(value); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryAxisValue"]
 N0["L1655 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisText` · L1659–1659

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1659–1659](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1659-L1659)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1631–1631](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1631-L1631) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1632–1632](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1632-L1632) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1633–1633](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1633-L1633) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1648–1648](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1648-L1648) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1649–1649](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1649-L1649) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1650–1650](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1650-L1650) | AxisText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1659 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.######", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowAxisError` · L1661–1666

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1661–1666](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1661-L1666)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ShowAxisError(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| message | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1642–1642](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1642-L1642) | ShowAxisError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1663 | Window.GetWindow | unresolved | None |
| 1664 | MessageBox.Show | unresolved | None |
| 1665 | MessageBox.Show | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1663 | if | 조건에 따라 분기합니다: if (Window.GetWindow(this) is { } owner) |
| 1664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(owner, message, "산포도 축 설정", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 1665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(message, "산포도 축 설정", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 1665 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowAxisError"]
 N0["L1663 if"]
 M -->|포함| N0
 N1["L1665 else"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
