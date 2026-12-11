# Drilling.UI/Views/CManualInspectionSampleView.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 191b302c37a65a9badc22bcdec6ba511d392a1af1d10e55455dd0221cc789ffb |
| 파일 분류 | code |
| 원본 크기/행 | 86,325 bytes / 1,742 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/0dc04d7fccc2837cafd5.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSampleView | ClassDeclaration | 12–1742 | CManualInspectionSampleView: UserControl |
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
| _resultLayoutPoints | FieldDeclaration | L106–106 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._resultLayoutPoints |
| _renderedOffsetPoints | FieldDeclaration | L107–107 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView._renderedOffsetPoints |
| _reviewViewerWindow | FieldDeclaration | L108–108 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow? Drilling.UI.Views.CManualInspectionSampleView._reviewViewerWindow |
| _sampleStartClickInProgress | FieldDeclaration | L109–109 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleStartClickInProgress |
| _sampleResultPending | FieldDeclaration | L110–110 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleResultPending |
| _loadedSampleResult | FieldDeclaration | L111–111 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._loadedSampleResult |
| _sampleDisplayFrame | FieldDeclaration | L112–112 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._sampleDisplayFrame |
| _sampleDisplayPoints | FieldDeclaration | L113–113 | System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)> Drilling.UI.Views.CManualInspectionSampleView._sampleDisplayPoints |
| RoughReferenceConfirmation | PropertyDeclaration | L115–116 | System.Func<string, string, bool> Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation |
| get_RoughReferenceConfirmation | GetAccessorDeclaration | L115–115 | System.Func<string, string, bool> Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation.get |
| set_RoughReferenceConfirmation | SetAccessorDeclaration | L115–115 | void Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation.set |
| FineSelectionBlockedNotice | PropertyDeclaration | L117–118 | System.Action<string, string> Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice |
| get_FineSelectionBlockedNotice | GetAccessorDeclaration | L117–117 | System.Action<string, string> Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice.get |
| set_FineSelectionBlockedNotice | SetAccessorDeclaration | L117–117 | void Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice.set |
| .ctor | ConstructorDeclaration | L120–136 | Drilling.UI.Views.CManualInspectionSampleView.CManualInspectionSampleView() |
| InspectionPreviewProviderChanged | MethodDeclaration | L138–152 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProviderChanged(DependencyObject, DependencyPropertyChangedEventArgs) |
| View_Loaded | MethodDeclaration | L154–162 | void Drilling.UI.Views.CManualInspectionSampleView.View_Loaded(object, RoutedEventArgs) |
| View_Unloaded | MethodDeclaration | L164–175 | void Drilling.UI.Views.CManualInspectionSampleView.View_Unloaded(object, RoutedEventArgs) |
| PrepareInspectionPreviewAsync | MethodDeclaration | L177–203 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() |
| View_DataContextChanged | MethodDeclaration | L205–211 | void Drilling.UI.Views.CManualInspectionSampleView.View_DataContextChanged(object, DependencyPropertyChangedEventArgs) |
| AttachController | MethodDeclaration | L213–219 | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() |
| DetachController | MethodDeclaration | L221–225 | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() |
| Controller_Changed | MethodDeclaration | L227–236 | void Drilling.UI.Views.CManualInspectionSampleView.Controller_Changed(object?, System.EventArgs) |
| Refresh | MethodDeclaration | L238–307 | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() |
| CellSelector_SelectionChanged | MethodDeclaration | L309–325 | void Drilling.UI.Views.CManualInspectionSampleView.CellSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| GlassCellPreviewLabel_Click | MethodDeclaration | L327–335 | void Drilling.UI.Views.CManualInspectionSampleView.GlassCellPreviewLabel_Click(object, RoutedEventArgs) |
| ResultMap_CellRequested | MethodDeclaration | L337–346 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMap_CellRequested(object?, int) |
| CellBasisMode_Click | MethodDeclaration | L348–348 | void Drilling.UI.Views.CManualInspectionSampleView.CellBasisMode_Click(object, RoutedEventArgs) |
| HeadBasisMode_Click | MethodDeclaration | L349–349 | void Drilling.UI.Views.CManualInspectionSampleView.HeadBasisMode_Click(object, RoutedEventArgs) |
| InspectionBasisMode_Click | MethodDeclaration | L350–362 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionBasisMode_Click(object, RoutedEventArgs) |
| ResultEditOnlyNg | PropertyDeclaration | L364–364 | bool Drilling.UI.Views.CManualInspectionSampleView.ResultEditOnlyNg |
| ResultEditLevel | PropertyDeclaration | L365–366 | int Drilling.UI.Views.CManualInspectionSampleView.ResultEditLevel |
| HasResultScopeFilter | PropertyDeclaration | L367–367 | bool Drilling.UI.Views.CManualInspectionSampleView.HasResultScopeFilter |
| ResultEditViewFilter_Click | MethodDeclaration | L369–369 | void Drilling.UI.Views.CManualInspectionSampleView.ResultEditViewFilter_Click(object, RoutedEventArgs) |
| ResultLevelSelector_SelectionChanged | MethodDeclaration | L371–374 | void Drilling.UI.Views.CManualInspectionSampleView.ResultLevelSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| RefreshResultEditViewFilters | MethodDeclaration | L376–382 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() |
| ResetResultEditViewFilters | MethodDeclaration | L384–391 | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() |
| SetViewBasis | MethodDeclaration | L393–401 | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) |
| InspectionModeSelector_SelectionChanged | MethodDeclaration | L403–431 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionModeSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| UsesModeDefinedInspectionTargets | MethodDeclaration | L433–434 | bool Drilling.UI.Views.CManualInspectionSampleView.UsesModeDefinedInspectionTargets(string) |
| ClearTransientMapSelection | MethodDeclaration | L436–442 | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() |
| InspectionHeadToggle_Click | MethodDeclaration | L444–451 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadToggle_Click(object, RoutedEventArgs) |
| UpdateInspectionHeadSelectionText | MethodDeclaration | L453–463 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() |
| RoughScope_Click | MethodDeclaration | L465–469 | void Drilling.UI.Views.CManualInspectionSampleView.RoughScope_Click(object, RoutedEventArgs) |
| InspectionOption_Click | MethodDeclaration | L471–471 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionOption_Click(object, RoutedEventArgs) |
| BeamSelector_SelectionChanged | MethodDeclaration | L472–472 | void Drilling.UI.Views.CManualInspectionSampleView.BeamSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| SelectionScope_Click | MethodDeclaration | L474–488 | void Drilling.UI.Views.CManualInspectionSampleView.SelectionScope_Click(object, RoutedEventArgs) |
| RefreshInspectionView | MethodDeclaration | L490–501 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() |
| UpdateInspectionOptions | MethodDeclaration | L503–523 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() |
| ResultMap_SelectionRequested | MethodDeclaration | L525–550 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMap_SelectionRequested(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| SampleReviewResultsChanged | MethodDeclaration | L552–555 | void Drilling.UI.Views.CManualInspectionSampleView.SampleReviewResultsChanged(object?, System.EventArgs) |
| ApplyScopedSelection | MethodDeclaration | L557–569 | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScopedSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| ExpandScopedSelectionKeys | MethodDeclaration | L571–630 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ExpandScopedSelectionKeys(System.Collections.Generic.IReadOnlyList<string>) |
| IsSelectedGlassLine | LocalFunctionStatement | L619–626 | bool IsSelectedGlassLine(double) |
| BuildCellModelIdentities | MethodDeclaration | L632–648 | System.Collections.Generic.Dictionary<int, string> Drilling.UI.Views.CManualInspectionSampleView.BuildCellModelIdentities(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) |
| TryBlockFineSelectionChange | MethodDeclaration | L650–673 | bool Drilling.UI.Views.CManualInspectionSampleView.TryBlockFineSelectionChange(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| TryChangeRoughRepresentative | MethodDeclaration | L675–707 | bool Drilling.UI.Views.CManualInspectionSampleView.TryChangeRoughRepresentative(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| ResultMapMode_Click | MethodDeclaration | L709–709 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMapMode_Click(object, RoutedEventArgs) |
| ResultDispersionMode_Click | MethodDeclaration | L710–710 | void Drilling.UI.Views.CManualInspectionSampleView.ResultDispersionMode_Click(object, RoutedEventArgs) |
| OffsetMapMode_Click | MethodDeclaration | L711–711 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetMapMode_Click(object, RoutedEventArgs) |
| OffsetDispersionMode_Click | MethodDeclaration | L712–712 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetDispersionMode_Click(object, RoutedEventArgs) |
| OffsetCollapse_Click | MethodDeclaration | L713–713 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetCollapse_Click(object, RoutedEventArgs) |
| OffsetExpand_Click | MethodDeclaration | L714–714 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetExpand_Click(object, RoutedEventArgs) |
| ResultScatterAxisApply_Click | MethodDeclaration | L715–716 | void Drilling.UI.Views.CManualInspectionSampleView.ResultScatterAxisApply_Click(object, RoutedEventArgs) |
| OffsetScatterAxisApply_Click | MethodDeclaration | L717–718 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterAxisApply_Click(object, RoutedEventArgs) |
| SetResultMode | MethodDeclaration | L720–726 | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) |
| SetOffsetMode | MethodDeclaration | L728–734 | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) |
| SetOffsetCollapsed | MethodDeclaration | L736–742 | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) |
| UpdateViewModes | MethodDeclaration | L744–763 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() |
| UpdateOffsetCollapse | MethodDeclaration | L765–770 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() |
| GetScopedPoints | MethodDeclaration | L772–778 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetScopedPoints() |
| GetBasisPoints | MethodDeclaration | L780–791 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() |
| IsAllCellScope | MethodDeclaration | L793–793 | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() |
| UpdateGlassCellPreviewVisibility | MethodDeclaration | L795–805 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) |
| GetInspectionProjection | MethodDeclaration | L807–865 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() |
| BuildPreviewPointIndex | MethodDeclaration | L867–877 | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex Drilling.UI.Views.CManualInspectionSampleView.BuildPreviewPointIndex(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| ResolvePreviewPointKeys | MethodDeclaration | L879–897 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex, int) |
| PreviewTargetMatchesPoint | MethodDeclaration | L899–903 | bool Drilling.UI.Views.CManualInspectionSampleView.PreviewTargetMatchesPoint(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CManualInspectionUiPoint) |
| SamePreviewTarget | MethodDeclaration | L905–906 | bool Drilling.UI.Views.CManualInspectionSampleView.SamePreviewTarget(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CSampleInspectionTarget) |
| PlanShotKey | MethodDeclaration | L908–909 | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) |
| SelectedFineLineCount | MethodDeclaration | L911–914 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() |
| SelectedBeamNo | MethodDeclaration | L916–916 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() |
| SelectedInspectionMethod | MethodDeclaration | L917–922 | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() |
| IsInspectionCandidate | MethodDeclaration | L923–924 | bool Drilling.UI.Views.CManualInspectionSampleView.IsInspectionCandidate(Drilling.UI.Views.CManualInspectionUiPoint) |
| RefreshInspectionPreview | MethodDeclaration | L926–972 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() |
| BuildInspectionPreviewRequest | MethodDeclaration | L974–1002 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() |
| ReviewStartButton_Click | MethodDeclaration | L1004–1034 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewStartButton_Click(object, RoutedEventArgs) |
| ReviewStopButton_Click | MethodDeclaration | L1036–1041 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewStopButton_Click(object, RoutedEventArgs) |
| SampleResultFile_Click | MethodDeclaration | L1043–1049 | void Drilling.UI.Views.CManualInspectionSampleView.SampleResultFile_Click(object, RoutedEventArgs) |
| SampleLastResult_Click | MethodDeclaration | L1051–1054 | void Drilling.UI.Views.CManualInspectionSampleView.SampleLastResult_Click(object, RoutedEventArgs) |
| OpenSampleResult | MethodDeclaration | L1056–1077 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) |
| ShowLoadedSampleResult | MethodDeclaration | L1079–1096 | void Drilling.UI.Views.CManualInspectionSampleView.ShowLoadedSampleResult(Drilling.UI.Views.CSampleReviewResultFrame) |
| SamplePointId | MethodDeclaration | L1098–1099 | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) |
| CurrentLoadedSampleResult | MethodDeclaration | L1101–1102 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() |
| CurrentLiveSampleResult | MethodDeclaration | L1104–1109 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleResult() |
| CurrentDisplayedSampleResult | MethodDeclaration | L1111–1111 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentDisplayedSampleResult() |
| IsLoadedResultShot | MethodDeclaration | L1113–1114 | bool Drilling.UI.Views.CManualInspectionSampleView.IsLoadedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) |
| IsDirectlyInspectedResultShot | MethodDeclaration | L1116–1117 | bool Drilling.UI.Views.CManualInspectionSampleView.IsDirectlyInspectedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) |
| ReviewViewerButton_Click | MethodDeclaration | L1119–1119 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewViewerButton_Click(object, RoutedEventArgs) |
| OpenReviewViewerAsync | MethodDeclaration | L1121–1159 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenReviewViewerAsync() |
| BuildReviewViewerRequest | MethodDeclaration | L1161–1170 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() |
| RefreshOpenReviewViewerRequest | MethodDeclaration | L1172–1176 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() |
| InvalidateInspectionPreviewCache | MethodDeclaration | L1178–1183 | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() |
| InspectionConditionSummary | MethodDeclaration | L1185–1196 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() |
| RefreshMaps | MethodDeclaration | L1198–1198 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() |
| RefreshMapsCore | MethodDeclaration | L1200–1383 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) |
| FormatReferenceAxis | MethodDeclaration | L1385–1387 | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) |
| SampleReviewMeasurementSource | FieldDeclaration | L1389–1389 | string Drilling.UI.Views.CManualInspectionSampleView.SampleReviewMeasurementSource |
| HasDisplayedResult | MethodDeclaration | L1391–1392 | bool Drilling.UI.Views.CManualInspectionSampleView.HasDisplayedResult(Drilling.UI.Views.CManualInspectionUiPoint) |
| FilterEditedResultPoints | MethodDeclaration | L1394–1403 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[]) |
| FilterEditedResultLevel | MethodDeclaration | L1405–1413 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultLevel(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiSnapshot, int) |
| AddEditedFineLineMasks | MethodDeclaration | L1415–1424 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.AddEditedFineLineMasks(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiPoint[]) |
| OverlaySampleReviewResults | MethodDeclaration | L1426–1463 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleReviewResults(Drilling.UI.Views.CManualInspectionUiPoint[]) |
| GetResultPoints | MethodDeclaration | L1465–1482 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection) |
| MapViewport_SizeChanged | MethodDeclaration | L1484–1484 | void Drilling.UI.Views.CManualInspectionSampleView.MapViewport_SizeChanged(object, SizeChangedEventArgs) |
| ResultMapScrollViewer_ScrollChanged | MethodDeclaration | L1486–1487 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMapScrollViewer_ScrollChanged(object, ScrollChangedEventArgs) |
| OffsetMapScrollViewer_ScrollChanged | MethodDeclaration | L1489–1490 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetMapScrollViewer_ScrollChanged(object, ScrollChangedEventArgs) |
| SynchronizeMapScroll | MethodDeclaration | L1492–1502 | void Drilling.UI.Views.CManualInspectionSampleView.SynchronizeMapScroll(ScrollViewer, ScrollViewer) |
| QueueMapCanvasUpdate | MethodDeclaration | L1504–1516 | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) |
| UpdateMapCanvasSize | MethodDeclaration | L1518–1579 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateMapCanvasSize(bool) |
| HeadCardHeight | MethodDeclaration | L1581–1588 | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) |
| ViewportSize | MethodDeclaration | L1590–1595 | Size Drilling.UI.Views.CManualInspectionSampleView.ViewportSize(ScrollViewer) |
| SetMapCanvasSize | MethodDeclaration | L1597–1603 | void Drilling.UI.Views.CManualInspectionSampleView.SetMapCanvasSize(FrameworkElement, double, double) |
| TryGetHeadCellGrid | MethodDeclaration | L1605–1611 | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) |
| TryGetAllCellCardGrid | MethodDeclaration | L1613–1620 | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetAllCellCardGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) |
| OffsetScatterPoints | MethodDeclaration | L1622–1643 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterPoints(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, string) |
| RefreshLevelLegend | MethodDeclaration | L1645–1698 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() |
| SeedScatterAxis | MethodDeclaration | L1700–1709 | void Drilling.UI.Views.CManualInspectionSampleView.SeedScatterAxis(Drilling.UI.Views.CManualInspectionScatterControl, TextBox, TextBox, TextBox) |
| ApplyScatterAxis | MethodDeclaration | L1711–1726 | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScatterAxis(Drilling.UI.Views.CManualInspectionScatterControl, TextBox, TextBox, TextBox) |
| TryAxisValue | MethodDeclaration | L1728–1732 | bool Drilling.UI.Views.CManualInspectionSampleView.TryAxisValue(string, out double) |
| AxisText | MethodDeclaration | L1734–1734 | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) |
| ShowAxisError | MethodDeclaration | L1736–1741 | void Drilling.UI.Views.CManualInspectionSampleView.ShowAxisError(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `InspectionPreviewProviderProperty` · L14–18

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:14–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L14-L18)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:20–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L20-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProvider |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.ISampleInspectionPreviewProvider? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InspectionPreviewProvider` · L22–22

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L22-L22)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L23-L23)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:28–33](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L28-L33)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.ViewChoice.ToString() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:912:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Number` · L39–39

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Number |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Number` · L39–39

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Number.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Label` · L40–40

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Label |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L53-L53)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L54-L54)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L55-L55)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.IManualInspectionController? Drilling.UI.Views.CManualInspectionSampleView._controller |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.IManualInspectionController? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_snapshot` · L58–58

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L58-L58)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L59-L59)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L60-L60)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSampleView._focusKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_workspaceIdentity` · L62–62

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L62-L62)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L63-L63)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L64-L64)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L65-L65)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L66-L66)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L67-L67)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._selectedCell |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectedHead` · L69–69

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._selectedHead |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionFilterEnabled` · L70–70

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._inspectionFilterEnabled |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_refreshPending` · L71–71

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._refreshPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_attached` · L72–72

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._attached |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_updating` · L73–73

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._updating |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultDispersion` · L74–74

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resultDispersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetDispersion` · L75–75

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetDispersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetCollapsed` · L76–76

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L76-L76)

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
| 76 | variable-initializer | 변수의 초기값을 지정합니다: _offsetCollapsed = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_levelLegendSignature` · L77–77

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L77-L77)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._offsetScatterSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetScatterPoints` · L79–79

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L79-L79)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L80-L80)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resultAxisInitialized |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetAxisInitialized` · L82–82

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetAxisInitialized |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_syncingMapScroll` · L83–83

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._syncingMapScroll |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resetMapScrollPending` · L84–84

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resetMapScrollPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_mapCanvasUpdatePending` · L85–85

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._mapCanvasUpdatePending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_mapCanvasScope` · L86–86

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L86-L86)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewPreparationCancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreview` · L88–88

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L88-L88)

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
| 88 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("") |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionPreview = CSampleInspectionPreview.Empty("") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewCacheProvider` · L89–89

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheProvider |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.ISampleInspectionPreviewProvider? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewCacheSource` · L90–90

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewRequestSignature` · L91–91

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L91-L91)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L92-L92)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._basisPointSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_basisPointCacheKey` · L94–94

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L94-L94)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L95-L95)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionPreview` · L97–97

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionPreview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionMode` · L98–98

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L98-L98)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionBeam |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionSelection` · L100–100

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L100-L100)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L101-L101)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._resultPointBasisSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultPointProjection` · L103–103

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection? Drilling.UI.Views.CManualInspectionSampleView._resultPointProjection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_filteredResultPointCache` · L104–104

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L104-L104)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L105-L105)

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

### FieldDeclaration `_resultLayoutPoints` · L106–106

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L106-L106)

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
| 106 | variable-initializer | 변수의 초기값을 지정합니다: _resultLayoutPoints = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_renderedOffsetPoints` · L107–107

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L107-L107)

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
| 107 | variable-initializer | 변수의 초기값을 지정합니다: _renderedOffsetPoints = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_reviewViewerWindow` · L108–108

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow? Drilling.UI.Views.CManualInspectionSampleView._reviewViewerWindow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleStartClickInProgress` · L109–109

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleStartClickInProgress |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleResultPending` · L110–110

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleResultPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_loadedSampleResult` · L111–111

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._loadedSampleResult |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleDisplayFrame` · L112–112

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._sampleDisplayFrame |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleDisplayPoints` · L113–113

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L113-L113)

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
| 113 | new | resolved | System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: _sampleDisplayPoints = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RoughReferenceConfirmation` · L115–116

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:115–116](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L115-L116)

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
| 116 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation(title, message, "변경") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RoughReferenceConfirmation` · L115–115

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, string, bool> Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Func<string, string, bool> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_RoughReferenceConfirmation` · L115–115

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L115-L115)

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

### PropertyDeclaration `FineSelectionBlockedNotice` · L117–118

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:117–118](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L117-L118)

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
| 118 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning(title, message) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FineSelectionBlockedNotice` · L117–117

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string, string> Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Action<string, string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_FineSelectionBlockedNotice` · L117–117

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L117-L117)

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

### ConstructorDeclaration `.ctor` · L120–136

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:120–136](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L120-L136)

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
| 122 | InitializeComponent | unresolved | None |
| 125 | Enumerable.Range(1, 16).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 125 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 133 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |
| 134 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:503 |
| 135 | UpdateOffsetCollapse | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:765 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 123 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.ItemsSource = InspectionModes |
| 124 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.SelectedItem = _inspectionMode |
| 125 | assignment | 값을 대상에 대입합니다: BeamSelector.ItemsSource = Enumerable.Range(1, 16).ToArray() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 16).ToArray() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 16) |
| 126 | assignment | 값을 대상에 대입합니다: BeamSelector.SelectedItem = 11 |
| 127 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.ItemsSource = new[] { "L1", "L2", "L3", "L4" } |
| 128 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.SelectedIndex = 0 |
| 129 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ResultMap.SelectionRequested += ResultMap_SelectionRequested |
| 130 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ResultMap.CellRequested += ResultMap_CellRequested |
| 131 | assignment | 값을 대상에 대입합니다: ResultMap.OperationMenuFactory = BuildSampleResultOperationMenu |
| 132 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ResultScatter.SelectionRequested += ResultMap_SelectionRequested |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 133 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: IsVisibleChanged += (_, _) => { if (IsLoaded && IsVisible) Refresh(); } |
| 133 | if | 조건에 따라 분기합니다: if (IsLoaded && IsVisible) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateOffsetCollapse() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L133 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionPreviewProviderChanged` · L138–152

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:138–152](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L138-L152)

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
| 148 | view.InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1178 |
| 149 | view.ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 150 | view.Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |
| 151 | view.PrepareInspectionPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:177 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 140 | if | 조건에 따라 분기합니다: if (target is not CManualInspectionSampleView view &#124;&#124; !view.IsInitialized) |
| 140 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 141 | if | 조건에 따라 분기합니다: if (view.IsLoaded) |
| 143 | if | 조건에 따라 분기합니다: if (e.OldValue is ISampleInspectionPreviewProvider previous) |
| 144 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: previous.SampleReviewResultsChanged -= view.SampleReviewResultsChanged |
| 145 | if | 조건에 따라 분기합니다: if (e.NewValue is ISampleInspectionPreviewProvider next) |
| 146 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: next.SampleReviewResultsChanged += view.SampleReviewResultsChanged |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.InvalidateInspectionPreviewCache() |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.ClearSampleOffsetPreview() |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.Refresh() |
| 151 | assignment | 값을 대상에 대입합니다: _ = view.PrepareInspectionPreviewAsync() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.PrepareInspectionPreviewAsync() |
| 151 | if | 조건에 따라 분기합니다: if (view.IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionPreviewProviderChanged"]
 N0["L140 if"]
 M -->|포함| N0
 N1["L141 if"]
 M -->|포함| N1
 N2["L143 if"]
 N1 -->|포함| N2
 N3["L145 if"]
 N1 -->|포함| N3
 N4["L151 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_Loaded` · L154–162

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:154–162](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L154-L162)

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
| 158 | AttachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:213 |
| 159 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:744 |
| 160 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |
| 161 | PrepareInspectionPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:177 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 156 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is { } provider) |
| 157 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: provider.SampleReviewResultsChanged += SampleReviewResultsChanged |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AttachController() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 161 | await | 비동기 완료를 기다립니다: await PrepareInspectionPreviewAsync() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrepareInspectionPreviewAsync() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_Loaded"]
 N0["L156 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_Unloaded` · L164–175

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:164–175](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L164-L175)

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
| 166 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 169 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 170 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 172 | .Close | unresolved | None |
| 174 | DetachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:221 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 167 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is { } provider) |
| 168 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: provider.SampleReviewResultsChanged -= SampleReviewResultsChanged |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 171 | assignment | 값을 대상에 대입합니다: _inspectionPreviewPreparationCancellation = null |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Close() |
| 173 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = null |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DetachController() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_Unloaded"]
 N0["L167 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PrepareInspectionPreviewAsync` · L177–203

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:177–203](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L177-L203)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L151-L151) | view.PrepareInspectionPreviewAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L161-L161) | PrepareInspectionPreviewAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 179 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 180 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 181 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 187 | provider.PrepareSampleInspectionPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:117 |
| 189 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 191 | InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1178 |
| 192 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 181 | local-declaration | 지역 변수를 선언합니다: var cancellation = new CancellationTokenSource(); |
| 181 | variable-initializer | 변수의 초기값을 지정합니다: cancellation = new CancellationTokenSource() |
| 182 | assignment | 값을 대상에 대입합니다: _inspectionPreviewPreparationCancellation = cancellation |
| 183 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 184 | if | 조건에 따라 분기합니다: if (provider is null) |
| 184 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 185 | try | 예외 처리 범위입니다: try |
| 187 | await | 비동기 완료를 기다립니다: await provider.PrepareSampleInspectionPreviewAsync(cancellation.Token) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.PrepareSampleInspectionPreviewAsync(cancellation.Token) |
| 188 | if | 조건에 따라 분기합니다: if (!cancellation.IsCancellationRequested && IsLoaded && ReferenceEquals(provider, InspectionPreviewProvider)) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateInspectionPreviewCache() |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 195 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellation.IsCancellationRequested) |
| 198 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 200 | if | 조건에 따라 분기합니다: if (!cancellation.IsCancellationRequested && IsLoaded) |
| 201 | assignment | 값을 대상에 대입합니다: GlassCellPreviewSummary.Text = $"INSPECTION 도면을 불러올 수 없습니다. {error.Message}" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PrepareInspectionPreviewAsync"]
 N0["L184 if"]
 M -->|포함| N0
 N1["L185 try"]
 M -->|포함| N1
 N2["L188 if"]
 N1 -->|포함| N2
 N3["L195 catch"]
 N1 -->|포함| N3
 N4["L198 catch"]
 N1 -->|포함| N4
 N5["L200 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_DataContextChanged` · L205–211

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:205–211](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L205-L211)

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
| 207 | DetachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:221 |
| 209 | AttachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:213 |
| 210 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DetachController() |
| 208 | assignment | 값을 대상에 대입합니다: _controller = DataContext as IManualInspectionController |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AttachController() |
| 209 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 210 | if | 조건에 따라 분기합니다: if (IsInitialized) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_DataContextChanged"]
 N0["L209 if"]
 M -->|포함| N0
 N1["L210 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AttachController` · L213–219

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:213–219](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L213-L219)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L158-L158) | AttachController | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L209-L209) | AttachController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 215 | assignment | 값을 대상에 대입합니다: _controller = DataContext as IManualInspectionController |
| 216 | if | 조건에 따라 분기합니다: if (_controller is null &#124;&#124; _attached) |
| 216 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 217 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _controller.Changed += Controller_Changed |
| 218 | assignment | 값을 대상에 대입합니다: _attached = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AttachController"]
 N0["L216 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DetachController` · L221–225

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:221–225](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L221-L225)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L174-L174) | DetachController | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L207-L207) | DetachController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 223 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _controller.Changed -= Controller_Changed |
| 223 | if | 조건에 따라 분기합니다: if (_controller is not null && _attached) |
| 224 | assignment | 값을 대상에 대입합니다: _attached = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DetachController"]
 N0["L223 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Controller_Changed` · L227–236

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:227–236](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L227-L236)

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
| 229 | Dispatcher.CheckAccess | unresolved | None |
| 229 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |
| 230 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 231 | Dispatcher.BeginInvoke | unresolved | None |
| 231 | new Action | unresolved | None |
| 233 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 234 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.CheckAccess() |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 229 | if | 조건에 따라 분기합니다: if (Dispatcher.CheckAccess()) |
| 229 | if | 조건에 따라 분기합니다: if (IsVisible) |
| 229 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _refreshPending, 1) |
| 230 | if | 조건에 따라 분기합니다: if (Interlocked.Exchange(ref _refreshPending, 1) != 0) |
| 230 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Background, new Action(() => { Interlocked.Exchange(ref _refreshPending, 0); if (IsVisible) Refresh(); })) |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(() => { Interlocked.Exchange(ref _refreshPending, 0); if (IsVisible) Refresh(); }) |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _refreshPending, 0) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 234 | if | 조건에 따라 분기합니다: if (IsVisible) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Controller_Changed"]
 N0["L229 if"]
 M -->|포함| N0
 N1["L229 if"]
 M -->|포함| N1
 N2["L230 if"]
 M -->|포함| N2
 N3["L234 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Refresh` · L238–307

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238–307](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L238-L307)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L197-L197) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L229-L229) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L133-L133) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L150-L150) | view.Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L160-L160) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:192–192](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L192-L192) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L210-L210) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L229-L229) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L234-L234) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:334–334](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L334-L334) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L345-L345) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L361-L361) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:400–400](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L400-L400) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:425–425](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L425-L425) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1092–1092](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1092-L1092) | Refresh | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 244 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |
| 246 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 246 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 246 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 246 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 246 | _snapshot.Points.Select(point => point.CellNo) .Concat | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Concat<int>(System.Collections.Generic.IEnumerable<int>) |
| 246 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 247 | _snapshot.CellLayouts.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 249 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 249 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 249 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 249 | _snapshot.Points.Select(point => point.HeadNo) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 249 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 253 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 255 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 256 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 257 | _inspectionHeads.Clear | resolved | void System.Collections.Generic.HashSet<int>.Clear() |
| 258 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 259 | _inspectionHeads.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 261 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 263 | _roughRepresentativeOverrides.Clear | resolved | void System.Collections.Generic.Dictionary<(string Scope, int HeadNo, int CellNo), string>.Clear() |
| 264 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |
| 266 | cells.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 266 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 267 | heads.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 267 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 268 | _inspectionHeads.RemoveWhere | resolved | int System.Collections.Generic.HashSet<int>.RemoveWhere(System.Predicate<int>) |
| 268 | heads.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 272 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 275 | new[] { 0 }.Concat(cells).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 275 | new[] { 0 }.Concat | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Concat<int>(System.Collections.Generic.IEnumerable<int>) |
| 277 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 281 | viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.ToArray<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>() |
| 281 | viewValues.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<int, Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>) |
| 281 | new ViewChoice | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice.ViewChoice(string, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:26 |
| 283 | choices.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.FirstOrDefault<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice, bool>) |
| 288 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.FirstOrDefault<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice, bool>) |
| 291 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 295 | heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>.ToArray<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>() |
| 295 | heads .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>(System.Func<int, Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>) |
| 296 | new InspectionHeadChoice | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.InspectionHeadChoice(int, bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:37 |
| 296 | _inspectionHeads.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 298 | UpdateInspectionHeadSelectionText | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:453 |
| 303 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:503 |
| 304 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1198 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 240 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; _updating) |
| 240 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 241 | assignment | 값을 대상에 대입합니다: _updating = true |
| 242 | try | 예외 처리 범위입니다: try |
| 244 | assignment | 값을 대상에 대입합니다: _snapshot = _controller?.Snapshot ?? new() |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 245 | local-declaration | 지역 변수를 선언합니다: var identity = _snapshot.RecipeId + "&#124;" + _snapshot.RunId + "&#124;" + _snapshot.CoordinateSignature; |
| 245 | variable-initializer | 변수의 초기값을 지정합니다: identity = _snapshot.RecipeId + "&#124;" + _snapshot.RunId + "&#124;" + _snapshot.CoordinateSignature |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0) |
| 246 | local-declaration | 지역 변수를 선언합니다: var cells = _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray(); |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: cells = _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray() |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Select(cell => cell.CellNo) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray() |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct() |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0) |
| 249 | local-declaration | 지역 변수를 선언합니다: var heads = _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray(); |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: heads = _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray() |
| 251 | if | 조건에 따라 분기합니다: if (_workspaceIdentity != identity) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 254 | assignment | 값을 대상에 대입합니다: _workspaceIdentity = identity |
| 255 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 256 | assignment | 값을 대상에 대입합니다: _selectedHead = heads.FirstOrDefault() |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Clear() |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 258 | local-declaration | 지역 변수를 선언합니다: var firstHead = heads.FirstOrDefault(); |
| 258 | variable-initializer | 변수의 초기값을 지정합니다: firstHead = heads.FirstOrDefault() |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Add(firstHead) |
| 259 | if | 조건에 따라 분기합니다: if (firstHead > 0) |
| 260 | assignment | 값을 대상에 대입합니다: _inspectionHeadSignature = "" |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 262 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides.Clear() |
| 264 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty("") |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("") |
| 266 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(_selectedCell) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 266 | if | 조건에 따라 분기합니다: if (_selectedCell < 0 &#124;&#124; (_selectedCell > 0 && !cells.Contains(_selectedCell))) |
| 267 | assignment | 값을 대상에 대입합니다: _selectedHead = heads.FirstOrDefault() |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Contains(_selectedHead) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 267 | if | 조건에 따라 분기합니다: if (_selectedHead <= 0 &#124;&#124; !heads.Contains(_selectedHead)) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.RemoveWhere(head => !heads.Contains(head)) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Contains(head) |
| 270 | local-declaration | 지역 변수를 선언합니다: var allowAllCells = _inspectionFilterEnabled &#124;&#124; _inspectionMode == ResultEditMode; |
| 270 | variable-initializer | 변수의 초기값을 지정합니다: allowAllCells = _inspectionFilterEnabled &#124;&#124; _inspectionMode == ResultEditMode |
| 271 | if | 조건에 따라 분기합니다: if (_viewBasis == "CELL" && !allowAllCells && _selectedCell == 0) |
| 272 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 273 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 273 | local-declaration | 지역 변수를 선언합니다: var viewValues = _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells; |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: viewValues = _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { 0 }.Concat(cells).ToArray() |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { 0 }.Concat(cells) |
| 275 | conditional-expression | 조건에 따라 결과식을 선택합니다: allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 276 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? _selectedHead : _selectedCell |
| 276 | local-declaration | 지역 변수를 선언합니다: var selectedViewNumber = _viewBasis == "HEAD" ? _selectedHead : _selectedCell; |
| 276 | variable-initializer | 변수의 초기값을 지정합니다: selectedViewNumber = _viewBasis == "HEAD" ? _selectedHead : _selectedCell |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", viewValues) |
| 277 | local-declaration | 지역 변수를 선언합니다: var signature = _viewBasis + "&#124;" + string.Join(",", viewValues); |
| 277 | variable-initializer | 변수의 초기값을 지정합니다: signature = _viewBasis + "&#124;" + string.Join(",", viewValues) |
| 278 | if | 조건에 따라 분기합니다: if (_viewChoiceSignature != signature) |
| 280 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = signature |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray() |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewValues.Select(number => new ViewChoice(_viewBasis, number)) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ViewChoice(_viewBasis, number) |
| 281 | local-declaration | 지역 변수를 선언합니다: var choices = viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray(); |
| 281 | variable-initializer | 변수의 초기값을 지정합니다: choices = viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray() |
| 282 | assignment | 값을 대상에 대입합니다: CellSelector.ItemsSource = choices |
| 283 | assignment | 값을 대상에 대입합니다: CellSelector.SelectedItem = choices.FirstOrDefault(choice => choice.Number == selectedViewNumber) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choices.FirstOrDefault(choice => choice.Number == selectedViewNumber) |
| 285 | else | 앞 조건이 거짓인 경로입니다: else |
| 285 | if | 조건에 따라 분기합니다: if (CellSelector.SelectedItem is not ViewChoice choice &#124;&#124; choice.Number != selectedViewNumber &#124;&#124; choice.Basis != _viewBasis) |
| 287 | assignment | 값을 대상에 대입합니다: CellSelector.SelectedItem = (CellSelector.ItemsSource as IEnumerable<ViewChoice>)? .FirstOrDefault(item => item.Number == selectedViewNumber && item.Basis == _viewBasis) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault(item => item.Number == selectedViewNumber && item.Basis == _viewBasis) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", heads) |
| 291 | local-declaration | 지역 변수를 선언합니다: var inspectionHeadSignature = string.Join(",", heads); |
| 291 | variable-initializer | 변수의 초기값을 지정합니다: inspectionHeadSignature = string.Join(",", heads) |
| 292 | if | 조건에 따라 분기합니다: if (_inspectionHeadSignature != inspectionHeadSignature) |
| 294 | assignment | 값을 대상에 대입합니다: _inspectionHeadSignature = inspectionHeadSignature |
| 295 | assignment | 값을 대상에 대입합니다: InspectionHeadItems.ItemsSource = heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray() |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray() |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InspectionHeadChoice(head, _inspectionHeads.Contains(head)) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Contains(head) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionHeadSelectionText() |
| 300 | assignment | 값을 대상에 대입합니다: CellBasisMode.IsChecked = _viewBasis == "CELL" |
| 301 | assignment | 값을 대상에 대입합니다: HeadBasisMode.IsChecked = _viewBasis == "HEAD" |
| 302 | assignment | 값을 대상에 대입합니다: InspectionBasisMode.IsChecked = _inspectionFilterEnabled |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 306 | assignment | 값을 대상에 대입합니다: _updating = false |
| 306 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Refresh"]
 N0["L240 if"]
 M -->|포함| N0
 N1["L242 try"]
 M -->|포함| N1
 N2["L251 if"]
 N1 -->|포함| N2
 N3["L259 if"]
 N2 -->|포함| N3
 N4["L266 if"]
 N1 -->|포함| N4
 N5["L267 if"]
 N1 -->|포함| N5
 N6["L271 if"]
 N1 -->|포함| N6
 N7["L278 if"]
 N1 -->|포함| N7
 N8["L285 else"]
 N7 -->|포함| N8
 N9["L285 if"]
 N7 -->|포함| N9
 N10["L292 if"]
 N1 -->|포함| N10
 N11["L306 finally"]
 N1 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellSelector_SelectionChanged` · L309–325

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:309–325](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L309-L325)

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
| 322 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:436 |
| 324 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1198 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 311 | if | 조건에 따라 분기합니다: if (_updating &#124;&#124; CellSelector.SelectedItem is not ViewChoice choice &#124;&#124; choice.Basis != _viewBasis) |
| 311 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 312 | if | 조건에 따라 분기합니다: if (_viewBasis == "HEAD") |
| 314 | if | 조건에 따라 분기합니다: if (choice.Number == _selectedHead) |
| 314 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 315 | assignment | 값을 대상에 대입합니다: _selectedHead = choice.Number |
| 317 | else | 앞 조건이 거짓인 경로입니다: else |
| 319 | if | 조건에 따라 분기합니다: if (choice.Number == _selectedCell) |
| 319 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 320 | assignment | 값을 대상에 대입합니다: _selectedCell = choice.Number |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 323 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CellSelector_SelectionChanged"]
 N0["L311 if"]
 M -->|포함| N0
 N1["L312 if"]
 M -->|포함| N1
 N2["L314 if"]
 N1 -->|포함| N2
 N3["L317 else"]
 N1 -->|포함| N3
 N4["L319 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GlassCellPreviewLabel_Click` · L327–335

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:327–335](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L327-L335)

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
| 330 | _snapshot.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 332 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:436 |
| 334 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 329 | if | 조건에 따라 분기합니다: if (sender is not Button { Tag: int cellNo }) |
| 329 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Any(point => point.CellNo == cellNo) |
| 330 | if | 조건에 따라 분기합니다: if (cellNo <= 0 &#124;&#124; !_snapshot.Points.Any(point => point.CellNo == cellNo)) |
| 330 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 331 | assignment | 값을 대상에 대입합니다: _selectedCell = cellNo |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 333 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GlassCellPreviewLabel_Click"]
 N0["L329 if"]
 M -->|포함| N0
 N1["L330 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMap_CellRequested` · L337–346

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:337–346](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L337-L346)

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
| 339 | _snapshot.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 343 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:436 |
| 345 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Any(point => point.CellNo == cellNo) |
| 339 | if | 조건에 따라 분기합니다: if (!ResultMap.NavigateCellHeadersOnClick &#124;&#124; cellNo <= 0 &#124;&#124; !_snapshot.Points.Any(point => point.CellNo == cellNo)) |
| 339 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 340 | assignment | 값을 대상에 대입합니다: _viewBasis = "CELL" |
| 341 | assignment | 값을 대상에 대입합니다: _selectedCell = cellNo |
| 342 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = "" |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 344 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultMap_CellRequested"]
 N0["L339 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellBasisMode_Click` · L348–348

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:348–348](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L348-L348)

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
| 348 | SetViewBasis | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetViewBasis("CELL") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HeadBasisMode_Click` · L349–349

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:349–349](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L349-L349)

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
| 349 | SetViewBasis | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetViewBasis("HEAD") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionBasisMode_Click` · L350–362

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:350–362](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L350-L362)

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
| 355 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:376 |
| 359 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 359 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 359 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 359 | _snapshot.Points.Select(point => point.CellNo).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 359 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 361 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 352 | assignment | 값을 대상에 대입합니다: _inspectionFilterEnabled = InspectionBasisMode.IsChecked == true |
| 353 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |
| 356 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 358 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled && _viewBasis == "CELL" && _selectedCell == 0) |
| 359 | assignment | 값을 대상에 대입합니다: _selectedCell = _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault() |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault() |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order() |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct() |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) |
| 360 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = "" |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionBasisMode_Click"]
 N0["L353 if"]
 M -->|포함| N0
 N1["L358 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultEditOnlyNg` · L364–364

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:364–364](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L364-L364)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.ResultEditOnlyNg |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultEditLevel` · L365–366

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:365–366](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L365-L366)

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
| 365 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == ResultEditMode && ResultLevelBasisMode.IsChecked == true ? ResultLevelSelector.SelectedIndex : -1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasResultScopeFilter` · L367–367

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L367-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.HasResultScopeFilter |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultEditViewFilter_Click` · L369–369

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L369-L369)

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
| 369 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:376 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultLevelSelector_SelectionChanged` · L371–374

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:371–374](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L371-L374)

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
| 373 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:376 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |
| 373 | if | 조건에 따라 분기합니다: if (ResultEditLevel >= 0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultLevelSelector_SelectionChanged"]
 N0["L373 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshResultEditViewFilters` · L376–382

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:376–382](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L376-L382)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L355-L355) | RefreshResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L369-L369) | RefreshResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L373-L373) | RefreshResultEditViewFilters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 380 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1200 |
| 381 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1172 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 378 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode) |
| 378 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 379 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.Visibility = ResultLevelBasisMode.IsChecked == true ? Visibility.Visible : Visibility.Collapsed |
| 379 | conditional-expression | 조건에 따라 결과식을 선택합니다: ResultLevelBasisMode.IsChecked == true ? Visibility.Visible : Visibility.Collapsed |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshResultEditViewFilters"]
 N0["L378 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetResultEditViewFilters` · L384–391

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:384–391](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L384-L391)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:418–418](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L418-L418) | ResetResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1083–1083](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1083-L1083) | ResetResultEditViewFilters | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 386 | assignment | 값을 대상에 대입합니다: _inspectionFilterEnabled = false |
| 387 | assignment | 값을 대상에 대입합니다: OnlyNgBasisMode.IsChecked = false |
| 388 | assignment | 값을 대상에 대입합니다: ResultLevelBasisMode.IsChecked = false |
| 389 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.SelectedIndex = 0 |
| 390 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.Visibility = Visibility.Collapsed |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetViewBasis` · L393–401

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:393–401](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L393-L401)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:348–348](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L348-L348) | SetViewBasis | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:349–349](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L349-L349) | SetViewBasis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 398 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:436 |
| 400 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 395 | if | 조건에 따라 분기합니다: if (_viewBasis == basis) |
| 395 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 396 | assignment | 값을 대상에 대입합니다: _viewBasis = basis |
| 397 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = "" |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 399 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetViewBasis"]
 N0["L395 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionModeSelector_SelectionChanged` · L403–431

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:403–431](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L403-L431)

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
| 409 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 410 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 418 | ResetResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:384 |
| 424 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:503 |
| 425 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |
| 426 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1172 |
| 429 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:503 |
| 430 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:490 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 405 | if | 조건에 따라 분기합니다: if (InspectionModeSelector.SelectedItem is not string mode) |
| 405 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 406 | local-declaration | 지역 변수를 선언합니다: var previousMode = _inspectionMode; |
| 406 | variable-initializer | 변수의 초기값을 지정합니다: previousMode = _inspectionMode |
| 407 | if | 조건에 따라 분기합니다: if (previousMode != mode) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 411 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 413 | assignment | 값을 대상에 대입합니다: _inspectionMode = mode |
| 414 | if | 조건에 따라 분기합니다: if (previousMode != mode && mode == "FINE") |
| 415 | assignment | 값을 대상에 대입합니다: FlyingMethod.IsChecked = true |
| 416 | if | 조건에 따라 분기합니다: if (mode == ResultEditMode &#124;&#124; previousMode == ResultEditMode) |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetResultEditViewFilters() |
| 419 | if | 조건에 따라 분기합니다: if (mode == ResultEditMode) |
| 421 | assignment | 값을 대상에 대입합니다: _viewBasis = "CELL" |
| 422 | assignment | 값을 대상에 대입합니다: _selectedCell = 0 |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 427 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionModeSelector_SelectionChanged"]
 N0["L405 if"]
 M -->|포함| N0
 N1["L407 if"]
 M -->|포함| N1
 N2["L414 if"]
 M -->|포함| N2
 N3["L416 if"]
 M -->|포함| N3
 N4["L419 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UsesModeDefinedInspectionTargets` · L433–434

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:433–434](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L433-L434)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:493–493](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L493-L493) | UsesModeDefinedInspectionTargets | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearTransientMapSelection` · L436–442

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:436–442](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L436-L442)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:322–322](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L322-L322) | ClearTransientMapSelection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L332-L332) | ClearTransientMapSelection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L343-L343) | ClearTransientMapSelection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:398–398](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L398-L398) | ClearTransientMapSelection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 441 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 440 | if | 조건에 따라 분기합니다: if (_inspectionMode is not ("SELECT SHOT" or "SELECT LINE")) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ClearTransientMapSelection"]
 N0["L440 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionHeadToggle_Click` · L444–451

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:444–451](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L444-L451)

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
| 447 | _inspectionHeads.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 448 | _inspectionHeads.Remove | resolved | bool System.Collections.Generic.HashSet<int>.Remove(int) |
| 449 | UpdateInspectionHeadSelectionText | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:453 |
| 450 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:490 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 446 | if | 조건에 따라 분기합니다: if (sender is not ToggleButton { Tag: int head } toggle) |
| 446 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Add(head) |
| 447 | if | 조건에 따라 분기합니다: if (toggle.IsChecked == true) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Remove(head) |
| 448 | else | 앞 조건이 거짓인 경로입니다: else |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionHeadSelectionText() |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionHeadToggle_Click"]
 N0["L446 if"]
 M -->|포함| N0
 N1["L447 if"]
 M -->|포함| N1
 N2["L448 else"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateInspectionHeadSelectionText` · L453–463

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:453–463](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L453-L463)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L298-L298) | UpdateInspectionHeadSelectionText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:449–449](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L449-L449) | UpdateInspectionHeadSelectionText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 456 | _inspectionHeads.Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 456 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 460 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 460 | heads.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 455 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 455 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().ToArray() |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 456 | local-declaration | 지역 변수를 선언합니다: var heads = _inspectionHeads.Order().ToArray(); |
| 456 | variable-initializer | 변수의 초기값을 지정합니다: heads = _inspectionHeads.Order().ToArray() |
| 457 | assignment | 값을 대상에 대입합니다: InspectionHeadSelectionText.Text = heads.Length switch { 0 => "선택 없음", <= 3 => string.Join(", ", heads.Select(head => $"H{head:00}")), _ => $"H{heads[0]:00} 외 {heads.Length - 1}" } |
| 457 | switch-expression | 값별 결과식을 선택합니다: heads.Length switch { 0 => "선택 없음", <= 3 => string.Join(", ", heads.Select(head => $"H{head:00}")), _ => $"H{heads[0]:00} 외 {heads.Length - 1}" } |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", heads.Select(head => $"H{head:00}")) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(head => $"H{head:00}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateInspectionHeadSelectionText"]
 N0["L455 if"]
 M -->|포함| N0
 N1["L457 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RoughScope_Click` · L465–469

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:465–469](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L465-L469)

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
| 467 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:503 |
| 468 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:490 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionOption_Click` · L471–471

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:471–471](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L471-L471)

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
| 471 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:490 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeamSelector_SelectionChanged` · L472–472

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:472–472](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L472-L472)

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
| 472 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:490 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectionScope_Click` · L474–488

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:474–488](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L474-L488)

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
| 479 | nameof | unresolved | None |
| 480 | nameof | unresolved | None |
| 485 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 487 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1198 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 476 | if | 조건에 따라 분기합니다: if (sender is not RadioButton button) |
| 476 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 477 | local-declaration | 지역 변수를 선언합니다: var scope = button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" }; |
| 477 | switch-expression | 값별 결과식을 선택합니다: button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" } |
| 477 | variable-initializer | 변수의 초기값을 지정합니다: scope = button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" } |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(SelectionGlassScope) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(SelectionHeadScope) |
| 483 | if | 조건에 따라 분기합니다: if (_selectionScope == scope) |
| 483 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 484 | assignment | 값을 대상에 대입합니다: _selectionScope = scope |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 486 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectionScope_Click"]
 N0["L476 if"]
 M -->|포함| N0
 N1["L477 switch-expression"]
 M -->|포함| N1
 N2["L483 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshInspectionView` · L490–501

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:490–501](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L490-L501)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:430–430](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L430-L430) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:450–450](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L450-L450) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:468–468](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L468-L468) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:471–471](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L471-L471) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:472–472](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L472-L472) | RefreshInspectionView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 493 | UsesModeDefinedInspectionTargets | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.UsesModeDefinedInspectionTargets(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:433 |
| 497 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 500 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1198 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 492 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; _updating) |
| 492 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UsesModeDefinedInspectionTargets(_inspectionMode) |
| 493 | if | 조건에 따라 분기합니다: if (UsesModeDefinedInspectionTargets(_inspectionMode)) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 498 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshInspectionView"]
 N0["L492 if"]
 M -->|포함| N0
 N1["L493 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateInspectionOptions` · L503–523

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:503–523](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L503-L523)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L134-L134) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L303-L303) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:424–424](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L424-L424) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:429–429](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L429-L429) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:467–467](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L467-L467) | UpdateInspectionOptions | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 505 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 505 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 506 | local-declaration | 지역 변수를 선언합니다: var pointOnly = _inspectionMode is "ROUGH" or "SELECT SHOT"; |
| 506 | variable-initializer | 변수의 초기값을 지정합니다: pointOnly = _inspectionMode is "ROUGH" or "SELECT SHOT" |
| 507 | local-declaration | 지역 변수를 선언합니다: var flyingOnly = _inspectionMode == "SELECT LINE"; |
| 507 | variable-initializer | 변수의 초기값을 지정합니다: flyingOnly = _inspectionMode == "SELECT LINE" |
| 508 | assignment | 값을 대상에 대입합니다: PtoPMethod.IsEnabled = !flyingOnly |
| 509 | assignment | 값을 대상에 대입합니다: FlyingMethod.IsEnabled = !pointOnly |
| 510 | assignment | 값을 대상에 대입합니다: PtoPMethod.IsChecked = true |
| 510 | if | 조건에 따라 분기합니다: if (pointOnly) |
| 511 | assignment | 값을 대상에 대입합니다: FlyingMethod.IsChecked = true |
| 511 | if | 조건에 따라 분기합니다: if (flyingOnly) |
| 512 | assignment | 값을 대상에 대입합니다: RoughOptionsPanel.Visibility = _inspectionMode == "ROUGH" ? Visibility.Visible : Visibility.Collapsed |
| 512 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == "ROUGH" ? Visibility.Visible : Visibility.Collapsed |
| 513 | assignment | 값을 대상에 대입합니다: FineOptionsPanel.Visibility = _inspectionMode == "FINE" ? Visibility.Visible : Visibility.Collapsed |
| 513 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == "FINE" ? Visibility.Visible : Visibility.Collapsed |
| 514 | assignment | 값을 대상에 대입합니다: SelectionOptionsPanel.Visibility = _inspectionMode is "SELECT SHOT" or "SELECT LINE" ? Visibility.Visible : Visibility.Collapsed |
| 514 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode is "SELECT SHOT" or "SELECT LINE" ? Visibility.Visible : Visibility.Collapsed |
| 517 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 517 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 518 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 518 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 519 | assignment | 값을 대상에 대입합니다: ResultEditDetailsPanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 519 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 520 | assignment | 값을 대상에 대입합니다: ResultEditCopyReferencePanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 520 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 521 | assignment | 값을 대상에 대입합니다: InspectionMethodPanel.Visibility = editing ? Visibility.Collapsed : Visibility.Visible |
| 521 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Collapsed : Visibility.Visible |
| 522 | assignment | 값을 대상에 대입합니다: ResultEditViewFilters.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 522 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateInspectionOptions"]
 N0["L505 if"]
 M -->|포함| N0
 N1["L510 if"]
 M -->|포함| N1
 N2["L511 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMap_SelectionRequested` · L525–550

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:525–550](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L525-L550)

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
| 529 | TryBlockFineSelectionChange | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryBlockFineSelectionChange(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:650 |
| 530 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 530 | TryChangeRoughRepresentative | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryChangeRoughRepresentative(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:675 |
| 533 | ApplyScopedSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScopedSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:557 |
| 536 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 538 | _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 538 | _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 538 | _renderedResultPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 542 | resultKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 543 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 543 | _selected.Remove | resolved | bool System.Collections.Generic.HashSet<string>.Remove(string) |
| 544 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 547 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 548 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1198 |
| 549 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1172 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 527 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider?.IsSampleReviewActive == true) |
| 527 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 528 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode && _sampleResultPending) |
| 528 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryBlockFineSelectionChange(e) |
| 529 | if | 조건에 따라 분기합니다: if (TryBlockFineSelectionChange(e)) |
| 529 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(sender, ResultMap) |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryChangeRoughRepresentative(e) |
| 530 | if | 조건에 따라 분기합니다: if (ReferenceEquals(sender, ResultMap) && TryChangeRoughRepresentative(e)) |
| 530 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 531 | if | 조건에 따라 분기합니다: if (_inspectionMode is "SELECT SHOT" or "SELECT LINE") |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScopedSelection(e) |
| 534 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 536 | if | 조건에 따라 분기합니다: if (!e.Additive) |
| 537 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null |
| 537 | local-declaration | 지역 변수를 선언합니다: var resultKeys = _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null; |
| 537 | variable-initializer | 변수의 초기값을 지정합니다: resultKeys = _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsDirectlyInspectedResultShot).Select(point => point.Key) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsDirectlyInspectedResultShot) |
| 540 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in e.Keys) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: resultKeys.Contains(key) |
| 542 | continue | 다음 반복으로 진행합니다: continue; |
| 542 | if | 조건에 따라 분기합니다: if (resultKeys is not null && !resultKeys.Contains(key)) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(key) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Remove(key) |
| 543 | if | 조건에 따라 분기합니다: if (e.Toggle && !_selected.Add(key)) |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(key) |
| 544 | else | 앞 조건이 거짓인 경로입니다: else |
| 544 | if | 조건에 따라 분기합니다: if (!e.Toggle) |
| 546 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 546 | if | 조건에 따라 분기합니다: if (e.ClearFocus) |
| 547 | assignment | 값을 대상에 대입합니다: _focusKey = e.FocusKey |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(e.FocusKey) |
| 547 | else | 앞 조건이 거짓인 경로입니다: else |
| 547 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(e.FocusKey)) |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 549 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultMap_SelectionRequested"]
 N0["L527 if"]
 M -->|포함| N0
 N1["L528 if"]
 M -->|포함| N1
 N2["L529 if"]
 M -->|포함| N2
 N3["L530 if"]
 M -->|포함| N3
 N4["L531 if"]
 M -->|포함| N4
 N5["L536 if"]
 M -->|포함| N5
 N6["L540 foreach"]
 M -->|포함| N6
 N7["L542 if"]
 N6 -->|포함| N7
 N8["L543 if"]
 N6 -->|포함| N8
 N9["L544 else"]
 N8 -->|포함| N9
 N10["L544 if"]
 N8 -->|포함| N10
 N11["L546 if"]
 M -->|포함| N11
 N12["L547 else"]
 N11 -->|포함| N12
 N13["L547 if"]
 N11 -->|포함| N13
 N14["L549 if"]
 M -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleReviewResultsChanged` · L552–555

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:552–555](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L552-L555)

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
| 554 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1200 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |
| 554 | if | 조건에 따라 분기합니다: if (IsVisible) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleReviewResultsChanged"]
 N0["L554 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyScopedSelection` · L557–569

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:557–569](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L557-L569)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:533–533](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L533-L533) | ApplyScopedSelection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 559 | ExpandScopedSelectionKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ExpandScopedSelectionKeys(System.Collections.Generic.IReadOnlyList<string>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:571 |
| 560 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 561 | expanded.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 562 | _selected.ExceptWith | resolved | void System.Collections.Generic.HashSet<string>.ExceptWith(System.Collections.Generic.IEnumerable<string>) |
| 564 | _selected.UnionWith | resolved | void System.Collections.Generic.HashSet<string>.UnionWith(System.Collections.Generic.IEnumerable<string>) |
| 567 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 568 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1198 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandScopedSelectionKeys(e.Keys) |
| 559 | local-declaration | 지역 변수를 선언합니다: var expanded = ExpandScopedSelectionKeys(e.Keys); |
| 559 | variable-initializer | 변수의 초기값을 지정합니다: expanded = ExpandScopedSelectionKeys(e.Keys) |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 560 | if | 조건에 따라 분기합니다: if (!e.Additive) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: expanded.All(_selected.Contains) |
| 561 | if | 조건에 따라 분기합니다: if (e.Toggle && expanded.Count > 0 && expanded.All(_selected.Contains)) |
| 562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.ExceptWith(expanded) |
| 563 | else | 앞 조건이 거짓인 경로입니다: else |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.UnionWith(expanded) |
| 566 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 566 | if | 조건에 따라 분기합니다: if (e.ClearFocus) |
| 567 | assignment | 값을 대상에 대입합니다: _focusKey = e.FocusKey |
| 567 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(e.FocusKey) |
| 567 | else | 앞 조건이 거짓인 경로입니다: else |
| 567 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(e.FocusKey)) |
| 568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyScopedSelection"]
 N0["L560 if"]
 M -->|포함| N0
 N1["L561 if"]
 M -->|포함| N1
 N2["L563 else"]
 N1 -->|포함| N2
 N3["L566 if"]
 M -->|포함| N3
 N4["L567 else"]
 N3 -->|포함| N4
 N5["L567 if"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExpandScopedSelectionKeys` · L571–630

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:571–630](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L571-L630)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:559–559](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L559-L559) | ExpandScopedSelectionKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 573 | requestedKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 574 | _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 574 | _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 574 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 575 | IsInspectionCandidate | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsInspectionCandidate(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:923 |
| 578 | candidates.Where(point => requested.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 578 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 578 | requested.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 579 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 581 | BuildCellModelIdentities | resolved | System.Collections.Generic.Dictionary<int, string> Drilling.UI.Views.CManualInspectionSampleView.BuildCellModelIdentities(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:632 |
| 585 | anchors.Select(point => point.Key) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 585 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 589 | anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<(string? Model, int Row, int Column, int BeamNo)>.ToHashSet<(string? Model, int Row, int Column, int BeamNo)>() |
| 589 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (string? Model, int Row, int Column, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (string? Model, int Row, int Column, int BeamNo)>) |
| 590 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 591 | candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 591 | candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 591 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 591 | locations.Contains | resolved | bool System.Collections.Generic.HashSet<(string? Model, int Row, int Column, int BeamNo)>.Contains((string? Model, int Row, int Column, int BeamNo)) |
| 592 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 596 | anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>.ToHashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>() |
| 596 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int Column, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int Column, int BeamNo)>) |
| 597 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 598 | candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 598 | candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 598 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 598 | headLocations.Contains | resolved | bool System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>.Contains((int HeadNo, string? Model, int Row, int Column, int BeamNo)) |
| 599 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 605 | anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int CellNo, int Row, int BeamNo)>.ToHashSet<(int CellNo, int Row, int BeamNo)>() |
| 605 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int Row, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int Row, int BeamNo)>) |
| 606 | candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 606 | candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 606 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 606 | cellLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int Row, int BeamNo)>.Contains((int CellNo, int Row, int BeamNo)) |
| 611 | anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int BeamNo)>.ToHashSet<(int HeadNo, string? Model, int Row, int BeamNo)>() |
| 611 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int BeamNo)>) |
| 612 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 613 | candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 613 | candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 613 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 613 | headLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int BeamNo)>.Contains((int HeadNo, string? Model, int Row, int BeamNo)) |
| 614 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 618 | anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 618 | anchors.Select(point => point.DesignYmm).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.Order<double>() |
| 618 | anchors.Select(point => point.DesignYmm).Distinct | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Distinct<double>() |
| 618 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double>) |
| 627 | anchors.Select(point => point.BeamNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 627 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 628 | candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 628 | candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 628 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 628 | selectedBeams.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 628 | IsSelectedGlassLine | resolved | bool IsSelectedGlassLine(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:619 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 573 | local-declaration | 지역 변수를 선언합니다: var requested = requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 573 | variable-initializer | 변수의 초기값을 지정합니다: requested = requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 574 | local-declaration | 지역 변수를 선언합니다: var candidates = _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 574 | variable-initializer | 변수의 초기값을 지정합니다: candidates = _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsInspectionCandidate(point) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => requested.Contains(point.Key)).ToArray() |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => requested.Contains(point.Key)) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.Contains(point.Key) |
| 578 | local-declaration | 지역 변수를 선언합니다: var anchors = candidates.Where(point => requested.Contains(point.Key)).ToArray(); |
| 578 | variable-initializer | 변수의 초기값을 지정합니다: anchors = candidates.Where(point => requested.Contains(point.Key)).ToArray() |
| 579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 579 | if | 조건에 따라 분기합니다: if (anchors.Length == 0) |
| 579 | return | 호출자에게 값 또는 제어를 반환합니다: return new(StringComparer.OrdinalIgnoreCase); |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCellModelIdentities(candidates) |
| 581 | local-declaration | 지역 변수를 선언합니다: var models = BuildCellModelIdentities(candidates); |
| 581 | variable-initializer | 변수의 초기값을 지정합니다: models = BuildCellModelIdentities(candidates) |
| 582 | if | 조건에 따라 분기합니다: if (_inspectionMode == "SELECT SHOT") |
| 584 | if | 조건에 따라 분기합니다: if (_selectionScope == "CELL") |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.Key) |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 585 | return | 호출자에게 값 또는 제어를 반환합니다: return anchors.Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 587 | if | 조건에 따라 분기합니다: if (_selectionScope == "GLASS") |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 589 | local-declaration | 지역 변수를 선언합니다: var locations = anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet(); |
| 589 | variable-initializer | 변수의 초기값을 지정합니다: locations = anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key) |
| 591 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 596 | local-declaration | 지역 변수를 선언합니다: var headLocations = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet(); |
| 596 | variable-initializer | 변수의 초기값을 지정합니다: headLocations = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key) |
| 598 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 603 | if | 조건에 따라 분기합니다: if (_selectionScope == "CELL") |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet() |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)) |
| 605 | local-declaration | 지역 변수를 선언합니다: var cellLines = anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet(); |
| 605 | variable-initializer | 변수의 초기값을 지정합니다: cellLines = anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet() |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellLines.Contains((point.CellNo, point.Row, point.BeamNo)) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key) |
| 606 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 609 | if | 조건에 따라 분기합니다: if (_selectionScope == "HEAD") |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet() |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)) |
| 611 | local-declaration | 지역 변수를 선언합니다: var headLines = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet(); |
| 611 | variable-initializer | 변수의 초기값을 지정합니다: headLines = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet() |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)) |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key) |
| 613 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray() |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct().Order() |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct() |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm) |
| 618 | local-declaration | 지역 변수를 선언합니다: var glassLineYs = anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray(); |
| 618 | variable-initializer | 변수의 초기값을 지정합니다: glassLineYs = anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray() |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.BeamNo).ToHashSet() |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.BeamNo) |
| 627 | local-declaration | 지역 변수를 선언합니다: var selectedBeams = anchors.Select(point => point.BeamNo).ToHashSet(); |
| 627 | variable-initializer | 변수의 초기값을 지정합니다: selectedBeams = anchors.Select(point => point.BeamNo).ToHashSet() |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedBeams.Contains(point.BeamNo) |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSelectedGlassLine(point.DesignYmm) |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key) |
| 628 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExpandScopedSelectionKeys"]
 N0["L579 if"]
 M -->|포함| N0
 N1["L582 if"]
 M -->|포함| N1
 N2["L584 if"]
 N1 -->|포함| N2
 N3["L587 if"]
 N1 -->|포함| N3
 N4["L603 if"]
 M -->|포함| N4
 N5["L609 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsSelectedGlassLine` · L619–626

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:619–626](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L619-L626)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:628–628](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L628-L628) | IsSelectedGlassLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 621 | Array.BinarySearch | resolved | int System.Array.BinarySearch<double>(double[], double) |
| 624 | Math.Abs | resolved | double System.Math.Abs(double) |
| 625 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.BinarySearch(glassLineYs, designY) |
| 621 | local-declaration | 지역 변수를 선언합니다: var index = Array.BinarySearch(glassLineYs, designY); |
| 621 | variable-initializer | 변수의 초기값을 지정합니다: index = Array.BinarySearch(glassLineYs, designY) |
| 622 | if | 조건에 따라 분기합니다: if (index >= 0) |
| 622 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 623 | assignment | 값을 대상에 대입합니다: index = ~index |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(glassLineYs[index] - designY) |
| 624 | return | 호출자에게 값 또는 제어를 반환합니다: return index < glassLineYs.Length && Math.Abs(glassLineYs[index] - designY) <= GlassLineToleranceMm &#124;&#124; index > 0 && Math.Abs(glassLineYs[index - 1] - designY) <= GlassLineToleranceMm; |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(glassLineYs[index - 1] - designY) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsSelectedGlassLine"]
 N0["L622 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCellModelIdentities` · L632–648

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:632–648](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L632-L648)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:581–581](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L581-L581) | BuildCellModelIdentities | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 635 | _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary | resolved | System.Collections.Generic.Dictionary<int, string> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, int, string>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, string>) |
| 635 | _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.GroupBy<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 635 | _snapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 638 | group.First | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.First<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 639 | new Dictionary<int, string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary(System.Collections.Generic.IDictionary<int, string>) |
| 640 | points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 642 | result.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<int, string>.ContainsKey(int) |
| 643 | cell.Max | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Max<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 644 | cell.Max | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Max<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}") |
| 635 | local-declaration | 지역 변수를 선언합니다: var explicitModels = _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}"); |
| 635 | variable-initializer | 변수의 초기값을 지정합니다: explicitModels = _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}") |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, string>(explicitModels) |
| 639 | local-declaration | 지역 변수를 선언합니다: var result = new Dictionary<int, string>(explicitModels); |
| 639 | variable-initializer | 변수의 초기값을 지정합니다: result = new Dictionary<int, string>(explicitModels) |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => point.CellNo) |
| 640 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in points.GroupBy(point => point.CellNo)) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.ContainsKey(cell.Key) |
| 642 | continue | 다음 반복으로 진행합니다: continue; |
| 642 | if | 조건에 따라 분기합니다: if (result.ContainsKey(cell.Key)) |
| 643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.Max(point => point.Row) |
| 643 | local-declaration | 지역 변수를 선언합니다: var rows = cell.Max(point => point.Row) + 1; |
| 643 | variable-initializer | 변수의 초기값을 지정합니다: rows = cell.Max(point => point.Row) + 1 |
| 644 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.Max(point => point.Column) |
| 644 | local-declaration | 지역 변수를 선언합니다: var columns = cell.Max(point => point.Column) + 1; |
| 644 | variable-initializer | 변수의 초기값을 지정합니다: columns = cell.Max(point => point.Column) + 1 |
| 645 | assignment | 값을 대상에 대입합니다: result[cell.Key] = $"GRID:{rows}x{columns}" |
| 647 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCellModelIdentities"]
 N0["L640 foreach"]
 M -->|포함| N0
 N1["L642 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryBlockFineSelectionChange` · L650–673

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:650–673](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L650-L673)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:529–529](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L529-L529) | TryBlockFineSelectionChange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 655 | e.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 656 | _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 656 | _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 656 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 656 | requestedKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 662 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:807 |
| 663 | candidates.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 663 | fineTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 664 | candidates.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 664 | fineTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 668 | FineSelectionBlockedNotice | resolved · 동적 구현 선택 가능 | void System.Action<string, string>.Invoke(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 652 | if | 조건에 따라 분기합니다: if (_inspectionMode != "FINE" &#124;&#124; e.Keys.Count == 0) |
| 653 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 655 | local-declaration | 지역 변수를 선언합니다: var requestedKeys = e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 655 | variable-initializer | 변수의 초기값을 지정합니다: requestedKeys = e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedKeys.Contains(point.Key) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 656 | local-declaration | 지역 변수를 선언합니다: var candidates = _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 656 | variable-initializer | 변수의 초기값을 지정합니다: candidates = _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 659 | if | 조건에 따라 분기합니다: if (candidates.Length == 0) |
| 660 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 662 | local-declaration | 지역 변수를 선언합니다: var fineTargets = GetInspectionProjection().TargetKeys; |
| 662 | variable-initializer | 변수의 초기값을 지정합니다: fineTargets = GetInspectionProjection().TargetKeys |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Count(candidate => !fineTargets.Contains(candidate.Key)) |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fineTargets.Contains(candidate.Key) |
| 663 | local-declaration | 지역 변수를 선언합니다: var additions = candidates.Count(candidate => !fineTargets.Contains(candidate.Key)); |
| 663 | variable-initializer | 변수의 초기값을 지정합니다: additions = candidates.Count(candidate => !fineTargets.Contains(candidate.Key)) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Count(candidate => fineTargets.Contains(candidate.Key)) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fineTargets.Contains(candidate.Key) |
| 664 | conditional-expression | 조건에 따라 결과식을 선택합니다: e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0 |
| 664 | local-declaration | 지역 변수를 선언합니다: var removals = e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0; |
| 664 | variable-initializer | 변수의 초기값을 지정합니다: removals = e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0 |
| 665 | if | 조건에 따라 분기합니다: if (additions == 0 && removals == 0) |
| 666 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FineSelectionBlockedNotice( "FINE 검사 대상 변경 불가", "FINE MODE에서는 검사 대상 SHOT을 추가하거나 해제할 수 없습니다.\n\n" + "검사 대상을 직접 변경하려면 MODE를 SELECT SHOT 또는 SELECT LINE으로 변경해 주세요.") |
| 672 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryBlockFineSelectionChange"]
 N0["L652 if"]
 M -->|포함| N0
 N1["L659 if"]
 M -->|포함| N1
 N2["L665 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryChangeRoughRepresentative` · L675–707

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:675–707](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L675-L707)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:530–530](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L530-L530) | TryChangeRoughRepresentative | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 680 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 681 | point.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 684 | _inspectionPreview.SelectableShots.FirstOrDefault | resolved | Drilling.UI.Views.CSampleInspectionTarget? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.FirstOrDefault<Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, bool>) |
| 685 | PreviewTargetMatchesPoint | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.PreviewTargetMatchesPoint(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:899 |
| 690 | _inspectionPreview.Targets.FirstOrDefault | resolved | Drilling.UI.Views.CSampleInspectionTarget? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.FirstOrDefault<Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, bool>) |
| 692 | SamePreviewTarget | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.SamePreviewTarget(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CSampleInspectionTarget) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:905 |
| 698 | RoughReferenceConfirmation | resolved · 동적 구현 선택 가능 | bool System.Func<string, string, bool>.Invoke(string, string) |
| 703 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 705 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1198 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 677 | if | 조건에 따라 분기합니다: if (_inspectionMode != "ROUGH" &#124;&#124; e.Keys.Count != 1 &#124;&#124; e.Additive &#124;&#124; e.Toggle) |
| 678 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)) |
| 680 | local-declaration | 지역 변수를 선언합니다: var requestedPoint = _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)); |
| 680 | variable-initializer | 변수의 초기값을 지정합니다: requestedPoint = _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)) |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase) |
| 682 | if | 조건에 따라 분기합니다: if (requestedPoint is null) |
| 683 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)) |
| 684 | local-declaration | 지역 변수를 선언합니다: var candidate = _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)); |
| 684 | variable-initializer | 변수의 초기값을 지정합니다: candidate = _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)) |
| 685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PreviewTargetMatchesPoint(shot, requestedPoint) |
| 686 | if | 조건에 따라 분기합니다: if (candidate is null) |
| 687 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 689 | local-declaration | 지역 변수를 선언합니다: var headCellScope = RoughHeadCellScope.IsChecked == true; |
| 689 | variable-initializer | 변수의 초기값을 지정합니다: headCellScope = RoughHeadCellScope.IsChecked == true |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)) |
| 690 | local-declaration | 지역 변수를 선언합니다: var current = _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)); |
| 690 | variable-initializer | 변수의 초기값을 지정합니다: current = _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)) |
| 692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamePreviewTarget(current, candidate) |
| 692 | if | 조건에 따라 분기합니다: if (current is null &#124;&#124; SamePreviewTarget(current, candidate)) |
| 693 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 695 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00} {current.Sho |
| 695 | local-declaration | 지역 변수를 선언합니다: var message = headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00 |
| 695 | variable-initializer | 변수의 초기값을 지정합니다: message = headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00} {c |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoughReferenceConfirmation("ROUGH 기준 SHOT 변경", message) |
| 698 | if | 조건에 따라 분기합니다: if (!RoughReferenceConfirmation("ROUGH 기준 SHOT 변경", message)) |
| 699 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 701 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? "HEAD_CELL" : "HEAD" |
| 701 | local-declaration | 지역 변수를 선언합니다: var scope = headCellScope ? "HEAD_CELL" : "HEAD"; |
| 701 | variable-initializer | 변수의 초기값을 지정합니다: scope = headCellScope ? "HEAD_CELL" : "HEAD" |
| 702 | assignment | 값을 대상에 대입합니다: _roughRepresentativeOverrides[(scope, candidate.HeadNo, headCellScope ? candidate.CellNo : 0)] = candidate.ShotKey |
| 702 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? candidate.CellNo : 0 |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 704 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 706 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryChangeRoughRepresentative"]
 N0["L677 if"]
 M -->|포함| N0
 N1["L682 if"]
 M -->|포함| N1
 N2["L686 if"]
 M -->|포함| N2
 N3["L692 if"]
 M -->|포함| N3
 N4["L698 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMapMode_Click` · L709–709

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:709–709](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L709-L709)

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
| 709 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:720 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultDispersionMode_Click` · L710–710

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:710–710](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L710-L710)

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
| 710 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:720 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetMapMode_Click` · L711–711

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:711–711](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L711-L711)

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
| 711 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:728 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetDispersionMode_Click` · L712–712

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:712–712](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L712-L712)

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
| 712 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:728 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetCollapse_Click` · L713–713

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:713–713](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L713-L713)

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
| 713 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:736 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetExpand_Click` · L714–714

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:714–714](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L714-L714)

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
| 714 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:736 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultScatterAxisApply_Click` · L715–716

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:715–716](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L715-L716)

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
| 715 | ApplyScatterAxis | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScatterAxis( ResultScatter, ResultScatterMinInput, ResultScatterMaxInput, ResultScatterUnitInput) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetScatterAxisApply_Click` · L717–718

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:717–718](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L717-L718)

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
| 717 | ApplyScatterAxis | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScatterAxis( OffsetScatter, OffsetScatterMinInput, OffsetScatterMaxInput, OffsetScatterUnitInput) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetResultMode` · L720–726

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:720–726](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L720-L726)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L82-L82) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:709–709](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L709-L709) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:710–710](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L710-L710) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1089–1089](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1089-L1089) | SetResultMode | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 724 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:744 |
| 725 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1200 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 722 | if | 조건에 따라 분기합니다: if (_resultDispersion == dispersion) |
| 722 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 723 | assignment | 값을 대상에 대입합니다: _resultDispersion = dispersion |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetResultMode"]
 N0["L722 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOffsetMode` · L728–734

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:728–734](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L728-L734)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L151-L151) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L218-L218) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:711–711](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L711-L711) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:712–712](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L712-L712) | SetOffsetMode | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 732 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:744 |
| 733 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1198 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 730 | if | 조건에 따라 분기합니다: if (_offsetDispersion == dispersion) |
| 730 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 731 | assignment | 값을 대상에 대입합니다: _offsetDispersion = dispersion |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetOffsetMode"]
 N0["L730 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOffsetCollapsed` · L736–742

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:736–742](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L736-L742)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L150-L150) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L217-L217) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:713–713](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L713-L713) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:714–714](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L714-L714) | SetOffsetCollapsed | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 740 | UpdateOffsetCollapse | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:765 |
| 741 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1198 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 738 | if | 조건에 따라 분기합니다: if (_offsetCollapsed == collapsed) |
| 738 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 739 | assignment | 값을 대상에 대입합니다: _offsetCollapsed = collapsed |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateOffsetCollapse() |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 741 | if | 조건에 따라 분기합니다: if (!collapsed) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetOffsetCollapsed"]
 N0["L738 if"]
 M -->|포함| N0
 N1["L741 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateViewModes` · L744–763

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:744–763](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L744-L763)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:159–159](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L159-L159) | UpdateViewModes | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:724–724](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L724-L724) | UpdateViewModes | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:732–732](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L732-L732) | UpdateViewModes | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 747 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:795 |
| 761 | UpdateOffsetCollapse | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:765 |
| 762 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1504 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 746 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 746 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 748 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.Visibility = _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 748 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 749 | assignment | 값을 대상에 대입합니다: ResultScatter.Visibility = _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 749 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 750 | assignment | 값을 대상에 대입합니다: OffsetMapScrollViewer.Visibility = _offsetDispersion ? Visibility.Collapsed : Visibility.Visible |
| 750 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Collapsed : Visibility.Visible |
| 751 | assignment | 값을 대상에 대입합니다: OffsetScatter.Visibility = _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 751 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 752 | assignment | 값을 대상에 대입합니다: ResultMapMode.IsChecked = !_resultDispersion |
| 753 | assignment | 값을 대상에 대입합니다: ResultDispersionMode.IsChecked = _resultDispersion |
| 754 | assignment | 값을 대상에 대입합니다: OffsetMapMode.IsChecked = !_offsetDispersion |
| 755 | assignment | 값을 대상에 대입합니다: OffsetDispersionMode.IsChecked = _offsetDispersion |
| 756 | assignment | 값을 대상에 대입합니다: ResultMapHeaderInfo.Visibility = _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 756 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 757 | assignment | 값을 대상에 대입합니다: ResultScatterAxisPanel.Visibility = _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 757 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 758 | assignment | 값을 대상에 대입합니다: ResultSummaryText.Visibility = Visibility.Visible |
| 759 | assignment | 값을 대상에 대입합니다: OffsetSummaryText.Visibility = Visibility.Visible |
| 760 | assignment | 값을 대상에 대입합니다: OffsetScatterAxisPanel.Visibility = _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 760 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateOffsetCollapse() |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateViewModes"]
 N0["L746 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateOffsetCollapse` · L765–770

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:765–770](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L765-L770)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L135-L135) | UpdateOffsetCollapse | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:740–740](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L740-L740) | UpdateOffsetCollapse | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:761–761](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L761-L761) | UpdateOffsetCollapse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 768 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:795 |
| 769 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1504 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 767 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 767 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateOffsetCollapse"]
 N0["L767 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetScopedPoints` · L772–778

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:772–778](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L772-L778)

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
| 774 | GetBasisPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:780 |
| 776 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:807 |
| 777 | basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 777 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 777 | inspectionKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 774 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetBasisPoints() |
| 774 | local-declaration | 지역 변수를 선언합니다: var basisPoints = GetBasisPoints(); |
| 774 | variable-initializer | 변수의 초기값을 지정합니다: basisPoints = GetBasisPoints() |
| 775 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled) |
| 775 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 776 | local-declaration | 지역 변수를 선언합니다: var inspectionKeys = GetInspectionProjection().PointKeys; |
| 776 | variable-initializer | 변수의 초기값을 지정합니다: inspectionKeys = GetInspectionProjection().PointKeys |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray() |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => inspectionKeys.Contains(point.Key)) |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionKeys.Contains(point.Key) |
| 777 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetScopedPoints"]
 N0["L775 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetBasisPoints` · L780–791

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:780–791](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L780-L791)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:774–774](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L774-L774) | GetBasisPoints | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1206–1206](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1206-L1206) | GetBasisPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 783 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 787 | (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 788 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 789 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 782 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 782 | local-declaration | 지역 변수를 선언합니다: var key = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}"; |
| 782 | variable-initializer | 변수의 초기값을 지정합니다: key = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_basisPointSource, _snapshot.Points) |
| 783 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_basisPointSource, _snapshot.Points) && _basisPointCacheKey == key) |
| 784 | return | 호출자에게 값 또는 제어를 반환합니다: return _basisPointCache; |
| 785 | assignment | 값을 대상에 대입합니다: _basisPointSource = _snapshot.Points |
| 786 | assignment | 값을 대상에 대입합니다: _basisPointCacheKey = key |
| 787 | assignment | 값을 대상에 대입합니다: _basisPointCache = (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray() |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray() |
| 787 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.HeadNo == _selectedHead) |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 789 | conditional-expression | 조건에 따라 결과식을 선택합니다: _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 790 | return | 호출자에게 값 또는 제어를 반환합니다: return _basisPointCache; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetBasisPoints"]
 N0["L783 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsAllCellScope` · L793–793

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:793–793](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L793-L793)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1234–1234](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1234-L1234) | IsAllCellScope | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1530–1530](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1530-L1530) | IsAllCellScope | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateGlassCellPreviewVisibility` · L795–805

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:795–805](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L795-L805)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:747–747](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L747-L747) | UpdateGlassCellPreviewVisibility | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:768–768](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L768-L768) | UpdateGlassCellPreviewVisibility | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1236–1236](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1236-L1236) | UpdateGlassCellPreviewVisibility | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 801 | new GridLength | unresolved | None |
| 801 | new GridLength | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 797 | assignment | 값을 대상에 대입합니다: GlassCellPreviewHeaderPanel.Visibility = visible ? Visibility.Visible : Visibility.Collapsed |
| 797 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Visible : Visibility.Collapsed |
| 798 | assignment | 값을 대상에 대입합니다: GlassCellPreviewPanel.Visibility = visible ? Visibility.Visible : Visibility.Collapsed |
| 798 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Visible : Visibility.Collapsed |
| 799 | assignment | 값을 대상에 대입합니다: ResultHeaderPanel.Visibility = visible ? Visibility.Collapsed : Visibility.Visible |
| 799 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Collapsed : Visibility.Visible |
| 800 | assignment | 값을 대상에 대입합니다: ResultMapPanel.Visibility = visible ? Visibility.Collapsed : Visibility.Visible |
| 800 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Collapsed : Visibility.Visible |
| 801 | assignment | 값을 대상에 대입합니다: OffsetAreaColumn.Width = _offsetCollapsed ? new GridLength(58) : new GridLength(1, GridUnitType.Star) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(58) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(1, GridUnitType.Star) |
| 801 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? new GridLength(58) : new GridLength(1, GridUnitType.Star) |
| 802 | assignment | 값을 대상에 대입합니다: OffsetHeaderPanel.Visibility = _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 802 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 803 | assignment | 값을 대상에 대입합니다: OffsetMapPanel.Visibility = _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 803 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 804 | assignment | 값을 대상에 대입합니다: OffsetCollapsedRail.Visibility = _offsetCollapsed ? Visibility.Visible : Visibility.Collapsed |
| 804 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Visible : Visibility.Collapsed |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetInspectionProjection` · L807–865

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:807–865](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L807-L865)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:662–662](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L662-L662) | GetInspectionProjection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:776–776](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L776-L776) | GetInspectionProjection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1205–1205](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1205-L1205) | GetInspectionProjection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 811 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:916 |
| 812 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 815 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 816 | _inspectionProjectionSelection.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 821 | _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 821 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 822 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 822 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 824 | layoutPoints.Where(IsInspectionCandidate).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 824 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 829 | BuildPreviewPointIndex | resolved | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex Drilling.UI.Views.CManualInspectionSampleView.BuildPreviewPointIndex(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:867 |
| 830 | ResolvePreviewPointKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:879 |
| 831 | targetKeys.RemoveWhere | resolved | int System.Collections.Generic.HashSet<string>.RemoveWhere(System.Predicate<string>) |
| 831 | index.ByUiKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 834 | layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 834 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 834 | targetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 838 | ResolvePreviewPointKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:879 |
| 839 | layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 839 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 839 | targetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 840 | displayKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 847 | candidates.Where(point => _selected.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 847 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 847 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 850 | points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 850 | points.Where(point => !point.IsMasked).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 850 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 859 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 860 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 861 | new | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection.InspectionProjection(Drilling.UI.Views.CManualInspectionUiPoint[], System.Collections.Generic.HashSet<string>, System.Collections.Generic.HashSet<string>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:44 |
| 862 | points.Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 862 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 809 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 809 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 810 | local-declaration | 지역 변수를 선언합니다: var previewSensitive = _inspectionMode is "ROUGH" or "FINE"; |
| 810 | variable-initializer | 변수의 초기값을 지정합니다: previewSensitive = _inspectionMode is "ROUGH" or "FINE" |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 811 | local-declaration | 지역 변수를 선언합니다: var beam = SelectedBeamNo(); |
| 811 | variable-initializer | 변수의 초기값을 지정합니다: beam = SelectedBeamNo() |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionProjectionSource, _snapshot.Points) |
| 812 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_inspectionProjectionSource, _snapshot.Points) && _inspectionProjectionMode == _inspectionMode && _inspectionProjectionBeam == beam && (!previewSensitive &#124;&#124; ReferenceEquals(_inspectionProjectionPreview, _…) |
| 815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionProjectionPreview, _inspectionPreview) |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionProjectionSelection.SetEquals(_selected) |
| 818 | return | 호출자에게 값 또는 제어를 반환합니다: return _inspectionProjection; |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray() |
| 821 | local-declaration | 지역 변수를 선언합니다: var layoutPoints = _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray(); |
| 821 | variable-initializer | 변수의 초기값을 지정합니다: layoutPoints = _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray() |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignXmm) |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignYmm) |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(IsInspectionCandidate).ToArray() |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(IsInspectionCandidate) |
| 824 | local-declaration | 지역 변수를 선언합니다: var candidates = layoutPoints.Where(IsInspectionCandidate).ToArray(); |
| 824 | variable-initializer | 변수의 초기값을 지정합니다: candidates = layoutPoints.Where(IsInspectionCandidate).ToArray() |
| 825 | local-declaration | 지역 변수를 선언합니다: HashSet<string> targetKeys; |
| 826 | local-declaration | 지역 변수를 선언합니다: CManualInspectionUiPoint[] points; |
| 827 | if | 조건에 따라 분기합니다: if (_inspectionMode is "ROUGH" or "FINE") |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildPreviewPointIndex(layoutPoints) |
| 829 | local-declaration | 지역 변수를 선언합니다: var index = BuildPreviewPointIndex(layoutPoints); |
| 829 | variable-initializer | 변수의 초기값을 지정합니다: index = BuildPreviewPointIndex(layoutPoints) |
| 830 | assignment | 값을 대상에 대입합니다: targetKeys = ResolvePreviewPointKeys(_inspectionPreview.Targets, index, beam) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolvePreviewPointKeys(_inspectionPreview.Targets, index, beam) |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.RemoveWhere(key => index.ByUiKey.TryGetValue(key, out var point) && point.IsMasked) |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByUiKey.TryGetValue(key, out var point) |
| 832 | if | 조건에 따라 분기합니다: if (_inspectionMode == "ROUGH") |
| 834 | assignment | 값을 대상에 대입합니다: points = layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray() |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray() |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)) |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.Contains(point.Key) |
| 836 | else | 앞 조건이 거짓인 경로입니다: else |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index, beam) |
| 838 | local-declaration | 지역 변수를 선언합니다: var displayKeys = ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index, beam); |
| 838 | variable-initializer | 변수의 초기값을 지정합니다: displayKeys = ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index, beam) |
| 839 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.Contains(point.Key) |
| 839 | assignment | 값을 대상에 대입합니다: points = layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray() |
| 839 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray() |
| 839 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)) |
| 840 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayKeys.Contains(point.Key) |
| 843 | else | 앞 조건이 거짓인 경로입니다: else |
| 845 | assignment | 값을 대상에 대입합니다: points = _inspectionMode switch { "SELECT SHOT" or "SELECT LINE" => candidates.Where(point => _selected.Contains(point.Key)).ToArray(), _ => candidates } |
| 845 | switch-expression | 값별 결과식을 선택합니다: _inspectionMode switch { "SELECT SHOT" or "SELECT LINE" => candidates.Where(point => _selected.Contains(point.Key)).ToArray(), _ => candidates } |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => _selected.Contains(point.Key)).ToArray() |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => _selected.Contains(point.Key)) |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked).Select(point => point.Key) |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked) |
| 850 | assignment | 값을 대상에 대입합니다: targetKeys = points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 854 | assignment | 값을 대상에 대입합니다: _inspectionProjectionSource = _snapshot.Points |
| 855 | assignment | 값을 대상에 대입합니다: _inspectionProjectionPreview = _inspectionPreview |
| 856 | assignment | 값을 대상에 대입합니다: _inspectionProjectionMode = _inspectionMode |
| 857 | assignment | 값을 대상에 대입합니다: _inspectionProjectionBeam = beam |
| 858 | assignment | 값을 대상에 대입합니다: _inspectionProjectionSelection = selectionSensitive ? new HashSet<string>(_selected, StringComparer.Ordinal) : new HashSet<string>(StringComparer.Ordinal) |
| 858 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive ? new HashSet<string>(_selected, StringComparer.Ordinal) : new HashSet<string>(StringComparer.Ordinal) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(_selected, StringComparer.Ordinal) |
| 860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 861 | assignment | 값을 대상에 대입합니다: _inspectionProjection = new(points, points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase), targetKeys) |
| 861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points, points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase), targetKeys) |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 864 | return | 호출자에게 값 또는 제어를 반환합니다: return _inspectionProjection; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetInspectionProjection"]
 N0["L812 if"]
 M -->|포함| N0
 N1["L827 if"]
 M -->|포함| N1
 N2["L832 if"]
 N1 -->|포함| N2
 N3["L836 else"]
 N2 -->|포함| N3
 N4["L843 else"]
 N1 -->|포함| N4
 N5["L845 switch-expression"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildPreviewPointIndex` · L867–877

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:867–877](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L867-L877)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:829–829](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L829-L829) | BuildPreviewPointIndex | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 869 | points.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 870 | available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 870 | available .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 873 | available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint[]> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, string, Drilling.UI.Views.CManualInspectionUiPoint[]>(System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, string>, System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CManualInspectionUiPoint[]>, System.Collections.Generic.IEqualityComparer<string>?) |
| 873 | available .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 874 | PlanShotKey | resolved | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:908 |
| 875 | group.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 876 | new | resolved | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex.PreviewPointIndex(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint[]>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:49 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToArray() |
| 869 | local-declaration | 지역 변수를 선언합니다: var available = points.ToArray(); |
| 869 | variable-initializer | 변수의 초기값을 지정합니다: available = points.ToArray() |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 870 | local-declaration | 지역 변수를 선언합니다: var byUiKey = available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(point => point.Key, StringComparer.OrdinalIgnoreCase); |
| 870 | variable-initializer | 변수의 초기값을 지정합니다: byUiKey = available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 873 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) |
| 873 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary(group => group.Key, group => group.ToArray(), StringComparer.OrdinalIgnoreCase) |
| 873 | local-declaration | 지역 변수를 선언합니다: var byPlanKey = available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary(group => group.Key, group => group.ToArray(), StringComparer.OrdinalIgnoreCase); |
| 873 | variable-initializer | 변수의 초기값을 지정합니다: byPlanKey = available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary(group => group.Key, group => group.ToArray(), StringComparer.OrdinalIgnoreCase) |
| 874 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PlanShotKey(point.CellNo, point.ShotNo) |
| 875 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToArray() |
| 876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(byUiKey, byPlanKey) |
| 876 | return | 호출자에게 값 또는 제어를 반환합니다: return new(byUiKey, byPlanKey); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolvePreviewPointKeys` · L879–897

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:879–897](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L879-L897)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:830–830](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L830-L830) | ResolvePreviewPointKeys | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:838–838](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L838-L838) | ResolvePreviewPointKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 884 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 887 | index.ByUiKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 888 | index.ByPlanKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint[]>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint[]) |
| 890 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 891 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 892 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 894 | result.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 884 | local-declaration | 지역 변수를 선언합니다: var result = new HashSet<string>(StringComparer.OrdinalIgnoreCase); |
| 884 | variable-initializer | 변수의 초기값을 지정합니다: result = new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 885 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in targets) |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByUiKey.TryGetValue(target.ShotKey, out var exact) |
| 888 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByPlanKey.TryGetValue(target.ShotKey, out var physicalMatches) |
| 889 | local-declaration | 지역 변수를 선언합니다: var matched = exact ?? physicalMatches? .FirstOrDefault(point => point.BeamNo == beamNo) ?? physicalMatches?.FirstOrDefault(point => point.BeamNo == 11) ?? physicalMatches?.FirstOrDefault(); |
| 889 | variable-initializer | 변수의 초기값을 지정합니다: matched = exact ?? physicalMatches? .FirstOrDefault(point => point.BeamNo == beamNo) ?? physicalMatches?.FirstOrDefault(point => point.BeamNo == 11) ?? physicalMatches?.FirstOrDefault() |
| 890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault(point => point.BeamNo == beamNo) |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault(point => point.BeamNo == 11) |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault() |
| 893 | if | 조건에 따라 분기합니다: if (matched is not null) |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Add(matched.Key) |
| 896 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolvePreviewPointKeys"]
 N0["L885 foreach"]
 M -->|포함| N0
 N1["L893 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PreviewTargetMatchesPoint` · L899–903

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:899–903](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L899-L903)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:685–685](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L685-L685) | PreviewTargetMatchesPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 902 | point.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 903 | target.ShotKey.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 903 | PlanShotKey | resolved | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:908 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.Key.Equals(target.ShotKey, StringComparison.OrdinalIgnoreCase) |
| 903 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ShotKey.Equals(PlanShotKey(point.CellNo, point.ShotNo), StringComparison.OrdinalIgnoreCase) |
| 903 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PlanShotKey(point.CellNo, point.ShotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SamePreviewTarget` · L905–906

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:905–906](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L905-L906)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:692–692](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L692-L692) | SamePreviewTarget | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 906 | left.ShotKey.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: left.ShotKey.Equals(right.ShotKey, StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PlanShotKey` · L908–909

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:908–909](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L908-L909)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:874–874](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L874-L874) | PlanShotKey | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:903–903](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L903-L903) | PlanShotKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 909 | Math.Max | resolved | int System.Math.Max(int, int) |
| 909 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, cellNo) |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedFineLineCount` · L911–914

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:911–914](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L911-L914)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:947–947](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L947-L947) | SelectedFineLineCount | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:995–995](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L995-L995) | SelectedFineLineCount | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190–1190](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1190-L1190) | SelectedFineLineCount | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 911 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine7.IsChecked == true ? 7 : FineLine5.IsChecked == true ? 5 : FineLine3.IsChecked == true ? 3 : 1 |
| 912 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine5.IsChecked == true ? 5 : FineLine3.IsChecked == true ? 3 : 1 |
| 913 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine3.IsChecked == true ? 3 : 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedBeamNo` · L916–916

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:916–916](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L916-L916)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:811–811](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L811-L811) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:949–949](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L949-L949) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:997–997](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L997-L997) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1169–1169](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1169-L1169) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1195–1195](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1195-L1195) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1436–1436](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1436-L1436) | SelectedBeamNo | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 916 | conditional-expression | 조건에 따라 결과식을 선택합니다: BeamSelector.SelectedItem is int beam ? beam : 11 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedInspectionMethod` · L917–922

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:917–922](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L917-L922)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:948–948](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L948-L948) | SelectedInspectionMethod | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:996–996](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L996-L996) | SelectedInspectionMethod | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1195–1195](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1195-L1195) | SelectedInspectionMethod | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 917 | switch-expression | 값별 결과식을 선택합니다: _inspectionMode switch { "ROUGH" or "SELECT SHOT" => "PtoP", "SELECT LINE" => "FLYING", _ => FlyingMethod.IsChecked == true ? "FLYING" : "PtoP" } |
| 921 | conditional-expression | 조건에 따라 결과식을 선택합니다: FlyingMethod.IsChecked == true ? "FLYING" : "PtoP" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectedInspectionMethod"]
 N0["L917 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsInspectionCandidate` · L923–924

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:923–924](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L923-L924)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:575–575](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L575-L575) | IsInspectionCandidate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 924 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 924 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignXmm) |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignYmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshInspectionPreview` · L926–972

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:926–972](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L926-L972)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1203–1203](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1203-L1203) | RefreshInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 932 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |
| 933 | InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1178 |
| 937 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:974 |
| 942 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<object?>) |
| 945 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 945 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 947 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:911 |
| 948 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:917 |
| 949 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:916 |
| 950 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 951 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 951 | selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Select<Drilling.UI.Views.CSampleInspectionShot, string>(System.Func<Drilling.UI.Views.CSampleInspectionShot, string>) |
| 951 | selectedShots .OrderBy(shot => shot.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ThenBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |
| 951 | selectedShots .OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.OrderBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |
| 954 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 955 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 963 | provider.BuildSampleInspectionPreview | resolved · 동적 구현 선택 가능 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:118 |
| 967 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 928 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 928 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 929 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 929 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 930 | if | 조건에 따라 분기합니다: if (provider is null) |
| 932 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty("INSPECTION 계산기를 찾을 수 없습니다.") |
| 932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("INSPECTION 계산기를 찾을 수 없습니다.") |
| 933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateInspectionPreviewCache() |
| 934 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 937 | local-declaration | 지역 변수를 선언합니다: var request = BuildInspectionPreviewRequest(); |
| 937 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildInspectionPreviewRequest() |
| 938 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 938 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 939 | local-declaration | 지역 변수를 선언합니다: var selectedShots = request.SelectedShots; |
| 939 | variable-initializer | 변수의 초기값을 지정합니다: selectedShots = request.SelectedShots |
| 940 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? "HEAD_CELL" : "HEAD" |
| 940 | local-declaration | 지역 변수를 선언합니다: var scope = request.UseHeadCellScope ? "HEAD_CELL" : "HEAD"; |
| 940 | variable-initializer | 변수의 초기값을 지정합니다: scope = request.UseHeadCellScope ? "HEAD_CELL" : "HEAD" |
| 941 | local-declaration | 지역 변수를 선언합니다: var representativeKeys = request.RoughRepresentativeShotKeys; |
| 941 | variable-initializer | 변수의 초기값을 지정합니다: representativeKeys = request.RoughRepresentativeShotKeys |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeKeys), selecti… |
| 942 | local-declaration | 지역 변수를 선언합니다: var requestSignature = string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeK |
| 942 | variable-initializer | 변수의 초기값을 지정합니다: requestSignature = string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeKeys) |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", _inspectionHeads.Order()) |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 947 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", representativeKeys) |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo) |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}")) |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}") |
| 951 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive ? string.Join(",", selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}")) : "" |
| 954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionPreviewCacheProvider, provider) |
| 954 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_inspectionPreviewCacheProvider, provider) && ReferenceEquals(_inspectionPreviewCacheSource, _snapshot.Points) && _inspectionPreviewRequestSignature == requestSignature) |
| 955 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionPreviewCacheSource, _snapshot.Points) |
| 958 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 961 | try | 예외 처리 범위입니다: try |
| 963 | assignment | 값을 대상에 대입합니다: _inspectionPreview = provider.BuildSampleInspectionPreview(request) |
| 963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.BuildSampleInspectionPreview(request) |
| 965 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 967 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty($"INSPECTION 대상을 계산할 수 없습니다. {error.Message}") |
| 967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty($"INSPECTION 대상을 계산할 수 없습니다. {error.Message}") |
| 969 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheProvider = provider |
| 970 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheSource = _snapshot.Points |
| 971 | assignment | 값을 대상에 대입합니다: _inspectionPreviewRequestSignature = requestSignature |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshInspectionPreview"]
 N0["L928 if"]
 M -->|포함| N0
 N1["L930 if"]
 M -->|포함| N1
 N2["L954 if"]
 M -->|포함| N2
 N3["L961 try"]
 M -->|포함| N3
 N4["L965 catch"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildInspectionPreviewRequest` · L974–1002

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:974–1002](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L974-L1002)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreviewRequest |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:937–937](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L937-L937) | BuildInspectionPreviewRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1012–1012](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1012-L1012) | BuildInspectionPreviewRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1163–1163](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1163-L1163) | BuildInspectionPreviewRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 979 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToArray | resolved | Drilling.UI.Views.CSampleInspectionShot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ToArray<Drilling.UI.Views.CSampleInspectionShot>() |
| 979 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Distinct<Drilling.UI.Views.CSampleInspectionShot>() |
| 979 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>) |
| 979 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 980 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 981 | new CSampleInspectionShot | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:18 |
| 986 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 986 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.Order<string>(System.Collections.Generic.IComparer<string>?) |
| 986 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>.Select<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, string>(System.Func<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, string>) |
| 986 | _roughRepresentativeOverrides .Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>.Where<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>(System.Func<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, bool>) |
| 987 | _inspectionHeads.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 991 | new | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest.CSampleInspectionPreviewRequest(string, System.Collections.Generic.IReadOnlyCollection<int>, bool, int, string, int, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleInspectionShot>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:73 |
| 993 | _inspectionHeads.Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 993 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 995 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:911 |
| 996 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:917 |
| 997 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:916 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 977 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 977 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 978 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToArray() : [] |
| 978 | local-declaration | 지역 변수를 선언합니다: var selectedShots = selectionSensitive ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() . |
| 978 | variable-initializer | 변수의 초기값을 지정합니다: selectedShots = selectionSensitive ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToAr |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToArray() |
| 980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleInspectionShot(point.CellNo, point.ShotNo) |
| 985 | conditional-expression | 조건에 따라 결과식을 선택합니다: RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD" |
| 985 | local-declaration | 지역 변수를 선언합니다: var scope = RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD"; |
| 985 | variable-initializer | 변수의 초기값을 지정합니다: scope = RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD" |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray() |
| 986 | local-declaration | 지역 변수를 선언합니다: var representativeKeys = _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 986 | variable-initializer | 변수의 초기값을 지정합니다: representativeKeys = _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray() |
| 987 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Contains(item.Key.HeadNo) |
| 991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( _inspectionMode, _inspectionHeads.Order().ToArray(), RoughHeadCellScope.IsChecked == true, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), selectedShots) { RoughRepresentativeShotKeys = repres… |
| 991 | return | 호출자에게 값 또는 제어를 반환합니다: return new( _inspectionMode, _inspectionHeads.Order().ToArray(), RoughHeadCellScope.IsChecked == true, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), selectedShots) { RoughRepresentativeShotKeys = represent |
| 993 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().ToArray() |
| 993 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 995 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 996 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1000 | assignment | 값을 대상에 대입합니다: RoughRepresentativeShotKeys = representativeKeys |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewStartButton_Click` · L1004–1034

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1004–1034](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1004-L1034)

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
| 1012 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:974 |
| 1014 | OpenReviewViewerAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenReviewViewerAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1121 |
| 1015 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1016 | provider.StartSampleReviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.StartSampleReviewAsync(Drilling.UI.Views.CSampleInspectionPreviewRequest, string, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:129 |
| 1017 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1019 | CRecipeConfirmDialog.ShowCompletion | candidate | OverloadResolutionFailure |
| 1021 | Window.GetWindow | unresolved | None |
| 1022 | .Close | unresolved | None |
| 1023 | OpenSampleResult | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1056 |
| 1028 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1006 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 1006 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 1007 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode &#124;&#124; _sampleStartClickInProgress &#124;&#124; _sampleResultPending &#124;&#124; provider is null &#124;&#124; provider.IsSampleReviewActive) |
| 1008 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1009 | assignment | 값을 대상에 대입합니다: _sampleStartClickInProgress = true |
| 1010 | try | 예외 처리 범위입니다: try |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 1012 | local-declaration | 지역 변수를 선언합니다: var request = BuildInspectionPreviewRequest(); |
| 1012 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildInspectionPreviewRequest() |
| 1013 | assignment | 값을 대상에 대입합니다: var (recipeId, runId) = (_snapshot.RecipeId, _snapshot.RunId) |
| 1014 | await | 비동기 완료를 기다립니다: await OpenReviewViewerAsync() |
| 1014 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenReviewViewerAsync() |
| 1015 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 1015 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider)) |
| 1015 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1016 | await | 비동기 완료를 기다립니다: await provider.StartSampleReviewAsync(request, recipeId, runId) |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.StartSampleReviewAsync(request, recipeId, runId) |
| 1016 | local-declaration | 지역 변수를 선언합니다: var path = await provider.StartSampleReviewAsync(request, recipeId, runId); |
| 1016 | variable-initializer | 변수의 초기값을 지정합니다: path = await provider.StartSampleReviewAsync(request, recipeId, runId) |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 1017 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(path) && IsLoaded) |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowCompletion("검사 완료", "검사가 완료되었습니다.\n검사 방식에 따라 범위에 포함되는 SHOT들의 OFFSET 계산을 진행합니다.", _reviewViewerWindow is { IsLoaded: true } viewer ? viewer : Window.GetWindow(this)) |
| 1021 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1021 | conditional-expression | 조건에 따라 결과식을 선택합니다: _reviewViewerWindow is { IsLoaded: true } viewer ? viewer : Window.GetWindow(this) |
| 1022 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Close() |
| 1023 | await | 비동기 완료를 기다립니다: await OpenSampleResult(path, recipeId, runId) |
| 1023 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(path, recipeId, runId) |
| 1026 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("SAMPLE 검사 확인", error.Message) |
| 1030 | finally | 종료 정리 구간입니다: finally |
| 1032 | assignment | 값을 대상에 대입합니다: _sampleStartClickInProgress = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReviewStartButton_Click"]
 N0["L1007 if"]
 M -->|포함| N0
 N1["L1010 try"]
 M -->|포함| N1
 N2["L1015 if"]
 N1 -->|포함| N2
 N3["L1017 if"]
 N1 -->|포함| N3
 N4["L1026 catch"]
 N1 -->|포함| N4
 N5["L1030 finally"]
 N1 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewStopButton_Click` · L1036–1041

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1036–1041](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1036-L1041)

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
| 1039 | provider.StopSampleReview | resolved · 동적 구현 선택 가능 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.StopSampleReview() · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:130 |
| 1040 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1038 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is not { CanStopSampleReview: true } provider) |
| 1038 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1039 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.StopSampleReview() |
| 1039 | try | 예외 처리 범위입니다: try |
| 1040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("SAMPLE 검사 중지 확인", error.Message) |
| 1040 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReviewStopButton_Click"]
 N0["L1038 if"]
 M -->|포함| N0
 N1["L1039 try"]
 M -->|포함| N1
 N2["L1040 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleResultFile_Click` · L1043–1049

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1043–1049](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1043-L1049)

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
| 1046 | new OpenFileDialog | unresolved | None |
| 1047 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 1048 | dialog.ShowDialog | unresolved | None |
| 1048 | Window.GetWindow | unresolved | None |
| 1048 | OpenSampleResult | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1045 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; _sampleStartClickInProgress &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { } provider) |
| 1045 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1046 | assignment | 값을 대상에 대입합니다: Filter = "Review Result (*.csv)&#124;*.csv" |
| 1046 | assignment | 값을 대상에 대입합니다: CheckFileExists = true |
| 1046 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true } |
| 1046 | local-declaration | 지역 변수를 선언합니다: var dialog = new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true }; |
| 1046 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true } |
| 1047 | assignment | 값을 대상에 대입합니다: dialog.InitialDirectory = provider.SampleResultDirectory |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(provider.SampleResultDirectory) |
| 1047 | if | 조건에 따라 분기합니다: if (Directory.Exists(provider.SampleResultDirectory)) |
| 1048 | await | 비동기 완료를 기다립니다: await OpenSampleResult(dialog.FileName, _snapshot.RecipeId, _snapshot.RunId) |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog(Window.GetWindow(this)) |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(dialog.FileName, _snapshot.RecipeId, _snapshot.RunId) |
| 1048 | if | 조건에 따라 분기합니다: if (dialog.ShowDialog(Window.GetWindow(this)) == true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleResultFile_Click"]
 N0["L1045 if"]
 M -->|포함| N0
 N1["L1047 if"]
 M -->|포함| N1
 N2["L1048 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleLastResult_Click` · L1051–1054

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1051–1054](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1051-L1054)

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
| 1053 | OpenSampleResult | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1056 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1053 | await | 비동기 완료를 기다립니다: await OpenSampleResult(null, _snapshot.RecipeId, _snapshot.RunId) |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(null, _snapshot.RecipeId, _snapshot.RunId) |
| 1053 | if | 조건에 따라 분기합니다: if (!_sampleStartClickInProgress) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleLastResult_Click"]
 N0["L1053 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenSampleResult` · L1056–1077

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1056–1077](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1056-L1077)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1023–1023](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1023-L1023) | OpenSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1053–1053](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1053-L1053) | OpenSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1063 | provider.OpenSampleResultAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:131 |
| 1065 | ShowLoadedSampleResult | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ShowLoadedSampleResult(Drilling.UI.Views.CSampleReviewResultFrame) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1079 |
| 1069 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1076 | EnsureSampleOffsetPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.EnsureSampleOffsetPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:45 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1058 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { } provider) |
| 1058 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1059 | assignment | 값을 대상에 대입합니다: _sampleResultPending = true |
| 1060 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = false |
| 1061 | try | 예외 처리 범위입니다: try |
| 1063 | await | 비동기 완료를 기다립니다: await provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1063 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1063 | local-declaration | 지역 변수를 선언합니다: var frame = await provider.OpenSampleResultAsync(path, recipeId, runId); |
| 1063 | variable-initializer | 변수의 초기값을 지정합니다: frame = await provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1064 | if | 조건에 따라 분기합니다: if (IsLoaded && recipeId == _snapshot.RecipeId && runId == _snapshot.RunId) |
| 1065 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowLoadedSampleResult(frame) |
| 1067 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1069 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("검사 결과 열기 실패", error.Message) |
| 1071 | finally | 종료 정리 구간입니다: finally |
| 1073 | assignment | 값을 대상에 대입합니다: _sampleResultPending = false |
| 1074 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = true |
| 1076 | await | 비동기 완료를 기다립니다: await EnsureSampleOffsetPreviewAsync() |
| 1076 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureSampleOffsetPreviewAsync() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenSampleResult"]
 N0["L1058 if"]
 M -->|포함| N0
 N1["L1061 try"]
 M -->|포함| N1
 N2["L1064 if"]
 N1 -->|포함| N2
 N3["L1067 catch"]
 N1 -->|포함| N3
 N4["L1071 finally"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowLoadedSampleResult` · L1079–1096

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1079–1096](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1079-L1096)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065–1065](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1065-L1065) | ShowLoadedSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1081 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 1083 | ResetResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:384 |
| 1087 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 1089 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:720 |
| 1092 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:238 |
| 1093 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1172 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 1082 | assignment | 값을 대상에 대입합니다: _loadedSampleResult = frame |
| 1083 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetResultEditViewFilters() |
| 1083 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 1084 | assignment | 값을 대상에 대입합니다: _sampleCopyReference = null |
| 1085 | assignment | 값을 대상에 대입합니다: _viewBasis = "CELL" |
| 1086 | assignment | 값을 대상에 대입합니다: _selectedCell = 0 |
| 1087 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 1088 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 1089 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(false) |
| 1090 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 1092 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 1093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 1095 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.SelectedItem = ResultEditMode |
| 1095 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowLoadedSampleResult"]
 N0["L1083 if"]
 M -->|포함| N0
 N1["L1090 if"]
 M -->|포함| N1
 N2["L1095 else"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SamplePointId` · L1098–1099

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1098–1099](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1098-L1099)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L236-L236) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L249-L249) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L49-L49) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L58-L58) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L101-L101) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L111-L111) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L120-L120) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L158-L158) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L187-L187) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1114–1114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1114-L1114) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1117–1117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1117-L1117) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1166–1166](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1166-L1166) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1375–1375](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1375-L1375) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1400–1400](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1400-L1400) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1410–1410](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1410-L1410) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1441–1441](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1441-L1441) | SamplePointId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1099 | new | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:30 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1099 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo, point.ShotNo, point.HeadNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentLoadedSampleResult` · L1101–1102

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101–1102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1101-L1102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L20-L20) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L50-L50) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L78-L78) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L135-L135) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L148-L148) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L168-L168) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L179-L179) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L211-L211) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L32-L32) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L56-L56) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L87-L87) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L122-L122) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L193-L193) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L206-L206) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L215-L215) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:223–223](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L223-L223) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1106–1106](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1106-L1106) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1111–1111](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1111-L1111) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1114–1114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1114-L1114) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1117–1117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1117-L1117) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1164–1164](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1164-L1164) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1368–1368](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1368-L1368) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1419–1419](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1419-L1419) | CurrentLoadedSampleResult | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1101 | conditional-expression | 조건에 따라 결과식을 선택합니다: _loadedSampleResult is { } frame && frame.RecipeId == _snapshot.RecipeId && frame.RunId == _snapshot.RunId ? frame : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentLiveSampleResult` · L1104–1109

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1104–1109](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1104-L1109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleResult() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L30-L30) | CurrentLiveSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L49-L49) | CurrentLiveSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L73-L73) | CurrentLiveSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1111–1111](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1111-L1111) | CurrentLiveSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1217–1217](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1217-L1217) | CurrentLiveSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1106 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1106 | local-declaration | 지역 변수를 선언합니다: var saved = CurrentLoadedSampleResult(); |
| 1106 | variable-initializer | 변수의 초기값을 지정합니다: saved = CurrentLoadedSampleResult() |
| 1107 | conditional-expression | 조건에 따라 결과식을 선택합니다: _sampleResultPending && saved is not null && InspectionPreviewProvider?.SampleResultMotion?.DisplayResult is { } live && live.RecipeId == saved.RecipeId && live.RunId == saved.RunId && live.FilePath == saved.FilePath ? live : null |
| 1107 | return | 호출자에게 값 또는 제어를 반환합니다: return _sampleResultPending && saved is not null && InspectionPreviewProvider?.SampleResultMotion?.DisplayResult is { } live && live.RecipeId == saved.RecipeId && live.RunId == saved.RunId && live.FilePath == saved.FilePath ? live |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentDisplayedSampleResult` · L1111–1111

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1111–1111](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1111-L1111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentDisplayedSampleResult() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1397–1397](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1397-L1397) | CurrentDisplayedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1408–1408](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1408-L1408) | CurrentDisplayedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1429–1429](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1429-L1429) | CurrentDisplayedSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1111 | CurrentLiveSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1104 |
| 1111 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLiveSampleResult() |
| 1111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsLoadedResultShot` · L1113–1114

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1113–1114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1113-L1114)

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
| 1114 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101 |
| 1114 | .Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 1114 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1098 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.ContainsKey(SamplePointId(point)) |
| 1114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsDirectlyInspectedResultShot` · L1116–1117

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1116–1117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1116-L1117)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L38-L38) | IsDirectlyInspectedResultShot | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L65-L65) | IsDirectlyInspectedResultShot | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L90-L90) | IsDirectlyInspectedResultShot | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L93-L93) | IsDirectlyInspectedResultShot | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L100-L100) | IsDirectlyInspectedResultShot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1117 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101 |
| 1117 | .Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1117 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1098 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.GetValueOrDefault(SamplePointId(point)) |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewViewerButton_Click` · L1119–1119

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1119–1119](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1119-L1119)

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
| 1119 | OpenReviewViewerAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenReviewViewerAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1121 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1119 | await | 비동기 완료를 기다립니다: await OpenReviewViewerAsync() |
| 1119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenReviewViewerAsync() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenReviewViewerAsync` · L1121–1159

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1121–1159](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1121-L1159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenReviewViewerAsync() |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1014–1014](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1014-L1014) | OpenReviewViewerAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1119–1119](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1119-L1119) | OpenReviewViewerAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1126 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1132 | provider.PrepareSampleInspectionPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:117 |
| 1133 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1134 | BuildReviewViewerRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1161 |
| 1137 | _reviewViewerWindow.UpdateRequest | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.UpdateRequest(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:65 |
| 1140 | _reviewViewerWindow.Activate | unresolved | None |
| 1144 | new CManualInspectionReviewViewerWindow | resolved | Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CManualInspectionReviewViewerWindow(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:30 |
| 1146 | Window.GetWindow | unresolved | None |
| 1151 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1153 | viewer.Show | unresolved | None |
| 1157 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1123 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 1123 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 1124 | if | 조건에 따라 분기합니다: if (provider is null) |
| 1126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("REVIEW VIEWER", "INSPECTION 도면을 준비할 수 없습니다.") |
| 1127 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1130 | try | 예외 처리 범위입니다: try |
| 1132 | await | 비동기 완료를 기다립니다: await provider.PrepareSampleInspectionPreviewAsync() |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.PrepareSampleInspectionPreviewAsync() |
| 1133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(InspectionPreviewProvider, provider) |
| 1133 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !ReferenceEquals(InspectionPreviewProvider, provider)) |
| 1133 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildReviewViewerRequest() |
| 1134 | local-declaration | 지역 변수를 선언합니다: var request = BuildReviewViewerRequest(); |
| 1134 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildReviewViewerRequest() |
| 1135 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow is { IsLoaded: true }) |
| 1137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewViewerWindow.UpdateRequest(request, _selectedCell) |
| 1138 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow.WindowState == WindowState.Minimized) |
| 1139 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow.WindowState = WindowState.Normal |
| 1140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewViewerWindow.Activate() |
| 1141 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) } |
| 1144 | local-declaration | 지역 변수를 선언합니다: var viewer = new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) }; |
| 1144 | variable-initializer | 변수의 초기값을 지정합니다: viewer = new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) } |
| 1146 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 1146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1148 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = viewer |
| 1149 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: viewer.Closed += (_, _) => { if (ReferenceEquals(_reviewViewerWindow, viewer)) _reviewViewerWindow = null; } |
| 1151 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = null |
| 1151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_reviewViewerWindow, viewer) |
| 1151 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_reviewViewerWindow, viewer)) |
| 1153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewer.Show() |
| 1155 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("REVIEW VIEWER", $"Viewer를 열 수 없습니다.\n{error.Message}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenReviewViewerAsync"]
 N0["L1124 if"]
 M -->|포함| N0
 N1["L1130 try"]
 M -->|포함| N1
 N2["L1133 if"]
 N1 -->|포함| N2
 N3["L1135 if"]
 N1 -->|포함| N3
 N4["L1138 if"]
 N3 -->|포함| N4
 N5["L1151 if"]
 N1 -->|포함| N5
 N6["L1155 catch"]
 N1 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildReviewViewerRequest` · L1161–1170

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1161–1170](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1161-L1170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreviewRequest |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1134–1134](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1134-L1134) | BuildReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1175–1175](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1175-L1175) | BuildReviewViewerRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1163 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:974 |
| 1164 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101 |
| 1165 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray | resolved | Drilling.UI.Views.CSampleInspectionShot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ToArray<Drilling.UI.Views.CSampleInspectionShot>() |
| 1165 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Distinct<Drilling.UI.Views.CSampleInspectionShot>() |
| 1165 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>) |
| 1165 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderByDescending<Drilling.UI.Views.CManualInspectionUiPoint, bool>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1165 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1166 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1166 | frame.Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 1166 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1098 |
| 1168 | new CSampleInspectionShot | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:18 |
| 1169 | new | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest.CSampleInspectionPreviewRequest(string, System.Collections.Generic.IReadOnlyCollection<int>, bool, int, string, int, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleInspectionShot>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:73 |
| 1169 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:916 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 1163 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode) |
| 1163 | return | 호출자에게 값 또는 제어를 반환합니다: return BuildInspectionPreviewRequest(); |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1164 | local-declaration | 지역 변수를 선언합니다: var frame = CurrentLoadedSampleResult(); |
| 1164 | variable-initializer | 변수의 초기값을 지정합니다: frame = CurrentLoadedSampleResult() |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1165 | conditional-expression | 조건에 따라 결과식을 선택합니다: frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) . |
| 1165 | local-declaration | 지역 변수를 선언합니다: var points = frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == |
| 1165 | variable-initializer | 변수의 초기값을 지정합니다: points = frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _fo |
| 1166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.ContainsKey(SamplePointId(point)) |
| 1166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleInspectionShot(point.CellNo, point.ShotNo) |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ResultEditMode, [], false, 1, "PtoP", frame?.BeamNo ?? SelectedBeamNo(), points) |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1169 | return | 호출자에게 값 또는 제어를 반환합니다: return new(ResultEditMode, [], false, 1, "PtoP", frame?.BeamNo ?? SelectedBeamNo(), points); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildReviewViewerRequest"]
 N0["L1163 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshOpenReviewViewerRequest` · L1172–1176

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1172–1176](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1172-L1176)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L381-L381) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:426–426](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L426-L426) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:549–549](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L549-L549) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1093–1093](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1093-L1093) | RefreshOpenReviewViewerRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1175 | viewer.UpdateRequest | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.UpdateRequest(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:65 |
| 1175 | BuildReviewViewerRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1161 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1174 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow is { IsLoaded: true } viewer) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewer.UpdateRequest(BuildReviewViewerRequest(), _selectedCell) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildReviewViewerRequest() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshOpenReviewViewerRequest"]
 N0["L1174 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InvalidateInspectionPreviewCache` · L1178–1183

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1178–1183](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1178-L1183)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L148-L148) | view.InvalidateInspectionPreviewCache | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L191-L191) | InvalidateInspectionPreviewCache | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:933–933](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L933-L933) | InvalidateInspectionPreviewCache | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1180 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheProvider = null |
| 1181 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheSource = null |
| 1182 | assignment | 값을 대상에 대입합니다: _inspectionPreviewRequestSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionConditionSummary` · L1185–1196

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1185–1196](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1185-L1196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1240–1240](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1240-L1240) | InspectionConditionSummary | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1341–1341](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1341-L1341) | InspectionConditionSummary | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1189 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1189 | _inspectionHeads.Order().Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 1189 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 1190 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:911 |
| 1195 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:917 |
| 1195 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:916 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1187 | local-declaration | 지역 변수를 선언합니다: var option = _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL"  |
| 1187 | switch-expression | 값별 결과식을 선택합니다: _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "HEAD")}",  |
| 1187 | variable-initializer | 변수의 초기값을 지정합니다: option = _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "H |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")) |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().Select(head => $"H{head:00}") |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 1189 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")) |
| 1189 | conditional-expression | 조건에 따라 결과식을 선택합니다: RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "HEAD" |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 1195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 1195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1195 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{_inspectionMode} · {option} · {SelectedInspectionMethod()} · Beam{SelectedBeamNo()}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionConditionSummary"]
 N0["L1187 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMaps` · L1198–1198

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1198–1198](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1198-L1198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L99-L99) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L140-L140) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L160-L160) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L125-L125) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:241–241](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L241-L241) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:304–304](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L304-L304) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:324–324](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L324-L324) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:487–487](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L487-L487) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:500–500](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L500-L500) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:548–548](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L548-L548) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:568–568](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L568-L568) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:705–705](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L705-L705) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:733–733](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L733-L733) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:741–741](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L741-L741) | RefreshMaps | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1198 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1200 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMapsCore` · L1200–1383

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1200–1383](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1200-L1383)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L212-L212) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L228-L228) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L380-L380) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:554–554](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L554-L554) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:725–725](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L725-L725) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1198–1198](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1198-L1198) | RefreshMapsCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1203 | RefreshInspectionPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:926 |
| 1205 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:807 |
| 1206 | GetBasisPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:780 |
| 1207 | CurrentSampleOffsetWritePreview | resolved | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:26 |
| 1208 | OverlaySampleOffsetWritePreview | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetWritePreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CSampleOffsetApplyPreview) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:233 |
| 1215 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:23 |
| 1216 | CurrentLiveSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:29 |
| 1217 | CurrentLiveSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1104 |
| 1217 | SavedSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.SavedSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:18 |
| 1218 | OverlaySampleReviewResults | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleReviewResults(Drilling.UI.Views.CManualInspectionUiPoint[]) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1426 |
| 1219 | FilterEditedResultPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[]) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1394 |
| 1220 | GetResultPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1465 |
| 1222 | OverlaySampleOffsetPreview | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetPreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:246 |
| 1224 | FilterEditedResultLevel | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultLevel(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiSnapshot, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1405 |
| 1228 | AddEditedFineLineMasks | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.AddEditedFineLineMasks(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiPoint[]) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1415 |
| 1234 | IsAllCellScope | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:793 |
| 1236 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:795 |
| 1240 | InspectionConditionSummary | resolved | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1185 |
| 1245 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1605 |
| 1246 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1605 |
| 1247 | layoutPoints.Select(point => point.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1247 | layoutPoints.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1248 | offsetPoints.Select(point => point.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1248 | offsetPoints.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1252 | displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 1252 | displaySnapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1253 | headCellNumbers.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1260 | displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 1260 | displaySnapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1261 | offsetHeadCellNumbers.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1265 | points.Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1265 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1267 | _selected.RemoveWhere | resolved | int System.Collections.Generic.HashSet<string>.RemoveWhere(System.Predicate<string>) |
| 1267 | keys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1268 | keys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1279 | OffsetMap.Configure | unresolved | None |
| 1288 | OffsetScatter.Configure | unresolved | None |
| 1288 | OffsetScatterPoints | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterPoints(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1622 |
| 1293 | SeedScatterAxis | candidate | OverloadResolutionFailure |
| 1300 | points.Where(IsDirectlyInspectedResultShot).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1300 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1302 | Enumerable.Empty<string> | resolved | System.Collections.Generic.IEnumerable<string> System.Linq.Enumerable.Empty<string>() |
| 1303 | points.Where(point => projection.TargetKeys.Contains(point.Key)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1303 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1303 | projection.TargetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1306 | ResultMap.Configure | unresolved | None |
| 1316 | ResultScatter.Configure | unresolved | None |
| 1321 | SeedScatterAxis | candidate | OverloadResolutionFailure |
| 1329 | RefreshLevelLegend | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1645 |
| 1332 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1504 |
| 1334 | points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)>.Count<(int CellNo, int ShotNo)>() |
| 1334 | points.Select(point => (point.CellNo, point.ShotNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)> System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)>.Distinct<(int CellNo, int ShotNo)>() |
| 1334 | points.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int ShotNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int ShotNo)>) |
| 1335 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1336 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1337 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1337 | HasDisplayedResult | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.HasDisplayedResult(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1391 |
| 1338 | offsetPoints.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1339 | offsetPoints.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1341 | InspectionConditionSummary | resolved | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1185 |
| 1345 | points.Select(point => point.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1345 | points.Select(point => point.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1345 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1347 | points.Select(point => point.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1347 | points.Select(point => point.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1347 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1348 | points.Select(point => point.HeadNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1348 | points.Select(point => point.HeadNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1348 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1353 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1354 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1363 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1365 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1367 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1368 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101 |
| 1369 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:32 |
| 1371 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1372 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1372 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 1375 | .Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1375 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1098 |
| 1376 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:177 |
| 1377 | FormatReferenceAxis | resolved | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1385 |
| 1378 | FormatReferenceAxis | resolved | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1385 |
| 1379 | BuildSampleSelectedShotRows | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW> Drilling.UI.Views.CManualInspectionSampleView.BuildSampleSelectedShotRows() · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:64 |
| 1382 | EnsureSampleOffsetPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.EnsureSampleOffsetPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:45 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1202 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 1202 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionPreview() |
| 1203 | if | 조건에 따라 분기합니다: if (!resultOnly) |
| 1204 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 1204 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 1205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 1205 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? null : GetInspectionProjection() |
| 1205 | local-declaration | 지역 변수를 선언합니다: var projection = editing ? null : GetInspectionProjection(); |
| 1205 | variable-initializer | 변수의 초기값을 지정합니다: projection = editing ? null : GetInspectionProjection() |
| 1206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetBasisPoints() |
| 1206 | local-declaration | 지역 변수를 선언합니다: var basisPoints = GetBasisPoints(); |
| 1206 | variable-initializer | 변수의 초기값을 지정합니다: basisPoints = GetBasisPoints() |
| 1207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetWritePreview() |
| 1207 | local-declaration | 지역 변수를 선언합니다: var writePreview = CurrentSampleOffsetWritePreview(); |
| 1207 | variable-initializer | 변수의 초기값을 지정합니다: writePreview = CurrentSampleOffsetWritePreview() |
| 1208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1208 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1208 | local-declaration | 지역 변수를 선언합니다: var offsetPoints = writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview); |
| 1208 | variable-initializer | 변수의 초기값을 지정합니다: offsetPoints = writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1209 | local-declaration | 지역 변수를 선언합니다: var displaySnapshot = _snapshot with { LevelMetric = "MAX_AXIS", LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm, LevelColors = _snapshot.CommonReviewLevelColors }; |
| 1209 | variable-initializer | 변수의 초기값을 지정합니다: displaySnapshot = _snapshot with { LevelMetric = "MAX_AXIS", LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm, LevelColors = _snapshot.CommonReviewLevelColors } |
| 1211 | assignment | 값을 대상에 대입합니다: LevelMetric = "MAX_AXIS" |
| 1212 | assignment | 값을 대상에 대입합니다: LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm |
| 1213 | assignment | 값을 대상에 대입합니다: LevelColors = _snapshot.CommonReviewLevelColors |
| 1215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 1215 | local-declaration | 지역 변수를 선언합니다: var savedPreview = CurrentSampleOffsetPreview(); |
| 1215 | variable-initializer | 변수의 초기값을 지정합니다: savedPreview = CurrentSampleOffsetPreview() |
| 1216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLiveSampleOffsetPreview() |
| 1216 | local-declaration | 지역 변수를 선언합니다: var livePreview = CurrentLiveSampleOffsetPreview(); |
| 1216 | variable-initializer | 변수의 초기값을 지정합니다: livePreview = CurrentLiveSampleOffsetPreview() |
| 1217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLiveSampleResult() |
| 1217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedSampleOffsetPreview() |
| 1217 | conditional-expression | 조건에 따라 결과식을 선택합니다: CurrentLiveSampleResult() is null ? SavedSampleOffsetPreview() : null |
| 1217 | local-declaration | 지역 변수를 선언합니다: var preview = livePreview ?? (CurrentLiveSampleResult() is null ? SavedSampleOffsetPreview() : null); |
| 1217 | variable-initializer | 변수의 초기값을 지정합니다: preview = livePreview ?? (CurrentLiveSampleResult() is null ? SavedSampleOffsetPreview() : null) |
| 1218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints) : GetResultPoints(basisPoints, projection)) |
| 1218 | conditional-expression | 조건에 따라 결과식을 선택합니다: projection is null ? FilterEditedResultPoints(basisPoints) : GetResultPoints(basisPoints, projection) |
| 1218 | local-declaration | 지역 변수를 선언합니다: var layoutPoints = OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints) : GetResultPoints(basisPoints, projection)); |
| 1218 | variable-initializer | 변수의 초기값을 지정합니다: layoutPoints = OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints) : GetResultPoints(basisPoints, projection)) |
| 1219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FilterEditedResultPoints(basisPoints) |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetResultPoints(basisPoints, projection) |
| 1221 | if | 조건에 따라 분기합니다: if (preview is not null) |
| 1222 | assignment | 값을 대상에 대입합니다: layoutPoints = OverlaySampleOffsetPreview(layoutPoints, preview) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleOffsetPreview(layoutPoints, preview) |
| 1223 | local-declaration | 지역 변수를 선언합니다: var level = ResultEditLevel; |
| 1223 | variable-initializer | 변수의 초기값을 지정합니다: level = ResultEditLevel |
| 1224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FilterEditedResultLevel(layoutPoints, displaySnapshot, level) |
| 1224 | conditional-expression | 조건에 따라 결과식을 선택합니다: level >= 0 ? FilterEditedResultLevel(layoutPoints, displaySnapshot, level) : layoutPoints |
| 1224 | local-declaration | 지역 변수를 선언합니다: var points = level >= 0 ? FilterEditedResultLevel(layoutPoints, displaySnapshot, level) : layoutPoints; |
| 1224 | variable-initializer | 변수의 초기값을 지정합니다: points = level >= 0 ? FilterEditedResultLevel(layoutPoints, displaySnapshot, level) : layoutPoints |
| 1225 | local-declaration | 지역 변수를 선언합니다: var fitResultTiles = editing && HasResultScopeFilter; |
| 1225 | variable-initializer | 변수의 초기값을 지정합니다: fitResultTiles = editing && HasResultScopeFilter |
| 1228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddEditedFineLineMasks(basisPoints, layoutPoints) |
| 1228 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? AddEditedFineLineMasks(basisPoints, layoutPoints) : layoutPoints |
| 1228 | local-declaration | 지역 변수를 선언합니다: var resultMapPoints = editing ? AddEditedFineLineMasks(basisPoints, layoutPoints) : layoutPoints; |
| 1228 | variable-initializer | 변수의 초기값을 지정합니다: resultMapPoints = editing ? AddEditedFineLineMasks(basisPoints, layoutPoints) : layoutPoints |
| 1230 | conditional-expression | 조건에 따라 결과식을 선택합니다: level >= 0 ? points : resultMapPoints |
| 1230 | local-declaration | 지역 변수를 선언합니다: var visibleResultMapPoints = level >= 0 ? points : resultMapPoints; |
| 1230 | variable-initializer | 변수의 초기값을 지정합니다: visibleResultMapPoints = level >= 0 ? points : resultMapPoints |
| 1231 | assignment | 값을 대상에 대입합니다: _renderedResultPoints = points |
| 1232 | assignment | 값을 대상에 대입합니다: _resultLayoutPoints = layoutPoints |
| 1233 | assignment | 값을 대상에 대입합니다: _renderedOffsetPoints = offsetPoints |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAllCellScope() |
| 1234 | local-declaration | 지역 변수를 선언합니다: var allCellScope = IsAllCellScope(); |
| 1234 | variable-initializer | 변수의 초기값을 지정합니다: allCellScope = IsAllCellScope() |
| 1235 | assignment | 값을 대상에 대입합니다: ResultMap.NavigateCellHeadersOnClick = _viewBasis == "HEAD" ? _selectedHead == 0 : _selectedCell == 0 |
| 1235 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? _selectedHead == 0 : _selectedCell == 0 |
| 1236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 1237 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 1237 | local-declaration | 지역 변수를 선언합니다: var basisScope = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}"; |
| 1237 | variable-initializer | 변수의 초기값을 지정합니다: basisScope = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 1238 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1238 | local-declaration | 지역 변수를 선언합니다: var scope = editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope; |
| 1238 | variable-initializer | 변수의 초기값을 지정합니다: scope = editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1239 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InspectionConditionSummary() |
| 1242 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1242 | conditional-expression | 조건에 따라 결과식을 선택합니다: allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1242 | local-declaration | 지역 변수를 선언합니다: var scopeLabel = _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}"; |
| 1242 | variable-initializer | 변수의 초기값을 지정합니다: scopeLabel = _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1243 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? "ALL" : "ALL INSPECTION" |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(layoutPoints, out _, out _) |
| 1245 | local-declaration | 지역 변수를 선언합니다: var preserveHeadCellPlacement = TryGetHeadCellGrid(layoutPoints, out _, out _); |
| 1245 | variable-initializer | 변수의 초기값을 지정합니다: preserveHeadCellPlacement = TryGetHeadCellGrid(layoutPoints, out _, out _) |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(offsetPoints, out _, out _) |
| 1246 | local-declaration | 지역 변수를 선언합니다: var preserveOffsetHeadCellPlacement = TryGetHeadCellGrid(offsetPoints, out _, out _); |
| 1246 | variable-initializer | 변수의 초기값을 지정합니다: preserveOffsetHeadCellPlacement = TryGetHeadCellGrid(offsetPoints, out _, out _) |
| 1247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Select(point => point.CellNo).ToHashSet() |
| 1247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Select(point => point.CellNo) |
| 1247 | local-declaration | 지역 변수를 선언합니다: var headCellNumbers = layoutPoints.Select(point => point.CellNo).ToHashSet(); |
| 1247 | variable-initializer | 변수의 초기값을 지정합니다: headCellNumbers = layoutPoints.Select(point => point.CellNo).ToHashSet() |
| 1248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Select(point => point.CellNo).ToHashSet() |
| 1248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Select(point => point.CellNo) |
| 1248 | local-declaration | 지역 변수를 선언합니다: var offsetHeadCellNumbers = offsetPoints.Select(point => point.CellNo).ToHashSet(); |
| 1248 | variable-initializer | 변수의 초기값을 지정합니다: offsetHeadCellNumbers = offsetPoints.Select(point => point.CellNo).ToHashSet() |
| 1249 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1249 | local-declaration | 지역 변수를 선언합니다: var mapSnapshot = preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot; |
| 1249 | variable-initializer | 변수의 초기값을 지정합니다: mapSnapshot = preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) |
| 1252 | assignment | 값을 대상에 대입합니다: CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headCellNumbers.Contains(layout.CellNo) |
| 1257 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1257 | local-declaration | 지역 변수를 선언합니다: var offsetMapSnapshot = preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot; |
| 1257 | variable-initializer | 변수의 초기값을 지정합니다: offsetMapSnapshot = preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) |
| 1260 | assignment | 값을 대상에 대입합니다: CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetHeadCellNumbers.Contains(layout.CellNo) |
| 1265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 1265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 1265 | local-declaration | 지역 변수를 선언합니다: var keys = points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal); |
| 1265 | variable-initializer | 변수의 초기값을 지정합니다: keys = points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 1266 | if | 조건에 따라 분기합니다: if (_inspectionMode is not ("SELECT SHOT" or "SELECT LINE")) |
| 1267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.RemoveWhere(key => !keys.Contains(key)) |
| 1267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(key) |
| 1268 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(_focusKey) |
| 1268 | if | 조건에 따라 분기합니다: if (_focusKey is not null && !keys.Contains(_focusKey)) |
| 1270 | local-declaration | 지역 변수를 선언합니다: var arrangeHeadGroupsHorizontally = _viewBasis == "CELL"; |
| 1270 | variable-initializer | 변수의 초기값을 지정합니다: arrangeHeadGroupsHorizontally = _viewBasis == "CELL" |
| 1271 | local-declaration | 지역 변수를 선언합니다: var singleCellScope = _viewBasis == "CELL" && _selectedCell > 0; |
| 1271 | variable-initializer | 변수의 초기값을 지정합니다: singleCellScope = _viewBasis == "CELL" && _selectedCell > 0 |
| 1272 | assignment | 값을 대상에 대입합니다: ResultMap.ShowTileValues = preview is not null &#124;&#124; fitResultTiles &#124;&#124; !allCellScope &#124;&#124; _inspectionMode is "ROUGH" or "ALL SHOT" |
| 1273 | assignment | 값을 대상에 대입합니다: ResultMap.ShowMeasuredTileValues = editing &#124;&#124; InspectionPreviewProvider?.IsSampleReviewActive == true |
| 1274 | assignment | 값을 대상에 대입합니다: ResultMap.LimitShotTileSize = fitResultTiles |
| 1275 | assignment | 값을 대상에 대입합니다: ResultMap.MaximumTileHeight = HasResultScopeFilter ? 64 : double.PositiveInfinity |
| 1275 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasResultScopeFilter ? 64 : double.PositiveInfinity |
| 1276 | assignment | 값을 대상에 대입합니다: OffsetMap.MaximumTileHeight = double.PositiveInfinity |
| 1277 | if | 조건에 따라 분기합니다: if (!resultOnly && !_offsetCollapsed && !_offsetDispersion) |
| 1279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMap.Configure(offsetMapSnapshot, offsetPoints, offsetPoints, [], null, null, "offsetplain", $"SAMPLE&#124;OFFSET&#124;{basisScope}", preserveCellPlacement: preserveOffsetHeadCellPlacement, arrangeHeadGroupsHorizontally: arra… |
| 1286 | if | 조건에 따라 분기합니다: if (!resultOnly && !_offsetCollapsed && _offsetDispersion) |
| 1288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetScatterPoints(offsetPoints, basisScope) |
| 1288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetScatter.Configure(OffsetScatterPoints(offsetPoints, basisScope), [], singleCellScope, _snapshot.ToleranceXUm, _snapshot.ToleranceYUm, $"{scopeLabel}에 저장된 Review Offset이 없습니다.", null, $"{_snapshot.RecipeId}&#124;{_snapsh… |
| 1291 | if | 조건에 따라 분기합니다: if (!_offsetAxisInitialized) |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SeedScatterAxis(OffsetScatter, OffsetScatterMinInput, OffsetScatterMaxInput, OffsetScatterUnitInput) |
| 1294 | assignment | 값을 대상에 대입합니다: _offsetAxisInitialized = true |
| 1299 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? points.Where(IsDirectlyInspectedResultShot).Select(point => point.Key) : _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.Contains(point.Key)).Sele |
| 1299 | local-declaration | 지역 변수를 선언합니다: var inspectionOutlineKeys = editing ? points.Where(IsDirectlyInspectedResultShot).Select(point => point.Key) : _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKe |
| 1299 | variable-initializer | 변수의 초기값을 지정합니다: inspectionOutlineKeys = editing ? points.Where(IsDirectlyInspectedResultShot).Select(point => point.Key) : _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.C |
| 1300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(IsDirectlyInspectedResultShot).Select(point => point.Key) |
| 1300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(IsDirectlyInspectedResultShot) |
| 1301 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key) |
| 1302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Empty<string>() |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key) |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => projection.TargetKeys.Contains(point.Key)) |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projection.TargetKeys.Contains(point.Key) |
| 1304 | if | 조건에 따라 분기합니다: if (!_resultDispersion) |
| 1306 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? _sampleCopyReference?.Key : null |
| 1306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMap.Configure(mapSnapshot, resultMapPoints, visibleResultMapPoints, _selected, _focusKey, editing ? _sampleCopyReference?.Key : null, preview is null ? "level" : "offsetpreview", $"SAMPLE&#124;RESULT&#124;{scope}", preserveC… |
| 1307 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? "level" : "offsetpreview" |
| 1313 | else | 앞 조건이 거짓인 경로입니다: else |
| 1315 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? $"{scope}:{level}" : scope |
| 1315 | local-declaration | 지역 변수를 선언합니다: var scatterScope = editing ? $"{scope}:{level}" : scope; |
| 1315 | variable-initializer | 변수의 초기값을 지정합니다: scatterScope = editing ? $"{scope}:{level}" : scope |
| 1316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultScatter.Configure(points, _selected, singleCellScope, _snapshot.ToleranceXUm, _snapshot.ToleranceYUm, $"{scopeLabel}에 유효한 검사 결과가 없습니다.", _focusKey, $"{_snapshot.RecipeId}&#124;{_snapshot.RunId}", $"SAMPLE&#124;RESULT&#124;{scatte… |
| 1319 | if | 조건에 따라 분기합니다: if (!_resultAxisInitialized) |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SeedScatterAxis(ResultScatter, ResultScatterMinInput, ResultScatterMaxInput, ResultScatterUnitInput) |
| 1322 | assignment | 값을 대상에 대입합니다: _resultAxisInitialized = true |
| 1325 | assignment | 값을 대상에 대입합니다: GlassCellPreviewImage.Source = null |
| 1326 | assignment | 값을 대상에 대입합니다: GlassCellPreviewOverlayImage.Source = null |
| 1327 | assignment | 값을 대상에 대입합니다: GlassCellPreviewLabels.ItemsSource = null |
| 1328 | assignment | 값을 대상에 대입합니다: GlassCellPreviewSummary.Text = "" |
| 1329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshLevelLegend() |
| 1330 | local-declaration | 지역 변수를 선언합니다: var resetMapScroll = _mapCanvasScope != scope; |
| 1330 | variable-initializer | 변수의 초기값을 지정합니다: resetMapScroll = _mapCanvasScope != scope |
| 1331 | assignment | 값을 대상에 대입합니다: _mapCanvasScope = scope |
| 1332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(resetMapScroll) |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count() |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)).Distinct() |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)) |
| 1334 | local-declaration | 지역 변수를 선언합니다: var shotCount = points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count(); |
| 1334 | variable-initializer | 변수의 초기값을 지정합니다: shotCount = points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count() |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(HasDisplayedResult) |
| 1335 | local-declaration | 지역 변수를 선언합니다: var measured = points.Count(HasDisplayedResult); |
| 1335 | variable-initializer | 변수의 초기값을 지정합니다: measured = points.Count(HasDisplayedResult) |
| 1336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK") |
| 1336 | local-declaration | 지역 변수를 선언합니다: var ok = points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK"); |
| 1336 | variable-initializer | 변수의 초기값을 지정합니다: ok = points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK") |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG") |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasDisplayedResult(point) |
| 1337 | local-declaration | 지역 변수를 선언합니다: var ng = points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG"); |
| 1337 | variable-initializer | 변수의 초기값을 지정합니다: ng = points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG") |
| 1338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized) |
| 1338 | local-declaration | 지역 변수를 선언합니다: var offsets = offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized); |
| 1338 | variable-initializer | 변수의 초기값을 지정합니다: offsets = offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized) |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Count(point => point.IsMeasurementOffsetInitialized) |
| 1339 | local-declaration | 지역 변수를 선언합니다: var initialized = offsetPoints.Count(point => point.IsMeasurementOffsetInitialized); |
| 1339 | variable-initializer | 변수의 초기값을 지정합니다: initialized = offsetPoints.Count(point => point.IsMeasurementOffsetInitialized) |
| 1341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InspectionConditionSummary() |
| 1341 | conditional-expression | 조건에 따라 결과식을 선택합니다: !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : "" |
| 1341 | local-declaration | 지역 변수를 선언합니다: var inspectionSummary = !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : ""; |
| 1341 | variable-initializer | 변수의 초기값을 지정합니다: inspectionSummary = !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : "" |
| 1342 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1342 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1342 | local-declaration | 지역 변수를 선언합니다: var allScopeMapName = preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP"; |
| 1342 | variable-initializer | 변수의 초기값을 지정합니다: allScopeMapName = preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1343 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? null : _inspectionPreview.ValidationMessage |
| 1343 | local-declaration | 지역 변수를 선언합니다: var planError = editing ? null : _inspectionPreview.ValidationMessage; |
| 1343 | variable-initializer | 변수의 초기값을 지정합니다: planError = editing ? null : _inspectionPreview.ValidationMessage |
| 1344 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"H{_selectedHead:00} 기준 · {(preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음")} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shotCount:N0}개" : allCellScope ? $"ALL · |
| 1344 | assignment | 값을 대상에 대입합니다: CellBasisText.Text = planError ?? ((_viewBasis == "HEAD" ? $"H{_selectedHead:00} 기준 · {(preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음")} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shot |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct().Count() |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct() |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1345 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음" |
| 1346 | conditional-expression | 조건에 따라 결과식을 선택합니다: allCellScope ? $"ALL · {allScopeMapName} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shotCount:N0}개" : $"CELL {_selectedCell:00} 기준 · HEAD {points.Select(point => point.HeadNo).Distinct().Count():N |
| 1347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct().Count() |
| 1347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct() |
| 1347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo).Distinct().Count() |
| 1348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo).Distinct() |
| 1348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo) |
| 1350 | assignment | 값을 대상에 대입합니다: CellBasisText.ToolTip = planError |
| 1351 | assignment | 값을 대상에 대입합니다: ResultMapTitle.Text = livePreview is not null ? "재검사 OFFSET 미리보기" : preview is null ? "검사 결과" : "계산된 OFFSET" |
| 1351 | conditional-expression | 조건에 따라 결과식을 선택합니다: livePreview is not null ? "재검사 OFFSET 미리보기" : preview is null ? "검사 결과" : "계산된 OFFSET" |
| 1351 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? "검사 결과" : "계산된 OFFSET" |
| 1352 | assignment | 값을 대상에 대입합니다: ResultSummaryText.Text = preview is null ? $"측정 {measured:N0} · OK {ok:N0} · NG {ng:N0} · 미측정 {Math.Max(0, points.Length - measured):N0}" : $"계산 {measured:N0} · 값 없음 {Math.Max(0, points.Length - measured):N0}" |
| 1352 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? $"측정 {measured:N0} · OK {ok:N0} · NG {ng:N0} · 미측정 {Math.Max(0, points.Length - measured):N0}" : $"계산 {measured:N0} · 값 없음 {Math.Max(0, points.Length - measured):N0}" |
| 1353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, points.Length - measured) |
| 1354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, points.Length - measured) |
| 1355 | local-declaration | 지역 변수를 선언합니다: var offsetTitle = writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" }; |
| 1355 | switch-expression | 값별 결과식을 선택합니다: writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" } |
| 1355 | variable-initializer | 변수의 초기값을 지정합니다: offsetTitle = writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" } |
| 1361 | assignment | 값을 대상에 대입합니다: OffsetMapTitle.Text = OffsetCollapsedTitle.Text = offsetTitle |
| 1361 | assignment | 값을 대상에 대입합니다: OffsetCollapsedTitle.Text = offsetTitle |
| 1362 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is null ? "현재값" : "미리보기" |
| 1362 | local-declaration | 지역 변수를 선언합니다: var offsetCountLabel = writePreview is null ? "현재값" : "미리보기"; |
| 1362 | variable-initializer | 변수의 초기값을 지정합니다: offsetCountLabel = writePreview is null ? "현재값" : "미리보기" |
| 1363 | assignment | 값을 대상에 대입합니다: OffsetSummaryText.Text = $"{offsetCountLabel} {offsets:N0} · 초기화 {initialized:N0} · 값 없음 {Math.Max(0, offsetPoints.Length - offsets - initialized):N0}" |
| 1363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, offsetPoints.Length - offsets - initialized) |
| 1364 | local-declaration | 지역 변수를 선언합니다: var offsetFileName = writePreview?.BasisFileName ?? _snapshot.FinalOffsetFileName; |
| 1364 | variable-initializer | 변수의 초기값을 지정합니다: offsetFileName = writePreview?.BasisFileName ?? _snapshot.FinalOffsetFileName |
| 1365 | assignment | 값을 대상에 대입합니다: OffsetFileNameText.Text = !string.IsNullOrWhiteSpace(offsetFileName) ? offsetFileName : "Review Offset 파일 없음" |
| 1365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(offsetFileName) |
| 1365 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(offsetFileName) ? offsetFileName : "Review Offset 파일 없음" |
| 1366 | assignment | 값을 대상에 대입합니다: OffsetFileNameText.ToolTip = writePreview is not null ? OffsetFileNameText.Text : !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1366 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is not null ? OffsetFileNameText.Text : !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) |
| 1367 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1368 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? CurrentLoadedSampleResult() : null |
| 1368 | local-declaration | 지역 변수를 선언합니다: var loadedResult = editing ? CurrentLoadedSampleResult() : null; |
| 1368 | variable-initializer | 변수의 초기값을 지정합니다: loadedResult = editing ? CurrentLoadedSampleResult() : null |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(loadedResult, savedPreview is not null) |
| 1370 | local-declaration | 지역 변수를 선언합니다: var resultPath = loadedResult?.FilePath; |
| 1370 | variable-initializer | 변수의 초기값을 지정합니다: resultPath = loadedResult?.FilePath |
| 1371 | assignment | 값을 대상에 대입합니다: SampleResultInspectionText.Text = string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) ? "-" : loadedResult.InspectionSummary |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) |
| 1371 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) ? "-" : loadedResult.InspectionSummary |
| 1372 | assignment | 값을 대상에 대입합니다: SampleResultFileText.Text = string.IsNullOrWhiteSpace(resultPath) ? "-" : Path.GetFileName(resultPath) |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(resultPath) |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(resultPath) |
| 1372 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(resultPath) ? "-" : Path.GetFileName(resultPath) |
| 1373 | assignment | 값을 대상에 대입합니다: SampleResultFileText.ToolTip = resultPath |
| 1374 | conditional-expression | 조건에 따라 결과식을 선택합니다: loadedResult is not null ? _sampleCopyReference : null |
| 1374 | local-declaration | 지역 변수를 선언합니다: var reference = loadedResult is not null ? _sampleCopyReference : null; |
| 1374 | variable-initializer | 변수의 초기값을 지정합니다: reference = loadedResult is not null ? _sampleCopyReference : null |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(reference) |
| 1375 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1375 | local-declaration | 지역 변수를 선언합니다: var referenceResult = reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)); |
| 1375 | variable-initializer | 변수의 초기값을 지정합니다: referenceResult = reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1376 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceText.Text = reference is null ? "-" : SampleResultShotLabel(reference) |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(reference) |
| 1376 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference is null ? "-" : SampleResultShotLabel(reference) |
| 1377 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceXText.Text = FormatReferenceAxis(referenceResult?.XUm) |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatReferenceAxis(referenceResult?.XUm) |
| 1378 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceYText.Text = FormatReferenceAxis(referenceResult?.YUm) |
| 1378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatReferenceAxis(referenceResult?.YUm) |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleSelectedShotRows() |
| 1379 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? BuildSampleSelectedShotRows().Count : 0 |
| 1379 | local-declaration | 지역 변수를 선언합니다: var selectedShotCount = editing ? BuildSampleSelectedShotRows().Count : 0; |
| 1379 | variable-initializer | 변수의 초기값을 지정합니다: selectedShotCount = editing ? BuildSampleSelectedShotRows().Count : 0 |
| 1380 | assignment | 값을 대상에 대입합니다: SampleSelectedShotCountText.Text = $"현재 선택 SHOT 갯수 : {selectedShotCount:N0}개" |
| 1381 | assignment | 값을 대상에 대입합니다: SampleSelectedShotListButton.IsEnabled = selectedShotCount > 0 |
| 1382 | assignment | 값을 대상에 대입합니다: _ = EnsureSampleOffsetPreviewAsync() |
| 1382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureSampleOffsetPreviewAsync() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshMapsCore"]
 N0["L1202 if"]
 M -->|포함| N0
 N1["L1203 if"]
 M -->|포함| N1
 N2["L1221 if"]
 M -->|포함| N2
 N3["L1266 if"]
 M -->|포함| N3
 N4["L1268 if"]
 M -->|포함| N4
 N5["L1277 if"]
 M -->|포함| N5
 N6["L1286 if"]
 M -->|포함| N6
 N7["L1291 if"]
 N6 -->|포함| N7
 N8["L1304 if"]
 M -->|포함| N8
 N9["L1313 else"]
 N8 -->|포함| N9
 N10["L1319 if"]
 N9 -->|포함| N10
 N11["L1355 switch-expression"]
 M -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatReferenceAxis` · L1385–1387

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1385–1387](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1385-L1387)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1377–1377](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1377-L1377) | FormatReferenceAxis | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1378–1378](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1378-L1378) | FormatReferenceAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1385 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1386 | (value / 1000.0).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1385 | conditional-expression | 조건에 따라 결과식을 선택합니다: valueUm is double value && double.IsFinite(value) ? (value / 1000.0).ToString("+0.0000;-0.0000;0.0000", CultureInfo.InvariantCulture) + " mm" : "-" |
| 1386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (value / 1000.0).ToString("+0.0000;-0.0000;0.0000", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SampleReviewMeasurementSource` · L1389–1389

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1389–1389](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1389-L1389)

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
| 1389 | variable-initializer | 변수의 초기값을 지정합니다: SampleReviewMeasurementSource = "SAMPLE_REVIEW" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasDisplayedResult` · L1391–1392

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1391–1392](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1391-L1392)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1337–1337](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1337-L1337) | HasDisplayedResult | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FilterEditedResultPoints` · L1394–1403

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1394–1403](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1394-L1403)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1219–1219](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1219-L1219) | FilterEditedResultPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1397 | CurrentDisplayedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentDisplayedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1111 |
| 1399 | basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!_inspectionFilterEnabled &#124;&#124; result.IsDirectlyInspected) && (!onlyNg &#124;&#124; result.Judge == "NG")).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1399 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1400 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1400 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1098 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1396 | if | 조건에 따라 분기합니다: if (!HasResultScopeFilter) |
| 1396 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 1397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentDisplayedSampleResult() |
| 1397 | if | 조건에 따라 분기합니다: if (CurrentDisplayedSampleResult() is not { } frame) |
| 1397 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 1398 | local-declaration | 지역 변수를 선언합니다: var onlyNg = ResultEditOnlyNg; |
| 1398 | variable-initializer | 변수의 초기값을 지정합니다: onlyNg = ResultEditOnlyNg |
| 1399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!_inspectionFilterEnabled &#124;&#124; result.IsDirectlyInspected) && (!onlyNg &#124;&#124; result.Judge… |
| 1399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!_inspectionFilterEnabled &#124;&#124; result.IsDirectlyInspected) && (!onlyNg &#124;&#124; result.Judge… |
| 1399 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!_inspectionFilterEnabled &#124;&#124; result.IsDirectlyInspected) && (!onlyNg &#124;&#124; result.Judge == |
| 1400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(point)) |
| 1400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FilterEditedResultPoints"]
 N0["L1396 if"]
 M -->|포함| N0
 N1["L1397 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FilterEditedResultLevel` · L1405–1413

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1405–1413](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1405-L1413)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1224–1224](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1224-L1224) | FilterEditedResultLevel | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1408 | CurrentDisplayedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentDisplayedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1111 |
| 1409 | layoutPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric, displaySnapshot.LevelBoundsUm) == level).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1409 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1410 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1410 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1098 |
| 1411 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentDisplayedSampleResult() |
| 1408 | if | 조건에 따라 분기합니다: if (CurrentDisplayedSampleResult() is not { } frame) |
| 1408 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 1409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric… |
| 1409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric… |
| 1409 | return | 호출자에게 값 또는 제어를 반환합니다: return layoutPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric, d |
| 1410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(point)) |
| 1410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric, displaySnapshot.LevelBoundsUm) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FilterEditedResultLevel"]
 N0["L1408 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddEditedFineLineMasks` · L1415–1424

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1415–1424](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1415-L1424)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1228–1228](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1228-L1228) | AddEditedFineLineMasks | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1419 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 1419 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101 |
| 1420 | results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row)>.ToHashSet<(int CellNo, int HeadNo, int Row)>() |
| 1420 | results.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo, int Row)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo, int Row)>) |
| 1421 | basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 1421 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1422 | measuredLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row)>.Contains((int CellNo, int HeadNo, int Row)) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1418 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled &#124;&#124; ResultEditOnlyNg &#124;&#124; results.Length == 0 &#124;&#124; !string.Equals(CurrentLoadedSampleResult()?.Mode, "FINE", StringComparison.OrdinalIgnoreCase)) |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(CurrentLoadedSampleResult()?.Mode, "FINE", StringComparison.OrdinalIgnoreCase) |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1419 | return | 호출자에게 값 또는 제어를 반환합니다: return results; |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet() |
| 1420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Select(point => (point.CellNo, point.HeadNo, point.Row)) |
| 1420 | local-declaration | 지역 변수를 선언합니다: var measuredLines = results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet(); |
| 1420 | variable-initializer | 변수의 초기값을 지정합니다: measuredLines = results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet() |
| 1421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) |
| 1421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select(point => point with { WorkingJudge = "UNMEASURED", WorkingXUm = null, WorkingYUm = null }) |
| 1421 | return | 호출자에게 값 또는 제어를 반환합니다: return [..results, ..basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select(point => point with { WorkingJudge = "UNMEASURED", WorkingXUm = null, WorkingYUm = null })] |
| 1422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measuredLines.Contains((point.CellNo, point.HeadNo, point.Row)) |
| 1423 | assignment | 값을 대상에 대입합니다: WorkingJudge = "UNMEASURED" |
| 1423 | assignment | 값을 대상에 대입합니다: WorkingXUm = null |
| 1423 | assignment | 값을 대상에 대입합니다: WorkingYUm = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddEditedFineLineMasks"]
 N0["L1418 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OverlaySampleReviewResults` · L1426–1463

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1426–1463](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1426-L1463)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1218–1220](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1218-L1220) | OverlaySampleReviewResults | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1429 | CurrentDisplayedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentDisplayedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1111 |
| 1430 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1433 | _sampleDisplayPoints.Clear | resolved | void System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.Clear() |
| 1435 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1436 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:916 |
| 1439 | points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.TryGetValue(point.Key, out var cached) && ReferenceEquals(point, cached.Source) && Equals(cached.Result, result)) return cached.Disp… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1439 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 1441 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1098 |
| 1442 | .Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1443 | .Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 1444 | _sampleDisplayPoints.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.TryGetValue(string, out (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)) |
| 1445 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1445 | Equals | resolved | bool object.Equals(object?, object?) |
| 1452 | frame!.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63 |
| 1458 | frame.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1428 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 1428 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentDisplayedSampleResult() |
| 1429 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? CurrentDisplayedSampleResult() : InspectionPreviewProvider?.SampleReviewResults |
| 1429 | local-declaration | 지역 변수를 선언합니다: var frame = editing ? CurrentDisplayedSampleResult() : InspectionPreviewProvider?.SampleReviewResults; |
| 1429 | variable-initializer | 변수의 초기값을 지정합니다: frame = editing ? CurrentDisplayedSampleResult() : InspectionPreviewProvider?.SampleReviewResults |
| 1430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, _sampleDisplayFrame) |
| 1430 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(frame, _sampleDisplayFrame)) |
| 1432 | assignment | 값을 대상에 대입합니다: _sampleDisplayFrame = frame |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleDisplayPoints.Clear() |
| 1435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_snapshot.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 1435 | if | 조건에 따라 분기합니다: if (!editing && (frame is null &#124;&#124; !frame.RecipeId.Equals(_snapshot.RecipeId, StringComparison.OrdinalIgnoreCase) &#124;&#124; frame.RunId != _snapshot.RunId &#124;&#124; frame.BeamNo != SelectedBeamNo())) |
| 1436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1437 | return | 호출자에게 값 또는 제어를 반환합니다: return points; |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.Tr… |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.Tr… |
| 1439 | return | 호출자에게 값 또는 제어를 반환합니다: return points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.TryGe |
| 1441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1441 | local-declaration | 지역 변수를 선언합니다: var id = SamplePointId(point); |
| 1441 | variable-initializer | 변수의 초기값을 지정합니다: id = SamplePointId(point) |
| 1442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.GetValueOrDefault(id) |
| 1442 | local-declaration | 지역 변수를 선언합니다: var result = frame?.Shots.GetValueOrDefault(id); |
| 1442 | variable-initializer | 변수의 초기값을 지정합니다: result = frame?.Shots.GetValueOrDefault(id) |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.ContainsKey(id) |
| 1443 | if | 조건에 따라 분기합니다: if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) |
| 1443 | return | 호출자에게 값 또는 제어를 반환합니다: return point; |
| 1444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleDisplayPoints.TryGetValue(point.Key, out var cached) |
| 1444 | if | 조건에 따라 분기합니다: if (_sampleDisplayPoints.TryGetValue(point.Key, out var cached) && ReferenceEquals(point, cached.Source) && Equals(cached.Result, result)) |
| 1445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(point, cached.Source) |
| 1445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(cached.Result, result) |
| 1446 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.Display; |
| 1447 | local-declaration | 지역 변수를 선언합니다: var display = point with { WorkingJudge = result?.Judge ?? "UNMEASURED", WorkingXUm = result?.XUm, WorkingYUm = result?.YUm, BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id), IsMeasurementOffsetInitialized = false,  |
| 1447 | variable-initializer | 변수의 초기값을 지정합니다: display = point with { WorkingJudge = result?.Judge ?? "UNMEASURED", WorkingXUm = result?.XUm, WorkingYUm = result?.YUm, BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id), IsMeasurementOffsetInitialized = false, IsMe |
| 1449 | assignment | 값을 대상에 대입합니다: WorkingJudge = result?.Judge ?? "UNMEASURED" |
| 1450 | assignment | 값을 대상에 대입합니다: WorkingXUm = result?.XUm |
| 1451 | assignment | 값을 대상에 대입합니다: WorkingYUm = result?.YUm |
| 1452 | assignment | 값을 대상에 대입합니다: BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id) |
| 1452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame!.GetShotBeam(id) |
| 1452 | conditional-expression | 조건에 따라 결과식을 선택합니다: result is null ? point.BeamNo : frame!.GetShotBeam(id) |
| 1453 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 1454 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = result is { Judge: "NG", XUm: null } |
| 1455 | assignment | 값을 대상에 대입합니다: Source = SampleReviewMeasurementSource |
| 1456 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 1457 | assignment | 값을 대상에 대입합니다: ReferenceKey = "" |
| 1458 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin = result is null ? "" : $"SAMPLE {frame!.Mode} · Beam {frame.GetShotBeam(id)}" |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.GetShotBeam(id) |
| 1458 | conditional-expression | 조건에 따라 결과식을 선택합니다: result is null ? "" : $"SAMPLE {frame!.Mode} · Beam {frame.GetShotBeam(id)}" |
| 1460 | assignment | 값을 대상에 대입합니다: _sampleDisplayPoints[point.Key] = (point, result, display) |
| 1461 | return | 호출자에게 값 또는 제어를 반환합니다: return display; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OverlaySampleReviewResults"]
 N0["L1430 if"]
 M -->|포함| N0
 N1["L1435 if"]
 M -->|포함| N1
 N2["L1443 if"]
 M -->|포함| N2
 N3["L1444 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetResultPoints` · L1465–1482

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1465–1482](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1465-L1482)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1220–1220](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1220-L1220) | GetResultPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1470 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1471 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1478 | basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1478 | basisPoints .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1479 | projection.PointKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1469 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled) |
| 1469 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 1470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_resultPointBasisSource, basisPoints) |
| 1470 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_resultPointBasisSource, basisPoints) && ReferenceEquals(_resultPointProjection, projection)) |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_resultPointProjection, projection) |
| 1473 | return | 호출자에게 값 또는 제어를 반환합니다: return _filteredResultPointCache; |
| 1476 | assignment | 값을 대상에 대입합니다: _resultPointBasisSource = basisPoints |
| 1477 | assignment | 값을 대상에 대입합니다: _resultPointProjection = projection |
| 1478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) |
| 1478 | assignment | 값을 대상에 대입합니다: _filteredResultPointCache = basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray() |
| 1478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray() |
| 1479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projection.PointKeys.Contains(point.Key) |
| 1481 | return | 호출자에게 값 또는 제어를 반환합니다: return _filteredResultPointCache; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetResultPoints"]
 N0["L1469 if"]
 M -->|포함| N0
 N1["L1470 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MapViewport_SizeChanged` · L1484–1484

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1484–1484](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1484-L1484)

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
| 1484 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1504 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMapScrollViewer_ScrollChanged` · L1486–1487

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1486–1487](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1486-L1487)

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
| 1487 | SynchronizeMapScroll | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeMapScroll(ResultMapScrollViewer, OffsetMapScrollViewer) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetMapScrollViewer_ScrollChanged` · L1489–1490

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1489–1490](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1489-L1490)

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
| 1490 | SynchronizeMapScroll | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeMapScroll(OffsetMapScrollViewer, ResultMapScrollViewer) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SynchronizeMapScroll` · L1492–1502

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1492–1502](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1492-L1502)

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
| 1498 | target.ScrollToHorizontalOffset | unresolved | None |
| 1499 | target.ScrollToVerticalOffset | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1494 | if | 조건에 따라 분기합니다: if (_syncingMapScroll &#124;&#124; _viewBasis != "HEAD" &#124;&#124; HasResultScopeFilter) |
| 1494 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1495 | try | 예외 처리 범위입니다: try |
| 1497 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = true |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ScrollToHorizontalOffset(source.HorizontalOffset) |
| 1499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ScrollToVerticalOffset(source.VerticalOffset) |
| 1501 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = false |
| 1501 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SynchronizeMapScroll"]
 N0["L1494 if"]
 M -->|포함| N0
 N1["L1495 try"]
 M -->|포함| N1
 N2["L1501 finally"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `QueueMapCanvasUpdate` · L1504–1516

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1504–1516](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1504-L1516)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:762–762](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L762-L762) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:769–769](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L769-L769) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1332–1332](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1332-L1332) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1484–1484](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1484-L1484) | QueueMapCanvasUpdate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1507 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 1508 | Dispatcher.BeginInvoke | unresolved | None |
| 1508 | new Action | unresolved | None |
| 1510 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 1514 | UpdateMapCanvasSize | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateMapCanvasSize(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1518 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1506 | assignment | 값을 대상에 대입합니다: _resetMapScrollPending &#124;= resetScroll |
| 1507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _mapCanvasUpdatePending, 1) |
| 1507 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; Interlocked.Exchange(ref _mapCanvasUpdatePending, 1) != 0) |
| 1507 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Loaded, new Action(() => { Interlocked.Exchange(ref _mapCanvasUpdatePending, 0); if (!IsLoaded) return; var reset = _resetMapScrollPending; _resetMapScrollPending = false; Update… |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(() => { Interlocked.Exchange(ref _mapCanvasUpdatePending, 0); if (!IsLoaded) return; var reset = _resetMapScrollPending; _resetMapScrollPending = false; UpdateMapCanvasSize(reset); }) |
| 1510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _mapCanvasUpdatePending, 0) |
| 1511 | if | 조건에 따라 분기합니다: if (!IsLoaded) |
| 1511 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1512 | local-declaration | 지역 변수를 선언합니다: var reset = _resetMapScrollPending; |
| 1512 | variable-initializer | 변수의 초기값을 지정합니다: reset = _resetMapScrollPending |
| 1513 | assignment | 값을 대상에 대입합니다: _resetMapScrollPending = false |
| 1514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMapCanvasSize(reset) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["QueueMapCanvasUpdate"]
 N0["L1507 if"]
 M -->|포함| N0
 N1["L1511 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateMapCanvasSize` · L1518–1579

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1518–1579](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1518-L1579)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1514–1514](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1514-L1514) | UpdateMapCanvasSize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1522 | ViewportSize | candidate | OverloadResolutionFailure |
| 1523 | ViewportSize | candidate | OverloadResolutionFailure |
| 1524 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1605 |
| 1525 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1605 |
| 1526 | TryGetAllCellCardGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetAllCellCardGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1613 |
| 1530 | IsAllCellScope | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:793 |
| 1539 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1543 | HeadCardHeight | resolved | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1581 |
| 1544 | Math.Max | candidate | OverloadResolutionFailure |
| 1545 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1546 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1549 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1555 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1559 | HeadCardHeight | resolved | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1581 |
| 1560 | Math.Max | candidate | OverloadResolutionFailure |
| 1561 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1562 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1565 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1567 | ResultMapScrollViewer.UpdateLayout | unresolved | None |
| 1568 | OffsetMapScrollViewer.UpdateLayout | unresolved | None |
| 1573 | ResultMapScrollViewer.ScrollToHorizontalOffset | unresolved | None |
| 1574 | ResultMapScrollViewer.ScrollToVerticalOffset | unresolved | None |
| 1575 | OffsetMapScrollViewer.ScrollToHorizontalOffset | unresolved | None |
| 1576 | OffsetMapScrollViewer.ScrollToVerticalOffset | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1520 | local-declaration | 지역 변수를 선언합니다: var resultLayoutPoints = _resultLayoutPoints; |
| 1520 | variable-initializer | 변수의 초기값을 지정합니다: resultLayoutPoints = _resultLayoutPoints |
| 1521 | local-declaration | 지역 변수를 선언합니다: var offsetPoints = _renderedOffsetPoints; |
| 1521 | variable-initializer | 변수의 초기값을 지정합니다: offsetPoints = _renderedOffsetPoints |
| 1522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ViewportSize(ResultMapScrollViewer) |
| 1522 | local-declaration | 지역 변수를 선언합니다: var resultViewport = ViewportSize(ResultMapScrollViewer); |
| 1522 | variable-initializer | 변수의 초기값을 지정합니다: resultViewport = ViewportSize(ResultMapScrollViewer) |
| 1523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ViewportSize(OffsetMapScrollViewer) |
| 1523 | local-declaration | 지역 변수를 선언합니다: var offsetViewport = ViewportSize(OffsetMapScrollViewer); |
| 1523 | variable-initializer | 변수의 초기값을 지정합니다: offsetViewport = ViewportSize(OffsetMapScrollViewer) |
| 1524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows) |
| 1524 | local-declaration | 지역 변수를 선언합니다: var resultCompact = TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows); |
| 1524 | variable-initializer | 변수의 초기값을 지정합니다: resultCompact = TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows) |
| 1525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows) |
| 1525 | local-declaration | 지역 변수를 선언합니다: var offsetCompact = TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows); |
| 1525 | variable-initializer | 변수의 초기값을 지정합니다: offsetCompact = TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows) |
| 1526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAllCellCardGrid(offsetPoints, out _, out _) |
| 1526 | local-declaration | 지역 변수를 선언합니다: var offsetPhysical = TryGetAllCellCardGrid(offsetPoints, out _, out _); |
| 1526 | variable-initializer | 변수의 초기값을 지정합니다: offsetPhysical = TryGetAllCellCardGrid(offsetPoints, out _, out _) |
| 1527 | assignment | 값을 대상에 대입합니다: OffsetMapScrollViewer.VerticalScrollBarVisibility = offsetPhysical ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1527 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetPhysical ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAllCellScope() |
| 1530 | local-declaration | 지역 변수를 선언합니다: var allInspectionMap = IsAllCellScope() && HasResultScopeFilter; |
| 1530 | variable-initializer | 변수의 초기값을 지정합니다: allInspectionMap = IsAllCellScope() && HasResultScopeFilter |
| 1531 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.HorizontalScrollBarVisibility = ScrollBarVisibility.Disabled |
| 1532 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.VerticalScrollBarVisibility = allInspectionMap ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1532 | conditional-expression | 조건에 따라 결과식을 선택합니다: allInspectionMap ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1535 | if | 조건에 따라 분기합니다: if (allInspectionMap) |
| 1539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, resultViewport.Height) |
| 1541 | else | 앞 조건이 거짓인 경로입니다: else |
| 1541 | if | 조건에 따라 분기합니다: if (resultCompact) |
| 1543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HeadCardHeight(resultLayoutPoints) |
| 1543 | local-declaration | 지역 변수를 선언합니다: var cardHeight = HeadCardHeight(resultLayoutPoints); |
| 1543 | variable-initializer | 변수의 초기값을 지정합니다: cardHeight = HeadCardHeight(resultLayoutPoints) |
| 1544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16) |
| 1544 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16); |
| 1544 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16) |
| 1545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, resultRows - 1) |
| 1546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, height) |
| 1548 | else | 앞 조건이 거짓인 경로입니다: else |
| 1549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, resultViewport.Height) |
| 1551 | if | 조건에 따라 분기합니다: if (offsetPhysical) |
| 1555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, offsetViewport.Height) |
| 1557 | else | 앞 조건이 거짓인 경로입니다: else |
| 1557 | if | 조건에 따라 분기합니다: if (offsetCompact) |
| 1559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HeadCardHeight(offsetPoints) |
| 1559 | local-declaration | 지역 변수를 선언합니다: var cardHeight = HeadCardHeight(offsetPoints); |
| 1559 | variable-initializer | 변수의 초기값을 지정합니다: cardHeight = HeadCardHeight(offsetPoints) |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16) |
| 1560 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16); |
| 1560 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16) |
| 1561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, offsetRows - 1) |
| 1562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, height) |
| 1564 | else | 앞 조건이 거짓인 경로입니다: else |
| 1565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, offsetViewport.Height) |
| 1567 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.UpdateLayout() |
| 1568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.UpdateLayout() |
| 1569 | if | 조건에 따라 분기합니다: if (!resetScroll) |
| 1569 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1570 | try | 예외 처리 범위입니다: try |
| 1572 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = true |
| 1573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.ScrollToHorizontalOffset(0) |
| 1574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.ScrollToVerticalOffset(0) |
| 1575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.ScrollToHorizontalOffset(0) |
| 1576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.ScrollToVerticalOffset(0) |
| 1578 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = false |
| 1578 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateMapCanvasSize"]
 N0["L1535 if"]
 M -->|포함| N0
 N1["L1541 else"]
 N0 -->|포함| N1
 N2["L1541 if"]
 N0 -->|포함| N2
 N3["L1548 else"]
 N1 -->|포함| N3
 N4["L1551 if"]
 M -->|포함| N4
 N5["L1557 else"]
 N4 -->|포함| N5
 N6["L1557 if"]
 N4 -->|포함| N6
 N7["L1564 else"]
 N5 -->|포함| N7
 N8["L1569 if"]
 M -->|포함| N8
 N9["L1570 try"]
 M -->|포함| N9
 N10["L1578 finally"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HeadCardHeight` · L1581–1588

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1581–1588](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1581-L1588)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1543–1543](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1543-L1543) | HeadCardHeight | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1559–1559](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1559-L1559) | HeadCardHeight | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1583 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max | resolved | int System.Collections.Generic.IEnumerable<int>.Max() |
| 1583 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.DefaultIfEmpty<int>(int) |
| 1583 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 1583 | points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 1584 | group.Select(point => point.Row).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1584 | group.Select(point => point.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1584 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1587 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max() |
| 1583 | local-declaration | 지역 변수를 선언합니다: var maximumShotRows = points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max(); |
| 1583 | variable-initializer | 변수의 초기값을 지정합니다: maximumShotRows = points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max() |
| 1584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row).Distinct().Count() |
| 1584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row).Distinct() |
| 1584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row) |
| 1587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(280, 24 + maximumShotRows * 20) |
| 1587 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Max(280, 24 + maximumShotRows * 20); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ViewportSize` · L1590–1595

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1590–1595](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1590-L1595)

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
| 1594 | new Size | unresolved | None |
| 1594 | Math.Max | candidate | OverloadResolutionFailure |
| 1594 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1592 | conditional-expression | 조건에 따라 결과식을 선택합니다: viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth |
| 1592 | local-declaration | 지역 변수를 선언합니다: var width = viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth; |
| 1592 | variable-initializer | 변수의 초기값을 지정합니다: width = viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth |
| 1593 | conditional-expression | 조건에 따라 결과식을 선택합니다: viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight |
| 1593 | local-declaration | 지역 변수를 선언합니다: var height = viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight; |
| 1593 | variable-initializer | 변수의 초기값을 지정합니다: height = viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight |
| 1594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(Math.Max(80, width), Math.Max(160, height)) |
| 1594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, width) |
| 1594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(160, height) |
| 1594 | return | 호출자에게 값 또는 제어를 반환합니다: return new Size(Math.Max(80, width), Math.Max(160, height)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetMapCanvasSize` · L1597–1603

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1597–1603](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1597-L1603)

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
| 1599 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1599 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 1600 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1600 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 1601 | Math.Abs | candidate | OverloadResolutionFailure |
| 1601 | double.IsNaN | candidate | OverloadResolutionFailure |
| 1602 | Math.Abs | candidate | OverloadResolutionFailure |
| 1602 | double.IsNaN | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1599 | assignment | 값을 대상에 대입합니다: width = Math.Max(80, Math.Ceiling(width)) |
| 1599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, Math.Ceiling(width)) |
| 1599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(width) |
| 1600 | assignment | 값을 대상에 대입합니다: height = Math.Max(160, Math.Ceiling(height)) |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(160, Math.Ceiling(height)) |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(height) |
| 1601 | assignment | 값을 대상에 대입합니다: map.Width = width |
| 1601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(map.Width - width) |
| 1601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(map.Width) |
| 1601 | if | 조건에 따라 분기합니다: if (Math.Abs(map.Width - width) > .5 &#124;&#124; double.IsNaN(map.Width)) |
| 1602 | assignment | 값을 대상에 대입합니다: map.Height = height |
| 1602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(map.Height - height) |
| 1602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(map.Height) |
| 1602 | if | 조건에 따라 분기합니다: if (Math.Abs(map.Height - height) > .5 &#124;&#124; double.IsNaN(map.Height)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetMapCanvasSize"]
 N0["L1601 if"]
 M -->|포함| N0
 N1["L1602 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetHeadCellGrid` · L1605–1611

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1605–1611](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1605-L1611)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1245–1245](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1245-L1245) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1246–1246](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1246-L1246) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1524–1524](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1524-L1524) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1525–1525](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1525-L1525) | TryGetHeadCellGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1609 | points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1609 | points.Select(point => point.CellNo).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 1609 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1610 | CManualInspectionMapControl.TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:613 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1607 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 1607 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 1608 | if | 조건에 따라 분기합니다: if (_viewBasis != "HEAD" &#124;&#124; points.Count == 0 &#124;&#124; _snapshot.CellLayouts.Count == 0) |
| 1608 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet() |
| 1609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Where(cell => cell > 0) |
| 1609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1609 | local-declaration | 지역 변수를 선언합니다: var cellNumbers = points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet(); |
| 1609 | variable-initializer | 변수의 초기값을 지정합니다: cellNumbers = points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet() |
| 1610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.TryGetCompactCellGrid(_snapshot, cellNumbers, out _, out columns, out rows) |
| 1610 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionMapControl.TryGetCompactCellGrid(_snapshot, cellNumbers, out _, out columns, out rows); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetHeadCellGrid"]
 N0["L1608 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetAllCellCardGrid` · L1613–1620

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1613–1620](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1613-L1620)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1526–1526](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1526-L1526) | TryGetAllCellCardGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1618 | points.Select(point => (point.CellNo, point.HeadNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Distinct<(int CellNo, int HeadNo)>() |
| 1618 | points.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 1619 | CManualInspectionMapControl.TryGetPhysicalCellGroupGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:648 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1615 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 1615 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 1616 | if | 조건에 따라 분기합니다: if (_viewBasis != "CELL" &#124;&#124; _selectedCell != 0 &#124;&#124; points.Count == 0 &#124;&#124; _snapshot.CellLayouts.Count == 0) |
| 1617 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.HeadNo)).Distinct() |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.HeadNo)) |
| 1618 | local-declaration | 지역 변수를 선언합니다: var groups = points.Select(point => (point.CellNo, point.HeadNo)).Distinct(); |
| 1618 | variable-initializer | 변수의 초기값을 지정합니다: groups = points.Select(point => (point.CellNo, point.HeadNo)).Distinct() |
| 1619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(_snapshot, groups, out _, out columns, out rows) |
| 1619 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(_snapshot, groups, out _, out columns, out rows); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetAllCellCardGrid"]
 N0["L1616 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetScatterPoints` · L1622–1643

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1622–1643](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1622-L1643)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1288–1288](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1288-L1288) | OffsetScatterPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1624 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1628 | points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, WorkingYUm = hasValue ? point.BaseYUm : null, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = false, IsOperatorRe… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1628 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_offsetScatterSource, points) |
| 1624 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_offsetScatterSource, points) && _offsetScatterScope == scope) |
| 1625 | return | 호출자에게 값 또는 제어를 반환합니다: return _offsetScatterPoints; |
| 1626 | assignment | 값을 대상에 대입합니다: _offsetScatterSource = points |
| 1627 | assignment | 값을 대상에 대입합니다: _offsetScatterScope = scope |
| 1628 | assignment | 값을 대상에 대입합니다: _offsetScatterPoints = points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXU |
| 1628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, Wor… |
| 1628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, Wor… |
| 1630 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1630 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1631 | return | 호출자에게 값 또는 제어를 반환합니다: return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, WorkingYUm = hasValue ? point.BaseYUm : null, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = fal |
| 1633 | assignment | 값을 대상에 대입합니다: WorkingJudge = hasValue ? "OK" : "UNMEASURED" |
| 1633 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? "OK" : "UNMEASURED" |
| 1634 | assignment | 값을 대상에 대입합니다: WorkingXUm = hasValue ? point.BaseXUm : null |
| 1634 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 1635 | assignment | 값을 대상에 대입합니다: WorkingYUm = hasValue ? point.BaseYUm : null |
| 1635 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 1636 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 1637 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = false |
| 1638 | assignment | 값을 대상에 대입합니다: IsOperatorResult = false |
| 1639 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 1642 | return | 호출자에게 값 또는 제어를 반환합니다: return _offsetScatterPoints; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OffsetScatterPoints"]
 N0["L1624 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshLevelLegend` · L1645–1698

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1645–1698](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1645-L1698)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1329–1329](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1329-L1329) | RefreshLevelLegend | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1649 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1649 | bounds.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<double>.Select<double, string>(System.Func<double, string>) |
| 1649 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1650 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1653 | ResultLevelLegend.Children.Clear | unresolved | None |
| 1664 | new StackPanel | unresolved | None |
| 1670 | content.Children.Add | unresolved | None |
| 1670 | new Border | unresolved | None |
| 1674 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1882 |
| 1675 | new Thickness | unresolved | None |
| 1678 | new TextBlock | unresolved | None |
| 1685 | text.SetResourceReference | unresolved | None |
| 1686 | content.Children.Add | unresolved | None |
| 1687 | new Border | unresolved | None |
| 1689 | new Thickness | unresolved | None |
| 1690 | new Thickness | unresolved | None |
| 1691 | new Thickness | unresolved | None |
| 1694 | chip.SetResourceReference | unresolved | None |
| 1695 | chip.SetResourceReference | unresolved | None |
| 1696 | ResultLevelLegend.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1647 | local-declaration | 지역 변수를 선언합니다: var bounds = _snapshot.CommonReviewLevelBoundsUm; |
| 1647 | variable-initializer | 변수의 초기값을 지정합니다: bounds = _snapshot.CommonReviewLevelBoundsUm |
| 1648 | local-declaration | 지역 변수를 선언합니다: var colors = _snapshot.CommonReviewLevelColors; |
| 1648 | variable-initializer | 변수의 초기값을 지정합니다: colors = _snapshot.CommonReviewLevelColors |
| 1649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) |
| 1649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture)) |
| 1649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("R", CultureInfo.InvariantCulture) |
| 1649 | local-declaration | 지역 변수를 선언합니다: var signature = string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) + "&#124;" + string.Join("&#124;", colors); |
| 1649 | variable-initializer | 변수의 초기값을 지정합니다: signature = string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) + "&#124;" + string.Join("&#124;", colors) |
| 1650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", colors) |
| 1651 | if | 조건에 따라 분기합니다: if (_levelLegendSignature == signature) |
| 1651 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1652 | assignment | 값을 대상에 대입합니다: _levelLegendSignature = signature |
| 1653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultLevelLegend.Children.Clear() |
| 1654 | if | 조건에 따라 분기합니다: if (bounds.Count < 3 &#124;&#124; colors.Count < 4) |
| 1654 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1655 | local-declaration | 지역 변수를 선언합니다: var ranges = new[] { $"0.0000 ~ {bounds[0] / 1000.0:0.0000} mm", $"> {bounds[0] / 1000.0:0.0000} ~ {bounds[1] / 1000.0:0.0000} mm", $"> {bounds[1] / 1000.0:0.0000} ~ {bounds[2] / 1000.0:0.0000} mm", $"> {bounds[2] / 1000.0:0.0000} |
| 1655 | variable-initializer | 변수의 초기값을 지정합니다: ranges = new[] { $"0.0000 ~ {bounds[0] / 1000.0:0.0000} mm", $"> {bounds[0] / 1000.0:0.0000} ~ {bounds[1] / 1000.0:0.0000} mm", $"> {bounds[1] / 1000.0:0.0000} ~ {bounds[2] / 1000.0:0.0000} mm", $"> {bounds[2] / 1000.0:0.0000} mm" |
| 1662 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 1662 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < 4; i++) |
| 1664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center } |
| 1664 | local-declaration | 지역 변수를 선언합니다: var content = new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center }; |
| 1664 | variable-initializer | 변수의 초기값을 지정합니다: content = new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center } |
| 1666 | assignment | 값을 대상에 대입합니다: Orientation = Orientation.Horizontal |
| 1667 | assignment | 값을 대상에 대입합니다: HorizontalAlignment = HorizontalAlignment.Center |
| 1668 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: content.Children.Add(new Border { Width = 9, Height = 9, Background = CManualInspectionDrawing.Color(colors[i]), Margin = new Thickness(0, 0, 5, 0), VerticalAlignment = VerticalAlignment.Center }) |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Border { Width = 9, Height = 9, Background = CManualInspectionDrawing.Color(colors[i]), Margin = new Thickness(0, 0, 5, 0), VerticalAlignment = VerticalAlignment.Center } |
| 1672 | assignment | 값을 대상에 대입합니다: Width = 9 |
| 1673 | assignment | 값을 대상에 대입합니다: Height = 9 |
| 1674 | assignment | 값을 대상에 대입합니다: Background = CManualInspectionDrawing.Color(colors[i]) |
| 1674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(colors[i]) |
| 1675 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(0, 0, 5, 0) |
| 1675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 0, 5, 0) |
| 1676 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center } |
| 1678 | local-declaration | 지역 변수를 선언합니다: var text = new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center }; |
| 1678 | variable-initializer | 변수의 초기값을 지정합니다: text = new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center } |
| 1680 | assignment | 값을 대상에 대입합니다: Text = $"L{i + 1} {ranges[i]}" |
| 1681 | assignment | 값을 대상에 대입합니다: FontSize = 9 |
| 1682 | assignment | 값을 대상에 대입합니다: FontWeight = FontWeights.SemiBold |
| 1683 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.SetResourceReference(TextBlock.ForegroundProperty, "TextMutedBrush") |
| 1686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: content.Children.Add(text) |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content } |
| 1687 | local-declaration | 지역 변수를 선언합니다: var chip = new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content }; |
| 1687 | variable-initializer | 변수의 초기값을 지정합니다: chip = new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content } |
| 1689 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(2, 0, 2, 0) |
| 1689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(2, 0, 2, 0) |
| 1690 | assignment | 값을 대상에 대입합니다: Padding = new Thickness(5, 2, 5, 2) |
| 1690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(5, 2, 5, 2) |
| 1691 | assignment | 값을 대상에 대입합니다: BorderThickness = new Thickness(1) |
| 1691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(1) |
| 1692 | assignment | 값을 대상에 대입합니다: Child = content |
| 1694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: chip.SetResourceReference(Border.BorderBrushProperty, "PanelBorderBrush") |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: chip.SetResourceReference(Border.BackgroundProperty, "GridBackgroundBrush") |
| 1696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultLevelLegend.Children.Add(chip) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshLevelLegend"]
 N0["L1651 if"]
 M -->|포함| N0
 N1["L1654 if"]
 M -->|포함| N1
 N2["L1662 for"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SeedScatterAxis` · L1700–1709

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1700–1709](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1700-L1709)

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
| 1703 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1704 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1706 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1734 |
| 1707 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1734 |
| 1708 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1734 |
| 1708 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1702 | conditional-expression | 조건에 따라 결과식을 선택합니다: scatter.DisplayValuesInMm ? 0.001 : 1.0 |
| 1702 | local-declaration | 지역 변수를 선언합니다: var displayScale = scatter.DisplayValuesInMm ? 0.001 : 1.0; |
| 1702 | variable-initializer | 변수의 초기값을 지정합니다: displayScale = scatter.DisplayValuesInMm ? 0.001 : 1.0 |
| 1703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(scatter.MinXUm, scatter.MinYUm) |
| 1703 | local-declaration | 지역 변수를 선언합니다: var min = Math.Min(scatter.MinXUm, scatter.MinYUm) * displayScale; |
| 1703 | variable-initializer | 변수의 초기값을 지정합니다: min = Math.Min(scatter.MinXUm, scatter.MinYUm) * displayScale |
| 1704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(scatter.MaxXUm, scatter.MaxYUm) |
| 1704 | local-declaration | 지역 변수를 선언합니다: var max = Math.Max(scatter.MaxXUm, scatter.MaxYUm) * displayScale; |
| 1704 | variable-initializer | 변수의 초기값을 지정합니다: max = Math.Max(scatter.MaxXUm, scatter.MaxYUm) * displayScale |
| 1705 | local-declaration | 지역 변수를 선언합니다: var step = (max - min) / 4; |
| 1705 | variable-initializer | 변수의 초기값을 지정합니다: step = (max - min) / 4 |
| 1706 | assignment | 값을 대상에 대입합니다: minimum.Text = AxisText(min) |
| 1706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(min) |
| 1707 | assignment | 값을 대상에 대입합니다: maximum.Text = AxisText(max) |
| 1707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(max) |
| 1708 | assignment | 값을 대상에 대입합니다: unit.Text = AxisText(step > 0 && double.IsFinite(step) ? step : 1) |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(step > 0 && double.IsFinite(step) ? step : 1) |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(step) |
| 1708 | conditional-expression | 조건에 따라 결과식을 선택합니다: step > 0 && double.IsFinite(step) ? step : 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyScatterAxis` · L1711–1726

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1711–1726](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1711-L1726)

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
| 1713 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1713 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1714 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1717 | ShowAxisError | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ShowAxisError(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1736 |
| 1721 | scatter.SetFixedRange | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedRange(double, double, double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:192 |
| 1722 | scatter.SetGridUnit | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetGridUnit(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:205 |
| 1723 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1734 |
| 1724 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1734 |
| 1725 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1734 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(minimumBox.Text, out var minimum) |
| 1713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(maximumBox.Text, out var maximum) |
| 1713 | if | 조건에 따라 분기합니다: if (!TryAxisValue(minimumBox.Text, out var minimum) &#124;&#124; !TryAxisValue(maximumBox.Text, out var maximum) &#124;&#124; !TryAxisValue(unitBox.Text, out var unit) &#124;&#124; minimum >= maximum &#124;&#124; unit <= 0 &#124;&#124; (maximum - minimum) / unit > 40) |
| 1714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(unitBox.Text, out var unit) |
| 1717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowAxisError("최소값은 최대값보다 작아야 하고, 한 칸 간격은 0보다 커야 합니다. 격자 수는 최대 40칸입니다. (단위: mm)") |
| 1718 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1720 | conditional-expression | 조건에 따라 결과식을 선택합니다: scatter.DisplayValuesInMm ? 1000.0 : 1.0 |
| 1720 | local-declaration | 지역 변수를 선언합니다: var internalScale = scatter.DisplayValuesInMm ? 1000.0 : 1.0; |
| 1720 | variable-initializer | 변수의 초기값을 지정합니다: internalScale = scatter.DisplayValuesInMm ? 1000.0 : 1.0 |
| 1721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.SetFixedRange(minimum * internalScale, maximum * internalScale, minimum * internalScale, maximum * internalScale) |
| 1722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.SetGridUnit(unit * internalScale) |
| 1723 | assignment | 값을 대상에 대입합니다: minimumBox.Text = AxisText(minimum) |
| 1723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(minimum) |
| 1724 | assignment | 값을 대상에 대입합니다: maximumBox.Text = AxisText(maximum) |
| 1724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(maximum) |
| 1725 | assignment | 값을 대상에 대입합니다: unitBox.Text = AxisText(unit) |
| 1725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(unit) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyScatterAxis"]
 N0["L1713 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryAxisValue` · L1728–1732

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1728–1732](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1728-L1732)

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
| 1730 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1730 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1731 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1731 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.CurrentCulture, out value) |
| 1730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1730 | if | 조건에 따라 분기합니다: if (double.TryParse(text, NumberStyles.Float, CultureInfo.CurrentCulture, out value) && double.IsFinite(value)) |
| 1730 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) |
| 1731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1731 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) && double.IsFinite(value); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryAxisValue"]
 N0["L1730 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisText` · L1734–1734

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1734–1734](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1734-L1734)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1706–1706](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1706-L1706) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1707–1707](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1707-L1707) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1708–1708](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1708-L1708) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1723–1723](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1723-L1723) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1724–1724](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1724-L1724) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1725–1725](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1725-L1725) | AxisText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1734 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.######", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowAxisError` · L1736–1741

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1736–1741](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1736-L1741)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1717–1717](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1717-L1717) | ShowAxisError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1738 | Window.GetWindow | unresolved | None |
| 1739 | MessageBox.Show | unresolved | None |
| 1740 | MessageBox.Show | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1738 | if | 조건에 따라 분기합니다: if (Window.GetWindow(this) is { } owner) |
| 1739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(owner, message, "산포도 축 설정", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 1740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(message, "산포도 축 설정", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 1740 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowAxisError"]
 N0["L1738 if"]
 M -->|포함| N0
 N1["L1740 else"]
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
