# Drilling.UI/Views/CManualInspectionSampleView.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 0194c982c9427675bf737913d086bf13ac23e16a24dccd4f4d0c9c4644bdb248 |
| 파일 분류 | code |
| 원본 크기/행 | 91,800 bytes / 1,835 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/0dc04d7fccc2837cafd5.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSampleView | ClassDeclaration | 12–1835 | CManualInspectionSampleView: UserControl |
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
| _viewGeneration | FieldDeclaration | L58–58 | int Drilling.UI.Views.CManualInspectionSampleView._viewGeneration |
| _workspaceController | FieldDeclaration | L59–59 | System.WeakReference<Drilling.UI.Views.IManualInspectionController>? Drilling.UI.Views.CManualInspectionSampleView._workspaceController |
| _snapshot | FieldDeclaration | L60–60 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.CManualInspectionSampleView._snapshot |
| _selected | FieldDeclaration | L61–61 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView._selected |
| _inspectionHeads | FieldDeclaration | L62–62 | System.Collections.Generic.HashSet<int> Drilling.UI.Views.CManualInspectionSampleView._inspectionHeads |
| _focusKey | FieldDeclaration | L63–63 | string? Drilling.UI.Views.CManualInspectionSampleView._focusKey |
| _workspaceIdentity | FieldDeclaration | L64–64 | string Drilling.UI.Views.CManualInspectionSampleView._workspaceIdentity |
| _viewChoiceSignature | FieldDeclaration | L65–65 | string Drilling.UI.Views.CManualInspectionSampleView._viewChoiceSignature |
| _inspectionHeadSignature | FieldDeclaration | L66–66 | string? Drilling.UI.Views.CManualInspectionSampleView._inspectionHeadSignature |
| _viewBasis | FieldDeclaration | L67–67 | string Drilling.UI.Views.CManualInspectionSampleView._viewBasis |
| _inspectionMode | FieldDeclaration | L68–68 | string Drilling.UI.Views.CManualInspectionSampleView._inspectionMode |
| _selectionScope | FieldDeclaration | L69–69 | string Drilling.UI.Views.CManualInspectionSampleView._selectionScope |
| _selectedCell | FieldDeclaration | L70–70 | int Drilling.UI.Views.CManualInspectionSampleView._selectedCell |
| _selectedHead | FieldDeclaration | L71–71 | int Drilling.UI.Views.CManualInspectionSampleView._selectedHead |
| _inspectionFilterEnabled | FieldDeclaration | L72–72 | bool Drilling.UI.Views.CManualInspectionSampleView._inspectionFilterEnabled |
| _refreshPending | FieldDeclaration | L73–73 | int Drilling.UI.Views.CManualInspectionSampleView._refreshPending |
| _attached | FieldDeclaration | L74–74 | bool Drilling.UI.Views.CManualInspectionSampleView._attached |
| _updating | FieldDeclaration | L75–75 | bool Drilling.UI.Views.CManualInspectionSampleView._updating |
| _resultDispersion | FieldDeclaration | L76–76 | bool Drilling.UI.Views.CManualInspectionSampleView._resultDispersion |
| _offsetDispersion | FieldDeclaration | L77–77 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetDispersion |
| _offsetCollapsed | FieldDeclaration | L78–78 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetCollapsed |
| _levelLegendSignature | FieldDeclaration | L79–79 | string Drilling.UI.Views.CManualInspectionSampleView._levelLegendSignature |
| _offsetScatterSource | FieldDeclaration | L80–80 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._offsetScatterSource |
| _offsetScatterPoints | FieldDeclaration | L81–81 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._offsetScatterPoints |
| _offsetScatterScope | FieldDeclaration | L82–82 | string Drilling.UI.Views.CManualInspectionSampleView._offsetScatterScope |
| _resultAxisInitialized | FieldDeclaration | L83–83 | bool Drilling.UI.Views.CManualInspectionSampleView._resultAxisInitialized |
| _offsetAxisInitialized | FieldDeclaration | L84–84 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetAxisInitialized |
| _syncingMapScroll | FieldDeclaration | L85–85 | bool Drilling.UI.Views.CManualInspectionSampleView._syncingMapScroll |
| _resetMapScrollPending | FieldDeclaration | L86–86 | bool Drilling.UI.Views.CManualInspectionSampleView._resetMapScrollPending |
| _mapCanvasUpdatePending | FieldDeclaration | L87–87 | int Drilling.UI.Views.CManualInspectionSampleView._mapCanvasUpdatePending |
| _mapCanvasScope | FieldDeclaration | L88–88 | string Drilling.UI.Views.CManualInspectionSampleView._mapCanvasScope |
| _inspectionPreviewPreparationCancellation | FieldDeclaration | L89–89 | System.Threading.CancellationTokenSource? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewPreparationCancellation |
| _inspectionPreview | FieldDeclaration | L90–90 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CManualInspectionSampleView._inspectionPreview |
| _inspectionPreviewCacheProvider | FieldDeclaration | L91–91 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheProvider |
| _inspectionPreviewCacheSource | FieldDeclaration | L92–92 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheSource |
| _inspectionPreviewRequestSignature | FieldDeclaration | L93–93 | string Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewRequestSignature |
| _roughRepresentativeOverrides | FieldDeclaration | L94–94 | System.Collections.Generic.Dictionary<(string Scope, int HeadNo, int CellNo), string> Drilling.UI.Views.CManualInspectionSampleView._roughRepresentativeOverrides |
| _basisPointSource | FieldDeclaration | L95–95 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._basisPointSource |
| _basisPointCacheKey | FieldDeclaration | L96–96 | string Drilling.UI.Views.CManualInspectionSampleView._basisPointCacheKey |
| _basisPointCache | FieldDeclaration | L97–97 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView._basisPointCache |
| _inspectionProjectionSource | FieldDeclaration | L98–98 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionSource |
| _inspectionProjectionPreview | FieldDeclaration | L99–99 | Drilling.UI.Views.CSampleInspectionPreview? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionPreview |
| _inspectionProjectionMode | FieldDeclaration | L100–100 | string Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionMode |
| _inspectionProjectionBeam | FieldDeclaration | L101–101 | int Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionBeam |
| _inspectionProjectionSelection | FieldDeclaration | L102–102 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionSelection |
| _inspectionProjection | FieldDeclaration | L103–103 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView._inspectionProjection |
| _resultPointBasisSource | FieldDeclaration | L104–104 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._resultPointBasisSource |
| _resultPointProjection | FieldDeclaration | L105–105 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection? Drilling.UI.Views.CManualInspectionSampleView._resultPointProjection |
| _filteredResultPointCache | FieldDeclaration | L106–106 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView._filteredResultPointCache |
| _renderedResultPoints | FieldDeclaration | L107–107 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._renderedResultPoints |
| _resultLayoutPoints | FieldDeclaration | L108–108 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._resultLayoutPoints |
| _renderedOffsetPoints | FieldDeclaration | L109–109 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._renderedOffsetPoints |
| _reviewViewerWindow | FieldDeclaration | L110–110 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow? Drilling.UI.Views.CManualInspectionSampleView._reviewViewerWindow |
| _sampleStartClickInProgress | FieldDeclaration | L111–111 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleStartClickInProgress |
| _sampleResultPending | FieldDeclaration | L112–112 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleResultPending |
| _loadedSampleResult | FieldDeclaration | L113–113 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._loadedSampleResult |
| _sampleDisplayFrame | FieldDeclaration | L114–114 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._sampleDisplayFrame |
| _sampleDisplayPoints | FieldDeclaration | L115–115 | System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)> Drilling.UI.Views.CManualInspectionSampleView._sampleDisplayPoints |
| RoughReferenceConfirmation | PropertyDeclaration | L117–118 | System.Func<string, string, bool> Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation |
| get_RoughReferenceConfirmation | GetAccessorDeclaration | L117–117 | System.Func<string, string, bool> Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation.get |
| set_RoughReferenceConfirmation | SetAccessorDeclaration | L117–117 | void Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation.set |
| FineSelectionBlockedNotice | PropertyDeclaration | L119–120 | System.Action<string, string> Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice |
| get_FineSelectionBlockedNotice | GetAccessorDeclaration | L119–119 | System.Action<string, string> Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice.get |
| set_FineSelectionBlockedNotice | SetAccessorDeclaration | L119–119 | void Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice.set |
| .ctor | ConstructorDeclaration | L122–145 | Drilling.UI.Views.CManualInspectionSampleView.CManualInspectionSampleView() |
| InspectionPreviewProviderChanged | MethodDeclaration | L147–168 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProviderChanged(DependencyObject, DependencyPropertyChangedEventArgs) |
| View_Loaded | MethodDeclaration | L170–179 | void Drilling.UI.Views.CManualInspectionSampleView.View_Loaded(object, RoutedEventArgs) |
| View_Unloaded | MethodDeclaration | L181–192 | void Drilling.UI.Views.CManualInspectionSampleView.View_Unloaded(object, RoutedEventArgs) |
| PrepareInspectionPreviewAsync | MethodDeclaration | L194–220 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() |
| View_DataContextChanged | MethodDeclaration | L222–238 | void Drilling.UI.Views.CManualInspectionSampleView.View_DataContextChanged(object, DependencyPropertyChangedEventArgs) |
| AttachController | MethodDeclaration | L240–246 | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() |
| DetachController | MethodDeclaration | L248–252 | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() |
| Controller_Changed | MethodDeclaration | L254–263 | void Drilling.UI.Views.CManualInspectionSampleView.Controller_Changed(object?, System.EventArgs) |
| Refresh | MethodDeclaration | L265–351 | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() |
| CellSelector_SelectionChanged | MethodDeclaration | L353–369 | void Drilling.UI.Views.CManualInspectionSampleView.CellSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| GlassCellPreviewLabel_Click | MethodDeclaration | L371–379 | void Drilling.UI.Views.CManualInspectionSampleView.GlassCellPreviewLabel_Click(object, RoutedEventArgs) |
| ResultMap_CellRequested | MethodDeclaration | L381–390 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMap_CellRequested(object?, int) |
| CellBasisMode_Click | MethodDeclaration | L392–392 | void Drilling.UI.Views.CManualInspectionSampleView.CellBasisMode_Click(object, RoutedEventArgs) |
| HeadBasisMode_Click | MethodDeclaration | L393–393 | void Drilling.UI.Views.CManualInspectionSampleView.HeadBasisMode_Click(object, RoutedEventArgs) |
| InspectionBasisMode_Click | MethodDeclaration | L394–406 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionBasisMode_Click(object, RoutedEventArgs) |
| ResultEditOnlyNg | PropertyDeclaration | L408–408 | bool Drilling.UI.Views.CManualInspectionSampleView.ResultEditOnlyNg |
| ResultEditLevel | PropertyDeclaration | L409–410 | int Drilling.UI.Views.CManualInspectionSampleView.ResultEditLevel |
| HasResultScopeFilter | PropertyDeclaration | L411–411 | bool Drilling.UI.Views.CManualInspectionSampleView.HasResultScopeFilter |
| ResultEditViewFilter_Click | MethodDeclaration | L413–413 | void Drilling.UI.Views.CManualInspectionSampleView.ResultEditViewFilter_Click(object, RoutedEventArgs) |
| ResultLevelSelector_SelectionChanged | MethodDeclaration | L415–418 | void Drilling.UI.Views.CManualInspectionSampleView.ResultLevelSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| RefreshResultEditViewFilters | MethodDeclaration | L420–426 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() |
| ResetResultEditViewFilters | MethodDeclaration | L428–435 | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() |
| SetViewBasis | MethodDeclaration | L437–445 | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) |
| InspectionModeSelector_SelectionChanged | MethodDeclaration | L447–475 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionModeSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| UsesModeDefinedInspectionTargets | MethodDeclaration | L477–478 | bool Drilling.UI.Views.CManualInspectionSampleView.UsesModeDefinedInspectionTargets(string) |
| ClearTransientMapSelection | MethodDeclaration | L480–486 | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() |
| InspectionHeadToggle_Click | MethodDeclaration | L488–495 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadToggle_Click(object, RoutedEventArgs) |
| UpdateInspectionHeadSelectionText | MethodDeclaration | L497–507 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() |
| RoughScope_Click | MethodDeclaration | L509–513 | void Drilling.UI.Views.CManualInspectionSampleView.RoughScope_Click(object, RoutedEventArgs) |
| InspectionOption_Click | MethodDeclaration | L515–515 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionOption_Click(object, RoutedEventArgs) |
| BeamSelector_SelectionChanged | MethodDeclaration | L516–516 | void Drilling.UI.Views.CManualInspectionSampleView.BeamSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| SelectionScope_Click | MethodDeclaration | L518–532 | void Drilling.UI.Views.CManualInspectionSampleView.SelectionScope_Click(object, RoutedEventArgs) |
| RefreshInspectionView | MethodDeclaration | L534–545 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() |
| UpdateInspectionOptions | MethodDeclaration | L547–567 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() |
| ResultMap_SelectionRequested | MethodDeclaration | L569–594 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMap_SelectionRequested(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| SampleReviewResultsChanged | MethodDeclaration | L596–599 | void Drilling.UI.Views.CManualInspectionSampleView.SampleReviewResultsChanged(object?, System.EventArgs) |
| ApplyScopedSelection | MethodDeclaration | L601–613 | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScopedSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| ExpandScopedSelectionKeys | MethodDeclaration | L615–674 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ExpandScopedSelectionKeys(System.Collections.Generic.IReadOnlyList<string>) |
| IsSelectedGlassLine | LocalFunctionStatement | L663–670 | bool IsSelectedGlassLine(double) |
| BuildCellModelIdentities | MethodDeclaration | L676–692 | System.Collections.Generic.Dictionary<int, string> Drilling.UI.Views.CManualInspectionSampleView.BuildCellModelIdentities(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) |
| TryBlockFineSelectionChange | MethodDeclaration | L694–717 | bool Drilling.UI.Views.CManualInspectionSampleView.TryBlockFineSelectionChange(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| TryChangeRoughRepresentative | MethodDeclaration | L719–751 | bool Drilling.UI.Views.CManualInspectionSampleView.TryChangeRoughRepresentative(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| ResultMapMode_Click | MethodDeclaration | L753–753 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMapMode_Click(object, RoutedEventArgs) |
| ResultDispersionMode_Click | MethodDeclaration | L754–754 | void Drilling.UI.Views.CManualInspectionSampleView.ResultDispersionMode_Click(object, RoutedEventArgs) |
| OffsetMapMode_Click | MethodDeclaration | L755–755 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetMapMode_Click(object, RoutedEventArgs) |
| OffsetDispersionMode_Click | MethodDeclaration | L756–756 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetDispersionMode_Click(object, RoutedEventArgs) |
| OffsetCollapse_Click | MethodDeclaration | L757–757 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetCollapse_Click(object, RoutedEventArgs) |
| OffsetExpand_Click | MethodDeclaration | L758–758 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetExpand_Click(object, RoutedEventArgs) |
| ResultScatterAxisApply_Click | MethodDeclaration | L759–760 | void Drilling.UI.Views.CManualInspectionSampleView.ResultScatterAxisApply_Click(object, RoutedEventArgs) |
| OffsetScatterAxisApply_Click | MethodDeclaration | L761–762 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterAxisApply_Click(object, RoutedEventArgs) |
| SetResultMode | MethodDeclaration | L764–770 | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) |
| SetOffsetMode | MethodDeclaration | L772–778 | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) |
| SetOffsetCollapsed | MethodDeclaration | L780–786 | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) |
| UpdateViewModes | MethodDeclaration | L788–807 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() |
| UpdateOffsetCollapse | MethodDeclaration | L809–814 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() |
| GetScopedPoints | MethodDeclaration | L816–822 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetScopedPoints() |
| GetBasisPoints | MethodDeclaration | L824–835 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() |
| IsAllCellScope | MethodDeclaration | L837–837 | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() |
| UpdateGlassCellPreviewVisibility | MethodDeclaration | L839–849 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) |
| GetInspectionProjection | MethodDeclaration | L851–910 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() |
| BuildPreviewPointIndex | MethodDeclaration | L912–948 | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex Drilling.UI.Views.CManualInspectionSampleView.BuildPreviewPointIndex(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CSampleInspectionPreview, int) |
| Rank | LocalFunctionStatement | L933–933 | int Rank(Drilling.UI.Views.CManualInspectionUiPoint) |
| ResolvePreviewPointKeys | MethodDeclaration | L950–959 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex) |
| PreviewTargetMatchesPoint | MethodDeclaration | L961–965 | bool Drilling.UI.Views.CManualInspectionSampleView.PreviewTargetMatchesPoint(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CManualInspectionUiPoint) |
| SamePreviewTarget | MethodDeclaration | L967–968 | bool Drilling.UI.Views.CManualInspectionSampleView.SamePreviewTarget(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CSampleInspectionTarget) |
| PlanShotKey | MethodDeclaration | L970–971 | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) |
| SelectedFineLineCount | MethodDeclaration | L973–976 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() |
| SelectedBeamNo | MethodDeclaration | L978–978 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() |
| SelectedInspectionMethod | MethodDeclaration | L979–984 | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() |
| IsInspectionCandidate | MethodDeclaration | L985–986 | bool Drilling.UI.Views.CManualInspectionSampleView.IsInspectionCandidate(Drilling.UI.Views.CManualInspectionUiPoint) |
| RefreshInspectionPreview | MethodDeclaration | L988–1034 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() |
| BuildInspectionPreviewRequest | MethodDeclaration | L1036–1064 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() |
| ReadyForInspectionConfirmationAsync | MethodDeclaration | L1068–1088 | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionSampleView.ReadyForInspectionConfirmationAsync() |
| ReviewStartButton_Click | MethodDeclaration | L1090–1121 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewStartButton_Click(object, RoutedEventArgs) |
| ReviewStopButton_Click | MethodDeclaration | L1123–1128 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewStopButton_Click(object, RoutedEventArgs) |
| SampleResultFile_Click | MethodDeclaration | L1130–1136 | void Drilling.UI.Views.CManualInspectionSampleView.SampleResultFile_Click(object, RoutedEventArgs) |
| SampleLastResult_Click | MethodDeclaration | L1138–1141 | void Drilling.UI.Views.CManualInspectionSampleView.SampleLastResult_Click(object, RoutedEventArgs) |
| OpenSampleResult | MethodDeclaration | L1143–1166 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) |
| ShowLoadedSampleResult | MethodDeclaration | L1168–1185 | void Drilling.UI.Views.CManualInspectionSampleView.ShowLoadedSampleResult(Drilling.UI.Views.CSampleReviewResultFrame) |
| SamplePointId | MethodDeclaration | L1187–1188 | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) |
| CurrentLoadedSampleResult | MethodDeclaration | L1190–1191 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() |
| CurrentLiveSampleResult | MethodDeclaration | L1193–1198 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleResult() |
| CurrentDisplayedSampleResult | MethodDeclaration | L1200–1200 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentDisplayedSampleResult() |
| IsLoadedResultShot | MethodDeclaration | L1202–1203 | bool Drilling.UI.Views.CManualInspectionSampleView.IsLoadedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) |
| IsDirectlyInspectedResultShot | MethodDeclaration | L1205–1206 | bool Drilling.UI.Views.CManualInspectionSampleView.IsDirectlyInspectedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) |
| ReviewViewerButton_Click | MethodDeclaration | L1208–1208 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewViewerButton_Click(object, RoutedEventArgs) |
| OpenReviewViewerAsync | MethodDeclaration | L1210–1248 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenReviewViewerAsync() |
| BuildReviewViewerRequest | MethodDeclaration | L1250–1259 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() |
| RefreshOpenReviewViewerRequest | MethodDeclaration | L1261–1265 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() |
| InvalidateInspectionPreviewCache | MethodDeclaration | L1267–1272 | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() |
| InspectionConditionSummary | MethodDeclaration | L1274–1285 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() |
| RefreshMaps | MethodDeclaration | L1287–1287 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() |
| RefreshMapsCore | MethodDeclaration | L1289–1475 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) |
| FormatReferenceAxis | MethodDeclaration | L1477–1479 | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) |
| SampleReviewMeasurementSource | FieldDeclaration | L1481–1481 | string Drilling.UI.Views.CManualInspectionSampleView.SampleReviewMeasurementSource |
| HasDisplayedResult | MethodDeclaration | L1483–1484 | bool Drilling.UI.Views.CManualInspectionSampleView.HasDisplayedResult(Drilling.UI.Views.CManualInspectionUiPoint) |
| FilterEditedResultPoints | MethodDeclaration | L1486–1495 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[]) |
| FilterEditedResultLevel | MethodDeclaration | L1497–1505 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultLevel(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiSnapshot, int) |
| AddEditedFineLineMasks | MethodDeclaration | L1507–1516 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.AddEditedFineLineMasks(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiPoint[]) |
| OverlaySampleReviewResults | MethodDeclaration | L1518–1556 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleReviewResults(Drilling.UI.Views.CManualInspectionUiPoint[]) |
| GetResultPoints | MethodDeclaration | L1558–1575 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection) |
| MapViewport_SizeChanged | MethodDeclaration | L1577–1577 | void Drilling.UI.Views.CManualInspectionSampleView.MapViewport_SizeChanged(object, SizeChangedEventArgs) |
| ResultMapScrollViewer_ScrollChanged | MethodDeclaration | L1579–1580 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMapScrollViewer_ScrollChanged(object, ScrollChangedEventArgs) |
| OffsetMapScrollViewer_ScrollChanged | MethodDeclaration | L1582–1583 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetMapScrollViewer_ScrollChanged(object, ScrollChangedEventArgs) |
| SynchronizeMapScroll | MethodDeclaration | L1585–1595 | void Drilling.UI.Views.CManualInspectionSampleView.SynchronizeMapScroll(ScrollViewer, ScrollViewer) |
| QueueMapCanvasUpdate | MethodDeclaration | L1597–1609 | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) |
| UpdateMapCanvasSize | MethodDeclaration | L1611–1672 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateMapCanvasSize(bool) |
| HeadCardHeight | MethodDeclaration | L1674–1681 | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) |
| ViewportSize | MethodDeclaration | L1683–1688 | Size Drilling.UI.Views.CManualInspectionSampleView.ViewportSize(ScrollViewer) |
| SetMapCanvasSize | MethodDeclaration | L1690–1696 | void Drilling.UI.Views.CManualInspectionSampleView.SetMapCanvasSize(FrameworkElement, double, double) |
| TryGetHeadCellGrid | MethodDeclaration | L1698–1704 | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) |
| TryGetAllCellCardGrid | MethodDeclaration | L1706–1713 | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetAllCellCardGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) |
| OffsetScatterPoints | MethodDeclaration | L1715–1736 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterPoints(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, string) |
| RefreshLevelLegend | MethodDeclaration | L1738–1791 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() |
| SeedScatterAxis | MethodDeclaration | L1793–1802 | void Drilling.UI.Views.CManualInspectionSampleView.SeedScatterAxis(Drilling.UI.Views.CManualInspectionScatterControl, TextBox, TextBox, TextBox) |
| ApplyScatterAxis | MethodDeclaration | L1804–1819 | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScatterAxis(Drilling.UI.Views.CManualInspectionScatterControl, TextBox, TextBox, TextBox) |
| TryAxisValue | MethodDeclaration | L1821–1825 | bool Drilling.UI.Views.CManualInspectionSampleView.TryAxisValue(string, out double) |
| AxisText | MethodDeclaration | L1827–1827 | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) |
| ShowAxisError | MethodDeclaration | L1829–1834 | void Drilling.UI.Views.CManualInspectionSampleView.ShowAxisError(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `InspectionPreviewProviderProperty` · L14–18

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:14–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L14-L18)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:20–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L20-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProvider |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.ISampleInspectionPreviewProvider? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InspectionPreviewProvider` · L22–22

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L22-L22)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L23-L23)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:28–33](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L28-L33)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.ViewChoice.ToString() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:912:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Number` · L39–39

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Number |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Number` · L39–39

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Number.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Label` · L40–40

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Label |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L53-L53)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L54-L54)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L55-L55)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.IManualInspectionController? Drilling.UI.Views.CManualInspectionSampleView._controller |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.IManualInspectionController? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_viewGeneration` · L58–58

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._viewGeneration |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_workspaceController` · L59–59

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.WeakReference<Drilling.UI.Views.IManualInspectionController>? Drilling.UI.Views.CManualInspectionSampleView._workspaceController |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.WeakReference<Drilling.UI.Views.IManualInspectionController>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_snapshot` · L60–60

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L60-L60)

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
| 60 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:186 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: _snapshot = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selected` · L61–61

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L61-L61)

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
| 61 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: _selected = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionHeads` · L62–62

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L62-L62)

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
| 62 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionHeads = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_focusKey` · L63–63

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSampleView._focusKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_workspaceIdentity` · L64–64

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L64-L64)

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
| 64 | variable-initializer | 변수의 초기값을 지정합니다: _workspaceIdentity = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_viewChoiceSignature` · L65–65

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L65-L65)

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
| 65 | variable-initializer | 변수의 초기값을 지정합니다: _viewChoiceSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionHeadSignature` · L66–66

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSampleView._inspectionHeadSignature |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_viewBasis` · L67–67

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L67-L67)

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
| 67 | variable-initializer | 변수의 초기값을 지정합니다: _viewBasis = "CELL" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionMode` · L68–68

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L68-L68)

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
| 68 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionMode = "ROUGH" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectionScope` · L69–69

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L69-L69)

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
| 69 | variable-initializer | 변수의 초기값을 지정합니다: _selectionScope = "CELL" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectedCell` · L70–70

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._selectedCell |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectedHead` · L71–71

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._selectedHead |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionFilterEnabled` · L72–72

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._inspectionFilterEnabled |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_refreshPending` · L73–73

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._refreshPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_attached` · L74–74

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._attached |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_updating` · L75–75

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._updating |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultDispersion` · L76–76

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resultDispersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetDispersion` · L77–77

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetDispersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetCollapsed` · L78–78

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetCollapsed |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: _offsetCollapsed = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_levelLegendSignature` · L79–79

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L79-L79)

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
| 79 | variable-initializer | 변수의 초기값을 지정합니다: _levelLegendSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetScatterSource` · L80–80

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._offsetScatterSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetScatterPoints` · L81–81

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L81-L81)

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
| 81 | variable-initializer | 변수의 초기값을 지정합니다: _offsetScatterPoints = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetScatterScope` · L82–82

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L82-L82)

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
| 82 | variable-initializer | 변수의 초기값을 지정합니다: _offsetScatterScope = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultAxisInitialized` · L83–83

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resultAxisInitialized |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetAxisInitialized` · L84–84

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetAxisInitialized |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_syncingMapScroll` · L85–85

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._syncingMapScroll |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resetMapScrollPending` · L86–86

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resetMapScrollPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_mapCanvasUpdatePending` · L87–87

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._mapCanvasUpdatePending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_mapCanvasScope` · L88–88

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L88-L88)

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
| 88 | variable-initializer | 변수의 초기값을 지정합니다: _mapCanvasScope = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewPreparationCancellation` · L89–89

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewPreparationCancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreview` · L90–90

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L90-L90)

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
| 90 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("") |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionPreview = CSampleInspectionPreview.Empty("") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewCacheProvider` · L91–91

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheProvider |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.ISampleInspectionPreviewProvider? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewCacheSource` · L92–92

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewRequestSignature` · L93–93

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L93-L93)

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
| 93 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionPreviewRequestSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_roughRepresentativeOverrides` · L94–94

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L94-L94)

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
| 94 | variable-initializer | 변수의 초기값을 지정합니다: _roughRepresentativeOverrides = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_basisPointSource` · L95–95

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._basisPointSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_basisPointCacheKey` · L96–96

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L96-L96)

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
| 96 | variable-initializer | 변수의 초기값을 지정합니다: _basisPointCacheKey = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_basisPointCache` · L97–97

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L97-L97)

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
| 97 | variable-initializer | 변수의 초기값을 지정합니다: _basisPointCache = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionSource` · L98–98

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionPreview` · L99–99

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionPreview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionMode` · L100–100

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L100-L100)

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
| 100 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionProjectionMode = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionBeam` · L101–101

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionBeam |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionSelection` · L102–102

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L102-L102)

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
| 102 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionProjectionSelection = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjection` · L103–103

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L103-L103)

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
| 103 | new | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection.InspectionProjection(Drilling.UI.Views.CManualInspectionUiPoint[], System.Collections.Generic.HashSet<string>, System.Collections.Generic.HashSet<string>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:44 |
| 103 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 103 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], new(StringComparer.Ordinal), new(StringComparer.Ordinal)) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionProjection = new([], new(StringComparer.Ordinal), new(StringComparer.Ordinal)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultPointBasisSource` · L104–104

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._resultPointBasisSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultPointProjection` · L105–105

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection? Drilling.UI.Views.CManualInspectionSampleView._resultPointProjection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_filteredResultPointCache` · L106–106

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L106-L106)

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
| 106 | variable-initializer | 변수의 초기값을 지정합니다: _filteredResultPointCache = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_renderedResultPoints` · L107–107

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L107-L107)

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
| 107 | variable-initializer | 변수의 초기값을 지정합니다: _renderedResultPoints = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultLayoutPoints` · L108–108

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._resultLayoutPoints |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: _resultLayoutPoints = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_renderedOffsetPoints` · L109–109

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L109-L109)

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
| 109 | variable-initializer | 변수의 초기값을 지정합니다: _renderedOffsetPoints = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_reviewViewerWindow` · L110–110

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow? Drilling.UI.Views.CManualInspectionSampleView._reviewViewerWindow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleStartClickInProgress` · L111–111

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleStartClickInProgress |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleResultPending` · L112–112

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleResultPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_loadedSampleResult` · L113–113

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L113-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._loadedSampleResult |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleDisplayFrame` · L114–114

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._sampleDisplayFrame |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleDisplayPoints` · L115–115

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L115-L115)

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
| 115 | new | resolved | System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: _sampleDisplayPoints = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RoughReferenceConfirmation` · L117–118

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:117–118](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L117-L118)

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
| 118 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation(title, message, "변경") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RoughReferenceConfirmation` · L117–117

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, string, bool> Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Func<string, string, bool> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_RoughReferenceConfirmation` · L117–117

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L117-L117)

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

### PropertyDeclaration `FineSelectionBlockedNotice` · L119–120

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:119–120](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L119-L120)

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
| 120 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning(title, message) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FineSelectionBlockedNotice` · L119–119

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string, string> Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Action<string, string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_FineSelectionBlockedNotice` · L119–119

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L119-L119)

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

### ConstructorDeclaration `.ctor` · L122–145

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:122–145](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L122-L145)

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
| 124 | InitializeComponent | unresolved | None |
| 127 | Enumerable.Range(1, 16).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 127 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 139 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |
| 141 | PrepareInspectionPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:194 |
| 143 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:547 |
| 144 | UpdateOffsetCollapse | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:809 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 125 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.ItemsSource = InspectionModes |
| 126 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.SelectedItem = _inspectionMode |
| 127 | assignment | 값을 대상에 대입합니다: BeamSelector.ItemsSource = Enumerable.Range(1, 16).ToArray() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 16).ToArray() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 16) |
| 128 | assignment | 값을 대상에 대입합니다: BeamSelector.SelectedItem = 11 |
| 129 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.ItemsSource = new[] { "L1", "L2", "L3", "L4" } |
| 130 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.SelectedIndex = 0 |
| 131 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ResultMap.SelectionRequested += ResultMap_SelectionRequested |
| 132 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ResultMap.CellRequested += ResultMap_CellRequested |
| 133 | assignment | 값을 대상에 대입합니다: ResultMap.OperationMenuFactory = BuildSampleResultOperationMenu |
| 134 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ResultScatter.SelectionRequested += ResultMap_SelectionRequested |
| 135 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: IsVisibleChanged += (_, _) => { ++_viewGeneration; if (!IsLoaded &#124;&#124; !IsVisible) return; Refresh(); if (_inspectionPreviewPreparationCancellation is null) _ = PrepareInspectionPreviewAsync(); } |
| 138 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !IsVisible) |
| 138 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 140 | if | 조건에 따라 분기합니다: if (_inspectionPreviewPreparationCancellation is null) |
| 141 | assignment | 값을 대상에 대입합니다: _ = PrepareInspectionPreviewAsync() |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrepareInspectionPreviewAsync() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateOffsetCollapse() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L138 if"]
 M -->|포함| N0
 N1["L140 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionPreviewProviderChanged` · L147–168

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:147–168](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L147-L168)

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
| 157 | view.InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1267 |
| 158 | view.ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 161 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 162 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 166 | view.Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |
| 167 | view.PrepareInspectionPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:194 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 149 | if | 조건에 따라 분기합니다: if (target is not CManualInspectionSampleView view &#124;&#124; !view.IsInitialized) |
| 149 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 150 | if | 조건에 따라 분기합니다: if (view.IsLoaded) |
| 152 | if | 조건에 따라 분기합니다: if (e.OldValue is ISampleInspectionPreviewProvider previous) |
| 153 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: previous.SampleReviewResultsChanged -= view.SampleReviewResultsChanged |
| 154 | if | 조건에 따라 분기합니다: if (e.NewValue is ISampleInspectionPreviewProvider next) |
| 155 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: next.SampleReviewResultsChanged += view.SampleReviewResultsChanged |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.InvalidateInspectionPreviewCache() |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.ClearSampleOffsetPreview() |
| 159 | if | 조건에 따라 분기합니다: if (!view.IsLoaded &#124;&#124; !view.IsVisible) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 163 | assignment | 값을 대상에 대입합니다: view._inspectionPreviewPreparationCancellation = null |
| 164 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.Refresh() |
| 167 | assignment | 값을 대상에 대입합니다: _ = view.PrepareInspectionPreviewAsync() |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.PrepareInspectionPreviewAsync() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionPreviewProviderChanged"]
 N0["L149 if"]
 M -->|포함| N0
 N1["L150 if"]
 M -->|포함| N1
 N2["L152 if"]
 N1 -->|포함| N2
 N3["L154 if"]
 N1 -->|포함| N3
 N4["L159 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_Loaded` · L170–179

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:170–179](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L170-L179)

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
| 174 | AttachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:240 |
| 175 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:788 |
| 177 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |
| 178 | PrepareInspectionPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:194 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is { } provider) |
| 173 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: provider.SampleReviewResultsChanged += SampleReviewResultsChanged |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AttachController() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |
| 176 | if | 조건에 따라 분기합니다: if (!IsVisible) |
| 176 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 178 | await | 비동기 완료를 기다립니다: await PrepareInspectionPreviewAsync() |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrepareInspectionPreviewAsync() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_Loaded"]
 N0["L172 if"]
 M -->|포함| N0
 N1["L176 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_Unloaded` · L181–192

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:181–192](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L181-L192)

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
| 183 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 186 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 187 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 189 | .Close | unresolved | None |
| 191 | DetachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:248 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 184 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is { } provider) |
| 185 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: provider.SampleReviewResultsChanged -= SampleReviewResultsChanged |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 188 | assignment | 값을 대상에 대입합니다: _inspectionPreviewPreparationCancellation = null |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Close() |
| 190 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = null |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DetachController() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_Unloaded"]
 N0["L184 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PrepareInspectionPreviewAsync` · L194–220

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:194–220](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L194-L220)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L141-L141) | PrepareInspectionPreviewAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L167-L167) | view.PrepareInspectionPreviewAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:178–178](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L178-L178) | PrepareInspectionPreviewAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L237-L237) | PrepareInspectionPreviewAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 196 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 197 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 198 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 204 | provider.PrepareSampleInspectionPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:117 |
| 206 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 208 | InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1267 |
| 209 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 198 | local-declaration | 지역 변수를 선언합니다: var cancellation = new CancellationTokenSource(); |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: cancellation = new CancellationTokenSource() |
| 199 | assignment | 값을 대상에 대입합니다: _inspectionPreviewPreparationCancellation = cancellation |
| 200 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 200 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 201 | if | 조건에 따라 분기합니다: if (provider is null) |
| 201 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 202 | try | 예외 처리 범위입니다: try |
| 204 | await | 비동기 완료를 기다립니다: await provider.PrepareSampleInspectionPreviewAsync(cancellation.Token) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.PrepareSampleInspectionPreviewAsync(cancellation.Token) |
| 205 | if | 조건에 따라 분기합니다: if (!cancellation.IsCancellationRequested && IsLoaded && IsVisible && ReferenceEquals(provider, InspectionPreviewProvider)) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateInspectionPreviewCache() |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 212 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellation.IsCancellationRequested) |
| 215 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 217 | if | 조건에 따라 분기합니다: if (!cancellation.IsCancellationRequested && IsLoaded) |
| 218 | assignment | 값을 대상에 대입합니다: GlassCellPreviewSummary.Text = $"INSPECTION 도면을 불러올 수 없습니다. {error.Message}" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PrepareInspectionPreviewAsync"]
 N0["L201 if"]
 M -->|포함| N0
 N1["L202 try"]
 M -->|포함| N1
 N2["L205 if"]
 N1 -->|포함| N2
 N3["L212 catch"]
 N1 -->|포함| N3
 N4["L215 catch"]
 N1 -->|포함| N4
 N5["L217 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_DataContextChanged` · L222–238

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:222–238](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L222-L238)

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
| 225 | DetachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:248 |
| 227 | AttachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:240 |
| 231 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 232 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 236 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |
| 237 | PrepareInspectionPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:194 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DetachController() |
| 226 | assignment | 값을 대상에 대입합니다: _controller = DataContext as IManualInspectionController |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AttachController() |
| 227 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 229 | if | 조건에 따라 분기합니다: if (_controller is not null) |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 233 | assignment | 값을 대상에 대입합니다: _inspectionPreviewPreparationCancellation = null |
| 235 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; !IsLoaded &#124;&#124; !IsVisible) |
| 235 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 237 | assignment | 값을 대상에 대입합니다: _ = PrepareInspectionPreviewAsync() |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrepareInspectionPreviewAsync() |
| 237 | if | 조건에 따라 분기합니다: if (_controller is not null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_DataContextChanged"]
 N0["L227 if"]
 M -->|포함| N0
 N1["L229 if"]
 M -->|포함| N1
 N2["L235 if"]
 M -->|포함| N2
 N3["L237 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AttachController` · L240–246

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:240–246](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L240-L246)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L174-L174) | AttachController | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:227–227](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L227-L227) | AttachController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 242 | assignment | 값을 대상에 대입합니다: _controller = DataContext as IManualInspectionController |
| 243 | if | 조건에 따라 분기합니다: if (_controller is null &#124;&#124; _attached) |
| 243 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 244 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _controller.Changed += Controller_Changed |
| 245 | assignment | 값을 대상에 대입합니다: _attached = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AttachController"]
 N0["L243 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DetachController` · L248–252

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:248–252](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L248-L252)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L191-L191) | DetachController | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:225–225](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L225-L225) | DetachController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 250 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _controller.Changed -= Controller_Changed |
| 250 | if | 조건에 따라 분기합니다: if (_controller is not null && _attached) |
| 251 | assignment | 값을 대상에 대입합니다: _attached = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DetachController"]
 N0["L250 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Controller_Changed` · L254–263

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:254–263](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L254-L263)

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
| 256 | Dispatcher.CheckAccess | unresolved | None |
| 256 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |
| 257 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 258 | Dispatcher.BeginInvoke | unresolved | None |
| 258 | new Action | unresolved | None |
| 260 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 261 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.CheckAccess() |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 256 | if | 조건에 따라 분기합니다: if (Dispatcher.CheckAccess()) |
| 256 | if | 조건에 따라 분기합니다: if (IsVisible) |
| 256 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _refreshPending, 1) |
| 257 | if | 조건에 따라 분기합니다: if (Interlocked.Exchange(ref _refreshPending, 1) != 0) |
| 257 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Background, new Action(() => { Interlocked.Exchange(ref _refreshPending, 0); if (IsVisible) Refresh(); })) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(() => { Interlocked.Exchange(ref _refreshPending, 0); if (IsVisible) Refresh(); }) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _refreshPending, 0) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 261 | if | 조건에 따라 분기합니다: if (IsVisible) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Controller_Changed"]
 N0["L256 if"]
 M -->|포함| N0
 N1["L256 if"]
 M -->|포함| N1
 N2["L257 if"]
 M -->|포함| N2
 N3["L261 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Refresh` · L265–351

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265–351](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L265-L351)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L199-L199) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:233–233](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L233-L233) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L139-L139) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L166-L166) | view.Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:177–177](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L177-L177) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L209-L209) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L236-L236) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:256–256](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L256-L256) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L261-L261) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:378–378](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L378-L378) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L389-L389) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:405–405](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L405-L405) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:444–444](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L444-L444) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:469–469](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L469-L469) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1181–1181](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1181-L1181) | Refresh | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 271 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:186 |
| 275 | _workspaceController.TryGetTarget | resolved | bool System.WeakReference<Drilling.UI.Views.IManualInspectionController>.TryGetTarget(out Drilling.UI.Views.IManualInspectionController) |
| 275 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 277 | new | resolved | System.WeakReference<Drilling.UI.Views.IManualInspectionController>.WeakReference(Drilling.UI.Views.IManualInspectionController) |
| 283 | _sampleDisplayPoints.Clear | resolved | void System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.Clear() |
| 284 | InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1267 |
| 285 | ResetResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:428 |
| 286 | .Close | unresolved | None |
| 290 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 290 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 290 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 290 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 290 | _snapshot.Points.Select(point => point.CellNo) .Concat | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Concat<int>(System.Collections.Generic.IEnumerable<int>) |
| 290 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 291 | _snapshot.CellLayouts.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 293 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 293 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 293 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 293 | _snapshot.Points.Select(point => point.HeadNo) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 293 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 297 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 299 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 300 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 301 | _inspectionHeads.Clear | resolved | void System.Collections.Generic.HashSet<int>.Clear() |
| 302 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 303 | _inspectionHeads.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 305 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 307 | _roughRepresentativeOverrides.Clear | resolved | void System.Collections.Generic.Dictionary<(string Scope, int HeadNo, int CellNo), string>.Clear() |
| 308 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |
| 310 | cells.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 310 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 311 | heads.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 311 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 312 | _inspectionHeads.RemoveWhere | resolved | int System.Collections.Generic.HashSet<int>.RemoveWhere(System.Predicate<int>) |
| 312 | heads.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 316 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 319 | new[] { 0 }.Concat(cells).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 319 | new[] { 0 }.Concat | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Concat<int>(System.Collections.Generic.IEnumerable<int>) |
| 321 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 325 | viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.ToArray<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>() |
| 325 | viewValues.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<int, Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>) |
| 325 | new ViewChoice | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice.ViewChoice(string, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:26 |
| 327 | choices.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.FirstOrDefault<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice, bool>) |
| 332 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.FirstOrDefault<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice, bool>) |
| 335 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 339 | heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>.ToArray<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>() |
| 339 | heads .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>(System.Func<int, Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>) |
| 340 | new InspectionHeadChoice | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.InspectionHeadChoice(int, bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:37 |
| 340 | _inspectionHeads.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 342 | UpdateInspectionHeadSelectionText | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:497 |
| 347 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:547 |
| 348 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 267 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; _updating) |
| 267 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 268 | assignment | 값을 대상에 대입합니다: _updating = true |
| 269 | try | 예외 처리 범위입니다: try |
| 271 | assignment | 값을 대상에 대입합니다: _snapshot = _controller?.Snapshot ?? new() |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 274 | if | 조건에 따라 분기합니다: if (_controller is not null && (_workspaceController is null &#124;&#124; !_workspaceController.TryGetTarget(out var previous) &#124;&#124; !ReferenceEquals(previous, _controller))) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _workspaceController.TryGetTarget(out var previous) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(previous, _controller) |
| 277 | assignment | 값을 대상에 대입합니다: _workspaceController = new(_controller) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_controller) |
| 278 | assignment | 값을 대상에 대입합니다: _workspaceIdentity = "" |
| 279 | assignment | 값을 대상에 대입합니다: _mapCanvasScope = "" |
| 280 | assignment | 값을 대상에 대입합니다: _loadedSampleResult = null |
| 281 | assignment | 값을 대상에 대입합니다: _sampleCopyReference = null |
| 282 | assignment | 값을 대상에 대입합니다: _sampleDisplayFrame = null |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleDisplayPoints.Clear() |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateInspectionPreviewCache() |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetResultEditViewFilters() |
| 285 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Close() |
| 287 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = null |
| 289 | local-declaration | 지역 변수를 선언합니다: var identity = _snapshot.RecipeId + "&#124;" + _snapshot.RunId + "&#124;" + _snapshot.CoordinateSignature; |
| 289 | variable-initializer | 변수의 초기값을 지정합니다: identity = _snapshot.RecipeId + "&#124;" + _snapshot.RunId + "&#124;" + _snapshot.CoordinateSignature |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray() |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct() |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0) |
| 290 | local-declaration | 지역 변수를 선언합니다: var cells = _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray(); |
| 290 | variable-initializer | 변수의 초기값을 지정합니다: cells = _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray() |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Select(cell => cell.CellNo) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray() |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct() |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0) |
| 293 | local-declaration | 지역 변수를 선언합니다: var heads = _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray(); |
| 293 | variable-initializer | 변수의 초기값을 지정합니다: heads = _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray() |
| 295 | if | 조건에 따라 분기합니다: if (_workspaceIdentity != identity) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 298 | assignment | 값을 대상에 대입합니다: _workspaceIdentity = identity |
| 299 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 300 | assignment | 값을 대상에 대입합니다: _selectedHead = heads.FirstOrDefault() |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Clear() |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 302 | local-declaration | 지역 변수를 선언합니다: var firstHead = heads.FirstOrDefault(); |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: firstHead = heads.FirstOrDefault() |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Add(firstHead) |
| 303 | if | 조건에 따라 분기합니다: if (firstHead > 0) |
| 304 | assignment | 값을 대상에 대입합니다: _inspectionHeadSignature = null |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 306 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides.Clear() |
| 308 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty("") |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("") |
| 310 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(_selectedCell) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 310 | if | 조건에 따라 분기합니다: if (_selectedCell < 0 &#124;&#124; (_selectedCell > 0 && !cells.Contains(_selectedCell))) |
| 311 | assignment | 값을 대상에 대입합니다: _selectedHead = heads.FirstOrDefault() |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Contains(_selectedHead) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 311 | if | 조건에 따라 분기합니다: if (_selectedHead <= 0 &#124;&#124; !heads.Contains(_selectedHead)) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.RemoveWhere(head => !heads.Contains(head)) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Contains(head) |
| 314 | local-declaration | 지역 변수를 선언합니다: var allowAllCells = _inspectionFilterEnabled &#124;&#124; _inspectionMode == ResultEditMode; |
| 314 | variable-initializer | 변수의 초기값을 지정합니다: allowAllCells = _inspectionFilterEnabled &#124;&#124; _inspectionMode == ResultEditMode |
| 315 | if | 조건에 따라 분기합니다: if (_viewBasis == "CELL" && !allowAllCells && _selectedCell == 0) |
| 316 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 317 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 317 | local-declaration | 지역 변수를 선언합니다: var viewValues = _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells; |
| 317 | variable-initializer | 변수의 초기값을 지정합니다: viewValues = _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { 0 }.Concat(cells).ToArray() |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { 0 }.Concat(cells) |
| 319 | conditional-expression | 조건에 따라 결과식을 선택합니다: allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 320 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? _selectedHead : _selectedCell |
| 320 | local-declaration | 지역 변수를 선언합니다: var selectedViewNumber = _viewBasis == "HEAD" ? _selectedHead : _selectedCell; |
| 320 | variable-initializer | 변수의 초기값을 지정합니다: selectedViewNumber = _viewBasis == "HEAD" ? _selectedHead : _selectedCell |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", viewValues) |
| 321 | local-declaration | 지역 변수를 선언합니다: var signature = _viewBasis + "&#124;" + string.Join(",", viewValues); |
| 321 | variable-initializer | 변수의 초기값을 지정합니다: signature = _viewBasis + "&#124;" + string.Join(",", viewValues) |
| 322 | if | 조건에 따라 분기합니다: if (_viewChoiceSignature != signature) |
| 324 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = signature |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray() |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewValues.Select(number => new ViewChoice(_viewBasis, number)) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ViewChoice(_viewBasis, number) |
| 325 | local-declaration | 지역 변수를 선언합니다: var choices = viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray(); |
| 325 | variable-initializer | 변수의 초기값을 지정합니다: choices = viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray() |
| 326 | assignment | 값을 대상에 대입합니다: CellSelector.ItemsSource = choices |
| 327 | assignment | 값을 대상에 대입합니다: CellSelector.SelectedItem = choices.FirstOrDefault(choice => choice.Number == selectedViewNumber) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choices.FirstOrDefault(choice => choice.Number == selectedViewNumber) |
| 329 | else | 앞 조건이 거짓인 경로입니다: else |
| 329 | if | 조건에 따라 분기합니다: if (CellSelector.SelectedItem is not ViewChoice choice &#124;&#124; choice.Number != selectedViewNumber &#124;&#124; choice.Basis != _viewBasis) |
| 331 | assignment | 값을 대상에 대입합니다: CellSelector.SelectedItem = (CellSelector.ItemsSource as IEnumerable<ViewChoice>)? .FirstOrDefault(item => item.Number == selectedViewNumber && item.Basis == _viewBasis) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault(item => item.Number == selectedViewNumber && item.Basis == _viewBasis) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", heads) |
| 335 | local-declaration | 지역 변수를 선언합니다: var inspectionHeadSignature = string.Join(",", heads); |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: inspectionHeadSignature = string.Join(",", heads) |
| 336 | if | 조건에 따라 분기합니다: if (_inspectionHeadSignature != inspectionHeadSignature) |
| 338 | assignment | 값을 대상에 대입합니다: _inspectionHeadSignature = inspectionHeadSignature |
| 339 | assignment | 값을 대상에 대입합니다: InspectionHeadItems.ItemsSource = heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray() |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray() |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InspectionHeadChoice(head, _inspectionHeads.Contains(head)) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Contains(head) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionHeadSelectionText() |
| 344 | assignment | 값을 대상에 대입합니다: CellBasisMode.IsChecked = _viewBasis == "CELL" |
| 345 | assignment | 값을 대상에 대입합니다: HeadBasisMode.IsChecked = _viewBasis == "HEAD" |
| 346 | assignment | 값을 대상에 대입합니다: InspectionBasisMode.IsChecked = _inspectionFilterEnabled |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 350 | assignment | 값을 대상에 대입합니다: _updating = false |
| 350 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Refresh"]
 N0["L267 if"]
 M -->|포함| N0
 N1["L269 try"]
 M -->|포함| N1
 N2["L274 if"]
 N1 -->|포함| N2
 N3["L285 if"]
 N2 -->|포함| N3
 N4["L295 if"]
 N1 -->|포함| N4
 N5["L303 if"]
 N4 -->|포함| N5
 N6["L310 if"]
 N1 -->|포함| N6
 N7["L311 if"]
 N1 -->|포함| N7
 N8["L315 if"]
 N1 -->|포함| N8
 N9["L322 if"]
 N1 -->|포함| N9
 N10["L329 else"]
 N9 -->|포함| N10
 N11["L329 if"]
 N9 -->|포함| N11
 N12["L336 if"]
 N1 -->|포함| N12
 N13["L350 finally"]
 N1 -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellSelector_SelectionChanged` · L353–369

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:353–369](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L353-L369)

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
| 366 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:480 |
| 368 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 355 | if | 조건에 따라 분기합니다: if (_updating &#124;&#124; CellSelector.SelectedItem is not ViewChoice choice &#124;&#124; choice.Basis != _viewBasis) |
| 355 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 356 | if | 조건에 따라 분기합니다: if (_viewBasis == "HEAD") |
| 358 | if | 조건에 따라 분기합니다: if (choice.Number == _selectedHead) |
| 358 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 359 | assignment | 값을 대상에 대입합니다: _selectedHead = choice.Number |
| 361 | else | 앞 조건이 거짓인 경로입니다: else |
| 363 | if | 조건에 따라 분기합니다: if (choice.Number == _selectedCell) |
| 363 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 364 | assignment | 값을 대상에 대입합니다: _selectedCell = choice.Number |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 367 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CellSelector_SelectionChanged"]
 N0["L355 if"]
 M -->|포함| N0
 N1["L356 if"]
 M -->|포함| N1
 N2["L358 if"]
 N1 -->|포함| N2
 N3["L361 else"]
 N1 -->|포함| N3
 N4["L363 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GlassCellPreviewLabel_Click` · L371–379

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:371–379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L371-L379)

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
| 374 | _snapshot.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 376 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:480 |
| 378 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 373 | if | 조건에 따라 분기합니다: if (sender is not Button { Tag: int cellNo }) |
| 373 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Any(point => point.CellNo == cellNo) |
| 374 | if | 조건에 따라 분기합니다: if (cellNo <= 0 &#124;&#124; !_snapshot.Points.Any(point => point.CellNo == cellNo)) |
| 374 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 375 | assignment | 값을 대상에 대입합니다: _selectedCell = cellNo |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 377 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GlassCellPreviewLabel_Click"]
 N0["L373 if"]
 M -->|포함| N0
 N1["L374 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMap_CellRequested` · L381–390

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:381–390](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L381-L390)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMap_CellRequested(object?, int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| cellNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 383 | _snapshot.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 387 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:480 |
| 389 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Any(point => point.CellNo == cellNo) |
| 383 | if | 조건에 따라 분기합니다: if (!ResultMap.NavigateCellHeadersOnClick &#124;&#124; cellNo <= 0 &#124;&#124; !_snapshot.Points.Any(point => point.CellNo == cellNo)) |
| 383 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 384 | assignment | 값을 대상에 대입합니다: _viewBasis = "CELL" |
| 385 | assignment | 값을 대상에 대입합니다: _selectedCell = cellNo |
| 386 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = "" |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 388 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultMap_CellRequested"]
 N0["L383 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellBasisMode_Click` · L392–392

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:392–392](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L392-L392)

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
| 392 | SetViewBasis | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:437 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetViewBasis("CELL") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HeadBasisMode_Click` · L393–393

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:393–393](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L393-L393)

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
| 393 | SetViewBasis | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:437 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetViewBasis("HEAD") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionBasisMode_Click` · L394–406

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:394–406](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L394-L406)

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
| 399 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:420 |
| 403 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 403 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 403 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 403 | _snapshot.Points.Select(point => point.CellNo).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 403 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 405 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 396 | assignment | 값을 대상에 대입합니다: _inspectionFilterEnabled = InspectionBasisMode.IsChecked == true |
| 397 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |
| 400 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 402 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled && _viewBasis == "CELL" && _selectedCell == 0) |
| 403 | assignment | 값을 대상에 대입합니다: _selectedCell = _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) |
| 404 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = "" |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionBasisMode_Click"]
 N0["L397 if"]
 M -->|포함| N0
 N1["L402 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultEditOnlyNg` · L408–408

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:408–408](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L408-L408)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.ResultEditOnlyNg |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultEditLevel` · L409–410

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:409–410](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L409-L410)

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
| 409 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == ResultEditMode && ResultLevelBasisMode.IsChecked == true ? ResultLevelSelector.SelectedIndex : -1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasResultScopeFilter` · L411–411

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:411–411](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L411-L411)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.HasResultScopeFilter |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultEditViewFilter_Click` · L413–413

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:413–413](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L413-L413)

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
| 413 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:420 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultLevelSelector_SelectionChanged` · L415–418

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:415–418](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L415-L418)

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
| 417 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:420 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |
| 417 | if | 조건에 따라 분기합니다: if (ResultEditLevel >= 0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultLevelSelector_SelectionChanged"]
 N0["L417 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshResultEditViewFilters` · L420–426

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:420–426](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L420-L426)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:399–399](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L399-L399) | RefreshResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:413–413](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L413-L413) | RefreshResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:417–417](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L417-L417) | RefreshResultEditViewFilters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 424 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1289 |
| 425 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1261 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 422 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode) |
| 422 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 423 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.Visibility = ResultLevelBasisMode.IsChecked == true ? Visibility.Visible : Visibility.Collapsed |
| 423 | conditional-expression | 조건에 따라 결과식을 선택합니다: ResultLevelBasisMode.IsChecked == true ? Visibility.Visible : Visibility.Collapsed |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshResultEditViewFilters"]
 N0["L422 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetResultEditViewFilters` · L428–435

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:428–435](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L428-L435)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:285–285](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L285-L285) | ResetResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:462–462](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L462-L462) | ResetResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1172–1172](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1172-L1172) | ResetResultEditViewFilters | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 430 | assignment | 값을 대상에 대입합니다: _inspectionFilterEnabled = false |
| 431 | assignment | 값을 대상에 대입합니다: OnlyNgBasisMode.IsChecked = false |
| 432 | assignment | 값을 대상에 대입합니다: ResultLevelBasisMode.IsChecked = false |
| 433 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.SelectedIndex = 0 |
| 434 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.Visibility = Visibility.Collapsed |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetViewBasis` · L437–445

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:437–445](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L437-L445)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:392–392](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L392-L392) | SetViewBasis | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:393–393](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L393-L393) | SetViewBasis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 442 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:480 |
| 444 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 439 | if | 조건에 따라 분기합니다: if (_viewBasis == basis) |
| 439 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 440 | assignment | 값을 대상에 대입합니다: _viewBasis = basis |
| 441 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = "" |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 443 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetViewBasis"]
 N0["L439 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionModeSelector_SelectionChanged` · L447–475

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:447–475](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L447-L475)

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
| 453 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 454 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 462 | ResetResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:428 |
| 468 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:547 |
| 469 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |
| 470 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1261 |
| 473 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:547 |
| 474 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:534 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 449 | if | 조건에 따라 분기합니다: if (InspectionModeSelector.SelectedItem is not string mode) |
| 449 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 450 | local-declaration | 지역 변수를 선언합니다: var previousMode = _inspectionMode; |
| 450 | variable-initializer | 변수의 초기값을 지정합니다: previousMode = _inspectionMode |
| 451 | if | 조건에 따라 분기합니다: if (previousMode != mode) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 455 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 457 | assignment | 값을 대상에 대입합니다: _inspectionMode = mode |
| 458 | if | 조건에 따라 분기합니다: if (previousMode != mode && mode == "FINE") |
| 459 | assignment | 값을 대상에 대입합니다: FlyingMethod.IsChecked = true |
| 460 | if | 조건에 따라 분기합니다: if (mode == ResultEditMode &#124;&#124; previousMode == ResultEditMode) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetResultEditViewFilters() |
| 463 | if | 조건에 따라 분기합니다: if (mode == ResultEditMode) |
| 465 | assignment | 값을 대상에 대입합니다: _viewBasis = "CELL" |
| 466 | assignment | 값을 대상에 대입합니다: _selectedCell = 0 |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 471 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionModeSelector_SelectionChanged"]
 N0["L449 if"]
 M -->|포함| N0
 N1["L451 if"]
 M -->|포함| N1
 N2["L458 if"]
 M -->|포함| N2
 N3["L460 if"]
 M -->|포함| N3
 N4["L463 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UsesModeDefinedInspectionTargets` · L477–478

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:477–478](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L477-L478)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:537–537](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L537-L537) | UsesModeDefinedInspectionTargets | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearTransientMapSelection` · L480–486

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:480–486](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L480-L486)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L366-L366) | ClearTransientMapSelection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:376–376](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L376-L376) | ClearTransientMapSelection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L387-L387) | ClearTransientMapSelection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:442–442](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L442-L442) | ClearTransientMapSelection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 485 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 484 | if | 조건에 따라 분기합니다: if (_inspectionMode is not ("SELECT SHOT" or "SELECT LINE")) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ClearTransientMapSelection"]
 N0["L484 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionHeadToggle_Click` · L488–495

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:488–495](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L488-L495)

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
| 491 | _inspectionHeads.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 492 | _inspectionHeads.Remove | resolved | bool System.Collections.Generic.HashSet<int>.Remove(int) |
| 493 | UpdateInspectionHeadSelectionText | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:497 |
| 494 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:534 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 490 | if | 조건에 따라 분기합니다: if (sender is not ToggleButton { Tag: int head } toggle) |
| 490 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Add(head) |
| 491 | if | 조건에 따라 분기합니다: if (toggle.IsChecked == true) |
| 492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Remove(head) |
| 492 | else | 앞 조건이 거짓인 경로입니다: else |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionHeadSelectionText() |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionHeadToggle_Click"]
 N0["L490 if"]
 M -->|포함| N0
 N1["L491 if"]
 M -->|포함| N1
 N2["L492 else"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateInspectionHeadSelectionText` · L497–507

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:497–507](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L497-L507)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L342-L342) | UpdateInspectionHeadSelectionText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:493–493](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L493-L493) | UpdateInspectionHeadSelectionText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 500 | _inspectionHeads.Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 500 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 504 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 504 | heads.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 499 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 499 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().ToArray() |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 500 | local-declaration | 지역 변수를 선언합니다: var heads = _inspectionHeads.Order().ToArray(); |
| 500 | variable-initializer | 변수의 초기값을 지정합니다: heads = _inspectionHeads.Order().ToArray() |
| 501 | assignment | 값을 대상에 대입합니다: InspectionHeadSelectionText.Text = heads.Length switch { 0 => "선택 없음", <= 3 => string.Join(", ", heads.Select(head => $"H{head:00}")), _ => $"H{heads[0]:00} 외 {heads.Length - 1}" } |
| 501 | switch-expression | 값별 결과식을 선택합니다: heads.Length switch { 0 => "선택 없음", <= 3 => string.Join(", ", heads.Select(head => $"H{head:00}")), _ => $"H{heads[0]:00} 외 {heads.Length - 1}" } |
| 504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", heads.Select(head => $"H{head:00}")) |
| 504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(head => $"H{head:00}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateInspectionHeadSelectionText"]
 N0["L499 if"]
 M -->|포함| N0
 N1["L501 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RoughScope_Click` · L509–513

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:509–513](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L509-L513)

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
| 511 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:547 |
| 512 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:534 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionOption_Click` · L515–515

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:515–515](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L515-L515)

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
| 515 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:534 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeamSelector_SelectionChanged` · L516–516

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:516–516](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L516-L516)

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
| 516 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:534 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectionScope_Click` · L518–532

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:518–532](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L518-L532)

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
| 523 | nameof | unresolved | None |
| 524 | nameof | unresolved | None |
| 529 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 531 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 520 | if | 조건에 따라 분기합니다: if (sender is not RadioButton button) |
| 520 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 521 | local-declaration | 지역 변수를 선언합니다: var scope = button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" }; |
| 521 | switch-expression | 값별 결과식을 선택합니다: button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" } |
| 521 | variable-initializer | 변수의 초기값을 지정합니다: scope = button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" } |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(SelectionGlassScope) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(SelectionHeadScope) |
| 527 | if | 조건에 따라 분기합니다: if (_selectionScope == scope) |
| 527 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 528 | assignment | 값을 대상에 대입합니다: _selectionScope = scope |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 530 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectionScope_Click"]
 N0["L520 if"]
 M -->|포함| N0
 N1["L521 switch-expression"]
 M -->|포함| N1
 N2["L527 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshInspectionView` · L534–545

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:534–545](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L534-L545)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:474–474](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L474-L474) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:494–494](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L494-L494) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:512–512](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L512-L512) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:515–515](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L515-L515) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:516–516](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L516-L516) | RefreshInspectionView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 537 | UsesModeDefinedInspectionTargets | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.UsesModeDefinedInspectionTargets(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:477 |
| 541 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 544 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 536 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; _updating) |
| 536 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UsesModeDefinedInspectionTargets(_inspectionMode) |
| 537 | if | 조건에 따라 분기합니다: if (UsesModeDefinedInspectionTargets(_inspectionMode)) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 542 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshInspectionView"]
 N0["L536 if"]
 M -->|포함| N0
 N1["L537 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateInspectionOptions` · L547–567

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:547–567](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L547-L567)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L143-L143) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:347–347](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L347-L347) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:468–468](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L468-L468) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:473–473](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L473-L473) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:511–511](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L511-L511) | UpdateInspectionOptions | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 549 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 549 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 550 | local-declaration | 지역 변수를 선언합니다: var pointOnly = _inspectionMode is "ROUGH" or "SELECT SHOT"; |
| 550 | variable-initializer | 변수의 초기값을 지정합니다: pointOnly = _inspectionMode is "ROUGH" or "SELECT SHOT" |
| 551 | local-declaration | 지역 변수를 선언합니다: var flyingOnly = _inspectionMode == "SELECT LINE"; |
| 551 | variable-initializer | 변수의 초기값을 지정합니다: flyingOnly = _inspectionMode == "SELECT LINE" |
| 552 | assignment | 값을 대상에 대입합니다: PtoPMethod.IsEnabled = !flyingOnly |
| 553 | assignment | 값을 대상에 대입합니다: FlyingMethod.IsEnabled = !pointOnly |
| 554 | assignment | 값을 대상에 대입합니다: PtoPMethod.IsChecked = true |
| 554 | if | 조건에 따라 분기합니다: if (pointOnly) |
| 555 | assignment | 값을 대상에 대입합니다: FlyingMethod.IsChecked = true |
| 555 | if | 조건에 따라 분기합니다: if (flyingOnly) |
| 556 | assignment | 값을 대상에 대입합니다: RoughOptionsPanel.Visibility = _inspectionMode == "ROUGH" ? Visibility.Visible : Visibility.Collapsed |
| 556 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == "ROUGH" ? Visibility.Visible : Visibility.Collapsed |
| 557 | assignment | 값을 대상에 대입합니다: FineOptionsPanel.Visibility = _inspectionMode == "FINE" ? Visibility.Visible : Visibility.Collapsed |
| 557 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == "FINE" ? Visibility.Visible : Visibility.Collapsed |
| 558 | assignment | 값을 대상에 대입합니다: SelectionOptionsPanel.Visibility = _inspectionMode is "SELECT SHOT" or "SELECT LINE" ? Visibility.Visible : Visibility.Collapsed |
| 558 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode is "SELECT SHOT" or "SELECT LINE" ? Visibility.Visible : Visibility.Collapsed |
| 561 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 561 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 562 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 562 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 563 | assignment | 값을 대상에 대입합니다: ResultEditDetailsPanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 563 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 564 | assignment | 값을 대상에 대입합니다: ResultEditCopyReferencePanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 564 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 565 | assignment | 값을 대상에 대입합니다: InspectionMethodPanel.Visibility = editing ? Visibility.Collapsed : Visibility.Visible |
| 565 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Collapsed : Visibility.Visible |
| 566 | assignment | 값을 대상에 대입합니다: ResultEditViewFilters.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 566 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateInspectionOptions"]
 N0["L549 if"]
 M -->|포함| N0
 N1["L554 if"]
 M -->|포함| N1
 N2["L555 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMap_SelectionRequested` · L569–594

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:569–594](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L569-L594)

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
| 573 | TryBlockFineSelectionChange | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryBlockFineSelectionChange(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:694 |
| 574 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 574 | TryChangeRoughRepresentative | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryChangeRoughRepresentative(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:719 |
| 577 | ApplyScopedSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScopedSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:601 |
| 580 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 582 | _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 582 | _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 582 | _renderedResultPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 586 | resultKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 587 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 587 | _selected.Remove | resolved | bool System.Collections.Generic.HashSet<string>.Remove(string) |
| 588 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 591 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 592 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |
| 593 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1261 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 571 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider?.IsSampleReviewActive == true) |
| 571 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 572 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode && _sampleResultPending) |
| 572 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryBlockFineSelectionChange(e) |
| 573 | if | 조건에 따라 분기합니다: if (TryBlockFineSelectionChange(e)) |
| 573 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(sender, ResultMap) |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryChangeRoughRepresentative(e) |
| 574 | if | 조건에 따라 분기합니다: if (ReferenceEquals(sender, ResultMap) && TryChangeRoughRepresentative(e)) |
| 574 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 575 | if | 조건에 따라 분기합니다: if (_inspectionMode is "SELECT SHOT" or "SELECT LINE") |
| 577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScopedSelection(e) |
| 578 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 580 | if | 조건에 따라 분기합니다: if (!e.Additive) |
| 581 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null |
| 581 | local-declaration | 지역 변수를 선언합니다: var resultKeys = _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null; |
| 581 | variable-initializer | 변수의 초기값을 지정합니다: resultKeys = _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key) |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsDirectlyInspectedResultShot) |
| 584 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in e.Keys) |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: resultKeys.Contains(key) |
| 586 | continue | 다음 반복으로 진행합니다: continue; |
| 586 | if | 조건에 따라 분기합니다: if (resultKeys is not null && !resultKeys.Contains(key)) |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(key) |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Remove(key) |
| 587 | if | 조건에 따라 분기합니다: if (e.Toggle && !_selected.Add(key)) |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(key) |
| 588 | else | 앞 조건이 거짓인 경로입니다: else |
| 588 | if | 조건에 따라 분기합니다: if (!e.Toggle) |
| 590 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 590 | if | 조건에 따라 분기합니다: if (e.ClearFocus) |
| 591 | assignment | 값을 대상에 대입합니다: _focusKey = e.FocusKey |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(e.FocusKey) |
| 591 | else | 앞 조건이 거짓인 경로입니다: else |
| 591 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(e.FocusKey)) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 593 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultMap_SelectionRequested"]
 N0["L571 if"]
 M -->|포함| N0
 N1["L572 if"]
 M -->|포함| N1
 N2["L573 if"]
 M -->|포함| N2
 N3["L574 if"]
 M -->|포함| N3
 N4["L575 if"]
 M -->|포함| N4
 N5["L580 if"]
 M -->|포함| N5
 N6["L584 foreach"]
 M -->|포함| N6
 N7["L586 if"]
 N6 -->|포함| N7
 N8["L587 if"]
 N6 -->|포함| N8
 N9["L588 else"]
 N8 -->|포함| N9
 N10["L588 if"]
 N8 -->|포함| N10
 N11["L590 if"]
 M -->|포함| N11
 N12["L591 else"]
 N11 -->|포함| N12
 N13["L591 if"]
 N11 -->|포함| N13
 N14["L593 if"]
 M -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleReviewResultsChanged` · L596–599

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:596–599](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L596-L599)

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
| 598 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1289 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |
| 598 | if | 조건에 따라 분기합니다: if (IsVisible) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleReviewResultsChanged"]
 N0["L598 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyScopedSelection` · L601–613

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:601–613](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L601-L613)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:577–577](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L577-L577) | ApplyScopedSelection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 603 | ExpandScopedSelectionKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ExpandScopedSelectionKeys(System.Collections.Generic.IReadOnlyList<string>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:615 |
| 604 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 605 | expanded.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 606 | _selected.ExceptWith | resolved | void System.Collections.Generic.HashSet<string>.ExceptWith(System.Collections.Generic.IEnumerable<string>) |
| 608 | _selected.UnionWith | resolved | void System.Collections.Generic.HashSet<string>.UnionWith(System.Collections.Generic.IEnumerable<string>) |
| 611 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 612 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandScopedSelectionKeys(e.Keys) |
| 603 | local-declaration | 지역 변수를 선언합니다: var expanded = ExpandScopedSelectionKeys(e.Keys); |
| 603 | variable-initializer | 변수의 초기값을 지정합니다: expanded = ExpandScopedSelectionKeys(e.Keys) |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 604 | if | 조건에 따라 분기합니다: if (!e.Additive) |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: expanded.All(_selected.Contains) |
| 605 | if | 조건에 따라 분기합니다: if (e.Toggle && expanded.Count > 0 && expanded.All(_selected.Contains)) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.ExceptWith(expanded) |
| 607 | else | 앞 조건이 거짓인 경로입니다: else |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.UnionWith(expanded) |
| 610 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 610 | if | 조건에 따라 분기합니다: if (e.ClearFocus) |
| 611 | assignment | 값을 대상에 대입합니다: _focusKey = e.FocusKey |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(e.FocusKey) |
| 611 | else | 앞 조건이 거짓인 경로입니다: else |
| 611 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(e.FocusKey)) |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyScopedSelection"]
 N0["L604 if"]
 M -->|포함| N0
 N1["L605 if"]
 M -->|포함| N1
 N2["L607 else"]
 N1 -->|포함| N2
 N3["L610 if"]
 M -->|포함| N3
 N4["L611 else"]
 N3 -->|포함| N4
 N5["L611 if"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExpandScopedSelectionKeys` · L615–674

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:615–674](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L615-L674)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:603–603](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L603-L603) | ExpandScopedSelectionKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 617 | requestedKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 618 | _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 618 | _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 618 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 619 | IsInspectionCandidate | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsInspectionCandidate(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:985 |
| 622 | candidates.Where(point => requested.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 622 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 622 | requested.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 623 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 625 | BuildCellModelIdentities | resolved | System.Collections.Generic.Dictionary<int, string> Drilling.UI.Views.CManualInspectionSampleView.BuildCellModelIdentities(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:676 |
| 629 | anchors.Select(point => point.Key) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 629 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 633 | anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<(string? Model, int Row, int Column, int BeamNo)>.ToHashSet<(string? Model, int Row, int Column, int BeamNo)>() |
| 633 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (string? Model, int Row, int Column, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (string? Model, int Row, int Column, int BeamNo)>) |
| 634 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 635 | candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 635 | candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 635 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 635 | locations.Contains | resolved | bool System.Collections.Generic.HashSet<(string? Model, int Row, int Column, int BeamNo)>.Contains((string? Model, int Row, int Column, int BeamNo)) |
| 636 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 640 | anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>.ToHashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>() |
| 640 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int Column, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int Column, int BeamNo)>) |
| 641 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 642 | candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 642 | candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 642 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 642 | headLocations.Contains | resolved | bool System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>.Contains((int HeadNo, string? Model, int Row, int Column, int BeamNo)) |
| 643 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 649 | anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int CellNo, int Row, int BeamNo)>.ToHashSet<(int CellNo, int Row, int BeamNo)>() |
| 649 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int Row, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int Row, int BeamNo)>) |
| 650 | candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 650 | candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 650 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 650 | cellLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int Row, int BeamNo)>.Contains((int CellNo, int Row, int BeamNo)) |
| 655 | anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int BeamNo)>.ToHashSet<(int HeadNo, string? Model, int Row, int BeamNo)>() |
| 655 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int BeamNo)>) |
| 656 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 657 | candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 657 | candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 657 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 657 | headLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int BeamNo)>.Contains((int HeadNo, string? Model, int Row, int BeamNo)) |
| 658 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 662 | anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 662 | anchors.Select(point => point.DesignYmm).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.Order<double>() |
| 662 | anchors.Select(point => point.DesignYmm).Distinct | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Distinct<double>() |
| 662 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double>) |
| 671 | anchors.Select(point => point.BeamNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 671 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 672 | candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 672 | candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 672 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 672 | selectedBeams.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 672 | IsSelectedGlassLine | resolved | bool IsSelectedGlassLine(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:663 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 617 | local-declaration | 지역 변수를 선언합니다: var requested = requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 617 | variable-initializer | 변수의 초기값을 지정합니다: requested = requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 618 | local-declaration | 지역 변수를 선언합니다: var candidates = _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 618 | variable-initializer | 변수의 초기값을 지정합니다: candidates = _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsInspectionCandidate(point) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => requested.Contains(point.Key)).ToArray() |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => requested.Contains(point.Key)) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.Contains(point.Key) |
| 622 | local-declaration | 지역 변수를 선언합니다: var anchors = candidates.Where(point => requested.Contains(point.Key)).ToArray(); |
| 622 | variable-initializer | 변수의 초기값을 지정합니다: anchors = candidates.Where(point => requested.Contains(point.Key)).ToArray() |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 623 | if | 조건에 따라 분기합니다: if (anchors.Length == 0) |
| 623 | return | 호출자에게 값 또는 제어를 반환합니다: return new(StringComparer.OrdinalIgnoreCase); |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCellModelIdentities(candidates) |
| 625 | local-declaration | 지역 변수를 선언합니다: var models = BuildCellModelIdentities(candidates); |
| 625 | variable-initializer | 변수의 초기값을 지정합니다: models = BuildCellModelIdentities(candidates) |
| 626 | if | 조건에 따라 분기합니다: if (_inspectionMode == "SELECT SHOT") |
| 628 | if | 조건에 따라 분기합니다: if (_selectionScope == "CELL") |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.Key) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 629 | return | 호출자에게 값 또는 제어를 반환합니다: return anchors.Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 631 | if | 조건에 따라 분기합니다: if (_selectionScope == "GLASS") |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 633 | local-declaration | 지역 변수를 선언합니다: var locations = anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet(); |
| 633 | variable-initializer | 변수의 초기값을 지정합니다: locations = anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key) |
| 635 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 640 | local-declaration | 지역 변수를 선언합니다: var headLocations = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet(); |
| 640 | variable-initializer | 변수의 초기값을 지정합니다: headLocations = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key) |
| 642 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 647 | if | 조건에 따라 분기합니다: if (_selectionScope == "CELL") |
| 649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet() |
| 649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)) |
| 649 | local-declaration | 지역 변수를 선언합니다: var cellLines = anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet(); |
| 649 | variable-initializer | 변수의 초기값을 지정합니다: cellLines = anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet() |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellLines.Contains((point.CellNo, point.Row, point.BeamNo)) |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key) |
| 650 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 653 | if | 조건에 따라 분기합니다: if (_selectionScope == "HEAD") |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet() |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)) |
| 655 | local-declaration | 지역 변수를 선언합니다: var headLines = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet(); |
| 655 | variable-initializer | 변수의 초기값을 지정합니다: headLines = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet() |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) |
| 657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)) |
| 657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key) |
| 657 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray() |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct().Order() |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct() |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm) |
| 662 | local-declaration | 지역 변수를 선언합니다: var glassLineYs = anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray(); |
| 662 | variable-initializer | 변수의 초기값을 지정합니다: glassLineYs = anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray() |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.BeamNo).ToHashSet() |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.BeamNo) |
| 671 | local-declaration | 지역 변수를 선언합니다: var selectedBeams = anchors.Select(point => point.BeamNo).ToHashSet(); |
| 671 | variable-initializer | 변수의 초기값을 지정합니다: selectedBeams = anchors.Select(point => point.BeamNo).ToHashSet() |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedBeams.Contains(point.BeamNo) |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSelectedGlassLine(point.DesignYmm) |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key) |
| 672 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExpandScopedSelectionKeys"]
 N0["L623 if"]
 M -->|포함| N0
 N1["L626 if"]
 M -->|포함| N1
 N2["L628 if"]
 N1 -->|포함| N2
 N3["L631 if"]
 N1 -->|포함| N3
 N4["L647 if"]
 M -->|포함| N4
 N5["L653 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsSelectedGlassLine` · L663–670

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:663–670](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L663-L670)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:672–672](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L672-L672) | IsSelectedGlassLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 665 | Array.BinarySearch | resolved | int System.Array.BinarySearch<double>(double[], double) |
| 668 | Math.Abs | resolved | double System.Math.Abs(double) |
| 669 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.BinarySearch(glassLineYs, designY) |
| 665 | local-declaration | 지역 변수를 선언합니다: var index = Array.BinarySearch(glassLineYs, designY); |
| 665 | variable-initializer | 변수의 초기값을 지정합니다: index = Array.BinarySearch(glassLineYs, designY) |
| 666 | if | 조건에 따라 분기합니다: if (index >= 0) |
| 666 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 667 | assignment | 값을 대상에 대입합니다: index = ~index |
| 668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(glassLineYs[index] - designY) |
| 668 | return | 호출자에게 값 또는 제어를 반환합니다: return index < glassLineYs.Length && Math.Abs(glassLineYs[index] - designY) <= GlassLineToleranceMm &#124;&#124; index > 0 && Math.Abs(glassLineYs[index - 1] - designY) <= GlassLineToleranceMm; |
| 669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(glassLineYs[index - 1] - designY) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsSelectedGlassLine"]
 N0["L666 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCellModelIdentities` · L676–692

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:676–692](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L676-L692)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:625–625](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L625-L625) | BuildCellModelIdentities | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 679 | _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary | resolved | System.Collections.Generic.Dictionary<int, string> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, int, string>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, string>) |
| 679 | _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.GroupBy<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 679 | _snapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 682 | group.First | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.First<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 683 | new Dictionary<int, string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary(System.Collections.Generic.IDictionary<int, string>) |
| 684 | points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 686 | result.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<int, string>.ContainsKey(int) |
| 687 | cell.Max | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Max<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 688 | cell.Max | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Max<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}") |
| 679 | local-declaration | 지역 변수를 선언합니다: var explicitModels = _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}"); |
| 679 | variable-initializer | 변수의 초기값을 지정합니다: explicitModels = _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}") |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, string>(explicitModels) |
| 683 | local-declaration | 지역 변수를 선언합니다: var result = new Dictionary<int, string>(explicitModels); |
| 683 | variable-initializer | 변수의 초기값을 지정합니다: result = new Dictionary<int, string>(explicitModels) |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => point.CellNo) |
| 684 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in points.GroupBy(point => point.CellNo)) |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.ContainsKey(cell.Key) |
| 686 | continue | 다음 반복으로 진행합니다: continue; |
| 686 | if | 조건에 따라 분기합니다: if (result.ContainsKey(cell.Key)) |
| 687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.Max(point => point.Row) |
| 687 | local-declaration | 지역 변수를 선언합니다: var rows = cell.Max(point => point.Row) + 1; |
| 687 | variable-initializer | 변수의 초기값을 지정합니다: rows = cell.Max(point => point.Row) + 1 |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.Max(point => point.Column) |
| 688 | local-declaration | 지역 변수를 선언합니다: var columns = cell.Max(point => point.Column) + 1; |
| 688 | variable-initializer | 변수의 초기값을 지정합니다: columns = cell.Max(point => point.Column) + 1 |
| 689 | assignment | 값을 대상에 대입합니다: result[cell.Key] = $"GRID:{rows}x{columns}" |
| 691 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCellModelIdentities"]
 N0["L684 foreach"]
 M -->|포함| N0
 N1["L686 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryBlockFineSelectionChange` · L694–717

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:694–717](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L694-L717)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:573–573](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L573-L573) | TryBlockFineSelectionChange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 699 | e.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 700 | _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 700 | _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 700 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 700 | requestedKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 706 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:851 |
| 707 | candidates.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 707 | fineTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 708 | candidates.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 708 | fineTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 712 | FineSelectionBlockedNotice | resolved · 동적 구현 선택 가능 | void System.Action<string, string>.Invoke(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 696 | if | 조건에 따라 분기합니다: if (_inspectionMode != "FINE" &#124;&#124; e.Keys.Count == 0) |
| 697 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 699 | local-declaration | 지역 변수를 선언합니다: var requestedKeys = e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 699 | variable-initializer | 변수의 초기값을 지정합니다: requestedKeys = e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedKeys.Contains(point.Key) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 700 | local-declaration | 지역 변수를 선언합니다: var candidates = _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 700 | variable-initializer | 변수의 초기값을 지정합니다: candidates = _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 703 | if | 조건에 따라 분기합니다: if (candidates.Length == 0) |
| 704 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 706 | local-declaration | 지역 변수를 선언합니다: var fineTargets = GetInspectionProjection().TargetKeys; |
| 706 | variable-initializer | 변수의 초기값을 지정합니다: fineTargets = GetInspectionProjection().TargetKeys |
| 707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Count(candidate => !fineTargets.Contains(candidate.Key)) |
| 707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fineTargets.Contains(candidate.Key) |
| 707 | local-declaration | 지역 변수를 선언합니다: var additions = candidates.Count(candidate => !fineTargets.Contains(candidate.Key)); |
| 707 | variable-initializer | 변수의 초기값을 지정합니다: additions = candidates.Count(candidate => !fineTargets.Contains(candidate.Key)) |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Count(candidate => fineTargets.Contains(candidate.Key)) |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fineTargets.Contains(candidate.Key) |
| 708 | conditional-expression | 조건에 따라 결과식을 선택합니다: e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0 |
| 708 | local-declaration | 지역 변수를 선언합니다: var removals = e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0; |
| 708 | variable-initializer | 변수의 초기값을 지정합니다: removals = e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0 |
| 709 | if | 조건에 따라 분기합니다: if (additions == 0 && removals == 0) |
| 710 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FineSelectionBlockedNotice( "FINE 검사 대상 변경 불가", "FINE MODE에서는 검사 대상 SHOT을 추가하거나 해제할 수 없습니다.\n\n" + "검사 대상을 직접 변경하려면 MODE를 SELECT SHOT 또는 SELECT LINE으로 변경해 주세요.") |
| 716 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryBlockFineSelectionChange"]
 N0["L696 if"]
 M -->|포함| N0
 N1["L703 if"]
 M -->|포함| N1
 N2["L709 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryChangeRoughRepresentative` · L719–751

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:719–751](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L719-L751)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:574–574](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L574-L574) | TryChangeRoughRepresentative | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 724 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 725 | point.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 728 | _inspectionPreview.SelectableShots.FirstOrDefault | resolved | Drilling.UI.Views.CSampleInspectionTarget? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.FirstOrDefault<Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, bool>) |
| 729 | PreviewTargetMatchesPoint | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.PreviewTargetMatchesPoint(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:961 |
| 734 | _inspectionPreview.Targets.FirstOrDefault | resolved | Drilling.UI.Views.CSampleInspectionTarget? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.FirstOrDefault<Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, bool>) |
| 736 | SamePreviewTarget | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.SamePreviewTarget(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CSampleInspectionTarget) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:967 |
| 742 | RoughReferenceConfirmation | resolved · 동적 구현 선택 가능 | bool System.Func<string, string, bool>.Invoke(string, string) |
| 747 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 749 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 721 | if | 조건에 따라 분기합니다: if (_inspectionMode != "ROUGH" &#124;&#124; e.Keys.Count != 1 &#124;&#124; e.Additive &#124;&#124; e.Toggle) |
| 722 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)) |
| 724 | local-declaration | 지역 변수를 선언합니다: var requestedPoint = _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)); |
| 724 | variable-initializer | 변수의 초기값을 지정합니다: requestedPoint = _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)) |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase) |
| 726 | if | 조건에 따라 분기합니다: if (requestedPoint is null) |
| 727 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)) |
| 728 | local-declaration | 지역 변수를 선언합니다: var candidate = _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)); |
| 728 | variable-initializer | 변수의 초기값을 지정합니다: candidate = _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)) |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PreviewTargetMatchesPoint(shot, requestedPoint) |
| 730 | if | 조건에 따라 분기합니다: if (candidate is null) |
| 731 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 733 | local-declaration | 지역 변수를 선언합니다: var headCellScope = RoughHeadCellScope.IsChecked == true; |
| 733 | variable-initializer | 변수의 초기값을 지정합니다: headCellScope = RoughHeadCellScope.IsChecked == true |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)) |
| 734 | local-declaration | 지역 변수를 선언합니다: var current = _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)); |
| 734 | variable-initializer | 변수의 초기값을 지정합니다: current = _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamePreviewTarget(current, candidate) |
| 736 | if | 조건에 따라 분기합니다: if (current is null &#124;&#124; SamePreviewTarget(current, candidate)) |
| 737 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 739 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00} {current.Sho |
| 739 | local-declaration | 지역 변수를 선언합니다: var message = headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00 |
| 739 | variable-initializer | 변수의 초기값을 지정합니다: message = headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00} {c |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoughReferenceConfirmation("ROUGH 기준 SHOT 변경", message) |
| 742 | if | 조건에 따라 분기합니다: if (!RoughReferenceConfirmation("ROUGH 기준 SHOT 변경", message)) |
| 743 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 745 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? "HEAD_CELL" : "HEAD" |
| 745 | local-declaration | 지역 변수를 선언합니다: var scope = headCellScope ? "HEAD_CELL" : "HEAD"; |
| 745 | variable-initializer | 변수의 초기값을 지정합니다: scope = headCellScope ? "HEAD_CELL" : "HEAD" |
| 746 | assignment | 값을 대상에 대입합니다: _roughRepresentativeOverrides[(scope, candidate.HeadNo, headCellScope ? candidate.CellNo : 0)] = candidate.ShotKey |
| 746 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? candidate.CellNo : 0 |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 748 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 750 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryChangeRoughRepresentative"]
 N0["L721 if"]
 M -->|포함| N0
 N1["L726 if"]
 M -->|포함| N1
 N2["L730 if"]
 M -->|포함| N2
 N3["L736 if"]
 M -->|포함| N3
 N4["L742 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMapMode_Click` · L753–753

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:753–753](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L753-L753)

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
| 753 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:764 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultDispersionMode_Click` · L754–754

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:754–754](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L754-L754)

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
| 754 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:764 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 754 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetMapMode_Click` · L755–755

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:755–755](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L755-L755)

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
| 755 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:772 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetDispersionMode_Click` · L756–756

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:756–756](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L756-L756)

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
| 756 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:772 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetCollapse_Click` · L757–757

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:757–757](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L757-L757)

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
| 757 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:780 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetExpand_Click` · L758–758

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:758–758](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L758-L758)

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
| 758 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:780 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultScatterAxisApply_Click` · L759–760

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:759–760](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L759-L760)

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
| 759 | ApplyScatterAxis | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScatterAxis( ResultScatter, ResultScatterMinInput, ResultScatterMaxInput, ResultScatterUnitInput) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetScatterAxisApply_Click` · L761–762

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:761–762](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L761-L762)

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
| 761 | ApplyScatterAxis | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScatterAxis( OffsetScatter, OffsetScatterMinInput, OffsetScatterMaxInput, OffsetScatterUnitInput) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetResultMode` · L764–770

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:764–770](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L764-L770)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L82-L82) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:753–753](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L753-L753) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:754–754](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L754-L754) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1178–1178](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1178-L1178) | SetResultMode | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 768 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:788 |
| 769 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1289 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 766 | if | 조건에 따라 분기합니다: if (_resultDispersion == dispersion) |
| 766 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 767 | assignment | 값을 대상에 대입합니다: _resultDispersion = dispersion |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |
| 769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetResultMode"]
 N0["L766 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOffsetMode` · L772–778

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:772–778](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L772-L778)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L151-L151) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:222–222](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L222-L222) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:755–755](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L755-L755) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:756–756](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L756-L756) | SetOffsetMode | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 776 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:788 |
| 777 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 774 | if | 조건에 따라 분기합니다: if (_offsetDispersion == dispersion) |
| 774 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 775 | assignment | 값을 대상에 대입합니다: _offsetDispersion = dispersion |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetOffsetMode"]
 N0["L774 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOffsetCollapsed` · L780–786

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:780–786](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L780-L786)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L150-L150) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L221-L221) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:757–757](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L757-L757) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:758–758](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L758-L758) | SetOffsetCollapsed | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 784 | UpdateOffsetCollapse | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:809 |
| 785 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 782 | if | 조건에 따라 분기합니다: if (_offsetCollapsed == collapsed) |
| 782 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 783 | assignment | 값을 대상에 대입합니다: _offsetCollapsed = collapsed |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateOffsetCollapse() |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 785 | if | 조건에 따라 분기합니다: if (!collapsed) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetOffsetCollapsed"]
 N0["L782 if"]
 M -->|포함| N0
 N1["L785 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateViewModes` · L788–807

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:788–807](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L788-L807)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L175-L175) | UpdateViewModes | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:768–768](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L768-L768) | UpdateViewModes | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:776–776](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L776-L776) | UpdateViewModes | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 791 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:839 |
| 805 | UpdateOffsetCollapse | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:809 |
| 806 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1597 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 790 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 790 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 792 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.Visibility = _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 792 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 793 | assignment | 값을 대상에 대입합니다: ResultScatter.Visibility = _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 793 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 794 | assignment | 값을 대상에 대입합니다: OffsetMapScrollViewer.Visibility = _offsetDispersion ? Visibility.Collapsed : Visibility.Visible |
| 794 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Collapsed : Visibility.Visible |
| 795 | assignment | 값을 대상에 대입합니다: OffsetScatter.Visibility = _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 795 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 796 | assignment | 값을 대상에 대입합니다: ResultMapMode.IsChecked = !_resultDispersion |
| 797 | assignment | 값을 대상에 대입합니다: ResultDispersionMode.IsChecked = _resultDispersion |
| 798 | assignment | 값을 대상에 대입합니다: OffsetMapMode.IsChecked = !_offsetDispersion |
| 799 | assignment | 값을 대상에 대입합니다: OffsetDispersionMode.IsChecked = _offsetDispersion |
| 800 | assignment | 값을 대상에 대입합니다: ResultMapHeaderInfo.Visibility = _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 800 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 801 | assignment | 값을 대상에 대입합니다: ResultScatterAxisPanel.Visibility = _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 801 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 802 | assignment | 값을 대상에 대입합니다: ResultSummaryText.Visibility = Visibility.Visible |
| 803 | assignment | 값을 대상에 대입합니다: OffsetSummaryText.Visibility = Visibility.Visible |
| 804 | assignment | 값을 대상에 대입합니다: OffsetScatterAxisPanel.Visibility = _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 804 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateOffsetCollapse() |
| 806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateViewModes"]
 N0["L790 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateOffsetCollapse` · L809–814

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:809–814](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L809-L814)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L144-L144) | UpdateOffsetCollapse | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:784–784](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L784-L784) | UpdateOffsetCollapse | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:805–805](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L805-L805) | UpdateOffsetCollapse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 812 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:839 |
| 813 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1597 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 811 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 811 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 813 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateOffsetCollapse"]
 N0["L811 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetScopedPoints` · L816–822

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:816–822](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L816-L822)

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
| 818 | GetBasisPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:824 |
| 820 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:851 |
| 821 | basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 821 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 821 | inspectionKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetBasisPoints() |
| 818 | local-declaration | 지역 변수를 선언합니다: var basisPoints = GetBasisPoints(); |
| 818 | variable-initializer | 변수의 초기값을 지정합니다: basisPoints = GetBasisPoints() |
| 819 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled) |
| 819 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 820 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 820 | local-declaration | 지역 변수를 선언합니다: var inspectionKeys = GetInspectionProjection().PointKeys; |
| 820 | variable-initializer | 변수의 초기값을 지정합니다: inspectionKeys = GetInspectionProjection().PointKeys |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray() |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => inspectionKeys.Contains(point.Key)) |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionKeys.Contains(point.Key) |
| 821 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetScopedPoints"]
 N0["L819 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetBasisPoints` · L824–835

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:824–835](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L824-L835)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:818–818](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L818-L818) | GetBasisPoints | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1295–1295](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1295-L1295) | GetBasisPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 827 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 831 | (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 832 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 833 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 826 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 826 | local-declaration | 지역 변수를 선언합니다: var key = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}"; |
| 826 | variable-initializer | 변수의 초기값을 지정합니다: key = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_basisPointSource, _snapshot.Points) |
| 827 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_basisPointSource, _snapshot.Points) && _basisPointCacheKey == key) |
| 828 | return | 호출자에게 값 또는 제어를 반환합니다: return _basisPointCache; |
| 829 | assignment | 값을 대상에 대입합니다: _basisPointSource = _snapshot.Points |
| 830 | assignment | 값을 대상에 대입합니다: _basisPointCacheKey = key |
| 831 | assignment | 값을 대상에 대입합니다: _basisPointCache = (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray() |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray() |
| 831 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.HeadNo == _selectedHead) |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 833 | conditional-expression | 조건에 따라 결과식을 선택합니다: _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 834 | return | 호출자에게 값 또는 제어를 반환합니다: return _basisPointCache; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetBasisPoints"]
 N0["L827 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsAllCellScope` · L837–837

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:837–837](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L837-L837)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1323–1323](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1323-L1323) | IsAllCellScope | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1623–1623](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1623-L1623) | IsAllCellScope | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateGlassCellPreviewVisibility` · L839–849

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:839–849](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L839-L849)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:791–791](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L791-L791) | UpdateGlassCellPreviewVisibility | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:812–812](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L812-L812) | UpdateGlassCellPreviewVisibility | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1325–1325](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1325-L1325) | UpdateGlassCellPreviewVisibility | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 845 | new GridLength | unresolved | None |
| 845 | new GridLength | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 841 | assignment | 값을 대상에 대입합니다: GlassCellPreviewHeaderPanel.Visibility = visible ? Visibility.Visible : Visibility.Collapsed |
| 841 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Visible : Visibility.Collapsed |
| 842 | assignment | 값을 대상에 대입합니다: GlassCellPreviewPanel.Visibility = visible ? Visibility.Visible : Visibility.Collapsed |
| 842 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Visible : Visibility.Collapsed |
| 843 | assignment | 값을 대상에 대입합니다: ResultHeaderPanel.Visibility = visible ? Visibility.Collapsed : Visibility.Visible |
| 843 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Collapsed : Visibility.Visible |
| 844 | assignment | 값을 대상에 대입합니다: ResultMapPanel.Visibility = visible ? Visibility.Collapsed : Visibility.Visible |
| 844 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Collapsed : Visibility.Visible |
| 845 | assignment | 값을 대상에 대입합니다: OffsetAreaColumn.Width = _offsetCollapsed ? new GridLength(58) : new GridLength(1, GridUnitType.Star) |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(58) |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(1, GridUnitType.Star) |
| 845 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? new GridLength(58) : new GridLength(1, GridUnitType.Star) |
| 846 | assignment | 값을 대상에 대입합니다: OffsetHeaderPanel.Visibility = _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 846 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 847 | assignment | 값을 대상에 대입합니다: OffsetMapPanel.Visibility = _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 847 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 848 | assignment | 값을 대상에 대입합니다: OffsetCollapsedRail.Visibility = _offsetCollapsed ? Visibility.Visible : Visibility.Collapsed |
| 848 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Visible : Visibility.Collapsed |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetInspectionProjection` · L851–910

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:851–910](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L851-L910)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:706–706](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L706-L706) | GetInspectionProjection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:820–820](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L820-L820) | GetInspectionProjection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1294–1294](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1294-L1294) | GetInspectionProjection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 855 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:978 |
| 856 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 859 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 860 | _inspectionProjectionSelection.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 865 | _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 865 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 866 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 866 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 873 | BuildPreviewPointIndex | resolved | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex Drilling.UI.Views.CManualInspectionSampleView.BuildPreviewPointIndex(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CSampleInspectionPreview, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:912 |
| 874 | ResolvePreviewPointKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:950 |
| 875 | targetKeys.RemoveWhere | resolved | int System.Collections.Generic.HashSet<string>.RemoveWhere(System.Predicate<string>) |
| 875 | index.ByUiKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 878 | layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 878 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 878 | targetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 882 | ResolvePreviewPointKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:950 |
| 883 | layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 883 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 883 | targetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 884 | displayKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 889 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 892 | candidates.Where(point => _selected.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 892 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 892 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 893 | candidates.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 895 | points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 895 | points.Where(point => !point.IsMasked).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 895 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 904 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 905 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 906 | new | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection.InspectionProjection(Drilling.UI.Views.CManualInspectionUiPoint[], System.Collections.Generic.HashSet<string>, System.Collections.Generic.HashSet<string>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:44 |
| 907 | points.Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 907 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 853 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 853 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 854 | local-declaration | 지역 변수를 선언합니다: var previewSensitive = _inspectionMode is "ROUGH" or "FINE"; |
| 854 | variable-initializer | 변수의 초기값을 지정합니다: previewSensitive = _inspectionMode is "ROUGH" or "FINE" |
| 855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 855 | local-declaration | 지역 변수를 선언합니다: var beam = SelectedBeamNo(); |
| 855 | variable-initializer | 변수의 초기값을 지정합니다: beam = SelectedBeamNo() |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionProjectionSource, _snapshot.Points) |
| 856 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_inspectionProjectionSource, _snapshot.Points) && _inspectionProjectionMode == _inspectionMode && _inspectionProjectionBeam == beam && (!previewSensitive &#124;&#124; ReferenceEquals(_inspectionProjectionPreview, _…) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionProjectionPreview, _inspectionPreview) |
| 860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionProjectionSelection.SetEquals(_selected) |
| 862 | return | 호출자에게 값 또는 제어를 반환합니다: return _inspectionProjection; |
| 865 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) |
| 865 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray() |
| 865 | local-declaration | 지역 변수를 선언합니다: var layoutPoints = _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray(); |
| 865 | variable-initializer | 변수의 초기값을 지정합니다: layoutPoints = _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray() |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignXmm) |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignYmm) |
| 869 | local-declaration | 지역 변수를 선언합니다: HashSet<string> targetKeys; |
| 870 | local-declaration | 지역 변수를 선언합니다: CManualInspectionUiPoint[] points; |
| 871 | if | 조건에 따라 분기합니다: if (_inspectionMode is "ROUGH" or "FINE") |
| 873 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildPreviewPointIndex(layoutPoints, _inspectionPreview, beam) |
| 873 | local-declaration | 지역 변수를 선언합니다: var index = BuildPreviewPointIndex(layoutPoints, _inspectionPreview, beam); |
| 873 | variable-initializer | 변수의 초기값을 지정합니다: index = BuildPreviewPointIndex(layoutPoints, _inspectionPreview, beam) |
| 874 | assignment | 값을 대상에 대입합니다: targetKeys = ResolvePreviewPointKeys(_inspectionPreview.Targets, index) |
| 874 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolvePreviewPointKeys(_inspectionPreview.Targets, index) |
| 875 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.RemoveWhere(key => index.ByUiKey.TryGetValue(key, out var point) && point.IsMasked) |
| 875 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByUiKey.TryGetValue(key, out var point) |
| 876 | if | 조건에 따라 분기합니다: if (_inspectionMode == "ROUGH") |
| 878 | assignment | 값을 대상에 대입합니다: points = layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray() |
| 878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray() |
| 878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)) |
| 878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.Contains(point.Key) |
| 880 | else | 앞 조건이 거짓인 경로입니다: else |
| 882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index) |
| 882 | local-declaration | 지역 변수를 선언합니다: var displayKeys = ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index); |
| 882 | variable-initializer | 변수의 초기값을 지정합니다: displayKeys = ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index) |
| 883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.Contains(point.Key) |
| 883 | assignment | 값을 대상에 대입합니다: points = layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray() |
| 883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray() |
| 883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)) |
| 884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayKeys.Contains(point.Key) |
| 887 | else | 앞 조건이 거짓인 경로입니다: else |
| 889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(IsInspectionCandidate) |
| 889 | local-declaration | 지역 변수를 선언합니다: var candidates = layoutPoints.Where(IsInspectionCandidate); |
| 889 | variable-initializer | 변수의 초기값을 지정합니다: candidates = layoutPoints.Where(IsInspectionCandidate) |
| 890 | assignment | 값을 대상에 대입합니다: points = _inspectionMode switch { "SELECT SHOT" or "SELECT LINE" => candidates.Where(point => _selected.Contains(point.Key)).ToArray(), _ => candidates.ToArray() } |
| 890 | switch-expression | 값별 결과식을 선택합니다: _inspectionMode switch { "SELECT SHOT" or "SELECT LINE" => candidates.Where(point => _selected.Contains(point.Key)).ToArray(), _ => candidates.ToArray() } |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => _selected.Contains(point.Key)).ToArray() |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => _selected.Contains(point.Key)) |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.ToArray() |
| 895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked).Select(point => point.Key) |
| 895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked) |
| 895 | assignment | 값을 대상에 대입합니다: targetKeys = points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 899 | assignment | 값을 대상에 대입합니다: _inspectionProjectionSource = _snapshot.Points |
| 900 | assignment | 값을 대상에 대입합니다: _inspectionProjectionPreview = _inspectionPreview |
| 901 | assignment | 값을 대상에 대입합니다: _inspectionProjectionMode = _inspectionMode |
| 902 | assignment | 값을 대상에 대입합니다: _inspectionProjectionBeam = beam |
| 903 | assignment | 값을 대상에 대입합니다: _inspectionProjectionSelection = selectionSensitive ? new HashSet<string>(_selected, StringComparer.Ordinal) : new HashSet<string>(StringComparer.Ordinal) |
| 903 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive ? new HashSet<string>(_selected, StringComparer.Ordinal) : new HashSet<string>(StringComparer.Ordinal) |
| 904 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(_selected, StringComparer.Ordinal) |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 906 | assignment | 값을 대상에 대입합니다: _inspectionProjection = new(points, points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase), targetKeys) |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points, points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase), targetKeys) |
| 907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 909 | return | 호출자에게 값 또는 제어를 반환합니다: return _inspectionProjection; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetInspectionProjection"]
 N0["L856 if"]
 M -->|포함| N0
 N1["L871 if"]
 M -->|포함| N1
 N2["L876 if"]
 N1 -->|포함| N2
 N3["L880 else"]
 N2 -->|포함| N3
 N4["L887 else"]
 N1 -->|포함| N4
 N5["L890 switch-expression"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildPreviewPointIndex` · L912–948

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:912–948](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L912-L948)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex Drilling.UI.Views.CManualInspectionSampleView.BuildPreviewPointIndex(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CSampleInspectionPreview, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | Drilling.UI.Views.CManualInspectionUiPoint[] | None | False /  |
| preview | Drilling.UI.Views.CSampleInspectionPreview | None | False /  |
| beamNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:873–873](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L873-L873) | BuildPreviewPointIndex | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 917 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 918 | new Dictionary<(int Cell, int Shot), string> | resolved | System.Collections.Generic.Dictionary<(int Cell, int Shot), string>.Dictionary() |
| 919 | preview.Targets.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.Concat<Drilling.UI.Views.CSampleInspectionTarget>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>) |
| 922 | requested.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 923 | key.IndexOf | resolved | int string.IndexOf(string, System.StringComparison) |
| 924 | key.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 925 | int.TryParse | resolved | bool int.TryParse(System.ReadOnlySpan<char>, out int) |
| 925 | key.AsSpan | resolved | System.ReadOnlySpan<char> string?.AsSpan(int, int) |
| 926 | int.TryParse | resolved | bool int.TryParse(System.ReadOnlySpan<char>, out int) |
| 926 | key.AsSpan | resolved | System.ReadOnlySpan<char> string?.AsSpan(int) |
| 927 | key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 927 | PlanShotKey | resolved | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:970 |
| 931 | new Dictionary<string, CManualInspectionUiPoint> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 932 | new Dictionary<string, CManualInspectionUiPoint> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 936 | requested.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 936 | byUiKey.TryAdd | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryAdd(string, Drilling.UI.Views.CManualInspectionUiPoint) |
| 937 | locations.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int Cell, int Shot), string>.TryGetValue((int Cell, int Shot), out string) |
| 937 | Math.Max | resolved | int System.Math.Max(int, int) |
| 937 | Math.Max | resolved | int System.Math.Max(int, int) |
| 938 | byPlanKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 938 | Rank | resolved | int Rank(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:933 |
| 938 | Rank | resolved | int Rank(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:933 |
| 942 | byPlanKey.Values.Where(point => !byUiKey.ContainsKey(point.Key)) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 942 | byPlanKey.Values.Where(point => !byUiKey.ContainsKey(point.Key)) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 942 | byPlanKey.Values.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 942 | byUiKey.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.ContainsKey(string) |
| 946 | fallbackKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 946 | byUiKey.TryAdd | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryAdd(string, Drilling.UI.Views.CManualInspectionUiPoint) |
| 947 | new | resolved | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex.PreviewPointIndex(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:49 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 917 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 917 | local-declaration | 지역 변수를 선언합니다: var requested = new HashSet<string>(StringComparer.OrdinalIgnoreCase); |
| 917 | variable-initializer | 변수의 초기값을 지정합니다: requested = new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 918 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<(int Cell, int Shot), string>() |
| 918 | local-declaration | 지역 변수를 선언합니다: var locations = new Dictionary<(int Cell, int Shot), string>(); |
| 918 | variable-initializer | 변수의 초기값을 지정합니다: locations = new Dictionary<(int Cell, int Shot), string>() |
| 919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Targets.Concat(preview.DisplayShots) |
| 919 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in preview.Targets.Concat(preview.DisplayShots)) |
| 921 | local-declaration | 지역 변수를 선언합니다: var key = target.ShotKey; |
| 921 | variable-initializer | 변수의 초기값을 지정합니다: key = target.ShotKey |
| 922 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.Add(key) |
| 922 | continue | 다음 반복으로 진행합니다: continue; |
| 922 | if | 조건에 따라 분기합니다: if (!requested.Add(key)) |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.IndexOf("_SHOT", StringComparison.OrdinalIgnoreCase) |
| 923 | local-declaration | 지역 변수를 선언합니다: var separator = key.IndexOf("_SHOT", StringComparison.OrdinalIgnoreCase); |
| 923 | variable-initializer | 변수의 초기값을 지정합니다: separator = key.IndexOf("_SHOT", StringComparison.OrdinalIgnoreCase) |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.StartsWith("CELL", StringComparison.OrdinalIgnoreCase) |
| 924 | if | 조건에 따라 분기합니다: if (separator > 4 && key.StartsWith("CELL", StringComparison.OrdinalIgnoreCase) && int.TryParse(key.AsSpan(4, separator - 4), out var cell) && int.TryParse(key.AsSpan(separator + 5), out var shot) && key.Equals(PlanShotKey(c…) |
| 925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(key.AsSpan(4, separator - 4), out var cell) |
| 925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.AsSpan(4, separator - 4) |
| 926 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(key.AsSpan(separator + 5), out var shot) |
| 926 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.AsSpan(separator + 5) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Equals(PlanShotKey(cell, shot), StringComparison.OrdinalIgnoreCase) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PlanShotKey(cell, shot) |
| 928 | assignment | 값을 대상에 대입합니다: locations[(cell, shot)] = key |
| 931 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionUiPoint>(StringComparer.OrdinalIgnoreCase) |
| 931 | local-declaration | 지역 변수를 선언합니다: var byUiKey = new Dictionary<string, CManualInspectionUiPoint>(StringComparer.OrdinalIgnoreCase); |
| 931 | variable-initializer | 변수의 초기값을 지정합니다: byUiKey = new Dictionary<string, CManualInspectionUiPoint>(StringComparer.OrdinalIgnoreCase) |
| 932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionUiPoint>(StringComparer.OrdinalIgnoreCase) |
| 932 | local-declaration | 지역 변수를 선언합니다: var byPlanKey = new Dictionary<string, CManualInspectionUiPoint>(StringComparer.OrdinalIgnoreCase); |
| 932 | variable-initializer | 변수의 초기값을 지정합니다: byPlanKey = new Dictionary<string, CManualInspectionUiPoint>(StringComparer.OrdinalIgnoreCase) |
| 934 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in points) |
| 936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.Contains(point.Key) |
| 936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byUiKey.TryAdd(point.Key, point) |
| 936 | if | 조건에 따라 분기합니다: if (requested.Contains(point.Key)) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: locations.TryGetValue((Math.Max(1, point.CellNo), Math.Max(1, point.ShotNo)), out var key) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, point.CellNo) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, point.ShotNo) |
| 937 | if | 조건에 따라 분기합니다: if (locations.TryGetValue((Math.Max(1, point.CellNo), Math.Max(1, point.ShotNo)), out var key) && (!byPlanKey.TryGetValue(key, out var previous) &#124;&#124; Rank(point) < Rank(previous))) |
| 938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byPlanKey.TryGetValue(key, out var previous) |
| 938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rank(point) |
| 938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rank(previous) |
| 939 | assignment | 값을 대상에 대입합니다: byPlanKey[key] = point |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byPlanKey.Values.Where(point => !byUiKey.ContainsKey(point.Key)) |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byUiKey.ContainsKey(point.Key) |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byPlanKey.Values.Where(point => !byUiKey.ContainsKey(point.Key)) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byPlanKey.Values.Where(point => !byUiKey.ContainsKey(point.Key)) .Select(point => point.Key) |
| 942 | local-declaration | 지역 변수를 선언합니다: var fallbackKeys = byPlanKey.Values.Where(point => !byUiKey.ContainsKey(point.Key)) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 942 | variable-initializer | 변수의 초기값을 지정합니다: fallbackKeys = byPlanKey.Values.Where(point => !byUiKey.ContainsKey(point.Key)) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 944 | if | 조건에 따라 분기합니다: if (fallbackKeys.Count > 0) |
| 945 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in points) |
| 946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fallbackKeys.Contains(point.Key) |
| 946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byUiKey.TryAdd(point.Key, point) |
| 946 | if | 조건에 따라 분기합니다: if (fallbackKeys.Contains(point.Key)) |
| 947 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(byUiKey, byPlanKey) |
| 947 | return | 호출자에게 값 또는 제어를 반환합니다: return new(byUiKey, byPlanKey); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildPreviewPointIndex"]
 N0["L919 foreach"]
 M -->|포함| N0
 N1["L922 if"]
 N0 -->|포함| N1
 N2["L924 if"]
 N0 -->|포함| N2
 N3["L934 foreach"]
 M -->|포함| N3
 N4["L936 if"]
 N3 -->|포함| N4
 N5["L937 if"]
 N3 -->|포함| N5
 N6["L944 if"]
 M -->|포함| N6
 N7["L945 foreach"]
 N6 -->|포함| N7
 N8["L946 if"]
 N7 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Rank` · L933–933

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:933–933](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L933-L933)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Rank(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:938–938](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L938-L938) | Rank | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:938–938](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L938-L938) | Rank | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 933 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.BeamNo == beamNo ? 0 : point.BeamNo == 11 ? 1 : 2 |
| 933 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.BeamNo == 11 ? 1 : 2 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolvePreviewPointKeys` · L950–959

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:950–959](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L950-L959)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| targets | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> | None | False /  |
| index | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:874–874](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L874-L874) | ResolvePreviewPointKeys | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:882–882](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L882-L882) | ResolvePreviewPointKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 953 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 955 | index.ByUiKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 956 | index.ByPlanKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 957 | result.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 953 | local-declaration | 지역 변수를 선언합니다: var result = new HashSet<string>(StringComparer.OrdinalIgnoreCase); |
| 953 | variable-initializer | 변수의 초기값을 지정합니다: result = new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 954 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in targets) |
| 955 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByUiKey.TryGetValue(target.ShotKey, out var matched) |
| 955 | if | 조건에 따라 분기합니다: if (index.ByUiKey.TryGetValue(target.ShotKey, out var matched) &#124;&#124; index.ByPlanKey.TryGetValue(target.ShotKey, out matched)) |
| 956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByPlanKey.TryGetValue(target.ShotKey, out matched) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Add(matched.Key) |
| 958 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolvePreviewPointKeys"]
 N0["L954 foreach"]
 M -->|포함| N0
 N1["L955 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PreviewTargetMatchesPoint` · L961–965

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:961–965](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L961-L965)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:729–729](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L729-L729) | PreviewTargetMatchesPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 964 | point.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 965 | target.ShotKey.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 965 | PlanShotKey | resolved | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:970 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.Key.Equals(target.ShotKey, StringComparison.OrdinalIgnoreCase) |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ShotKey.Equals(PlanShotKey(point.CellNo, point.ShotNo), StringComparison.OrdinalIgnoreCase) |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PlanShotKey(point.CellNo, point.ShotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SamePreviewTarget` · L967–968

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:967–968](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L967-L968)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:736–736](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L736-L736) | SamePreviewTarget | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 968 | left.ShotKey.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 968 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: left.ShotKey.Equals(right.ShotKey, StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PlanShotKey` · L970–971

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:970–971](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L970-L971)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:927–927](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L927-L927) | PlanShotKey | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:965–965](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L965-L965) | PlanShotKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 971 | Math.Max | resolved | int System.Math.Max(int, int) |
| 971 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, cellNo) |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedFineLineCount` · L973–976

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:973–976](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L973-L976)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1009–1009](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1009-L1009) | SelectedFineLineCount | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1057–1057](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1057-L1057) | SelectedFineLineCount | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1279–1279](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1279-L1279) | SelectedFineLineCount | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 973 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine7.IsChecked == true ? 7 : FineLine5.IsChecked == true ? 5 : FineLine3.IsChecked == true ? 3 : 1 |
| 974 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine5.IsChecked == true ? 5 : FineLine3.IsChecked == true ? 3 : 1 |
| 975 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine3.IsChecked == true ? 3 : 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedBeamNo` · L978–978

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:978–978](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L978-L978)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:855–855](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L855-L855) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1011–1011](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1011-L1011) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1059–1059](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1059-L1059) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1258–1258](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1258-L1258) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1284–1284](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1284-L1284) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1528–1528](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1528-L1528) | SelectedBeamNo | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 978 | conditional-expression | 조건에 따라 결과식을 선택합니다: BeamSelector.SelectedItem is int beam ? beam : 11 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedInspectionMethod` · L979–984

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:979–984](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L979-L984)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1010–1010](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1010-L1010) | SelectedInspectionMethod | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1058–1058](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1058-L1058) | SelectedInspectionMethod | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1284–1284](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1284-L1284) | SelectedInspectionMethod | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 979 | switch-expression | 값별 결과식을 선택합니다: _inspectionMode switch { "ROUGH" or "SELECT SHOT" => "PtoP", "SELECT LINE" => "FLYING", _ => FlyingMethod.IsChecked == true ? "FLYING" : "PtoP" } |
| 983 | conditional-expression | 조건에 따라 결과식을 선택합니다: FlyingMethod.IsChecked == true ? "FLYING" : "PtoP" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectedInspectionMethod"]
 N0["L979 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsInspectionCandidate` · L985–986

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:985–986](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L985-L986)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:619–619](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L619-L619) | IsInspectionCandidate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 986 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 986 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignXmm) |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignYmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshInspectionPreview` · L988–1034

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:988–1034](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L988-L1034)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1292–1292](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1292-L1292) | RefreshInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 994 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |
| 995 | InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1267 |
| 999 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1036 |
| 1004 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<object?>) |
| 1007 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 1007 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 1009 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:973 |
| 1010 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:979 |
| 1011 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:978 |
| 1012 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1013 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1013 | selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Select<Drilling.UI.Views.CSampleInspectionShot, string>(System.Func<Drilling.UI.Views.CSampleInspectionShot, string>) |
| 1013 | selectedShots .OrderBy(shot => shot.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ThenBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |
| 1013 | selectedShots .OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.OrderBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |
| 1016 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1017 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1025 | provider.BuildSampleInspectionPreview | resolved · 동적 구현 선택 가능 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:118 |
| 1029 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 990 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 990 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 991 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 991 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 992 | if | 조건에 따라 분기합니다: if (provider is null) |
| 994 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty("INSPECTION 계산기를 찾을 수 없습니다.") |
| 994 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("INSPECTION 계산기를 찾을 수 없습니다.") |
| 995 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateInspectionPreviewCache() |
| 996 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 999 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 999 | local-declaration | 지역 변수를 선언합니다: var request = BuildInspectionPreviewRequest(); |
| 999 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildInspectionPreviewRequest() |
| 1000 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 1000 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 1001 | local-declaration | 지역 변수를 선언합니다: var selectedShots = request.SelectedShots; |
| 1001 | variable-initializer | 변수의 초기값을 지정합니다: selectedShots = request.SelectedShots |
| 1002 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? "HEAD_CELL" : "HEAD" |
| 1002 | local-declaration | 지역 변수를 선언합니다: var scope = request.UseHeadCellScope ? "HEAD_CELL" : "HEAD"; |
| 1002 | variable-initializer | 변수의 초기값을 지정합니다: scope = request.UseHeadCellScope ? "HEAD_CELL" : "HEAD" |
| 1003 | local-declaration | 지역 변수를 선언합니다: var representativeKeys = request.RoughRepresentativeShotKeys; |
| 1003 | variable-initializer | 변수의 초기값을 지정합니다: representativeKeys = request.RoughRepresentativeShotKeys |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeKeys), selecti… |
| 1004 | local-declaration | 지역 변수를 선언합니다: var requestSignature = string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeK |
| 1004 | variable-initializer | 변수의 초기값을 지정합니다: requestSignature = string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeKeys) |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", _inspectionHeads.Order()) |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 1009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 1010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", representativeKeys) |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo) |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}")) |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}") |
| 1013 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive ? string.Join(",", selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}")) : "" |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionPreviewCacheProvider, provider) |
| 1016 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_inspectionPreviewCacheProvider, provider) && ReferenceEquals(_inspectionPreviewCacheSource, _snapshot.Points) && _inspectionPreviewRequestSignature == requestSignature) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionPreviewCacheSource, _snapshot.Points) |
| 1020 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1023 | try | 예외 처리 범위입니다: try |
| 1025 | assignment | 값을 대상에 대입합니다: _inspectionPreview = provider.BuildSampleInspectionPreview(request) |
| 1025 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.BuildSampleInspectionPreview(request) |
| 1027 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1029 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty($"INSPECTION 대상을 계산할 수 없습니다. {error.Message}") |
| 1029 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty($"INSPECTION 대상을 계산할 수 없습니다. {error.Message}") |
| 1031 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheProvider = provider |
| 1032 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheSource = _snapshot.Points |
| 1033 | assignment | 값을 대상에 대입합니다: _inspectionPreviewRequestSignature = requestSignature |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshInspectionPreview"]
 N0["L990 if"]
 M -->|포함| N0
 N1["L992 if"]
 M -->|포함| N1
 N2["L1016 if"]
 M -->|포함| N2
 N3["L1023 try"]
 M -->|포함| N3
 N4["L1027 catch"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildInspectionPreviewRequest` · L1036–1064

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1036–1064](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1036-L1064)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreviewRequest |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:999–999](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L999-L999) | BuildInspectionPreviewRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1099–1099](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1099-L1099) | BuildInspectionPreviewRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1252–1252](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1252-L1252) | BuildInspectionPreviewRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1041 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToArray | resolved | Drilling.UI.Views.CSampleInspectionShot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ToArray<Drilling.UI.Views.CSampleInspectionShot>() |
| 1041 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Distinct<Drilling.UI.Views.CSampleInspectionShot>() |
| 1041 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>) |
| 1041 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1042 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1043 | new CSampleInspectionShot | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:18 |
| 1048 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1048 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.Order<string>(System.Collections.Generic.IComparer<string>?) |
| 1048 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>.Select<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, string>(System.Func<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, string>) |
| 1048 | _roughRepresentativeOverrides .Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>.Where<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>(System.Func<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, bool>) |
| 1049 | _inspectionHeads.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1053 | new | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest.CSampleInspectionPreviewRequest(string, System.Collections.Generic.IReadOnlyCollection<int>, bool, int, string, int, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleInspectionShot>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:73 |
| 1055 | _inspectionHeads.Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 1055 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 1057 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:973 |
| 1058 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:979 |
| 1059 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:978 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1039 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 1039 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 1040 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive && _selected.Count > 0 ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct( |
| 1040 | local-declaration | 지역 변수를 선언합니다: var selectedShots = selectionSensitive && _selected.Count > 0 ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point |
| 1040 | variable-initializer | 변수의 초기값을 지정합니다: selectedShots = selectionSensitive && _selected.Count > 0 ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.Sho |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToArray() |
| 1042 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1043 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleInspectionShot(point.CellNo, point.ShotNo) |
| 1047 | conditional-expression | 조건에 따라 결과식을 선택합니다: RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD" |
| 1047 | local-declaration | 지역 변수를 선언합니다: var scope = RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD"; |
| 1047 | variable-initializer | 변수의 초기값을 지정합니다: scope = RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD" |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray() |
| 1048 | local-declaration | 지역 변수를 선언합니다: var representativeKeys = _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 1048 | variable-initializer | 변수의 초기값을 지정합니다: representativeKeys = _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray() |
| 1049 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Contains(item.Key.HeadNo) |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( _inspectionMode, _inspectionHeads.Order().ToArray(), RoughHeadCellScope.IsChecked == true, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), selectedShots) { RoughRepresentativeShotKeys = repres… |
| 1053 | return | 호출자에게 값 또는 제어를 반환합니다: return new( _inspectionMode, _inspectionHeads.Order().ToArray(), RoughHeadCellScope.IsChecked == true, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), selectedShots) { RoughRepresentativeShotKeys = represent |
| 1055 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().ToArray() |
| 1055 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 1057 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 1058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 1059 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1062 | assignment | 값을 대상에 대입합니다: RoughRepresentativeShotKeys = representativeKeys |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadyForInspectionConfirmationAsync` · L1068–1088

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1068–1088](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1068-L1088)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionSampleView.ReadyForInspectionConfirmationAsync() |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<bool> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L175-L175) | ReadyForInspectionConfirmationAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L217-L217) | ReadyForInspectionConfirmationAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L212-L212) | ReadyForInspectionConfirmationAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1098–1098](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1098-L1098) | ReadyForInspectionConfirmationAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1077 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1084 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1070 | local-declaration | 지역 변수를 선언합니다: var controller = _controller; |
| 1070 | variable-initializer | 변수의 초기값을 지정합니다: controller = _controller |
| 1071 | if | 조건에 따라 분기합니다: if (controller?.PendingDataRefresh is not { } refresh) |
| 1071 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1072 | local-declaration | 지역 변수를 선언합니다: var generation = _viewGeneration; |
| 1072 | variable-initializer | 변수의 초기값을 지정합니다: generation = _viewGeneration |
| 1073 | local-declaration | 지역 변수를 선언합니다: var mode = _inspectionMode; |
| 1073 | variable-initializer | 변수의 초기값을 지정합니다: mode = _inspectionMode |
| 1074 | local-declaration | 지역 변수를 선언합니다: var before = _snapshot; |
| 1074 | variable-initializer | 변수의 초기값을 지정합니다: before = _snapshot |
| 1075 | await | 비동기 완료를 기다립니다: await refresh |
| 1075 | local-declaration | 지역 변수를 선언합니다: var ready = await refresh; |
| 1075 | variable-initializer | 변수의 초기값을 지정합니다: ready = await refresh |
| 1076 | if | 조건에 따라 분기합니다: if (generation != _viewGeneration &#124;&#124; !IsLoaded &#124;&#124; !IsVisible &#124;&#124; mode != _inspectionMode &#124;&#124; !ReferenceEquals(controller, _controller) &#124;&#124; InspectionPreviewProvider?.IsSampleReviewActive == true) |
| 1077 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(controller, _controller) |
| 1078 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1079 | local-declaration | 지역 변수를 선언합니다: var now = controller.Snapshot; |
| 1079 | variable-initializer | 변수의 초기값을 지정합니다: now = controller.Snapshot |
| 1080 | if | 조건에 따라 분기합니다: if (ready && before.RecipeId == now.RecipeId && before.RunId == now.RunId && before.CoordinateSignature == now.CoordinateSignature && before.ActiveRevisionId == now.ActiveRevisionId && before.SourcePath == now.SourcePath) |
| 1082 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1084 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("검사 데이터 확인", ready ? "검사 데이터가 변경되었습니다. 갱신된 맵과 검사 대상을 확인한 후 다시 시도해 주세요." : "검사 데이터 갱신을 완료하지 못했습니다. 현재 레시피와 검사 결과를 다시 확인해 주세요.") |
| 1084 | conditional-expression | 조건에 따라 결과식을 선택합니다: ready ? "검사 데이터가 변경되었습니다. 갱신된 맵과 검사 대상을 확인한 후 다시 시도해 주세요." : "검사 데이터 갱신을 완료하지 못했습니다. 현재 레시피와 검사 결과를 다시 확인해 주세요." |
| 1087 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadyForInspectionConfirmationAsync"]
 N0["L1071 if"]
 M -->|포함| N0
 N1["L1076 if"]
 M -->|포함| N1
 N2["L1080 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewStartButton_Click` · L1090–1121

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1090–1121](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1090-L1121)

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
| 1098 | ReadyForInspectionConfirmationAsync | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionSampleView.ReadyForInspectionConfirmationAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1068 |
| 1098 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1099 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1036 |
| 1101 | OpenReviewViewerAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenReviewViewerAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1210 |
| 1102 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1103 | provider.StartSampleReviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.StartSampleReviewAsync(Drilling.UI.Views.CSampleInspectionPreviewRequest, string, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:129 |
| 1104 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1106 | CRecipeConfirmDialog.ShowCompletion | candidate | OverloadResolutionFailure |
| 1108 | Window.GetWindow | unresolved | None |
| 1109 | .Close | unresolved | None |
| 1110 | OpenSampleResult | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1143 |
| 1115 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1092 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 1092 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 1093 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode &#124;&#124; _sampleStartClickInProgress &#124;&#124; _sampleResultPending &#124;&#124; _offsetWriteBusy &#124;&#124; provider is null &#124;&#124; provider.IsSampleReviewActive) |
| 1094 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1095 | assignment | 값을 대상에 대입합니다: _sampleStartClickInProgress = true |
| 1096 | try | 예외 처리 범위입니다: try |
| 1098 | await | 비동기 완료를 기다립니다: await ReadyForInspectionConfirmationAsync() |
| 1098 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadyForInspectionConfirmationAsync() |
| 1098 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 1098 | if | 조건에 따라 분기합니다: if (!await ReadyForInspectionConfirmationAsync() &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider)) |
| 1098 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1099 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 1099 | local-declaration | 지역 변수를 선언합니다: var request = BuildInspectionPreviewRequest(); |
| 1099 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildInspectionPreviewRequest() |
| 1100 | assignment | 값을 대상에 대입합니다: var (recipeId, runId) = (_snapshot.RecipeId, _snapshot.RunId) |
| 1101 | await | 비동기 완료를 기다립니다: await OpenReviewViewerAsync() |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenReviewViewerAsync() |
| 1102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 1102 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider)) |
| 1102 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1103 | await | 비동기 완료를 기다립니다: await provider.StartSampleReviewAsync(request, recipeId, runId) |
| 1103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.StartSampleReviewAsync(request, recipeId, runId) |
| 1103 | local-declaration | 지역 변수를 선언합니다: var path = await provider.StartSampleReviewAsync(request, recipeId, runId); |
| 1103 | variable-initializer | 변수의 초기값을 지정합니다: path = await provider.StartSampleReviewAsync(request, recipeId, runId) |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 1104 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(path) && IsLoaded) |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowCompletion("검사 완료", "검사가 완료되었습니다.\n검사 방식에 따라 범위에 포함되는 SHOT들의 OFFSET 계산을 진행합니다.", _reviewViewerWindow is { IsLoaded: true } viewer ? viewer : Window.GetWindow(this)) |
| 1108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1108 | conditional-expression | 조건에 따라 결과식을 선택합니다: _reviewViewerWindow is { IsLoaded: true } viewer ? viewer : Window.GetWindow(this) |
| 1109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Close() |
| 1110 | await | 비동기 완료를 기다립니다: await OpenSampleResult(path, recipeId, runId) |
| 1110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(path, recipeId, runId) |
| 1113 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("SAMPLE 검사 확인", error.Message) |
| 1117 | finally | 종료 정리 구간입니다: finally |
| 1119 | assignment | 값을 대상에 대입합니다: _sampleStartClickInProgress = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReviewStartButton_Click"]
 N0["L1093 if"]
 M -->|포함| N0
 N1["L1096 try"]
 M -->|포함| N1
 N2["L1098 if"]
 N1 -->|포함| N2
 N3["L1102 if"]
 N1 -->|포함| N3
 N4["L1104 if"]
 N1 -->|포함| N4
 N5["L1113 catch"]
 N1 -->|포함| N5
 N6["L1117 finally"]
 N1 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewStopButton_Click` · L1123–1128

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1123–1128](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1123-L1128)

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
| 1126 | provider.StopSampleReview | resolved · 동적 구현 선택 가능 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.StopSampleReview() · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:130 |
| 1127 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1125 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is not { CanStopSampleReview: true } provider) |
| 1125 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.StopSampleReview() |
| 1126 | try | 예외 처리 범위입니다: try |
| 1127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("SAMPLE 검사 중지 확인", error.Message) |
| 1127 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReviewStopButton_Click"]
 N0["L1125 if"]
 M -->|포함| N0
 N1["L1126 try"]
 M -->|포함| N1
 N2["L1127 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleResultFile_Click` · L1130–1136

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1130–1136](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1130-L1136)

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
| 1133 | new OpenFileDialog | unresolved | None |
| 1134 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 1135 | dialog.ShowDialog | unresolved | None |
| 1135 | Window.GetWindow | unresolved | None |
| 1135 | OpenSampleResult | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1132 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; _sampleStartClickInProgress &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { } provider) |
| 1132 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1133 | assignment | 값을 대상에 대입합니다: Filter = "Review Result (*.csv)&#124;*.csv" |
| 1133 | assignment | 값을 대상에 대입합니다: CheckFileExists = true |
| 1133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true } |
| 1133 | local-declaration | 지역 변수를 선언합니다: var dialog = new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true }; |
| 1133 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true } |
| 1134 | assignment | 값을 대상에 대입합니다: dialog.InitialDirectory = provider.SampleResultDirectory |
| 1134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(provider.SampleResultDirectory) |
| 1134 | if | 조건에 따라 분기합니다: if (Directory.Exists(provider.SampleResultDirectory)) |
| 1135 | await | 비동기 완료를 기다립니다: await OpenSampleResult(dialog.FileName, _snapshot.RecipeId, _snapshot.RunId) |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog(Window.GetWindow(this)) |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(dialog.FileName, _snapshot.RecipeId, _snapshot.RunId) |
| 1135 | if | 조건에 따라 분기합니다: if (dialog.ShowDialog(Window.GetWindow(this)) == true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleResultFile_Click"]
 N0["L1132 if"]
 M -->|포함| N0
 N1["L1134 if"]
 M -->|포함| N1
 N2["L1135 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleLastResult_Click` · L1138–1141

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138–1141](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1138-L1141)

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
| 1140 | OpenSampleResult | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1143 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1140 | await | 비동기 완료를 기다립니다: await OpenSampleResult(null, _snapshot.RecipeId, _snapshot.RunId) |
| 1140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(null, _snapshot.RecipeId, _snapshot.RunId) |
| 1140 | if | 조건에 따라 분기합니다: if (!_sampleStartClickInProgress) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleLastResult_Click"]
 N0["L1140 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenSampleResult` · L1143–1166

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1143–1166](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1143-L1166)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1110–1110](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1110-L1110) | OpenSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1140–1140](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1140-L1140) | OpenSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1151 | provider.OpenSampleResultAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:131 |
| 1152 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1152 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1154 | ShowLoadedSampleResult | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ShowLoadedSampleResult(Drilling.UI.Views.CSampleReviewResultFrame) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1168 |
| 1158 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1165 | EnsureSampleOffsetPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.EnsureSampleOffsetPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:45 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1145 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { } provider) |
| 1145 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1146 | local-declaration | 지역 변수를 선언합니다: var controller = _controller; |
| 1146 | variable-initializer | 변수의 초기값을 지정합니다: controller = _controller |
| 1147 | assignment | 값을 대상에 대입합니다: _sampleResultPending = true |
| 1148 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = false |
| 1149 | try | 예외 처리 범위입니다: try |
| 1151 | await | 비동기 완료를 기다립니다: await provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1151 | local-declaration | 지역 변수를 선언합니다: var frame = await provider.OpenSampleResultAsync(path, recipeId, runId); |
| 1151 | variable-initializer | 변수의 초기값을 지정합니다: frame = await provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(controller, _controller) |
| 1152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 1152 | if | 조건에 따라 분기합니다: if (IsLoaded && ReferenceEquals(controller, _controller) && ReferenceEquals(provider, InspectionPreviewProvider) && recipeId == _snapshot.RecipeId && runId == _snapshot.RunId) |
| 1154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowLoadedSampleResult(frame) |
| 1156 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("검사 결과 열기 실패", error.Message) |
| 1160 | finally | 종료 정리 구간입니다: finally |
| 1162 | assignment | 값을 대상에 대입합니다: _sampleResultPending = false |
| 1163 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = true |
| 1165 | await | 비동기 완료를 기다립니다: await EnsureSampleOffsetPreviewAsync() |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureSampleOffsetPreviewAsync() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenSampleResult"]
 N0["L1145 if"]
 M -->|포함| N0
 N1["L1149 try"]
 M -->|포함| N1
 N2["L1152 if"]
 N1 -->|포함| N2
 N3["L1156 catch"]
 N1 -->|포함| N3
 N4["L1160 finally"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowLoadedSampleResult` · L1168–1185

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1168–1185](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1168-L1185)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1154–1154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1154-L1154) | ShowLoadedSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1170 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 1172 | ResetResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:428 |
| 1176 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 1178 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:764 |
| 1181 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |
| 1182 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1261 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 1171 | assignment | 값을 대상에 대입합니다: _loadedSampleResult = frame |
| 1172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetResultEditViewFilters() |
| 1172 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 1173 | assignment | 값을 대상에 대입합니다: _sampleCopyReference = null |
| 1174 | assignment | 값을 대상에 대입합니다: _viewBasis = "CELL" |
| 1175 | assignment | 값을 대상에 대입합니다: _selectedCell = 0 |
| 1176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 1177 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 1178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(false) |
| 1179 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 1181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 1182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 1184 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.SelectedItem = ResultEditMode |
| 1184 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowLoadedSampleResult"]
 N0["L1172 if"]
 M -->|포함| N0
 N1["L1179 if"]
 M -->|포함| N1
 N2["L1184 else"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SamplePointId` · L1187–1188

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187–1188](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1187-L1188)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L240-L240) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:253–253](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L253-L253) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L49-L49) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L58-L58) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L101-L101) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L111-L111) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L120-L120) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L158-L158) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L187-L187) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1203–1203](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1203-L1203) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1206–1206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1206-L1206) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1255–1255](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1255-L1255) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1467–1467](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1467-L1467) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1492–1492](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1492-L1492) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1502–1502](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1502-L1502) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1534–1534](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1534-L1534) | SamplePointId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1188 | new | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:30 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo, point.ShotNo, point.HeadNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentLoadedSampleResult` · L1190–1191

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190–1191](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1190-L1191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L20-L20) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L50-L50) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L78-L78) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L135-L135) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L148-L148) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L168-L168) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:176–176](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L176-L176) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L181-L181) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L214-L214) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L32-L32) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L56-L56) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L87-L87) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L122-L122) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L193-L193) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L206-L206) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L213-L213) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L217-L217) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:225–225](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L225-L225) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1195–1195](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1195-L1195) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1200–1200](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1200-L1200) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1203–1203](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1203-L1203) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1206–1206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1206-L1206) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1253–1253](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1253-L1253) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1460–1460](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1460-L1460) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1511–1511](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1511-L1511) | CurrentLoadedSampleResult | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1190 | conditional-expression | 조건에 따라 결과식을 선택합니다: _loadedSampleResult is { } frame && frame.RecipeId == _snapshot.RecipeId && frame.RunId == _snapshot.RunId ? frame : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentLiveSampleResult` · L1193–1198

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1193–1198](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1193-L1198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleResult() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L30-L30) | CurrentLiveSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L49-L49) | CurrentLiveSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L73-L73) | CurrentLiveSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1200–1200](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1200-L1200) | CurrentLiveSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1306–1306](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1306-L1306) | CurrentLiveSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1195 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1195 | local-declaration | 지역 변수를 선언합니다: var saved = CurrentLoadedSampleResult(); |
| 1195 | variable-initializer | 변수의 초기값을 지정합니다: saved = CurrentLoadedSampleResult() |
| 1196 | conditional-expression | 조건에 따라 결과식을 선택합니다: _sampleResultPending && saved is not null && InspectionPreviewProvider?.SampleResultMotion?.DisplayResult is { } live && live.RecipeId == saved.RecipeId && live.RunId == saved.RunId && live.FilePath == saved.FilePath ? live : null |
| 1196 | return | 호출자에게 값 또는 제어를 반환합니다: return _sampleResultPending && saved is not null && InspectionPreviewProvider?.SampleResultMotion?.DisplayResult is { } live && live.RecipeId == saved.RecipeId && live.RunId == saved.RunId && live.FilePath == saved.FilePath ? live |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentDisplayedSampleResult` · L1200–1200

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1200–1200](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1200-L1200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentDisplayedSampleResult() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1489–1489](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1489-L1489) | CurrentDisplayedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1500–1500](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1500-L1500) | CurrentDisplayedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1521–1521](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1521-L1521) | CurrentDisplayedSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1200 | CurrentLiveSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1193 |
| 1200 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLiveSampleResult() |
| 1200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsLoadedResultShot` · L1202–1203

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1202–1203](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1202-L1203)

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
| 1203 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 1203 | .Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 1203 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.ContainsKey(SamplePointId(point)) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsDirectlyInspectedResultShot` · L1205–1206

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1205–1206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1205-L1206)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.IsDirectlyInspectedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L38-L38) | IsDirectlyInspectedResultShot | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L65-L65) | IsDirectlyInspectedResultShot | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L90-L90) | IsDirectlyInspectedResultShot | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L93-L93) | IsDirectlyInspectedResultShot | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L100-L100) | IsDirectlyInspectedResultShot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1206 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 1206 | .Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1206 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.GetValueOrDefault(SamplePointId(point)) |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewViewerButton_Click` · L1208–1208

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1208–1208](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1208-L1208)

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
| 1208 | OpenReviewViewerAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenReviewViewerAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1210 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1208 | await | 비동기 완료를 기다립니다: await OpenReviewViewerAsync() |
| 1208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenReviewViewerAsync() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenReviewViewerAsync` · L1210–1248

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1210–1248](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1210-L1248)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenReviewViewerAsync() |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101–1101](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1101-L1101) | OpenReviewViewerAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1208–1208](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1208-L1208) | OpenReviewViewerAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1215 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1221 | provider.PrepareSampleInspectionPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:117 |
| 1222 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1223 | BuildReviewViewerRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1250 |
| 1226 | _reviewViewerWindow.UpdateRequest | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.UpdateRequest(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:65 |
| 1229 | _reviewViewerWindow.Activate | unresolved | None |
| 1233 | new CManualInspectionReviewViewerWindow | resolved | Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CManualInspectionReviewViewerWindow(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:30 |
| 1235 | Window.GetWindow | unresolved | None |
| 1240 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1242 | viewer.Show | unresolved | None |
| 1246 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1212 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 1212 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 1213 | if | 조건에 따라 분기합니다: if (provider is null) |
| 1215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("REVIEW VIEWER", "INSPECTION 도면을 준비할 수 없습니다.") |
| 1216 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1219 | try | 예외 처리 범위입니다: try |
| 1221 | await | 비동기 완료를 기다립니다: await provider.PrepareSampleInspectionPreviewAsync() |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.PrepareSampleInspectionPreviewAsync() |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(InspectionPreviewProvider, provider) |
| 1222 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !ReferenceEquals(InspectionPreviewProvider, provider)) |
| 1222 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildReviewViewerRequest() |
| 1223 | local-declaration | 지역 변수를 선언합니다: var request = BuildReviewViewerRequest(); |
| 1223 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildReviewViewerRequest() |
| 1224 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow is { IsLoaded: true }) |
| 1226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewViewerWindow.UpdateRequest(request, _selectedCell) |
| 1227 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow.WindowState == WindowState.Minimized) |
| 1228 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow.WindowState = WindowState.Normal |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewViewerWindow.Activate() |
| 1230 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) } |
| 1233 | local-declaration | 지역 변수를 선언합니다: var viewer = new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) }; |
| 1233 | variable-initializer | 변수의 초기값을 지정합니다: viewer = new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) } |
| 1235 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1237 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = viewer |
| 1238 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: viewer.Closed += (_, _) => { if (ReferenceEquals(_reviewViewerWindow, viewer)) _reviewViewerWindow = null; } |
| 1240 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = null |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_reviewViewerWindow, viewer) |
| 1240 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_reviewViewerWindow, viewer)) |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewer.Show() |
| 1244 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("REVIEW VIEWER", $"Viewer를 열 수 없습니다.\n{error.Message}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenReviewViewerAsync"]
 N0["L1213 if"]
 M -->|포함| N0
 N1["L1219 try"]
 M -->|포함| N1
 N2["L1222 if"]
 N1 -->|포함| N2
 N3["L1224 if"]
 N1 -->|포함| N3
 N4["L1227 if"]
 N3 -->|포함| N4
 N5["L1240 if"]
 N1 -->|포함| N5
 N6["L1244 catch"]
 N1 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildReviewViewerRequest` · L1250–1259

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1250–1259](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1250-L1259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreviewRequest |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1223–1223](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1223-L1223) | BuildReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1264–1264](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1264-L1264) | BuildReviewViewerRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1252 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1036 |
| 1253 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 1254 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray | resolved | Drilling.UI.Views.CSampleInspectionShot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ToArray<Drilling.UI.Views.CSampleInspectionShot>() |
| 1254 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Distinct<Drilling.UI.Views.CSampleInspectionShot>() |
| 1254 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>) |
| 1254 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderByDescending<Drilling.UI.Views.CManualInspectionUiPoint, bool>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1254 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1255 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1255 | frame.Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 1255 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |
| 1257 | new CSampleInspectionShot | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:18 |
| 1258 | new | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest.CSampleInspectionPreviewRequest(string, System.Collections.Generic.IReadOnlyCollection<int>, bool, int, string, int, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleInspectionShot>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:73 |
| 1258 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:978 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 1252 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode) |
| 1252 | return | 호출자에게 값 또는 제어를 반환합니다: return BuildInspectionPreviewRequest(); |
| 1253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1253 | local-declaration | 지역 변수를 선언합니다: var frame = CurrentLoadedSampleResult(); |
| 1253 | variable-initializer | 변수의 초기값을 지정합니다: frame = CurrentLoadedSampleResult() |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1254 | conditional-expression | 조건에 따라 결과식을 선택합니다: frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) . |
| 1254 | local-declaration | 지역 변수를 선언합니다: var points = frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == |
| 1254 | variable-initializer | 변수의 초기값을 지정합니다: points = frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _fo |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.ContainsKey(SamplePointId(point)) |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleInspectionShot(point.CellNo, point.ShotNo) |
| 1258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ResultEditMode, [], false, 1, "PtoP", frame?.BeamNo ?? SelectedBeamNo(), points) |
| 1258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1258 | return | 호출자에게 값 또는 제어를 반환합니다: return new(ResultEditMode, [], false, 1, "PtoP", frame?.BeamNo ?? SelectedBeamNo(), points); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildReviewViewerRequest"]
 N0["L1252 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshOpenReviewViewerRequest` · L1261–1265

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1261–1265](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1261-L1265)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:425–425](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L425-L425) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:470–470](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L470-L470) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:593–593](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L593-L593) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1182–1182](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1182-L1182) | RefreshOpenReviewViewerRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1264 | viewer.UpdateRequest | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.UpdateRequest(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:65 |
| 1264 | BuildReviewViewerRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1250 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1263 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow is { IsLoaded: true } viewer) |
| 1264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewer.UpdateRequest(BuildReviewViewerRequest(), _selectedCell) |
| 1264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildReviewViewerRequest() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshOpenReviewViewerRequest"]
 N0["L1263 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InvalidateInspectionPreviewCache` · L1267–1272

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1267–1272](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1267-L1272)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L157-L157) | view.InvalidateInspectionPreviewCache | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L208-L208) | InvalidateInspectionPreviewCache | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:284–284](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L284-L284) | InvalidateInspectionPreviewCache | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:995–995](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L995-L995) | InvalidateInspectionPreviewCache | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1269 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheProvider = null |
| 1270 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheSource = null |
| 1271 | assignment | 값을 대상에 대입합니다: _inspectionPreviewRequestSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionConditionSummary` · L1274–1285

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1274–1285](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1274-L1285)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1329–1329](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1329-L1329) | InspectionConditionSummary | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1433–1433](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1433-L1433) | InspectionConditionSummary | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1278 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1278 | _inspectionHeads.Order().Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 1278 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 1279 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:973 |
| 1284 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:979 |
| 1284 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:978 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1276 | local-declaration | 지역 변수를 선언합니다: var option = _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL"  |
| 1276 | switch-expression | 값별 결과식을 선택합니다: _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "HEAD")}",  |
| 1276 | variable-initializer | 변수의 초기값을 지정합니다: option = _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "H |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")) |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().Select(head => $"H{head:00}") |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 1278 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")) |
| 1278 | conditional-expression | 조건에 따라 결과식을 선택합니다: RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "HEAD" |
| 1279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1284 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{_inspectionMode} · {option} · {SelectedInspectionMethod()} · Beam{SelectedBeamNo()}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionConditionSummary"]
 N0["L1276 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMaps` · L1287–1287

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287–1287](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1287-L1287)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L99-L99) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L140-L140) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L160-L160) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L125-L125) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:243–243](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L243-L243) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:348–348](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L348-L348) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L368-L368) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:531–531](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L531-L531) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:544–544](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L544-L544) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:592–592](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L592-L592) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:612–612](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L612-L612) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:749–749](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L749-L749) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:777–777](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L777-L777) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:785–785](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L785-L785) | RefreshMaps | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1287 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1289 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMapsCore` · L1289–1475

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1289–1475](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1289-L1475)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L214-L214) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:230–230](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L230-L230) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:424–424](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L424-L424) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:598–598](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L598-L598) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:769–769](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L769-L769) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287–1287](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1287-L1287) | RefreshMapsCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1292 | RefreshInspectionPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:988 |
| 1294 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:851 |
| 1295 | GetBasisPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:824 |
| 1296 | CurrentSampleOffsetWritePreview | resolved | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:26 |
| 1297 | OverlaySampleOffsetWritePreview | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetWritePreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CSampleOffsetApplyPreview) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:237 |
| 1304 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:23 |
| 1305 | CurrentLiveSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:29 |
| 1306 | CurrentLiveSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1193 |
| 1306 | SavedSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.SavedSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:18 |
| 1307 | OverlaySampleReviewResults | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleReviewResults(Drilling.UI.Views.CManualInspectionUiPoint[]) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1518 |
| 1308 | FilterEditedResultPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[]) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1486 |
| 1309 | GetResultPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1558 |
| 1311 | OverlaySampleOffsetPreview | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetPreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:250 |
| 1313 | FilterEditedResultLevel | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultLevel(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiSnapshot, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1497 |
| 1317 | AddEditedFineLineMasks | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.AddEditedFineLineMasks(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiPoint[]) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1507 |
| 1323 | IsAllCellScope | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:837 |
| 1325 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:839 |
| 1329 | InspectionConditionSummary | resolved | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1274 |
| 1334 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1698 |
| 1335 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1698 |
| 1336 | layoutPoints.Select(point => point.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1336 | layoutPoints.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1337 | offsetPoints.Select(point => point.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1337 | offsetPoints.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1341 | displaySnapshot.CellLayouts .Where(layout => headCellNumbers!.Contains(layout.CellNo)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 1341 | displaySnapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1342 | headCellNumbers!.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1349 | displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers!.Contains(layout.CellNo)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 1349 | displaySnapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1350 | offsetHeadCellNumbers!.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1357 | points.Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1357 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1358 | _selected.RemoveWhere | resolved | int System.Collections.Generic.HashSet<string>.RemoveWhere(System.Predicate<string>) |
| 1358 | keys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1359 | keys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1371 | OffsetMap.Configure | unresolved | None |
| 1380 | OffsetScatter.Configure | unresolved | None |
| 1380 | OffsetScatterPoints | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterPoints(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1715 |
| 1385 | SeedScatterAxis | candidate | OverloadResolutionFailure |
| 1392 | points.Where(IsDirectlyInspectedResultShot).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1392 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1394 | Enumerable.Empty<string> | resolved | System.Collections.Generic.IEnumerable<string> System.Linq.Enumerable.Empty<string>() |
| 1395 | points.Where(point => projection.TargetKeys.Contains(point.Key)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1395 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1395 | projection.TargetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1398 | ResultMap.Configure | unresolved | None |
| 1408 | ResultScatter.Configure | unresolved | None |
| 1413 | SeedScatterAxis | candidate | OverloadResolutionFailure |
| 1421 | RefreshLevelLegend | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1738 |
| 1424 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1597 |
| 1426 | points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)>.Count<(int CellNo, int ShotNo)>() |
| 1426 | points.Select(point => (point.CellNo, point.ShotNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)> System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)>.Distinct<(int CellNo, int ShotNo)>() |
| 1426 | points.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int ShotNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int ShotNo)>) |
| 1427 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1428 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1429 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1429 | HasDisplayedResult | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.HasDisplayedResult(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1483 |
| 1430 | offsetPoints.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1431 | offsetPoints.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1433 | InspectionConditionSummary | resolved | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1274 |
| 1437 | points.Select(point => point.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1437 | points.Select(point => point.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1437 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1439 | points.Select(point => point.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1439 | points.Select(point => point.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1439 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1440 | points.Select(point => point.HeadNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1440 | points.Select(point => point.HeadNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1440 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1445 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1446 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1455 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1457 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1459 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1460 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 1461 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:32 |
| 1463 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1464 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1464 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 1467 | .Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1467 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |
| 1468 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:177 |
| 1469 | FormatReferenceAxis | resolved | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1477 |
| 1470 | FormatReferenceAxis | resolved | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1477 |
| 1471 | BuildSampleSelectedShotRows | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW> Drilling.UI.Views.CManualInspectionSampleView.BuildSampleSelectedShotRows() · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:64 |
| 1474 | EnsureSampleOffsetPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.EnsureSampleOffsetPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:45 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1291 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 1291 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionPreview() |
| 1292 | if | 조건에 따라 분기합니다: if (!resultOnly) |
| 1293 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 1293 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 1294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 1294 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? null : GetInspectionProjection() |
| 1294 | local-declaration | 지역 변수를 선언합니다: var projection = editing ? null : GetInspectionProjection(); |
| 1294 | variable-initializer | 변수의 초기값을 지정합니다: projection = editing ? null : GetInspectionProjection() |
| 1295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetBasisPoints() |
| 1295 | local-declaration | 지역 변수를 선언합니다: var basisPoints = GetBasisPoints(); |
| 1295 | variable-initializer | 변수의 초기값을 지정합니다: basisPoints = GetBasisPoints() |
| 1296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetWritePreview() |
| 1296 | local-declaration | 지역 변수를 선언합니다: var writePreview = CurrentSampleOffsetWritePreview(); |
| 1296 | variable-initializer | 변수의 초기값을 지정합니다: writePreview = CurrentSampleOffsetWritePreview() |
| 1297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1297 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1297 | local-declaration | 지역 변수를 선언합니다: var offsetPoints = writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview); |
| 1297 | variable-initializer | 변수의 초기값을 지정합니다: offsetPoints = writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1298 | local-declaration | 지역 변수를 선언합니다: var displaySnapshot = _snapshot with { LevelMetric = "MAX_AXIS", LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm, LevelColors = _snapshot.CommonReviewLevelColors }; |
| 1298 | variable-initializer | 변수의 초기값을 지정합니다: displaySnapshot = _snapshot with { LevelMetric = "MAX_AXIS", LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm, LevelColors = _snapshot.CommonReviewLevelColors } |
| 1300 | assignment | 값을 대상에 대입합니다: LevelMetric = "MAX_AXIS" |
| 1301 | assignment | 값을 대상에 대입합니다: LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm |
| 1302 | assignment | 값을 대상에 대입합니다: LevelColors = _snapshot.CommonReviewLevelColors |
| 1304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 1304 | local-declaration | 지역 변수를 선언합니다: var savedPreview = CurrentSampleOffsetPreview(); |
| 1304 | variable-initializer | 변수의 초기값을 지정합니다: savedPreview = CurrentSampleOffsetPreview() |
| 1305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLiveSampleOffsetPreview() |
| 1305 | local-declaration | 지역 변수를 선언합니다: var livePreview = CurrentLiveSampleOffsetPreview(); |
| 1305 | variable-initializer | 변수의 초기값을 지정합니다: livePreview = CurrentLiveSampleOffsetPreview() |
| 1306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLiveSampleResult() |
| 1306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedSampleOffsetPreview() |
| 1306 | conditional-expression | 조건에 따라 결과식을 선택합니다: CurrentLiveSampleResult() is null ? SavedSampleOffsetPreview() : null |
| 1306 | local-declaration | 지역 변수를 선언합니다: var preview = livePreview ?? (CurrentLiveSampleResult() is null ? SavedSampleOffsetPreview() : null); |
| 1306 | variable-initializer | 변수의 초기값을 지정합니다: preview = livePreview ?? (CurrentLiveSampleResult() is null ? SavedSampleOffsetPreview() : null) |
| 1307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints) : GetResultPoints(basisPoints, projection)) |
| 1307 | conditional-expression | 조건에 따라 결과식을 선택합니다: projection is null ? FilterEditedResultPoints(basisPoints) : GetResultPoints(basisPoints, projection) |
| 1307 | local-declaration | 지역 변수를 선언합니다: var layoutPoints = OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints) : GetResultPoints(basisPoints, projection)); |
| 1307 | variable-initializer | 변수의 초기값을 지정합니다: layoutPoints = OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints) : GetResultPoints(basisPoints, projection)) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FilterEditedResultPoints(basisPoints) |
| 1309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetResultPoints(basisPoints, projection) |
| 1310 | if | 조건에 따라 분기합니다: if (preview is not null) |
| 1311 | assignment | 값을 대상에 대입합니다: layoutPoints = OverlaySampleOffsetPreview(layoutPoints, preview) |
| 1311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleOffsetPreview(layoutPoints, preview) |
| 1312 | local-declaration | 지역 변수를 선언합니다: var level = ResultEditLevel; |
| 1312 | variable-initializer | 변수의 초기값을 지정합니다: level = ResultEditLevel |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FilterEditedResultLevel(layoutPoints, displaySnapshot, level) |
| 1313 | conditional-expression | 조건에 따라 결과식을 선택합니다: level >= 0 ? FilterEditedResultLevel(layoutPoints, displaySnapshot, level) : layoutPoints |
| 1313 | local-declaration | 지역 변수를 선언합니다: var points = level >= 0 ? FilterEditedResultLevel(layoutPoints, displaySnapshot, level) : layoutPoints; |
| 1313 | variable-initializer | 변수의 초기값을 지정합니다: points = level >= 0 ? FilterEditedResultLevel(layoutPoints, displaySnapshot, level) : layoutPoints |
| 1314 | local-declaration | 지역 변수를 선언합니다: var fitResultTiles = editing && HasResultScopeFilter; |
| 1314 | variable-initializer | 변수의 초기값을 지정합니다: fitResultTiles = editing && HasResultScopeFilter |
| 1317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddEditedFineLineMasks(basisPoints, layoutPoints) |
| 1317 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? AddEditedFineLineMasks(basisPoints, layoutPoints) : layoutPoints |
| 1317 | local-declaration | 지역 변수를 선언합니다: var resultMapPoints = editing ? AddEditedFineLineMasks(basisPoints, layoutPoints) : layoutPoints; |
| 1317 | variable-initializer | 변수의 초기값을 지정합니다: resultMapPoints = editing ? AddEditedFineLineMasks(basisPoints, layoutPoints) : layoutPoints |
| 1319 | conditional-expression | 조건에 따라 결과식을 선택합니다: level >= 0 ? points : resultMapPoints |
| 1319 | local-declaration | 지역 변수를 선언합니다: var visibleResultMapPoints = level >= 0 ? points : resultMapPoints; |
| 1319 | variable-initializer | 변수의 초기값을 지정합니다: visibleResultMapPoints = level >= 0 ? points : resultMapPoints |
| 1320 | assignment | 값을 대상에 대입합니다: _renderedResultPoints = points |
| 1321 | assignment | 값을 대상에 대입합니다: _resultLayoutPoints = layoutPoints |
| 1322 | assignment | 값을 대상에 대입합니다: _renderedOffsetPoints = offsetPoints |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAllCellScope() |
| 1323 | local-declaration | 지역 변수를 선언합니다: var allCellScope = IsAllCellScope(); |
| 1323 | variable-initializer | 변수의 초기값을 지정합니다: allCellScope = IsAllCellScope() |
| 1324 | assignment | 값을 대상에 대입합니다: ResultMap.NavigateCellHeadersOnClick = _viewBasis == "HEAD" ? _selectedHead == 0 : _selectedCell == 0 |
| 1324 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? _selectedHead == 0 : _selectedCell == 0 |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 1326 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 1326 | local-declaration | 지역 변수를 선언합니다: var basisScope = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}"; |
| 1326 | variable-initializer | 변수의 초기값을 지정합니다: basisScope = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 1327 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1327 | local-declaration | 지역 변수를 선언합니다: var scope = editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope; |
| 1327 | variable-initializer | 변수의 초기값을 지정합니다: scope = editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1328 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InspectionConditionSummary() |
| 1331 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1331 | conditional-expression | 조건에 따라 결과식을 선택합니다: allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1331 | local-declaration | 지역 변수를 선언합니다: var scopeLabel = _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}"; |
| 1331 | variable-initializer | 변수의 초기값을 지정합니다: scopeLabel = _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1332 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? "ALL" : "ALL INSPECTION" |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(layoutPoints, out _, out _) |
| 1334 | local-declaration | 지역 변수를 선언합니다: var preserveHeadCellPlacement = TryGetHeadCellGrid(layoutPoints, out _, out _); |
| 1334 | variable-initializer | 변수의 초기값을 지정합니다: preserveHeadCellPlacement = TryGetHeadCellGrid(layoutPoints, out _, out _) |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(offsetPoints, out _, out _) |
| 1335 | local-declaration | 지역 변수를 선언합니다: var preserveOffsetHeadCellPlacement = TryGetHeadCellGrid(offsetPoints, out _, out _); |
| 1335 | variable-initializer | 변수의 초기값을 지정합니다: preserveOffsetHeadCellPlacement = TryGetHeadCellGrid(offsetPoints, out _, out _) |
| 1336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Select(point => point.CellNo).ToHashSet() |
| 1336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Select(point => point.CellNo) |
| 1336 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveHeadCellPlacement ? layoutPoints.Select(point => point.CellNo).ToHashSet() : null |
| 1336 | local-declaration | 지역 변수를 선언합니다: var headCellNumbers = preserveHeadCellPlacement ? layoutPoints.Select(point => point.CellNo).ToHashSet() : null; |
| 1336 | variable-initializer | 변수의 초기값을 지정합니다: headCellNumbers = preserveHeadCellPlacement ? layoutPoints.Select(point => point.CellNo).ToHashSet() : null |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Select(point => point.CellNo).ToHashSet() |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Select(point => point.CellNo) |
| 1337 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveOffsetHeadCellPlacement ? offsetPoints.Select(point => point.CellNo).ToHashSet() : null |
| 1337 | local-declaration | 지역 변수를 선언합니다: var offsetHeadCellNumbers = preserveOffsetHeadCellPlacement ? offsetPoints.Select(point => point.CellNo).ToHashSet() : null; |
| 1337 | variable-initializer | 변수의 초기값을 지정합니다: offsetHeadCellNumbers = preserveOffsetHeadCellPlacement ? offsetPoints.Select(point => point.CellNo).ToHashSet() : null |
| 1338 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers!.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1338 | local-declaration | 지역 변수를 선언합니다: var mapSnapshot = preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers!.Contains(layout.CellNo)) .ToArray() } : displaySnapshot; |
| 1338 | variable-initializer | 변수의 초기값을 지정합니다: mapSnapshot = preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers!.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => headCellNumbers!.Contains(layout.CellNo)) |
| 1341 | assignment | 값을 대상에 대입합니다: CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers!.Contains(layout.CellNo)) .ToArray() |
| 1341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => headCellNumbers!.Contains(layout.CellNo)) .ToArray() |
| 1342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headCellNumbers!.Contains(layout.CellNo) |
| 1346 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers!.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1346 | local-declaration | 지역 변수를 선언합니다: var offsetMapSnapshot = preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers!.Contains(layout.CellNo)) .ToArray() } : displaySnapshot; |
| 1346 | variable-initializer | 변수의 초기값을 지정합니다: offsetMapSnapshot = preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers!.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers!.Contains(layout.CellNo)) |
| 1349 | assignment | 값을 대상에 대입합니다: CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers!.Contains(layout.CellNo)) .ToArray() |
| 1349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers!.Contains(layout.CellNo)) .ToArray() |
| 1350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetHeadCellNumbers!.Contains(layout.CellNo) |
| 1354 | local-declaration | 지역 변수를 선언합니다: var trimSelection = _selected.Count > 0 && _inspectionMode is not ("SELECT SHOT" or "SELECT LINE"); |
| 1354 | variable-initializer | 변수의 초기값을 지정합니다: trimSelection = _selected.Count > 0 && _inspectionMode is not ("SELECT SHOT" or "SELECT LINE") |
| 1355 | if | 조건에 따라 분기합니다: if (trimSelection &#124;&#124; _focusKey is not null) |
| 1357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 1357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 1357 | local-declaration | 지역 변수를 선언합니다: var keys = points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal); |
| 1357 | variable-initializer | 변수의 초기값을 지정합니다: keys = points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.RemoveWhere(key => !keys.Contains(key)) |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(key) |
| 1358 | if | 조건에 따라 분기합니다: if (trimSelection) |
| 1359 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 1359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(_focusKey) |
| 1359 | if | 조건에 따라 분기합니다: if (_focusKey is not null && !keys.Contains(_focusKey)) |
| 1362 | local-declaration | 지역 변수를 선언합니다: var arrangeHeadGroupsHorizontally = _viewBasis == "CELL"; |
| 1362 | variable-initializer | 변수의 초기값을 지정합니다: arrangeHeadGroupsHorizontally = _viewBasis == "CELL" |
| 1363 | local-declaration | 지역 변수를 선언합니다: var singleCellScope = _viewBasis == "CELL" && _selectedCell > 0; |
| 1363 | variable-initializer | 변수의 초기값을 지정합니다: singleCellScope = _viewBasis == "CELL" && _selectedCell > 0 |
| 1364 | assignment | 값을 대상에 대입합니다: ResultMap.ShowTileValues = preview is not null &#124;&#124; fitResultTiles &#124;&#124; !allCellScope &#124;&#124; _inspectionMode is "ROUGH" or "ALL SHOT" |
| 1365 | assignment | 값을 대상에 대입합니다: ResultMap.ShowMeasuredTileValues = editing &#124;&#124; InspectionPreviewProvider?.IsSampleReviewActive == true |
| 1366 | assignment | 값을 대상에 대입합니다: ResultMap.LimitShotTileSize = fitResultTiles |
| 1367 | assignment | 값을 대상에 대입합니다: ResultMap.MaximumTileHeight = HasResultScopeFilter ? 64 : double.PositiveInfinity |
| 1367 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasResultScopeFilter ? 64 : double.PositiveInfinity |
| 1368 | assignment | 값을 대상에 대입합니다: OffsetMap.MaximumTileHeight = double.PositiveInfinity |
| 1369 | if | 조건에 따라 분기합니다: if (!resultOnly && !_offsetCollapsed && !_offsetDispersion) |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMap.Configure(offsetMapSnapshot, offsetPoints, offsetPoints, [], null, null, "offsetplain", $"SAMPLE&#124;OFFSET&#124;{basisScope}", preserveCellPlacement: preserveOffsetHeadCellPlacement, arrangeHeadGroupsHorizontally: arra… |
| 1378 | if | 조건에 따라 분기합니다: if (!resultOnly && !_offsetCollapsed && _offsetDispersion) |
| 1380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetScatterPoints(offsetPoints, basisScope) |
| 1380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetScatter.Configure(OffsetScatterPoints(offsetPoints, basisScope), [], singleCellScope, _snapshot.ToleranceXUm, _snapshot.ToleranceYUm, $"{scopeLabel}에 저장된 Review Offset이 없습니다.", null, $"{_snapshot.RecipeId}&#124;{_snapsh… |
| 1383 | if | 조건에 따라 분기합니다: if (!_offsetAxisInitialized) |
| 1385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SeedScatterAxis(OffsetScatter, OffsetScatterMinInput, OffsetScatterMaxInput, OffsetScatterUnitInput) |
| 1386 | assignment | 값을 대상에 대입합니다: _offsetAxisInitialized = true |
| 1391 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? points.Where(IsDirectlyInspectedResultShot).Select(point => point.Key) : _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.Contains(point.Key)).Sele |
| 1391 | local-declaration | 지역 변수를 선언합니다: var inspectionOutlineKeys = editing ? points.Where(IsDirectlyInspectedResultShot).Select(point => point.Key) : _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKe |
| 1391 | variable-initializer | 변수의 초기값을 지정합니다: inspectionOutlineKeys = editing ? points.Where(IsDirectlyInspectedResultShot).Select(point => point.Key) : _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.C |
| 1392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(IsDirectlyInspectedResultShot).Select(point => point.Key) |
| 1392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(IsDirectlyInspectedResultShot) |
| 1393 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key) |
| 1394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Empty<string>() |
| 1395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key) |
| 1395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => projection.TargetKeys.Contains(point.Key)) |
| 1395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projection.TargetKeys.Contains(point.Key) |
| 1396 | if | 조건에 따라 분기합니다: if (!_resultDispersion) |
| 1398 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? _sampleCopyReference?.Key : null |
| 1398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMap.Configure(mapSnapshot, resultMapPoints, visibleResultMapPoints, _selected, _focusKey, editing ? _sampleCopyReference?.Key : null, preview is null ? "level" : "offsetpreview", $"SAMPLE&#124;RESULT&#124;{scope}", preserveC… |
| 1399 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? "level" : "offsetpreview" |
| 1405 | else | 앞 조건이 거짓인 경로입니다: else |
| 1407 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? $"{scope}:{level}" : scope |
| 1407 | local-declaration | 지역 변수를 선언합니다: var scatterScope = editing ? $"{scope}:{level}" : scope; |
| 1407 | variable-initializer | 변수의 초기값을 지정합니다: scatterScope = editing ? $"{scope}:{level}" : scope |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultScatter.Configure(points, _selected, singleCellScope, _snapshot.ToleranceXUm, _snapshot.ToleranceYUm, $"{scopeLabel}에 유효한 검사 결과가 없습니다.", _focusKey, $"{_snapshot.RecipeId}&#124;{_snapshot.RunId}", $"SAMPLE&#124;RESULT&#124;{scatte… |
| 1411 | if | 조건에 따라 분기합니다: if (!_resultAxisInitialized) |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SeedScatterAxis(ResultScatter, ResultScatterMinInput, ResultScatterMaxInput, ResultScatterUnitInput) |
| 1414 | assignment | 값을 대상에 대입합니다: _resultAxisInitialized = true |
| 1417 | assignment | 값을 대상에 대입합니다: GlassCellPreviewImage.Source = null |
| 1418 | assignment | 값을 대상에 대입합니다: GlassCellPreviewOverlayImage.Source = null |
| 1419 | assignment | 값을 대상에 대입합니다: GlassCellPreviewLabels.ItemsSource = null |
| 1420 | assignment | 값을 대상에 대입합니다: GlassCellPreviewSummary.Text = "" |
| 1421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshLevelLegend() |
| 1422 | local-declaration | 지역 변수를 선언합니다: var resetMapScroll = _mapCanvasScope != scope; |
| 1422 | variable-initializer | 변수의 초기값을 지정합니다: resetMapScroll = _mapCanvasScope != scope |
| 1423 | assignment | 값을 대상에 대입합니다: _mapCanvasScope = scope |
| 1424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(resetMapScroll) |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count() |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)).Distinct() |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)) |
| 1426 | local-declaration | 지역 변수를 선언합니다: var shotCount = points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count(); |
| 1426 | variable-initializer | 변수의 초기값을 지정합니다: shotCount = points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count() |
| 1427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(HasDisplayedResult) |
| 1427 | local-declaration | 지역 변수를 선언합니다: var measured = points.Count(HasDisplayedResult); |
| 1427 | variable-initializer | 변수의 초기값을 지정합니다: measured = points.Count(HasDisplayedResult) |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK") |
| 1428 | local-declaration | 지역 변수를 선언합니다: var ok = points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK"); |
| 1428 | variable-initializer | 변수의 초기값을 지정합니다: ok = points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK") |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG") |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasDisplayedResult(point) |
| 1429 | local-declaration | 지역 변수를 선언합니다: var ng = points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG"); |
| 1429 | variable-initializer | 변수의 초기값을 지정합니다: ng = points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG") |
| 1430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized) |
| 1430 | local-declaration | 지역 변수를 선언합니다: var offsets = offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized); |
| 1430 | variable-initializer | 변수의 초기값을 지정합니다: offsets = offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized) |
| 1431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Count(point => point.IsMeasurementOffsetInitialized) |
| 1431 | local-declaration | 지역 변수를 선언합니다: var initialized = offsetPoints.Count(point => point.IsMeasurementOffsetInitialized); |
| 1431 | variable-initializer | 변수의 초기값을 지정합니다: initialized = offsetPoints.Count(point => point.IsMeasurementOffsetInitialized) |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InspectionConditionSummary() |
| 1433 | conditional-expression | 조건에 따라 결과식을 선택합니다: !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : "" |
| 1433 | local-declaration | 지역 변수를 선언합니다: var inspectionSummary = !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : ""; |
| 1433 | variable-initializer | 변수의 초기값을 지정합니다: inspectionSummary = !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : "" |
| 1434 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1434 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1434 | local-declaration | 지역 변수를 선언합니다: var allScopeMapName = preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP"; |
| 1434 | variable-initializer | 변수의 초기값을 지정합니다: allScopeMapName = preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1435 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? null : _inspectionPreview.ValidationMessage |
| 1435 | local-declaration | 지역 변수를 선언합니다: var planError = editing ? null : _inspectionPreview.ValidationMessage; |
| 1435 | variable-initializer | 변수의 초기값을 지정합니다: planError = editing ? null : _inspectionPreview.ValidationMessage |
| 1436 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"H{_selectedHead:00} 기준 · {(preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음")} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shotCount:N0}개" : allCellScope ? $"ALL · |
| 1436 | assignment | 값을 대상에 대입합니다: CellBasisText.Text = planError ?? ((_viewBasis == "HEAD" ? $"H{_selectedHead:00} 기준 · {(preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음")} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shot |
| 1437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct().Count() |
| 1437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct() |
| 1437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1437 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음" |
| 1438 | conditional-expression | 조건에 따라 결과식을 선택합니다: allCellScope ? $"ALL · {allScopeMapName} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shotCount:N0}개" : $"CELL {_selectedCell:00} 기준 · HEAD {points.Select(point => point.HeadNo).Distinct().Count():N |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct().Count() |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct() |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo).Distinct().Count() |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo).Distinct() |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo) |
| 1442 | assignment | 값을 대상에 대입합니다: CellBasisText.ToolTip = planError |
| 1443 | assignment | 값을 대상에 대입합니다: ResultMapTitle.Text = livePreview is not null ? "재검사 OFFSET 미리보기" : preview is null ? "검사 결과" : "계산된 OFFSET" |
| 1443 | conditional-expression | 조건에 따라 결과식을 선택합니다: livePreview is not null ? "재검사 OFFSET 미리보기" : preview is null ? "검사 결과" : "계산된 OFFSET" |
| 1443 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? "검사 결과" : "계산된 OFFSET" |
| 1444 | assignment | 값을 대상에 대입합니다: ResultSummaryText.Text = preview is null ? $"측정 {measured:N0} · OK {ok:N0} · NG {ng:N0} · 미측정 {Math.Max(0, points.Length - measured):N0}" : $"계산 {measured:N0} · 값 없음 {Math.Max(0, points.Length - measured):N0}" |
| 1444 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? $"측정 {measured:N0} · OK {ok:N0} · NG {ng:N0} · 미측정 {Math.Max(0, points.Length - measured):N0}" : $"계산 {measured:N0} · 값 없음 {Math.Max(0, points.Length - measured):N0}" |
| 1445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, points.Length - measured) |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, points.Length - measured) |
| 1447 | local-declaration | 지역 변수를 선언합니다: var offsetTitle = writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" }; |
| 1447 | switch-expression | 값별 결과식을 선택합니다: writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" } |
| 1447 | variable-initializer | 변수의 초기값을 지정합니다: offsetTitle = writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" } |
| 1453 | assignment | 값을 대상에 대입합니다: OffsetMapTitle.Text = OffsetCollapsedTitle.Text = offsetTitle |
| 1453 | assignment | 값을 대상에 대입합니다: OffsetCollapsedTitle.Text = offsetTitle |
| 1454 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is null ? "현재값" : "미리보기" |
| 1454 | local-declaration | 지역 변수를 선언합니다: var offsetCountLabel = writePreview is null ? "현재값" : "미리보기"; |
| 1454 | variable-initializer | 변수의 초기값을 지정합니다: offsetCountLabel = writePreview is null ? "현재값" : "미리보기" |
| 1455 | assignment | 값을 대상에 대입합니다: OffsetSummaryText.Text = $"{offsetCountLabel} {offsets:N0} · 초기화 {initialized:N0} · 값 없음 {Math.Max(0, offsetPoints.Length - offsets - initialized):N0}" |
| 1455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, offsetPoints.Length - offsets - initialized) |
| 1456 | local-declaration | 지역 변수를 선언합니다: var offsetFileName = writePreview?.BasisFileName ?? _snapshot.FinalOffsetFileName; |
| 1456 | variable-initializer | 변수의 초기값을 지정합니다: offsetFileName = writePreview?.BasisFileName ?? _snapshot.FinalOffsetFileName |
| 1457 | assignment | 값을 대상에 대입합니다: OffsetFileNameText.Text = !string.IsNullOrWhiteSpace(offsetFileName) ? offsetFileName : "Review Offset 파일 없음" |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(offsetFileName) |
| 1457 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(offsetFileName) ? offsetFileName : "Review Offset 파일 없음" |
| 1458 | assignment | 값을 대상에 대입합니다: OffsetFileNameText.ToolTip = writePreview is not null ? OffsetFileNameText.Text : !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1458 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is not null ? OffsetFileNameText.Text : !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) |
| 1459 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1460 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? CurrentLoadedSampleResult() : null |
| 1460 | local-declaration | 지역 변수를 선언합니다: var loadedResult = editing ? CurrentLoadedSampleResult() : null; |
| 1460 | variable-initializer | 변수의 초기값을 지정합니다: loadedResult = editing ? CurrentLoadedSampleResult() : null |
| 1461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(loadedResult, savedPreview is not null) |
| 1462 | local-declaration | 지역 변수를 선언합니다: var resultPath = loadedResult?.FilePath; |
| 1462 | variable-initializer | 변수의 초기값을 지정합니다: resultPath = loadedResult?.FilePath |
| 1463 | assignment | 값을 대상에 대입합니다: SampleResultInspectionText.Text = string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) ? "-" : loadedResult.InspectionSummary |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) |
| 1463 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) ? "-" : loadedResult.InspectionSummary |
| 1464 | assignment | 값을 대상에 대입합니다: SampleResultFileText.Text = string.IsNullOrWhiteSpace(resultPath) ? "-" : Path.GetFileName(resultPath) |
| 1464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(resultPath) |
| 1464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(resultPath) |
| 1464 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(resultPath) ? "-" : Path.GetFileName(resultPath) |
| 1465 | assignment | 값을 대상에 대입합니다: SampleResultFileText.ToolTip = resultPath |
| 1466 | conditional-expression | 조건에 따라 결과식을 선택합니다: loadedResult is not null ? _sampleCopyReference : null |
| 1466 | local-declaration | 지역 변수를 선언합니다: var reference = loadedResult is not null ? _sampleCopyReference : null; |
| 1466 | variable-initializer | 변수의 초기값을 지정합니다: reference = loadedResult is not null ? _sampleCopyReference : null |
| 1467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(reference) |
| 1467 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1467 | local-declaration | 지역 변수를 선언합니다: var referenceResult = reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)); |
| 1467 | variable-initializer | 변수의 초기값을 지정합니다: referenceResult = reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1468 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceText.Text = reference is null ? "-" : SampleResultShotLabel(reference) |
| 1468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(reference) |
| 1468 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference is null ? "-" : SampleResultShotLabel(reference) |
| 1469 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceXText.Text = FormatReferenceAxis(referenceResult?.XUm) |
| 1469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatReferenceAxis(referenceResult?.XUm) |
| 1470 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceYText.Text = FormatReferenceAxis(referenceResult?.YUm) |
| 1470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatReferenceAxis(referenceResult?.YUm) |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleSelectedShotRows() |
| 1471 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? BuildSampleSelectedShotRows().Count : 0 |
| 1471 | local-declaration | 지역 변수를 선언합니다: var selectedShotCount = editing ? BuildSampleSelectedShotRows().Count : 0; |
| 1471 | variable-initializer | 변수의 초기값을 지정합니다: selectedShotCount = editing ? BuildSampleSelectedShotRows().Count : 0 |
| 1472 | assignment | 값을 대상에 대입합니다: SampleSelectedShotCountText.Text = $"현재 선택 SHOT 갯수 : {selectedShotCount:N0}개" |
| 1473 | assignment | 값을 대상에 대입합니다: SampleSelectedShotListButton.IsEnabled = selectedShotCount > 0 |
| 1474 | assignment | 값을 대상에 대입합니다: _ = EnsureSampleOffsetPreviewAsync() |
| 1474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureSampleOffsetPreviewAsync() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshMapsCore"]
 N0["L1291 if"]
 M -->|포함| N0
 N1["L1292 if"]
 M -->|포함| N1
 N2["L1310 if"]
 M -->|포함| N2
 N3["L1355 if"]
 M -->|포함| N3
 N4["L1358 if"]
 N3 -->|포함| N4
 N5["L1359 if"]
 N3 -->|포함| N5
 N6["L1369 if"]
 M -->|포함| N6
 N7["L1378 if"]
 M -->|포함| N7
 N8["L1383 if"]
 N7 -->|포함| N8
 N9["L1396 if"]
 M -->|포함| N9
 N10["L1405 else"]
 N9 -->|포함| N10
 N11["L1411 if"]
 N10 -->|포함| N11
 N12["L1447 switch-expression"]
 M -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatReferenceAxis` · L1477–1479

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1477–1479](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1477-L1479)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1469–1469](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1469-L1469) | FormatReferenceAxis | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1470–1470](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1470-L1470) | FormatReferenceAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1477 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1478 | (value / 1000.0).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1477 | conditional-expression | 조건에 따라 결과식을 선택합니다: valueUm is double value && double.IsFinite(value) ? (value / 1000.0).ToString("+0.0000;-0.0000;0.0000", CultureInfo.InvariantCulture) + " mm" : "-" |
| 1478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (value / 1000.0).ToString("+0.0000;-0.0000;0.0000", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SampleReviewMeasurementSource` · L1481–1481

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1481–1481](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1481-L1481)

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
| 1481 | variable-initializer | 변수의 초기값을 지정합니다: SampleReviewMeasurementSource = "SAMPLE_REVIEW" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasDisplayedResult` · L1483–1484

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1483–1484](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1483-L1484)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1429–1429](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1429-L1429) | HasDisplayedResult | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FilterEditedResultPoints` · L1486–1495

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1486–1495](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1486-L1495)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[]) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| basisPoints | Drilling.UI.Views.CManualInspectionUiPoint[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1308–1308](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1308-L1308) | FilterEditedResultPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1489 | CurrentDisplayedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentDisplayedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1200 |
| 1491 | basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!_inspectionFilterEnabled &#124;&#124; result.IsDirectlyInspected) && (!onlyNg &#124;&#124; result.Judge == "NG")).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1491 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1492 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1492 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1488 | if | 조건에 따라 분기합니다: if (!HasResultScopeFilter) |
| 1488 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 1489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentDisplayedSampleResult() |
| 1489 | if | 조건에 따라 분기합니다: if (CurrentDisplayedSampleResult() is not { } frame) |
| 1489 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 1490 | local-declaration | 지역 변수를 선언합니다: var onlyNg = ResultEditOnlyNg; |
| 1490 | variable-initializer | 변수의 초기값을 지정합니다: onlyNg = ResultEditOnlyNg |
| 1491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!_inspectionFilterEnabled &#124;&#124; result.IsDirectlyInspected) && (!onlyNg &#124;&#124; result.Judge… |
| 1491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!_inspectionFilterEnabled &#124;&#124; result.IsDirectlyInspected) && (!onlyNg &#124;&#124; result.Judge… |
| 1491 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!_inspectionFilterEnabled &#124;&#124; result.IsDirectlyInspected) && (!onlyNg &#124;&#124; result.Judge == |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(point)) |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FilterEditedResultPoints"]
 N0["L1488 if"]
 M -->|포함| N0
 N1["L1489 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FilterEditedResultLevel` · L1497–1505

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1497–1505](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1497-L1505)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultLevel(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiSnapshot, int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| layoutPoints | Drilling.UI.Views.CManualInspectionUiPoint[] | None | False /  |
| displaySnapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| level | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1313–1313](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1313-L1313) | FilterEditedResultLevel | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1500 | CurrentDisplayedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentDisplayedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1200 |
| 1501 | layoutPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric, displaySnapshot.LevelBoundsUm) == level).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1501 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1502 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1502 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |
| 1503 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:172 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentDisplayedSampleResult() |
| 1500 | if | 조건에 따라 분기합니다: if (CurrentDisplayedSampleResult() is not { } frame) |
| 1500 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 1501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric… |
| 1501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric… |
| 1501 | return | 호출자에게 값 또는 제어를 반환합니다: return layoutPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric, d |
| 1502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(point)) |
| 1502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric, displaySnapshot.LevelBoundsUm) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FilterEditedResultLevel"]
 N0["L1500 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddEditedFineLineMasks` · L1507–1516

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1507–1516](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1507-L1516)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1317–1317](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1317-L1317) | AddEditedFineLineMasks | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1511 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 1511 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 1512 | results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row)>.ToHashSet<(int CellNo, int HeadNo, int Row)>() |
| 1512 | results.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo, int Row)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo, int Row)>) |
| 1513 | basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 1513 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1514 | measuredLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row)>.Contains((int CellNo, int HeadNo, int Row)) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1510 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled &#124;&#124; ResultEditOnlyNg &#124;&#124; results.Length == 0 &#124;&#124; !string.Equals(CurrentLoadedSampleResult()?.Mode, "FINE", StringComparison.OrdinalIgnoreCase)) |
| 1511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(CurrentLoadedSampleResult()?.Mode, "FINE", StringComparison.OrdinalIgnoreCase) |
| 1511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1511 | return | 호출자에게 값 또는 제어를 반환합니다: return results; |
| 1512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet() |
| 1512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Select(point => (point.CellNo, point.HeadNo, point.Row)) |
| 1512 | local-declaration | 지역 변수를 선언합니다: var measuredLines = results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet(); |
| 1512 | variable-initializer | 변수의 초기값을 지정합니다: measuredLines = results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet() |
| 1513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) |
| 1513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select(point => point with { WorkingJudge = "UNMEASURED", WorkingXUm = null, WorkingYUm = null }) |
| 1513 | return | 호출자에게 값 또는 제어를 반환합니다: return [..results, ..basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select(point => point with { WorkingJudge = "UNMEASURED", WorkingXUm = null, WorkingYUm = null })] |
| 1514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measuredLines.Contains((point.CellNo, point.HeadNo, point.Row)) |
| 1515 | assignment | 값을 대상에 대입합니다: WorkingJudge = "UNMEASURED" |
| 1515 | assignment | 값을 대상에 대입합니다: WorkingXUm = null |
| 1515 | assignment | 값을 대상에 대입합니다: WorkingYUm = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddEditedFineLineMasks"]
 N0["L1510 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OverlaySampleReviewResults` · L1518–1556

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1518–1556](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1518-L1556)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1307–1309](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1307-L1309) | OverlaySampleReviewResults | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1521 | CurrentDisplayedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentDisplayedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1200 |
| 1522 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1525 | _sampleDisplayPoints.Clear | resolved | void System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.Clear() |
| 1527 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1528 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:978 |
| 1531 | points.Select(point => { if (point.IsMasked) return point; var id = SamplePointId(point); CSampleReviewMeasurement? result = null; if (frame?.Shots.TryGetValue(id, out result) != true && !editing) return point; if (_sampleDisplayPoints.TryGetValue(point.Key, out var cached) && ReferenceEquals(point, cached.Source) && Equals(cached.Result, result)) … | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1531 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 1534 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |
| 1536 | .Shots.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.UI.Views.CSampleReviewMeasurement?) |
| 1537 | _sampleDisplayPoints.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.TryGetValue(string, out (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)) |
| 1538 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1538 | Equals | resolved | bool object.Equals(object?, object?) |
| 1545 | frame!.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63 |
| 1551 | frame.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1520 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 1520 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 1521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentDisplayedSampleResult() |
| 1521 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? CurrentDisplayedSampleResult() : InspectionPreviewProvider?.SampleReviewResults |
| 1521 | local-declaration | 지역 변수를 선언합니다: var frame = editing ? CurrentDisplayedSampleResult() : InspectionPreviewProvider?.SampleReviewResults; |
| 1521 | variable-initializer | 변수의 초기값을 지정합니다: frame = editing ? CurrentDisplayedSampleResult() : InspectionPreviewProvider?.SampleReviewResults |
| 1522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, _sampleDisplayFrame) |
| 1522 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(frame, _sampleDisplayFrame)) |
| 1524 | assignment | 값을 대상에 대입합니다: _sampleDisplayFrame = frame |
| 1525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleDisplayPoints.Clear() |
| 1527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_snapshot.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 1527 | if | 조건에 따라 분기합니다: if (!editing && (frame is null &#124;&#124; !frame.RecipeId.Equals(_snapshot.RecipeId, StringComparison.OrdinalIgnoreCase) &#124;&#124; frame.RunId != _snapshot.RunId &#124;&#124; frame.BeamNo != SelectedBeamNo())) |
| 1528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1529 | return | 호출자에게 값 또는 제어를 반환합니다: return points; |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { if (point.IsMasked) return point; var id = SamplePointId(point); CSampleReviewMeasurement? result = null; if (frame?.Shots.TryGetValue(id, out result) != true && !editing) return point; if (_samp… |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { if (point.IsMasked) return point; var id = SamplePointId(point); CSampleReviewMeasurement? result = null; if (frame?.Shots.TryGetValue(id, out result) != true && !editing) return point; if (_samp… |
| 1531 | return | 호출자에게 값 또는 제어를 반환합니다: return points.Select(point => { if (point.IsMasked) return point; var id = SamplePointId(point); CSampleReviewMeasurement? result = null; if (frame?.Shots.TryGetValue(id, out result) != true && !editing) return point; if (_sampleD |
| 1533 | if | 조건에 따라 분기합니다: if (point.IsMasked) |
| 1533 | return | 호출자에게 값 또는 제어를 반환합니다: return point; |
| 1534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1534 | local-declaration | 지역 변수를 선언합니다: var id = SamplePointId(point); |
| 1534 | variable-initializer | 변수의 초기값을 지정합니다: id = SamplePointId(point) |
| 1535 | local-declaration | 지역 변수를 선언합니다: CSampleReviewMeasurement? result = null; |
| 1535 | variable-initializer | 변수의 초기값을 지정합니다: result = null |
| 1536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.TryGetValue(id, out result) |
| 1536 | if | 조건에 따라 분기합니다: if (frame?.Shots.TryGetValue(id, out result) != true && !editing) |
| 1536 | return | 호출자에게 값 또는 제어를 반환합니다: return point; |
| 1537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleDisplayPoints.TryGetValue(point.Key, out var cached) |
| 1537 | if | 조건에 따라 분기합니다: if (_sampleDisplayPoints.TryGetValue(point.Key, out var cached) && ReferenceEquals(point, cached.Source) && Equals(cached.Result, result)) |
| 1538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(point, cached.Source) |
| 1538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(cached.Result, result) |
| 1539 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.Display; |
| 1540 | local-declaration | 지역 변수를 선언합니다: var display = point with { WorkingJudge = result?.Judge ?? "UNMEASURED", WorkingXUm = result?.XUm, WorkingYUm = result?.YUm, BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id), IsMeasurementOffsetInitialized = false,  |
| 1540 | variable-initializer | 변수의 초기값을 지정합니다: display = point with { WorkingJudge = result?.Judge ?? "UNMEASURED", WorkingXUm = result?.XUm, WorkingYUm = result?.YUm, BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id), IsMeasurementOffsetInitialized = false, IsMe |
| 1542 | assignment | 값을 대상에 대입합니다: WorkingJudge = result?.Judge ?? "UNMEASURED" |
| 1543 | assignment | 값을 대상에 대입합니다: WorkingXUm = result?.XUm |
| 1544 | assignment | 값을 대상에 대입합니다: WorkingYUm = result?.YUm |
| 1545 | assignment | 값을 대상에 대입합니다: BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id) |
| 1545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame!.GetShotBeam(id) |
| 1545 | conditional-expression | 조건에 따라 결과식을 선택합니다: result is null ? point.BeamNo : frame!.GetShotBeam(id) |
| 1546 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 1547 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = result is { Judge: "NG", XUm: null } |
| 1548 | assignment | 값을 대상에 대입합니다: Source = SampleReviewMeasurementSource |
| 1549 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 1550 | assignment | 값을 대상에 대입합니다: ReferenceKey = "" |
| 1551 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin = result is null ? "" : $"SAMPLE {frame!.Mode} · Beam {frame.GetShotBeam(id)}" |
| 1551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.GetShotBeam(id) |
| 1551 | conditional-expression | 조건에 따라 결과식을 선택합니다: result is null ? "" : $"SAMPLE {frame!.Mode} · Beam {frame.GetShotBeam(id)}" |
| 1553 | assignment | 값을 대상에 대입합니다: _sampleDisplayPoints[point.Key] = (point, result, display) |
| 1554 | return | 호출자에게 값 또는 제어를 반환합니다: return display; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OverlaySampleReviewResults"]
 N0["L1522 if"]
 M -->|포함| N0
 N1["L1527 if"]
 M -->|포함| N1
 N2["L1533 if"]
 M -->|포함| N2
 N3["L1536 if"]
 M -->|포함| N3
 N4["L1537 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetResultPoints` · L1558–1575

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1558–1575](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1558-L1575)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1309–1309](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1309-L1309) | GetResultPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1563 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1564 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1571 | basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1571 | basisPoints .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1572 | projection.PointKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1562 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled) |
| 1562 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 1563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_resultPointBasisSource, basisPoints) |
| 1563 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_resultPointBasisSource, basisPoints) && ReferenceEquals(_resultPointProjection, projection)) |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_resultPointProjection, projection) |
| 1566 | return | 호출자에게 값 또는 제어를 반환합니다: return _filteredResultPointCache; |
| 1569 | assignment | 값을 대상에 대입합니다: _resultPointBasisSource = basisPoints |
| 1570 | assignment | 값을 대상에 대입합니다: _resultPointProjection = projection |
| 1571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) |
| 1571 | assignment | 값을 대상에 대입합니다: _filteredResultPointCache = basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray() |
| 1571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray() |
| 1572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projection.PointKeys.Contains(point.Key) |
| 1574 | return | 호출자에게 값 또는 제어를 반환합니다: return _filteredResultPointCache; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetResultPoints"]
 N0["L1562 if"]
 M -->|포함| N0
 N1["L1563 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MapViewport_SizeChanged` · L1577–1577

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1577–1577](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1577-L1577)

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
| 1577 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1597 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMapScrollViewer_ScrollChanged` · L1579–1580

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1579–1580](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1579-L1580)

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
| 1580 | SynchronizeMapScroll | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeMapScroll(ResultMapScrollViewer, OffsetMapScrollViewer) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetMapScrollViewer_ScrollChanged` · L1582–1583

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1582–1583](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1582-L1583)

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
| 1583 | SynchronizeMapScroll | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeMapScroll(OffsetMapScrollViewer, ResultMapScrollViewer) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SynchronizeMapScroll` · L1585–1595

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1585–1595](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1585-L1595)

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
| 1591 | target.ScrollToHorizontalOffset | unresolved | None |
| 1592 | target.ScrollToVerticalOffset | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1587 | if | 조건에 따라 분기합니다: if (_syncingMapScroll &#124;&#124; _viewBasis != "HEAD" &#124;&#124; HasResultScopeFilter) |
| 1587 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1588 | try | 예외 처리 범위입니다: try |
| 1590 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = true |
| 1591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ScrollToHorizontalOffset(source.HorizontalOffset) |
| 1592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ScrollToVerticalOffset(source.VerticalOffset) |
| 1594 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = false |
| 1594 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SynchronizeMapScroll"]
 N0["L1587 if"]
 M -->|포함| N0
 N1["L1588 try"]
 M -->|포함| N1
 N2["L1594 finally"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `QueueMapCanvasUpdate` · L1597–1609

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1597–1609](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1597-L1609)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:806–806](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L806-L806) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:813–813](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L813-L813) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1424–1424](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1424-L1424) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1577–1577](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1577-L1577) | QueueMapCanvasUpdate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1600 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 1601 | Dispatcher.BeginInvoke | unresolved | None |
| 1601 | new Action | unresolved | None |
| 1603 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 1607 | UpdateMapCanvasSize | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateMapCanvasSize(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1611 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1599 | assignment | 값을 대상에 대입합니다: _resetMapScrollPending &#124;= resetScroll |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _mapCanvasUpdatePending, 1) |
| 1600 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; Interlocked.Exchange(ref _mapCanvasUpdatePending, 1) != 0) |
| 1600 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Loaded, new Action(() => { Interlocked.Exchange(ref _mapCanvasUpdatePending, 0); if (!IsLoaded) return; var reset = _resetMapScrollPending; _resetMapScrollPending = false; Update… |
| 1601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(() => { Interlocked.Exchange(ref _mapCanvasUpdatePending, 0); if (!IsLoaded) return; var reset = _resetMapScrollPending; _resetMapScrollPending = false; UpdateMapCanvasSize(reset); }) |
| 1603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _mapCanvasUpdatePending, 0) |
| 1604 | if | 조건에 따라 분기합니다: if (!IsLoaded) |
| 1604 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1605 | local-declaration | 지역 변수를 선언합니다: var reset = _resetMapScrollPending; |
| 1605 | variable-initializer | 변수의 초기값을 지정합니다: reset = _resetMapScrollPending |
| 1606 | assignment | 값을 대상에 대입합니다: _resetMapScrollPending = false |
| 1607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMapCanvasSize(reset) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["QueueMapCanvasUpdate"]
 N0["L1600 if"]
 M -->|포함| N0
 N1["L1604 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateMapCanvasSize` · L1611–1672

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1611–1672](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1611-L1672)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1607–1607](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1607-L1607) | UpdateMapCanvasSize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1615 | ViewportSize | candidate | OverloadResolutionFailure |
| 1616 | ViewportSize | candidate | OverloadResolutionFailure |
| 1617 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1698 |
| 1618 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1698 |
| 1619 | TryGetAllCellCardGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetAllCellCardGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1706 |
| 1623 | IsAllCellScope | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:837 |
| 1632 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1636 | HeadCardHeight | resolved | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1674 |
| 1637 | Math.Max | candidate | OverloadResolutionFailure |
| 1638 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1639 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1642 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1648 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1652 | HeadCardHeight | resolved | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1674 |
| 1653 | Math.Max | candidate | OverloadResolutionFailure |
| 1654 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1655 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1658 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1660 | ResultMapScrollViewer.UpdateLayout | unresolved | None |
| 1661 | OffsetMapScrollViewer.UpdateLayout | unresolved | None |
| 1666 | ResultMapScrollViewer.ScrollToHorizontalOffset | unresolved | None |
| 1667 | ResultMapScrollViewer.ScrollToVerticalOffset | unresolved | None |
| 1668 | OffsetMapScrollViewer.ScrollToHorizontalOffset | unresolved | None |
| 1669 | OffsetMapScrollViewer.ScrollToVerticalOffset | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1613 | local-declaration | 지역 변수를 선언합니다: var resultLayoutPoints = _resultLayoutPoints; |
| 1613 | variable-initializer | 변수의 초기값을 지정합니다: resultLayoutPoints = _resultLayoutPoints |
| 1614 | local-declaration | 지역 변수를 선언합니다: var offsetPoints = _renderedOffsetPoints; |
| 1614 | variable-initializer | 변수의 초기값을 지정합니다: offsetPoints = _renderedOffsetPoints |
| 1615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ViewportSize(ResultMapScrollViewer) |
| 1615 | local-declaration | 지역 변수를 선언합니다: var resultViewport = ViewportSize(ResultMapScrollViewer); |
| 1615 | variable-initializer | 변수의 초기값을 지정합니다: resultViewport = ViewportSize(ResultMapScrollViewer) |
| 1616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ViewportSize(OffsetMapScrollViewer) |
| 1616 | local-declaration | 지역 변수를 선언합니다: var offsetViewport = ViewportSize(OffsetMapScrollViewer); |
| 1616 | variable-initializer | 변수의 초기값을 지정합니다: offsetViewport = ViewportSize(OffsetMapScrollViewer) |
| 1617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows) |
| 1617 | local-declaration | 지역 변수를 선언합니다: var resultCompact = TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows); |
| 1617 | variable-initializer | 변수의 초기값을 지정합니다: resultCompact = TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows) |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows) |
| 1618 | local-declaration | 지역 변수를 선언합니다: var offsetCompact = TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows); |
| 1618 | variable-initializer | 변수의 초기값을 지정합니다: offsetCompact = TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows) |
| 1619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAllCellCardGrid(offsetPoints, out _, out _) |
| 1619 | local-declaration | 지역 변수를 선언합니다: var offsetPhysical = TryGetAllCellCardGrid(offsetPoints, out _, out _); |
| 1619 | variable-initializer | 변수의 초기값을 지정합니다: offsetPhysical = TryGetAllCellCardGrid(offsetPoints, out _, out _) |
| 1620 | assignment | 값을 대상에 대입합니다: OffsetMapScrollViewer.VerticalScrollBarVisibility = offsetPhysical ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1620 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetPhysical ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAllCellScope() |
| 1623 | local-declaration | 지역 변수를 선언합니다: var allInspectionMap = IsAllCellScope() && HasResultScopeFilter; |
| 1623 | variable-initializer | 변수의 초기값을 지정합니다: allInspectionMap = IsAllCellScope() && HasResultScopeFilter |
| 1624 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.HorizontalScrollBarVisibility = ScrollBarVisibility.Disabled |
| 1625 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.VerticalScrollBarVisibility = allInspectionMap ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1625 | conditional-expression | 조건에 따라 결과식을 선택합니다: allInspectionMap ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1628 | if | 조건에 따라 분기합니다: if (allInspectionMap) |
| 1632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, resultViewport.Height) |
| 1634 | else | 앞 조건이 거짓인 경로입니다: else |
| 1634 | if | 조건에 따라 분기합니다: if (resultCompact) |
| 1636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HeadCardHeight(resultLayoutPoints) |
| 1636 | local-declaration | 지역 변수를 선언합니다: var cardHeight = HeadCardHeight(resultLayoutPoints); |
| 1636 | variable-initializer | 변수의 초기값을 지정합니다: cardHeight = HeadCardHeight(resultLayoutPoints) |
| 1637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16) |
| 1637 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16); |
| 1637 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16) |
| 1638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, resultRows - 1) |
| 1639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, height) |
| 1641 | else | 앞 조건이 거짓인 경로입니다: else |
| 1642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, resultViewport.Height) |
| 1644 | if | 조건에 따라 분기합니다: if (offsetPhysical) |
| 1648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, offsetViewport.Height) |
| 1650 | else | 앞 조건이 거짓인 경로입니다: else |
| 1650 | if | 조건에 따라 분기합니다: if (offsetCompact) |
| 1652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HeadCardHeight(offsetPoints) |
| 1652 | local-declaration | 지역 변수를 선언합니다: var cardHeight = HeadCardHeight(offsetPoints); |
| 1652 | variable-initializer | 변수의 초기값을 지정합니다: cardHeight = HeadCardHeight(offsetPoints) |
| 1653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16) |
| 1653 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16); |
| 1653 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16) |
| 1654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, offsetRows - 1) |
| 1655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, height) |
| 1657 | else | 앞 조건이 거짓인 경로입니다: else |
| 1658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, offsetViewport.Height) |
| 1660 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.UpdateLayout() |
| 1661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.UpdateLayout() |
| 1662 | if | 조건에 따라 분기합니다: if (!resetScroll) |
| 1662 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1663 | try | 예외 처리 범위입니다: try |
| 1665 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = true |
| 1666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.ScrollToHorizontalOffset(0) |
| 1667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.ScrollToVerticalOffset(0) |
| 1668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.ScrollToHorizontalOffset(0) |
| 1669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.ScrollToVerticalOffset(0) |
| 1671 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = false |
| 1671 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateMapCanvasSize"]
 N0["L1628 if"]
 M -->|포함| N0
 N1["L1634 else"]
 N0 -->|포함| N1
 N2["L1634 if"]
 N0 -->|포함| N2
 N3["L1641 else"]
 N1 -->|포함| N3
 N4["L1644 if"]
 M -->|포함| N4
 N5["L1650 else"]
 N4 -->|포함| N5
 N6["L1650 if"]
 N4 -->|포함| N6
 N7["L1657 else"]
 N5 -->|포함| N7
 N8["L1662 if"]
 M -->|포함| N8
 N9["L1663 try"]
 M -->|포함| N9
 N10["L1671 finally"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HeadCardHeight` · L1674–1681

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1674–1681](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1674-L1681)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1636–1636](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1636-L1636) | HeadCardHeight | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1652–1652](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1652-L1652) | HeadCardHeight | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1676 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max | resolved | int System.Collections.Generic.IEnumerable<int>.Max() |
| 1676 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.DefaultIfEmpty<int>(int) |
| 1676 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 1676 | points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 1677 | group.Select(point => point.Row).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1677 | group.Select(point => point.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1677 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1680 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) |
| 1676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) |
| 1676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) |
| 1676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max() |
| 1676 | local-declaration | 지역 변수를 선언합니다: var maximumShotRows = points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max(); |
| 1676 | variable-initializer | 변수의 초기값을 지정합니다: maximumShotRows = points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max() |
| 1677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row).Distinct().Count() |
| 1677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row).Distinct() |
| 1677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row) |
| 1680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(280, 24 + maximumShotRows * 20) |
| 1680 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Max(280, 24 + maximumShotRows * 20); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ViewportSize` · L1683–1688

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1683–1688](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1683-L1688)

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
| 1687 | new Size | unresolved | None |
| 1687 | Math.Max | candidate | OverloadResolutionFailure |
| 1687 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1685 | conditional-expression | 조건에 따라 결과식을 선택합니다: viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth |
| 1685 | local-declaration | 지역 변수를 선언합니다: var width = viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth; |
| 1685 | variable-initializer | 변수의 초기값을 지정합니다: width = viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth |
| 1686 | conditional-expression | 조건에 따라 결과식을 선택합니다: viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight |
| 1686 | local-declaration | 지역 변수를 선언합니다: var height = viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight; |
| 1686 | variable-initializer | 변수의 초기값을 지정합니다: height = viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(Math.Max(80, width), Math.Max(160, height)) |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, width) |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(160, height) |
| 1687 | return | 호출자에게 값 또는 제어를 반환합니다: return new Size(Math.Max(80, width), Math.Max(160, height)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetMapCanvasSize` · L1690–1696

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1690–1696](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1690-L1696)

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
| 1692 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1692 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 1693 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1693 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 1694 | Math.Abs | candidate | OverloadResolutionFailure |
| 1694 | double.IsNaN | candidate | OverloadResolutionFailure |
| 1695 | Math.Abs | candidate | OverloadResolutionFailure |
| 1695 | double.IsNaN | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1692 | assignment | 값을 대상에 대입합니다: width = Math.Max(80, Math.Ceiling(width)) |
| 1692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, Math.Ceiling(width)) |
| 1692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(width) |
| 1693 | assignment | 값을 대상에 대입합니다: height = Math.Max(160, Math.Ceiling(height)) |
| 1693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(160, Math.Ceiling(height)) |
| 1693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(height) |
| 1694 | assignment | 값을 대상에 대입합니다: map.Width = width |
| 1694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(map.Width - width) |
| 1694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(map.Width) |
| 1694 | if | 조건에 따라 분기합니다: if (Math.Abs(map.Width - width) > .5 &#124;&#124; double.IsNaN(map.Width)) |
| 1695 | assignment | 값을 대상에 대입합니다: map.Height = height |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(map.Height - height) |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(map.Height) |
| 1695 | if | 조건에 따라 분기합니다: if (Math.Abs(map.Height - height) > .5 &#124;&#124; double.IsNaN(map.Height)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetMapCanvasSize"]
 N0["L1694 if"]
 M -->|포함| N0
 N1["L1695 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetHeadCellGrid` · L1698–1704

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1698–1704](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1698-L1704)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1334–1334](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1334-L1334) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1335–1335](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1335-L1335) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1617–1617](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1617-L1617) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1618–1618](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1618-L1618) | TryGetHeadCellGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1702 | points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1702 | points.Select(point => point.CellNo).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 1702 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1703 | CManualInspectionMapControl.TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:644 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1700 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 1700 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 1701 | if | 조건에 따라 분기합니다: if (_viewBasis != "HEAD" &#124;&#124; points.Count == 0 &#124;&#124; _snapshot.CellLayouts.Count == 0) |
| 1701 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet() |
| 1702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Where(cell => cell > 0) |
| 1702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1702 | local-declaration | 지역 변수를 선언합니다: var cellNumbers = points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet(); |
| 1702 | variable-initializer | 변수의 초기값을 지정합니다: cellNumbers = points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet() |
| 1703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.TryGetCompactCellGrid(_snapshot, cellNumbers, out _, out columns, out rows) |
| 1703 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionMapControl.TryGetCompactCellGrid(_snapshot, cellNumbers, out _, out columns, out rows); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetHeadCellGrid"]
 N0["L1701 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetAllCellCardGrid` · L1706–1713

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1706–1713](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1706-L1713)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1619–1619](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1619-L1619) | TryGetAllCellCardGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1711 | points.Select(point => (point.CellNo, point.HeadNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Distinct<(int CellNo, int HeadNo)>() |
| 1711 | points.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 1712 | CManualInspectionMapControl.TryGetPhysicalCellGroupGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:679 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1708 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 1708 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 1709 | if | 조건에 따라 분기합니다: if (_viewBasis != "CELL" &#124;&#124; _selectedCell != 0 &#124;&#124; points.Count == 0 &#124;&#124; _snapshot.CellLayouts.Count == 0) |
| 1710 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.HeadNo)).Distinct() |
| 1711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.HeadNo)) |
| 1711 | local-declaration | 지역 변수를 선언합니다: var groups = points.Select(point => (point.CellNo, point.HeadNo)).Distinct(); |
| 1711 | variable-initializer | 변수의 초기값을 지정합니다: groups = points.Select(point => (point.CellNo, point.HeadNo)).Distinct() |
| 1712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(_snapshot, groups, out _, out columns, out rows) |
| 1712 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(_snapshot, groups, out _, out columns, out rows); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetAllCellCardGrid"]
 N0["L1709 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetScatterPoints` · L1715–1736

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1715–1736](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1715-L1736)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1380–1380](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1380-L1380) | OffsetScatterPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1717 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1721 | points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, WorkingYUm = hasValue ? point.BaseYUm : null, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = false, IsOperatorRe… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1721 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_offsetScatterSource, points) |
| 1717 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_offsetScatterSource, points) && _offsetScatterScope == scope) |
| 1718 | return | 호출자에게 값 또는 제어를 반환합니다: return _offsetScatterPoints; |
| 1719 | assignment | 값을 대상에 대입합니다: _offsetScatterSource = points |
| 1720 | assignment | 값을 대상에 대입합니다: _offsetScatterScope = scope |
| 1721 | assignment | 값을 대상에 대입합니다: _offsetScatterPoints = points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXU |
| 1721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, Wor… |
| 1721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, Wor… |
| 1723 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1723 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1724 | return | 호출자에게 값 또는 제어를 반환합니다: return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, WorkingYUm = hasValue ? point.BaseYUm : null, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = fal |
| 1726 | assignment | 값을 대상에 대입합니다: WorkingJudge = hasValue ? "OK" : "UNMEASURED" |
| 1726 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? "OK" : "UNMEASURED" |
| 1727 | assignment | 값을 대상에 대입합니다: WorkingXUm = hasValue ? point.BaseXUm : null |
| 1727 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 1728 | assignment | 값을 대상에 대입합니다: WorkingYUm = hasValue ? point.BaseYUm : null |
| 1728 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 1729 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 1730 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = false |
| 1731 | assignment | 값을 대상에 대입합니다: IsOperatorResult = false |
| 1732 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 1735 | return | 호출자에게 값 또는 제어를 반환합니다: return _offsetScatterPoints; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OffsetScatterPoints"]
 N0["L1717 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshLevelLegend` · L1738–1791

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1738–1791](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1738-L1791)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1421–1421](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1421-L1421) | RefreshLevelLegend | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1742 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1742 | bounds.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<double>.Select<double, string>(System.Func<double, string>) |
| 1742 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1743 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1746 | ResultLevelLegend.Children.Clear | unresolved | None |
| 1757 | new StackPanel | unresolved | None |
| 1763 | content.Children.Add | unresolved | None |
| 1763 | new Border | unresolved | None |
| 1767 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1933 |
| 1768 | new Thickness | unresolved | None |
| 1771 | new TextBlock | unresolved | None |
| 1778 | text.SetResourceReference | unresolved | None |
| 1779 | content.Children.Add | unresolved | None |
| 1780 | new Border | unresolved | None |
| 1782 | new Thickness | unresolved | None |
| 1783 | new Thickness | unresolved | None |
| 1784 | new Thickness | unresolved | None |
| 1787 | chip.SetResourceReference | unresolved | None |
| 1788 | chip.SetResourceReference | unresolved | None |
| 1789 | ResultLevelLegend.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1740 | local-declaration | 지역 변수를 선언합니다: var bounds = _snapshot.CommonReviewLevelBoundsUm; |
| 1740 | variable-initializer | 변수의 초기값을 지정합니다: bounds = _snapshot.CommonReviewLevelBoundsUm |
| 1741 | local-declaration | 지역 변수를 선언합니다: var colors = _snapshot.CommonReviewLevelColors; |
| 1741 | variable-initializer | 변수의 초기값을 지정합니다: colors = _snapshot.CommonReviewLevelColors |
| 1742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) |
| 1742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture)) |
| 1742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("R", CultureInfo.InvariantCulture) |
| 1742 | local-declaration | 지역 변수를 선언합니다: var signature = string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) + "&#124;" + string.Join("&#124;", colors); |
| 1742 | variable-initializer | 변수의 초기값을 지정합니다: signature = string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) + "&#124;" + string.Join("&#124;", colors) |
| 1743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", colors) |
| 1744 | if | 조건에 따라 분기합니다: if (_levelLegendSignature == signature) |
| 1744 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1745 | assignment | 값을 대상에 대입합니다: _levelLegendSignature = signature |
| 1746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultLevelLegend.Children.Clear() |
| 1747 | if | 조건에 따라 분기합니다: if (bounds.Count < 3 &#124;&#124; colors.Count < 4) |
| 1747 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1748 | local-declaration | 지역 변수를 선언합니다: var ranges = new[] { $"0.0000 ~ {bounds[0] / 1000.0:0.0000} mm", $"> {bounds[0] / 1000.0:0.0000} ~ {bounds[1] / 1000.0:0.0000} mm", $"> {bounds[1] / 1000.0:0.0000} ~ {bounds[2] / 1000.0:0.0000} mm", $"> {bounds[2] / 1000.0:0.0000} |
| 1748 | variable-initializer | 변수의 초기값을 지정합니다: ranges = new[] { $"0.0000 ~ {bounds[0] / 1000.0:0.0000} mm", $"> {bounds[0] / 1000.0:0.0000} ~ {bounds[1] / 1000.0:0.0000} mm", $"> {bounds[1] / 1000.0:0.0000} ~ {bounds[2] / 1000.0:0.0000} mm", $"> {bounds[2] / 1000.0:0.0000} mm" |
| 1755 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 1755 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < 4; i++) |
| 1757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center } |
| 1757 | local-declaration | 지역 변수를 선언합니다: var content = new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center }; |
| 1757 | variable-initializer | 변수의 초기값을 지정합니다: content = new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center } |
| 1759 | assignment | 값을 대상에 대입합니다: Orientation = Orientation.Horizontal |
| 1760 | assignment | 값을 대상에 대입합니다: HorizontalAlignment = HorizontalAlignment.Center |
| 1761 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: content.Children.Add(new Border { Width = 9, Height = 9, Background = CManualInspectionDrawing.Color(colors[i]), Margin = new Thickness(0, 0, 5, 0), VerticalAlignment = VerticalAlignment.Center }) |
| 1763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Border { Width = 9, Height = 9, Background = CManualInspectionDrawing.Color(colors[i]), Margin = new Thickness(0, 0, 5, 0), VerticalAlignment = VerticalAlignment.Center } |
| 1765 | assignment | 값을 대상에 대입합니다: Width = 9 |
| 1766 | assignment | 값을 대상에 대입합니다: Height = 9 |
| 1767 | assignment | 값을 대상에 대입합니다: Background = CManualInspectionDrawing.Color(colors[i]) |
| 1767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(colors[i]) |
| 1768 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(0, 0, 5, 0) |
| 1768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 0, 5, 0) |
| 1769 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center } |
| 1771 | local-declaration | 지역 변수를 선언합니다: var text = new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center }; |
| 1771 | variable-initializer | 변수의 초기값을 지정합니다: text = new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center } |
| 1773 | assignment | 값을 대상에 대입합니다: Text = $"L{i + 1} {ranges[i]}" |
| 1774 | assignment | 값을 대상에 대입합니다: FontSize = 9 |
| 1775 | assignment | 값을 대상에 대입합니다: FontWeight = FontWeights.SemiBold |
| 1776 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.SetResourceReference(TextBlock.ForegroundProperty, "TextMutedBrush") |
| 1779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: content.Children.Add(text) |
| 1780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content } |
| 1780 | local-declaration | 지역 변수를 선언합니다: var chip = new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content }; |
| 1780 | variable-initializer | 변수의 초기값을 지정합니다: chip = new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content } |
| 1782 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(2, 0, 2, 0) |
| 1782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(2, 0, 2, 0) |
| 1783 | assignment | 값을 대상에 대입합니다: Padding = new Thickness(5, 2, 5, 2) |
| 1783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(5, 2, 5, 2) |
| 1784 | assignment | 값을 대상에 대입합니다: BorderThickness = new Thickness(1) |
| 1784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(1) |
| 1785 | assignment | 값을 대상에 대입합니다: Child = content |
| 1787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: chip.SetResourceReference(Border.BorderBrushProperty, "PanelBorderBrush") |
| 1788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: chip.SetResourceReference(Border.BackgroundProperty, "GridBackgroundBrush") |
| 1789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultLevelLegend.Children.Add(chip) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshLevelLegend"]
 N0["L1744 if"]
 M -->|포함| N0
 N1["L1747 if"]
 M -->|포함| N1
 N2["L1755 for"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SeedScatterAxis` · L1793–1802

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1793–1802](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1793-L1802)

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
| 1796 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1797 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1799 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1827 |
| 1800 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1827 |
| 1801 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1827 |
| 1801 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1795 | conditional-expression | 조건에 따라 결과식을 선택합니다: scatter.DisplayValuesInMm ? 0.001 : 1.0 |
| 1795 | local-declaration | 지역 변수를 선언합니다: var displayScale = scatter.DisplayValuesInMm ? 0.001 : 1.0; |
| 1795 | variable-initializer | 변수의 초기값을 지정합니다: displayScale = scatter.DisplayValuesInMm ? 0.001 : 1.0 |
| 1796 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(scatter.MinXUm, scatter.MinYUm) |
| 1796 | local-declaration | 지역 변수를 선언합니다: var min = Math.Min(scatter.MinXUm, scatter.MinYUm) * displayScale; |
| 1796 | variable-initializer | 변수의 초기값을 지정합니다: min = Math.Min(scatter.MinXUm, scatter.MinYUm) * displayScale |
| 1797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(scatter.MaxXUm, scatter.MaxYUm) |
| 1797 | local-declaration | 지역 변수를 선언합니다: var max = Math.Max(scatter.MaxXUm, scatter.MaxYUm) * displayScale; |
| 1797 | variable-initializer | 변수의 초기값을 지정합니다: max = Math.Max(scatter.MaxXUm, scatter.MaxYUm) * displayScale |
| 1798 | local-declaration | 지역 변수를 선언합니다: var step = (max - min) / 4; |
| 1798 | variable-initializer | 변수의 초기값을 지정합니다: step = (max - min) / 4 |
| 1799 | assignment | 값을 대상에 대입합니다: minimum.Text = AxisText(min) |
| 1799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(min) |
| 1800 | assignment | 값을 대상에 대입합니다: maximum.Text = AxisText(max) |
| 1800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(max) |
| 1801 | assignment | 값을 대상에 대입합니다: unit.Text = AxisText(step > 0 && double.IsFinite(step) ? step : 1) |
| 1801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(step > 0 && double.IsFinite(step) ? step : 1) |
| 1801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(step) |
| 1801 | conditional-expression | 조건에 따라 결과식을 선택합니다: step > 0 && double.IsFinite(step) ? step : 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyScatterAxis` · L1804–1819

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1804–1819](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1804-L1819)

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
| 1806 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1806 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1807 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1810 | ShowAxisError | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ShowAxisError(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1829 |
| 1814 | scatter.SetFixedRange | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedRange(double, double, double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:192 |
| 1815 | scatter.SetGridUnit | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetGridUnit(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:205 |
| 1816 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1827 |
| 1817 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1827 |
| 1818 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1827 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(minimumBox.Text, out var minimum) |
| 1806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(maximumBox.Text, out var maximum) |
| 1806 | if | 조건에 따라 분기합니다: if (!TryAxisValue(minimumBox.Text, out var minimum) &#124;&#124; !TryAxisValue(maximumBox.Text, out var maximum) &#124;&#124; !TryAxisValue(unitBox.Text, out var unit) &#124;&#124; minimum >= maximum &#124;&#124; unit <= 0 &#124;&#124; (maximum - minimum) / unit > 40) |
| 1807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(unitBox.Text, out var unit) |
| 1810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowAxisError("최소값은 최대값보다 작아야 하고, 한 칸 간격은 0보다 커야 합니다. 격자 수는 최대 40칸입니다. (단위: mm)") |
| 1811 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1813 | conditional-expression | 조건에 따라 결과식을 선택합니다: scatter.DisplayValuesInMm ? 1000.0 : 1.0 |
| 1813 | local-declaration | 지역 변수를 선언합니다: var internalScale = scatter.DisplayValuesInMm ? 1000.0 : 1.0; |
| 1813 | variable-initializer | 변수의 초기값을 지정합니다: internalScale = scatter.DisplayValuesInMm ? 1000.0 : 1.0 |
| 1814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.SetFixedRange(minimum * internalScale, maximum * internalScale, minimum * internalScale, maximum * internalScale) |
| 1815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.SetGridUnit(unit * internalScale) |
| 1816 | assignment | 값을 대상에 대입합니다: minimumBox.Text = AxisText(minimum) |
| 1816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(minimum) |
| 1817 | assignment | 값을 대상에 대입합니다: maximumBox.Text = AxisText(maximum) |
| 1817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(maximum) |
| 1818 | assignment | 값을 대상에 대입합니다: unitBox.Text = AxisText(unit) |
| 1818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(unit) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyScatterAxis"]
 N0["L1806 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryAxisValue` · L1821–1825

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1821–1825](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1821-L1825)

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
| 1823 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1823 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1824 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1824 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.CurrentCulture, out value) |
| 1823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1823 | if | 조건에 따라 분기합니다: if (double.TryParse(text, NumberStyles.Float, CultureInfo.CurrentCulture, out value) && double.IsFinite(value)) |
| 1823 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) |
| 1824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1824 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) && double.IsFinite(value); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryAxisValue"]
 N0["L1823 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisText` · L1827–1827

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1827–1827](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1827-L1827)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1799–1799](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1799-L1799) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1800–1800](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1800-L1800) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1801–1801](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1801-L1801) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1816–1816](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1816-L1816) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1817–1817](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1817-L1817) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1818–1818](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1818-L1818) | AxisText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1827 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.######", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowAxisError` · L1829–1834

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1829–1834](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1829-L1834)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1810–1810](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1810-L1810) | ShowAxisError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1831 | Window.GetWindow | unresolved | None |
| 1832 | MessageBox.Show | unresolved | None |
| 1833 | MessageBox.Show | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1831 | if | 조건에 따라 분기합니다: if (Window.GetWindow(this) is { } owner) |
| 1832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(owner, message, "산포도 축 설정", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 1833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(message, "산포도 축 설정", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 1833 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowAxisError"]
 N0["L1831 if"]
 M -->|포함| N0
 N1["L1833 else"]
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
