# Drilling.UI/Views/CManualInspectionSampleView.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 7c532f1b1a79708421a7531da45d1551a238b9f8e3cbce8f98dd98e480703850 |
| 파일 분류 | code |
| 원본 크기/행 | 81,164 bytes / 1,646 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/0dc04d7fccc2837cafd5.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSampleView | ClassDeclaration | 12–1646 | CManualInspectionSampleView: UserControl |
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
| .ctor | ConstructorDeclaration | L119–132 | Drilling.UI.Views.CManualInspectionSampleView.CManualInspectionSampleView() |
| InspectionPreviewProviderChanged | MethodDeclaration | L134–147 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProviderChanged(DependencyObject, DependencyPropertyChangedEventArgs) |
| View_Loaded | MethodDeclaration | L149–157 | void Drilling.UI.Views.CManualInspectionSampleView.View_Loaded(object, RoutedEventArgs) |
| View_Unloaded | MethodDeclaration | L159–170 | void Drilling.UI.Views.CManualInspectionSampleView.View_Unloaded(object, RoutedEventArgs) |
| PrepareInspectionPreviewAsync | MethodDeclaration | L172–198 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() |
| View_DataContextChanged | MethodDeclaration | L200–206 | void Drilling.UI.Views.CManualInspectionSampleView.View_DataContextChanged(object, DependencyPropertyChangedEventArgs) |
| AttachController | MethodDeclaration | L208–214 | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() |
| DetachController | MethodDeclaration | L216–220 | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() |
| Controller_Changed | MethodDeclaration | L222–231 | void Drilling.UI.Views.CManualInspectionSampleView.Controller_Changed(object?, System.EventArgs) |
| Refresh | MethodDeclaration | L233–302 | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() |
| CellSelector_SelectionChanged | MethodDeclaration | L304–320 | void Drilling.UI.Views.CManualInspectionSampleView.CellSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| GlassCellPreviewLabel_Click | MethodDeclaration | L322–330 | void Drilling.UI.Views.CManualInspectionSampleView.GlassCellPreviewLabel_Click(object, RoutedEventArgs) |
| CellBasisMode_Click | MethodDeclaration | L332–332 | void Drilling.UI.Views.CManualInspectionSampleView.CellBasisMode_Click(object, RoutedEventArgs) |
| HeadBasisMode_Click | MethodDeclaration | L333–333 | void Drilling.UI.Views.CManualInspectionSampleView.HeadBasisMode_Click(object, RoutedEventArgs) |
| InspectionBasisMode_Click | MethodDeclaration | L334–346 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionBasisMode_Click(object, RoutedEventArgs) |
| ResultEditOnlyNg | PropertyDeclaration | L348–348 | bool Drilling.UI.Views.CManualInspectionSampleView.ResultEditOnlyNg |
| ResultEditLevel | PropertyDeclaration | L349–350 | int Drilling.UI.Views.CManualInspectionSampleView.ResultEditLevel |
| HasResultViewFilter | PropertyDeclaration | L351–352 | bool Drilling.UI.Views.CManualInspectionSampleView.HasResultViewFilter |
| ResultEditViewFilter_Click | MethodDeclaration | L354–354 | void Drilling.UI.Views.CManualInspectionSampleView.ResultEditViewFilter_Click(object, RoutedEventArgs) |
| ResultLevelSelector_SelectionChanged | MethodDeclaration | L356–359 | void Drilling.UI.Views.CManualInspectionSampleView.ResultLevelSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| RefreshResultEditViewFilters | MethodDeclaration | L361–367 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() |
| ResetResultEditViewFilters | MethodDeclaration | L369–376 | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() |
| SetViewBasis | MethodDeclaration | L378–386 | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) |
| InspectionModeSelector_SelectionChanged | MethodDeclaration | L388–414 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionModeSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| UsesModeDefinedInspectionTargets | MethodDeclaration | L416–417 | bool Drilling.UI.Views.CManualInspectionSampleView.UsesModeDefinedInspectionTargets(string) |
| ClearTransientMapSelection | MethodDeclaration | L419–425 | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() |
| InspectionHeadToggle_Click | MethodDeclaration | L427–434 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadToggle_Click(object, RoutedEventArgs) |
| UpdateInspectionHeadSelectionText | MethodDeclaration | L436–446 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() |
| RoughScope_Click | MethodDeclaration | L448–452 | void Drilling.UI.Views.CManualInspectionSampleView.RoughScope_Click(object, RoutedEventArgs) |
| InspectionOption_Click | MethodDeclaration | L454–454 | void Drilling.UI.Views.CManualInspectionSampleView.InspectionOption_Click(object, RoutedEventArgs) |
| BeamSelector_SelectionChanged | MethodDeclaration | L455–455 | void Drilling.UI.Views.CManualInspectionSampleView.BeamSelector_SelectionChanged(object, SelectionChangedEventArgs) |
| SelectionScope_Click | MethodDeclaration | L457–471 | void Drilling.UI.Views.CManualInspectionSampleView.SelectionScope_Click(object, RoutedEventArgs) |
| RefreshInspectionView | MethodDeclaration | L473–484 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() |
| UpdateInspectionOptions | MethodDeclaration | L486–500 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() |
| ResultMap_SelectionRequested | MethodDeclaration | L502–527 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMap_SelectionRequested(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| SampleReviewResultsChanged | MethodDeclaration | L529–529 | void Drilling.UI.Views.CManualInspectionSampleView.SampleReviewResultsChanged(object?, System.EventArgs) |
| ApplyScopedSelection | MethodDeclaration | L531–543 | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScopedSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| ExpandScopedSelectionKeys | MethodDeclaration | L545–604 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ExpandScopedSelectionKeys(System.Collections.Generic.IReadOnlyList<string>) |
| IsSelectedGlassLine | LocalFunctionStatement | L593–600 | bool IsSelectedGlassLine(double) |
| BuildCellModelIdentities | MethodDeclaration | L606–622 | System.Collections.Generic.Dictionary<int, string> Drilling.UI.Views.CManualInspectionSampleView.BuildCellModelIdentities(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) |
| TryBlockFineSelectionChange | MethodDeclaration | L624–647 | bool Drilling.UI.Views.CManualInspectionSampleView.TryBlockFineSelectionChange(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| TryChangeRoughRepresentative | MethodDeclaration | L649–681 | bool Drilling.UI.Views.CManualInspectionSampleView.TryChangeRoughRepresentative(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| ResultMapMode_Click | MethodDeclaration | L683–683 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMapMode_Click(object, RoutedEventArgs) |
| ResultDispersionMode_Click | MethodDeclaration | L684–684 | void Drilling.UI.Views.CManualInspectionSampleView.ResultDispersionMode_Click(object, RoutedEventArgs) |
| OffsetMapMode_Click | MethodDeclaration | L685–685 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetMapMode_Click(object, RoutedEventArgs) |
| OffsetDispersionMode_Click | MethodDeclaration | L686–686 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetDispersionMode_Click(object, RoutedEventArgs) |
| OffsetCollapse_Click | MethodDeclaration | L687–687 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetCollapse_Click(object, RoutedEventArgs) |
| OffsetExpand_Click | MethodDeclaration | L688–688 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetExpand_Click(object, RoutedEventArgs) |
| ResultScatterAxisApply_Click | MethodDeclaration | L689–690 | void Drilling.UI.Views.CManualInspectionSampleView.ResultScatterAxisApply_Click(object, RoutedEventArgs) |
| OffsetScatterAxisApply_Click | MethodDeclaration | L691–692 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterAxisApply_Click(object, RoutedEventArgs) |
| SetResultMode | MethodDeclaration | L694–698 | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) |
| SetOffsetMode | MethodDeclaration | L700–704 | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) |
| SetOffsetCollapsed | MethodDeclaration | L706–710 | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) |
| UpdateViewModes | MethodDeclaration | L712–731 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() |
| UpdateOffsetCollapse | MethodDeclaration | L733–738 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() |
| GetScopedPoints | MethodDeclaration | L740–746 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetScopedPoints() |
| GetBasisPoints | MethodDeclaration | L748–759 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() |
| IsAllCellScope | MethodDeclaration | L761–761 | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() |
| UpdateGlassCellPreviewVisibility | MethodDeclaration | L763–773 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) |
| GetInspectionProjection | MethodDeclaration | L775–833 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() |
| BuildPreviewPointIndex | MethodDeclaration | L835–845 | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex Drilling.UI.Views.CManualInspectionSampleView.BuildPreviewPointIndex(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| ResolvePreviewPointKeys | MethodDeclaration | L847–865 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex, int) |
| PreviewTargetMatchesPoint | MethodDeclaration | L867–871 | bool Drilling.UI.Views.CManualInspectionSampleView.PreviewTargetMatchesPoint(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CManualInspectionUiPoint) |
| SamePreviewTarget | MethodDeclaration | L873–874 | bool Drilling.UI.Views.CManualInspectionSampleView.SamePreviewTarget(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CSampleInspectionTarget) |
| PlanShotKey | MethodDeclaration | L876–877 | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) |
| SelectedFineLineCount | MethodDeclaration | L879–882 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() |
| SelectedBeamNo | MethodDeclaration | L884–884 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() |
| SelectedInspectionMethod | MethodDeclaration | L885–885 | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() |
| IsInspectionCandidate | MethodDeclaration | L886–887 | bool Drilling.UI.Views.CManualInspectionSampleView.IsInspectionCandidate(Drilling.UI.Views.CManualInspectionUiPoint) |
| RefreshInspectionPreview | MethodDeclaration | L889–935 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() |
| BuildInspectionPreviewRequest | MethodDeclaration | L937–965 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() |
| ReviewStartButton_Click | MethodDeclaration | L967–989 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewStartButton_Click(object, RoutedEventArgs) |
| ReviewStopButton_Click | MethodDeclaration | L991–996 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewStopButton_Click(object, RoutedEventArgs) |
| SampleResultFile_Click | MethodDeclaration | L998–1004 | void Drilling.UI.Views.CManualInspectionSampleView.SampleResultFile_Click(object, RoutedEventArgs) |
| SampleLastResult_Click | MethodDeclaration | L1006–1009 | void Drilling.UI.Views.CManualInspectionSampleView.SampleLastResult_Click(object, RoutedEventArgs) |
| OpenSampleResult | MethodDeclaration | L1011–1031 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) |
| ShowLoadedSampleResult | MethodDeclaration | L1033–1050 | void Drilling.UI.Views.CManualInspectionSampleView.ShowLoadedSampleResult(Drilling.UI.Views.CSampleReviewResultFrame) |
| SamplePointId | MethodDeclaration | L1052–1053 | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) |
| CurrentLoadedSampleResult | MethodDeclaration | L1055–1056 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() |
| IsLoadedResultShot | MethodDeclaration | L1058–1059 | bool Drilling.UI.Views.CManualInspectionSampleView.IsLoadedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) |
| ReviewViewerButton_Click | MethodDeclaration | L1061–1099 | void Drilling.UI.Views.CManualInspectionSampleView.ReviewViewerButton_Click(object, RoutedEventArgs) |
| BuildReviewViewerRequest | MethodDeclaration | L1101–1110 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() |
| RefreshOpenReviewViewerRequest | MethodDeclaration | L1112–1116 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() |
| InvalidateInspectionPreviewCache | MethodDeclaration | L1118–1123 | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() |
| InspectionConditionSummary | MethodDeclaration | L1125–1136 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() |
| RefreshMaps | MethodDeclaration | L1138–1138 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() |
| RefreshMapsCore | MethodDeclaration | L1140–1294 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) |
| FormatReferenceAxis | MethodDeclaration | L1296–1298 | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) |
| SampleReviewMeasurementSource | FieldDeclaration | L1300–1300 | string Drilling.UI.Views.CManualInspectionSampleView.SampleReviewMeasurementSource |
| HasDisplayedResult | MethodDeclaration | L1302–1303 | bool Drilling.UI.Views.CManualInspectionSampleView.HasDisplayedResult(Drilling.UI.Views.CManualInspectionUiPoint) |
| FilterEditedResultPoints | MethodDeclaration | L1305–1317 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiSnapshot) |
| AddEditedFineLineMasks | MethodDeclaration | L1319–1328 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.AddEditedFineLineMasks(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiPoint[]) |
| OverlaySampleReviewResults | MethodDeclaration | L1330–1367 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleReviewResults(Drilling.UI.Views.CManualInspectionUiPoint[]) |
| GetResultPoints | MethodDeclaration | L1369–1386 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection) |
| MapViewport_SizeChanged | MethodDeclaration | L1388–1388 | void Drilling.UI.Views.CManualInspectionSampleView.MapViewport_SizeChanged(object, SizeChangedEventArgs) |
| ResultMapScrollViewer_ScrollChanged | MethodDeclaration | L1390–1391 | void Drilling.UI.Views.CManualInspectionSampleView.ResultMapScrollViewer_ScrollChanged(object, ScrollChangedEventArgs) |
| OffsetMapScrollViewer_ScrollChanged | MethodDeclaration | L1393–1394 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetMapScrollViewer_ScrollChanged(object, ScrollChangedEventArgs) |
| SynchronizeMapScroll | MethodDeclaration | L1396–1406 | void Drilling.UI.Views.CManualInspectionSampleView.SynchronizeMapScroll(ScrollViewer, ScrollViewer) |
| QueueMapCanvasUpdate | MethodDeclaration | L1408–1420 | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) |
| UpdateMapCanvasSize | MethodDeclaration | L1422–1483 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateMapCanvasSize(bool) |
| HeadCardHeight | MethodDeclaration | L1485–1492 | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) |
| ViewportSize | MethodDeclaration | L1494–1499 | Size Drilling.UI.Views.CManualInspectionSampleView.ViewportSize(ScrollViewer) |
| SetMapCanvasSize | MethodDeclaration | L1501–1507 | void Drilling.UI.Views.CManualInspectionSampleView.SetMapCanvasSize(FrameworkElement, double, double) |
| TryGetHeadCellGrid | MethodDeclaration | L1509–1515 | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) |
| TryGetAllCellCardGrid | MethodDeclaration | L1517–1524 | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetAllCellCardGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) |
| OffsetScatterPoints | MethodDeclaration | L1526–1547 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterPoints(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, string) |
| RefreshLevelLegend | MethodDeclaration | L1549–1602 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() |
| SeedScatterAxis | MethodDeclaration | L1604–1613 | void Drilling.UI.Views.CManualInspectionSampleView.SeedScatterAxis(Drilling.UI.Views.CManualInspectionScatterControl, TextBox, TextBox, TextBox) |
| ApplyScatterAxis | MethodDeclaration | L1615–1630 | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScatterAxis(Drilling.UI.Views.CManualInspectionScatterControl, TextBox, TextBox, TextBox) |
| TryAxisValue | MethodDeclaration | L1632–1636 | bool Drilling.UI.Views.CManualInspectionSampleView.TryAxisValue(string, out double) |
| AxisText | MethodDeclaration | L1638–1638 | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) |
| ShowAxisError | MethodDeclaration | L1640–1645 | void Drilling.UI.Views.CManualInspectionSampleView.ShowAxisError(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `InspectionPreviewProviderProperty` · L14–18

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:14–18](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L14-L18)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:20–24](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L20-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView.InspectionPreviewProvider |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.ISampleInspectionPreviewProvider? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InspectionPreviewProvider` · L22–22

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L22-L22)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L23-L23)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:28–33](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L28-L33)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.ViewChoice.ToString() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:912:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Number` · L39–39

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Number |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Number` · L39–39

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Number.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Label` · L40–40

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.Label |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.IsSelected.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsSelected` · L41–41

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L41-L41)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L53-L53)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L54-L54)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L55-L55)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.IManualInspectionController? Drilling.UI.Views.CManualInspectionSampleView._controller |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.IManualInspectionController? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_snapshot` · L58–58

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L58-L58)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L59-L59)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L60-L60)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionSampleView._focusKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_workspaceIdentity` · L62–62

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L62-L62)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L63-L63)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L64-L64)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L65-L65)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L66-L66)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L67-L67)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._selectedCell |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectedHead` · L69–69

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._selectedHead |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionFilterEnabled` · L70–70

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._inspectionFilterEnabled |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_refreshPending` · L71–71

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._refreshPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_attached` · L72–72

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._attached |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_updating` · L73–73

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._updating |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultDispersion` · L74–74

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resultDispersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetDispersion` · L75–75

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetDispersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetCollapsed` · L76–76

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetCollapsed |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_levelLegendSignature` · L77–77

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L77-L77)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._offsetScatterSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetScatterPoints` · L79–79

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L79-L79)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L80-L80)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resultAxisInitialized |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetAxisInitialized` · L82–82

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetAxisInitialized |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_syncingMapScroll` · L83–83

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._syncingMapScroll |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resetMapScrollPending` · L84–84

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._resetMapScrollPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_mapCanvasUpdatePending` · L85–85

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._mapCanvasUpdatePending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_mapCanvasScope` · L86–86

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L86-L86)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewPreparationCancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreview` · L88–88

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L88-L88)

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
| 88 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:78 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("") |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: _inspectionPreview = CSampleInspectionPreview.Empty("") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewCacheProvider` · L89–89

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ISampleInspectionPreviewProvider? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheProvider |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.ISampleInspectionPreviewProvider? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewCacheSource` · L90–90

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionPreviewCacheSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionPreviewRequestSignature` · L91–91

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L91-L91)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L92-L92)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._basisPointSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_basisPointCacheKey` · L94–94

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L94-L94)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L95-L95)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionPreview` · L97–97

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview? Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionPreview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionMode` · L98–98

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L98-L98)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView._inspectionProjectionBeam |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_inspectionProjectionSelection` · L100–100

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L100-L100)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L101-L101)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionSampleView._resultPointBasisSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_resultPointProjection` · L103–103

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection? Drilling.UI.Views.CManualInspectionSampleView._resultPointProjection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_filteredResultPointCache` · L104–104

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L104-L104)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L105-L105)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L106-L106)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow? Drilling.UI.Views.CManualInspectionSampleView._reviewViewerWindow |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleStartClickInProgress` · L108–108

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleStartClickInProgress |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleResultPending` · L109–109

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._sampleResultPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_loadedSampleResult` · L110–110

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._loadedSampleResult |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleDisplayFrame` · L111–111

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._sampleDisplayFrame |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleDisplayPoints` · L112–112

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L112-L112)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:114–115](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L114-L115)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, string, bool> Drilling.UI.Views.CManualInspectionSampleView.RoughReferenceConfirmation.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Func<string, string, bool> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_RoughReferenceConfirmation` · L114–114

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L114-L114)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:116–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L116-L117)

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

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string, string> Drilling.UI.Views.CManualInspectionSampleView.FineSelectionBlockedNotice.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Action<string, string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_FineSelectionBlockedNotice` · L116–116

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L116-L116)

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

### ConstructorDeclaration `.ctor` · L119–132

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:119–132](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L119-L132)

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
| 131 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:486 |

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
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionPreviewProviderChanged` · L134–147

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:134–147](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L134-L147)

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
| 144 | view.InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1118 |
| 145 | view.Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |
| 146 | view.PrepareInspectionPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:172 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 136 | if | 조건에 따라 분기합니다: if (target is not CManualInspectionSampleView view &#124;&#124; !view.IsInitialized) |
| 136 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 137 | if | 조건에 따라 분기합니다: if (view.IsLoaded) |
| 139 | if | 조건에 따라 분기합니다: if (e.OldValue is ISampleInspectionPreviewProvider previous) |
| 140 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: previous.SampleReviewResultsChanged -= view.SampleReviewResultsChanged |
| 141 | if | 조건에 따라 분기합니다: if (e.NewValue is ISampleInspectionPreviewProvider next) |
| 142 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: next.SampleReviewResultsChanged += view.SampleReviewResultsChanged |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.InvalidateInspectionPreviewCache() |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.Refresh() |
| 146 | assignment | 값을 대상에 대입합니다: _ = view.PrepareInspectionPreviewAsync() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.PrepareInspectionPreviewAsync() |
| 146 | if | 조건에 따라 분기합니다: if (view.IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionPreviewProviderChanged"]
 N0["L136 if"]
 M -->|포함| N0
 N1["L137 if"]
 M -->|포함| N1
 N2["L139 if"]
 N1 -->|포함| N2
 N3["L141 if"]
 N1 -->|포함| N3
 N4["L146 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_Loaded` · L149–157

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:149–157](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L149-L157)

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
| 153 | AttachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:208 |
| 154 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:712 |
| 155 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |
| 156 | PrepareInspectionPreviewAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:172 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 151 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is { } provider) |
| 152 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: provider.SampleReviewResultsChanged += SampleReviewResultsChanged |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AttachController() |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 156 | await | 비동기 완료를 기다립니다: await PrepareInspectionPreviewAsync() |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrepareInspectionPreviewAsync() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_Loaded"]
 N0["L151 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_Unloaded` · L159–170

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:159–170](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L159-L170)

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
| 161 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:100 |
| 164 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 165 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 167 | .Close | unresolved | None |
| 169 | DetachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:216 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 162 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is { } provider) |
| 163 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: provider.SampleReviewResultsChanged -= SampleReviewResultsChanged |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 166 | assignment | 값을 대상에 대입합니다: _inspectionPreviewPreparationCancellation = null |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Close() |
| 168 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = null |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DetachController() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_Unloaded"]
 N0["L162 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PrepareInspectionPreviewAsync` · L172–198

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:172–198](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L172-L198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.PrepareInspectionPreviewAsync() |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L146-L146) | view.PrepareInspectionPreviewAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L156-L156) | PrepareInspectionPreviewAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 174 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 175 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 176 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 182 | provider.PrepareSampleInspectionPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:100 |
| 184 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 186 | InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1118 |
| 187 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 176 | local-declaration | 지역 변수를 선언합니다: var cancellation = new CancellationTokenSource(); |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: cancellation = new CancellationTokenSource() |
| 177 | assignment | 값을 대상에 대입합니다: _inspectionPreviewPreparationCancellation = cancellation |
| 178 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 179 | if | 조건에 따라 분기합니다: if (provider is null) |
| 179 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 180 | try | 예외 처리 범위입니다: try |
| 182 | await | 비동기 완료를 기다립니다: await provider.PrepareSampleInspectionPreviewAsync(cancellation.Token) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.PrepareSampleInspectionPreviewAsync(cancellation.Token) |
| 183 | if | 조건에 따라 분기합니다: if (!cancellation.IsCancellationRequested && IsLoaded && ReferenceEquals(provider, InspectionPreviewProvider)) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateInspectionPreviewCache() |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 190 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellation.IsCancellationRequested) |
| 193 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 195 | if | 조건에 따라 분기합니다: if (!cancellation.IsCancellationRequested && IsLoaded) |
| 196 | assignment | 값을 대상에 대입합니다: GlassCellPreviewSummary.Text = $"INSPECTION 도면을 불러올 수 없습니다. {error.Message}" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PrepareInspectionPreviewAsync"]
 N0["L179 if"]
 M -->|포함| N0
 N1["L180 try"]
 M -->|포함| N1
 N2["L183 if"]
 N1 -->|포함| N2
 N3["L190 catch"]
 N1 -->|포함| N3
 N4["L193 catch"]
 N1 -->|포함| N4
 N5["L195 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_DataContextChanged` · L200–206

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:200–206](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L200-L206)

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
| 202 | DetachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:216 |
| 204 | AttachController | resolved | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:208 |
| 205 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DetachController() |
| 203 | assignment | 값을 대상에 대입합니다: _controller = DataContext as IManualInspectionController |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AttachController() |
| 204 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 205 | if | 조건에 따라 분기합니다: if (IsInitialized) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_DataContextChanged"]
 N0["L204 if"]
 M -->|포함| N0
 N1["L205 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AttachController` · L208–214

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:208–214](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L208-L214)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.AttachController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L153-L153) | AttachController | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L204-L204) | AttachController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 210 | assignment | 값을 대상에 대입합니다: _controller = DataContext as IManualInspectionController |
| 211 | if | 조건에 따라 분기합니다: if (_controller is null &#124;&#124; _attached) |
| 211 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 212 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _controller.Changed += Controller_Changed |
| 213 | assignment | 값을 대상에 대입합니다: _attached = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AttachController"]
 N0["L211 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DetachController` · L216–220

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:216–220](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L216-L220)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.DetachController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L169-L169) | DetachController | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L202-L202) | DetachController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 218 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _controller.Changed -= Controller_Changed |
| 218 | if | 조건에 따라 분기합니다: if (_controller is not null && _attached) |
| 219 | assignment | 값을 대상에 대입합니다: _attached = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DetachController"]
 N0["L218 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Controller_Changed` · L222–231

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:222–231](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L222-L231)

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
| 224 | Dispatcher.CheckAccess | unresolved | None |
| 224 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |
| 225 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 226 | Dispatcher.BeginInvoke | unresolved | None |
| 226 | new Action | unresolved | None |
| 228 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 229 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.CheckAccess() |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 224 | if | 조건에 따라 분기합니다: if (Dispatcher.CheckAccess()) |
| 224 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _refreshPending, 1) |
| 225 | if | 조건에 따라 분기합니다: if (Interlocked.Exchange(ref _refreshPending, 1) != 0) |
| 225 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Background, new Action(() => { Interlocked.Exchange(ref _refreshPending, 0); Refresh(); })) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(() => { Interlocked.Exchange(ref _refreshPending, 0); Refresh(); }) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _refreshPending, 0) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Controller_Changed"]
 N0["L224 if"]
 M -->|포함| N0
 N1["L225 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Refresh` · L233–302

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233–302](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L233-L302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:176–176](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L176-L176) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L206-L206) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L145-L145) | view.Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L155-L155) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L187-L187) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L205-L205) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L224-L224) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L229-L229) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:329–329](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L329-L329) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L345-L345) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L385-L385) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:408–408](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L408-L408) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1046–1046](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1046-L1046) | Refresh | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 239 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |
| 241 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 241 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 241 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 241 | _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 241 | _snapshot.Points.Select(point => point.CellNo) .Concat | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Concat<int>(System.Collections.Generic.IEnumerable<int>) |
| 241 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 242 | _snapshot.CellLayouts.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 244 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 244 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 244 | _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 244 | _snapshot.Points.Select(point => point.HeadNo) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 244 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 248 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:100 |
| 250 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 251 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 252 | _inspectionHeads.Clear | resolved | void System.Collections.Generic.HashSet<int>.Clear() |
| 253 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 254 | _inspectionHeads.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 256 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 258 | _roughRepresentativeOverrides.Clear | resolved | void System.Collections.Generic.Dictionary<(string Scope, int HeadNo, int CellNo), string>.Clear() |
| 259 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:78 |
| 261 | cells.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 261 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 262 | heads.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 262 | heads.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 263 | _inspectionHeads.RemoveWhere | resolved | int System.Collections.Generic.HashSet<int>.RemoveWhere(System.Predicate<int>) |
| 263 | heads.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 267 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 270 | new[] { 0 }.Concat(cells).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 270 | new[] { 0 }.Concat | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Concat<int>(System.Collections.Generic.IEnumerable<int>) |
| 272 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 276 | viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.ToArray<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>() |
| 276 | viewValues.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<int, Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>) |
| 276 | new ViewChoice | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice.ViewChoice(string, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:26 |
| 278 | choices.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.FirstOrDefault<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice, bool>) |
| 283 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionSampleView.ViewChoice? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>.FirstOrDefault<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice>(System.Func<Drilling.UI.Views.CManualInspectionSampleView.ViewChoice, bool>) |
| 286 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 290 | heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>.ToArray<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>() |
| 290 | heads .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>(System.Func<int, Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice>) |
| 291 | new InspectionHeadChoice | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionHeadChoice.InspectionHeadChoice(int, bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:37 |
| 291 | _inspectionHeads.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 293 | UpdateInspectionHeadSelectionText | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:436 |
| 298 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:486 |
| 299 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 235 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; _updating) |
| 235 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 236 | assignment | 값을 대상에 대입합니다: _updating = true |
| 237 | try | 예외 처리 범위입니다: try |
| 239 | assignment | 값을 대상에 대입합니다: _snapshot = _controller?.Snapshot ?? new() |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 240 | local-declaration | 지역 변수를 선언합니다: var identity = _snapshot.RecipeId + "&#124;" + _snapshot.RunId + "&#124;" + _snapshot.CoordinateSignature; |
| 240 | variable-initializer | 변수의 초기값을 지정합니다: identity = _snapshot.RecipeId + "&#124;" + _snapshot.RunId + "&#124;" + _snapshot.CoordinateSignature |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray() |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct() |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0) |
| 241 | local-declaration | 지역 변수를 선언합니다: var cells = _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray(); |
| 241 | variable-initializer | 변수의 초기값을 지정합니다: cells = _snapshot.Points.Select(point => point.CellNo) .Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray() |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Select(cell => cell.CellNo) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray() |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct() |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0) |
| 244 | local-declaration | 지역 변수를 선언합니다: var heads = _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray(); |
| 244 | variable-initializer | 변수의 초기값을 지정합니다: heads = _snapshot.Points.Select(point => point.HeadNo) .Where(head => head > 0).Distinct().OrderBy(head => head).ToArray() |
| 246 | if | 조건에 따라 분기합니다: if (_workspaceIdentity != identity) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 249 | assignment | 값을 대상에 대입합니다: _workspaceIdentity = identity |
| 250 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 251 | assignment | 값을 대상에 대입합니다: _selectedHead = heads.FirstOrDefault() |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Clear() |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 253 | local-declaration | 지역 변수를 선언합니다: var firstHead = heads.FirstOrDefault(); |
| 253 | variable-initializer | 변수의 초기값을 지정합니다: firstHead = heads.FirstOrDefault() |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Add(firstHead) |
| 254 | if | 조건에 따라 분기합니다: if (firstHead > 0) |
| 255 | assignment | 값을 대상에 대입합니다: _inspectionHeadSignature = "" |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 257 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides.Clear() |
| 259 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty("") |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("") |
| 261 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(_selectedCell) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 261 | if | 조건에 따라 분기합니다: if (_selectedCell < 0 &#124;&#124; (_selectedCell > 0 && !cells.Contains(_selectedCell))) |
| 262 | assignment | 값을 대상에 대입합니다: _selectedHead = heads.FirstOrDefault() |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Contains(_selectedHead) |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.FirstOrDefault() |
| 262 | if | 조건에 따라 분기합니다: if (_selectedHead <= 0 &#124;&#124; !heads.Contains(_selectedHead)) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.RemoveWhere(head => !heads.Contains(head)) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Contains(head) |
| 265 | local-declaration | 지역 변수를 선언합니다: var allowAllCells = _inspectionFilterEnabled &#124;&#124; _inspectionMode == ResultEditMode; |
| 265 | variable-initializer | 변수의 초기값을 지정합니다: allowAllCells = _inspectionFilterEnabled &#124;&#124; _inspectionMode == ResultEditMode |
| 266 | if | 조건에 따라 분기합니다: if (_viewBasis == "CELL" && !allowAllCells && _selectedCell == 0) |
| 267 | assignment | 값을 대상에 대입합니다: _selectedCell = cells.FirstOrDefault() |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 268 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 268 | local-declaration | 지역 변수를 선언합니다: var viewValues = _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells; |
| 268 | variable-initializer | 변수의 초기값을 지정합니다: viewValues = _viewBasis == "HEAD" ? heads : allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { 0 }.Concat(cells).ToArray() |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { 0 }.Concat(cells) |
| 270 | conditional-expression | 조건에 따라 결과식을 선택합니다: allowAllCells ? new[] { 0 }.Concat(cells).ToArray() : cells |
| 271 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? _selectedHead : _selectedCell |
| 271 | local-declaration | 지역 변수를 선언합니다: var selectedViewNumber = _viewBasis == "HEAD" ? _selectedHead : _selectedCell; |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: selectedViewNumber = _viewBasis == "HEAD" ? _selectedHead : _selectedCell |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", viewValues) |
| 272 | local-declaration | 지역 변수를 선언합니다: var signature = _viewBasis + "&#124;" + string.Join(",", viewValues); |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: signature = _viewBasis + "&#124;" + string.Join(",", viewValues) |
| 273 | if | 조건에 따라 분기합니다: if (_viewChoiceSignature != signature) |
| 275 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = signature |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray() |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewValues.Select(number => new ViewChoice(_viewBasis, number)) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ViewChoice(_viewBasis, number) |
| 276 | local-declaration | 지역 변수를 선언합니다: var choices = viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray(); |
| 276 | variable-initializer | 변수의 초기값을 지정합니다: choices = viewValues.Select(number => new ViewChoice(_viewBasis, number)).ToArray() |
| 277 | assignment | 값을 대상에 대입합니다: CellSelector.ItemsSource = choices |
| 278 | assignment | 값을 대상에 대입합니다: CellSelector.SelectedItem = choices.FirstOrDefault(choice => choice.Number == selectedViewNumber) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choices.FirstOrDefault(choice => choice.Number == selectedViewNumber) |
| 280 | else | 앞 조건이 거짓인 경로입니다: else |
| 280 | if | 조건에 따라 분기합니다: if (CellSelector.SelectedItem is not ViewChoice choice &#124;&#124; choice.Number != selectedViewNumber &#124;&#124; choice.Basis != _viewBasis) |
| 282 | assignment | 값을 대상에 대입합니다: CellSelector.SelectedItem = (CellSelector.ItemsSource as IEnumerable<ViewChoice>)? .FirstOrDefault(item => item.Number == selectedViewNumber && item.Basis == _viewBasis) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault(item => item.Number == selectedViewNumber && item.Basis == _viewBasis) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", heads) |
| 286 | local-declaration | 지역 변수를 선언합니다: var inspectionHeadSignature = string.Join(",", heads); |
| 286 | variable-initializer | 변수의 초기값을 지정합니다: inspectionHeadSignature = string.Join(",", heads) |
| 287 | if | 조건에 따라 분기합니다: if (_inspectionHeadSignature != inspectionHeadSignature) |
| 289 | assignment | 값을 대상에 대입합니다: _inspectionHeadSignature = inspectionHeadSignature |
| 290 | assignment | 값을 대상에 대입합니다: InspectionHeadItems.ItemsSource = heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray() |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))).ToArray() |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads .Select(head => new InspectionHeadChoice(head, _inspectionHeads.Contains(head))) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InspectionHeadChoice(head, _inspectionHeads.Contains(head)) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Contains(head) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionHeadSelectionText() |
| 295 | assignment | 값을 대상에 대입합니다: CellBasisMode.IsChecked = _viewBasis == "CELL" |
| 296 | assignment | 값을 대상에 대입합니다: HeadBasisMode.IsChecked = _viewBasis == "HEAD" |
| 297 | assignment | 값을 대상에 대입합니다: InspectionBasisMode.IsChecked = _inspectionFilterEnabled |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 301 | assignment | 값을 대상에 대입합니다: _updating = false |
| 301 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Refresh"]
 N0["L235 if"]
 M -->|포함| N0
 N1["L237 try"]
 M -->|포함| N1
 N2["L246 if"]
 N1 -->|포함| N2
 N3["L254 if"]
 N2 -->|포함| N3
 N4["L261 if"]
 N1 -->|포함| N4
 N5["L262 if"]
 N1 -->|포함| N5
 N6["L266 if"]
 N1 -->|포함| N6
 N7["L273 if"]
 N1 -->|포함| N7
 N8["L280 else"]
 N7 -->|포함| N8
 N9["L280 if"]
 N7 -->|포함| N9
 N10["L287 if"]
 N1 -->|포함| N10
 N11["L301 finally"]
 N1 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellSelector_SelectionChanged` · L304–320

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:304–320](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L304-L320)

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
| 317 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:419 |
| 319 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 306 | if | 조건에 따라 분기합니다: if (_updating &#124;&#124; CellSelector.SelectedItem is not ViewChoice choice &#124;&#124; choice.Basis != _viewBasis) |
| 306 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 307 | if | 조건에 따라 분기합니다: if (_viewBasis == "HEAD") |
| 309 | if | 조건에 따라 분기합니다: if (choice.Number == _selectedHead) |
| 309 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 310 | assignment | 값을 대상에 대입합니다: _selectedHead = choice.Number |
| 312 | else | 앞 조건이 거짓인 경로입니다: else |
| 314 | if | 조건에 따라 분기합니다: if (choice.Number == _selectedCell) |
| 314 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 315 | assignment | 값을 대상에 대입합니다: _selectedCell = choice.Number |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 318 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CellSelector_SelectionChanged"]
 N0["L306 if"]
 M -->|포함| N0
 N1["L307 if"]
 M -->|포함| N1
 N2["L309 if"]
 N1 -->|포함| N2
 N3["L312 else"]
 N1 -->|포함| N3
 N4["L314 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GlassCellPreviewLabel_Click` · L322–330

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:322–330](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L322-L330)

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
| 325 | _snapshot.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 327 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:419 |
| 329 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 324 | if | 조건에 따라 분기합니다: if (sender is not Button { Tag: int cellNo }) |
| 324 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Any(point => point.CellNo == cellNo) |
| 325 | if | 조건에 따라 분기합니다: if (cellNo <= 0 &#124;&#124; !_snapshot.Points.Any(point => point.CellNo == cellNo)) |
| 325 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 326 | assignment | 값을 대상에 대입합니다: _selectedCell = cellNo |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 328 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GlassCellPreviewLabel_Click"]
 N0["L324 if"]
 M -->|포함| N0
 N1["L325 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellBasisMode_Click` · L332–332

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L332-L332)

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
| 332 | SetViewBasis | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:378 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetViewBasis("CELL") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HeadBasisMode_Click` · L333–333

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L333-L333)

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
| 333 | SetViewBasis | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetViewBasis(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:378 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetViewBasis("HEAD") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionBasisMode_Click` · L334–346

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:334–346](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L334-L346)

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
| 339 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:361 |
| 343 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 343 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 343 | _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 343 | _snapshot.Points.Select(point => point.CellNo).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 343 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 345 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 336 | assignment | 값을 대상에 대입합니다: _inspectionFilterEnabled = InspectionBasisMode.IsChecked == true |
| 337 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |
| 340 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 342 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled && _viewBasis == "CELL" && _selectedCell == 0) |
| 343 | assignment | 값을 대상에 대입합니다: _selectedCell = _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault() |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order().FirstOrDefault() |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct().Order() |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0).Distinct() |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo).Where(cell => cell > 0) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(point => point.CellNo) |
| 344 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = "" |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionBasisMode_Click"]
 N0["L337 if"]
 M -->|포함| N0
 N1["L342 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultEditOnlyNg` · L348–348

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:348–348](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L348-L348)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.ResultEditOnlyNg |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultEditLevel` · L349–350

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:349–350](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L349-L350)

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
| 349 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == ResultEditMode && ResultLevelBasisMode.IsChecked == true ? ResultLevelSelector.SelectedIndex : -1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasResultViewFilter` · L351–352

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:351–352](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L351-L352)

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
| 351 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultEditViewFilter_Click` · L354–354

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L354-L354)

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
| 354 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:361 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultLevelSelector_SelectionChanged` · L356–359

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:356–359](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L356-L359)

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
| 358 | RefreshResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:361 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshResultEditViewFilters() |
| 358 | if | 조건에 따라 분기합니다: if (ResultEditLevel >= 0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultLevelSelector_SelectionChanged"]
 N0["L358 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshResultEditViewFilters` · L361–367

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:361–367](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L361-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshResultEditViewFilters() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:339–339](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L339-L339) | RefreshResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L354-L354) | RefreshResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:358–358](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L358-L358) | RefreshResultEditViewFilters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 365 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1140 |
| 366 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1112 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 363 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode) |
| 363 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 364 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.Visibility = ResultLevelBasisMode.IsChecked == true ? Visibility.Visible : Visibility.Collapsed |
| 364 | conditional-expression | 조건에 따라 결과식을 선택합니다: ResultLevelBasisMode.IsChecked == true ? Visibility.Visible : Visibility.Collapsed |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshResultEditViewFilters"]
 N0["L363 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetResultEditViewFilters` · L369–376

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:369–376](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L369-L376)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:401–401](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L401-L401) | ResetResultEditViewFilters | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1037–1037](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1037-L1037) | ResetResultEditViewFilters | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 371 | assignment | 값을 대상에 대입합니다: _inspectionFilterEnabled = false |
| 372 | assignment | 값을 대상에 대입합니다: OnlyNgBasisMode.IsChecked = false |
| 373 | assignment | 값을 대상에 대입합니다: ResultLevelBasisMode.IsChecked = false |
| 374 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.SelectedIndex = 0 |
| 375 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.Visibility = Visibility.Collapsed |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetViewBasis` · L378–386

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:378–386](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L378-L386)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L332-L332) | SetViewBasis | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L333-L333) | SetViewBasis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 383 | ClearTransientMapSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:419 |
| 385 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 380 | if | 조건에 따라 분기합니다: if (_viewBasis == basis) |
| 380 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 381 | assignment | 값을 대상에 대입합니다: _viewBasis = basis |
| 382 | assignment | 값을 대상에 대입합니다: _viewChoiceSignature = "" |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearTransientMapSelection() |
| 384 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetViewBasis"]
 N0["L380 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionModeSelector_SelectionChanged` · L388–414

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:388–414](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L388-L414)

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
| 394 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:100 |
| 395 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 401 | ResetResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:369 |
| 407 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:486 |
| 408 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |
| 409 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1112 |
| 412 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:486 |
| 413 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:473 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 390 | if | 조건에 따라 분기합니다: if (InspectionModeSelector.SelectedItem is not string mode) |
| 390 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 391 | local-declaration | 지역 변수를 선언합니다: var previousMode = _inspectionMode; |
| 391 | variable-initializer | 변수의 초기값을 지정합니다: previousMode = _inspectionMode |
| 392 | if | 조건에 따라 분기합니다: if (previousMode != mode) |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 396 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 398 | assignment | 값을 대상에 대입합니다: _inspectionMode = mode |
| 399 | if | 조건에 따라 분기합니다: if (mode == ResultEditMode &#124;&#124; previousMode == ResultEditMode) |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetResultEditViewFilters() |
| 402 | if | 조건에 따라 분기합니다: if (mode == ResultEditMode) |
| 404 | assignment | 값을 대상에 대입합니다: _viewBasis = "CELL" |
| 405 | assignment | 값을 대상에 대입합니다: _selectedCell = 0 |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 410 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionModeSelector_SelectionChanged"]
 N0["L390 if"]
 M -->|포함| N0
 N1["L392 if"]
 M -->|포함| N1
 N2["L399 if"]
 M -->|포함| N2
 N3["L402 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UsesModeDefinedInspectionTargets` · L416–417

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:416–417](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L416-L417)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:476–476](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L476-L476) | UsesModeDefinedInspectionTargets | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearTransientMapSelection` · L419–425

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:419–425](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L419-L425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ClearTransientMapSelection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L317-L317) | ClearTransientMapSelection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:327–327](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L327-L327) | ClearTransientMapSelection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:383–383](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L383-L383) | ClearTransientMapSelection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 424 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 423 | if | 조건에 따라 분기합니다: if (_inspectionMode is not ("SELECT SHOT" or "SELECT LINE")) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ClearTransientMapSelection"]
 N0["L423 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionHeadToggle_Click` · L427–434

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:427–434](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L427-L434)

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
| 430 | _inspectionHeads.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 431 | _inspectionHeads.Remove | resolved | bool System.Collections.Generic.HashSet<int>.Remove(int) |
| 432 | UpdateInspectionHeadSelectionText | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:436 |
| 433 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:473 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 429 | if | 조건에 따라 분기합니다: if (sender is not ToggleButton { Tag: int head } toggle) |
| 429 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Add(head) |
| 430 | if | 조건에 따라 분기합니다: if (toggle.IsChecked == true) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Remove(head) |
| 431 | else | 앞 조건이 거짓인 경로입니다: else |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionHeadSelectionText() |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionHeadToggle_Click"]
 N0["L429 if"]
 M -->|포함| N0
 N1["L430 if"]
 M -->|포함| N1
 N2["L431 else"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateInspectionHeadSelectionText` · L436–446

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:436–446](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L436-L446)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionHeadSelectionText() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:293–293](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L293-L293) | UpdateInspectionHeadSelectionText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:432–432](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L432-L432) | UpdateInspectionHeadSelectionText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 439 | _inspectionHeads.Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 439 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 443 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 443 | heads.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 438 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 438 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().ToArray() |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 439 | local-declaration | 지역 변수를 선언합니다: var heads = _inspectionHeads.Order().ToArray(); |
| 439 | variable-initializer | 변수의 초기값을 지정합니다: heads = _inspectionHeads.Order().ToArray() |
| 440 | assignment | 값을 대상에 대입합니다: InspectionHeadSelectionText.Text = heads.Length switch { 0 => "선택 없음", <= 3 => string.Join(", ", heads.Select(head => $"H{head:00}")), _ => $"H{heads[0]:00} 외 {heads.Length - 1}" } |
| 440 | switch-expression | 값별 결과식을 선택합니다: heads.Length switch { 0 => "선택 없음", <= 3 => string.Join(", ", heads.Select(head => $"H{head:00}")), _ => $"H{heads[0]:00} 외 {heads.Length - 1}" } |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", heads.Select(head => $"H{head:00}")) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(head => $"H{head:00}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateInspectionHeadSelectionText"]
 N0["L438 if"]
 M -->|포함| N0
 N1["L440 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RoughScope_Click` · L448–452

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:448–452](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L448-L452)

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
| 450 | UpdateInspectionOptions | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:486 |
| 451 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:473 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInspectionOptions() |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionOption_Click` · L454–454

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:454–454](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L454-L454)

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
| 454 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:473 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeamSelector_SelectionChanged` · L455–455

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:455–455](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L455-L455)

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
| 455 | RefreshInspectionView | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:473 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectionScope_Click` · L457–471

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:457–471](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L457-L471)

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
| 462 | nameof | unresolved | None |
| 463 | nameof | unresolved | None |
| 468 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 470 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 459 | if | 조건에 따라 분기합니다: if (sender is not RadioButton button) |
| 459 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 460 | local-declaration | 지역 변수를 선언합니다: var scope = button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" }; |
| 460 | switch-expression | 값별 결과식을 선택합니다: button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" } |
| 460 | variable-initializer | 변수의 초기값을 지정합니다: scope = button.Name switch { nameof(SelectionGlassScope) => "GLASS", nameof(SelectionHeadScope) => "HEAD", _ => "CELL" } |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(SelectionGlassScope) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(SelectionHeadScope) |
| 466 | if | 조건에 따라 분기합니다: if (_selectionScope == scope) |
| 466 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 467 | assignment | 값을 대상에 대입합니다: _selectionScope = scope |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 469 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectionScope_Click"]
 N0["L459 if"]
 M -->|포함| N0
 N1["L460 switch-expression"]
 M -->|포함| N1
 N2["L466 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshInspectionView` · L473–484

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:473–484](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L473-L484)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionView() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:413–413](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L413-L413) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:433–433](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L433-L433) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:451–451](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L451-L451) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:454–454](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L454-L454) | RefreshInspectionView | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:455–455](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L455-L455) | RefreshInspectionView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 476 | UsesModeDefinedInspectionTargets | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.UsesModeDefinedInspectionTargets(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:416 |
| 480 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 483 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 475 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; _updating) |
| 475 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UsesModeDefinedInspectionTargets(_inspectionMode) |
| 476 | if | 조건에 따라 분기합니다: if (UsesModeDefinedInspectionTargets(_inspectionMode)) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 481 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshInspectionView"]
 N0["L475 if"]
 M -->|포함| N0
 N1["L476 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateInspectionOptions` · L486–500

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:486–500](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L486-L500)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateInspectionOptions() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L131-L131) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L298-L298) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:407–407](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L407-L407) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:412–412](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L412-L412) | UpdateInspectionOptions | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:450–450](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L450-L450) | UpdateInspectionOptions | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 488 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 488 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 489 | assignment | 값을 대상에 대입합니다: RoughOptionsPanel.Visibility = _inspectionMode == "ROUGH" ? Visibility.Visible : Visibility.Collapsed |
| 489 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == "ROUGH" ? Visibility.Visible : Visibility.Collapsed |
| 490 | assignment | 값을 대상에 대입합니다: FineOptionsPanel.Visibility = _inspectionMode == "FINE" ? Visibility.Visible : Visibility.Collapsed |
| 490 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == "FINE" ? Visibility.Visible : Visibility.Collapsed |
| 491 | assignment | 값을 대상에 대입합니다: SelectionOptionsPanel.Visibility = _inspectionMode is "SELECT SHOT" or "SELECT LINE" ? Visibility.Visible : Visibility.Collapsed |
| 491 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode is "SELECT SHOT" or "SELECT LINE" ? Visibility.Visible : Visibility.Collapsed |
| 494 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 494 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 495 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 495 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 496 | assignment | 값을 대상에 대입합니다: ResultEditDetailsPanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 496 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 497 | assignment | 값을 대상에 대입합니다: ResultEditCopyReferencePanel.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 497 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |
| 498 | assignment | 값을 대상에 대입합니다: InspectionMethodPanel.Visibility = editing ? Visibility.Collapsed : Visibility.Visible |
| 498 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Collapsed : Visibility.Visible |
| 499 | assignment | 값을 대상에 대입합니다: ResultEditViewFilters.Visibility = editing ? Visibility.Visible : Visibility.Collapsed |
| 499 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? Visibility.Visible : Visibility.Collapsed |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateInspectionOptions"]
 N0["L488 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMap_SelectionRequested` · L502–527

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:502–527](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L502-L527)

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
| 506 | TryBlockFineSelectionChange | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryBlockFineSelectionChange(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:624 |
| 507 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 507 | TryChangeRoughRepresentative | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryChangeRoughRepresentative(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:649 |
| 510 | ApplyScopedSelection | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ApplyScopedSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:531 |
| 513 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 515 | _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 515 | _renderedResultPoints.Where(IsLoadedResultShot).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 515 | _renderedResultPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 519 | resultKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 520 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 520 | _selected.Remove | resolved | bool System.Collections.Generic.HashSet<string>.Remove(string) |
| 521 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 524 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 525 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138 |
| 526 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1112 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 504 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider?.IsSampleReviewActive == true) |
| 504 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 505 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode && _sampleResultPending) |
| 505 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryBlockFineSelectionChange(e) |
| 506 | if | 조건에 따라 분기합니다: if (TryBlockFineSelectionChange(e)) |
| 506 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(sender, ResultMap) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryChangeRoughRepresentative(e) |
| 507 | if | 조건에 따라 분기합니다: if (ReferenceEquals(sender, ResultMap) && TryChangeRoughRepresentative(e)) |
| 507 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 508 | if | 조건에 따라 분기합니다: if (_inspectionMode is "SELECT SHOT" or "SELECT LINE") |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScopedSelection(e) |
| 511 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 513 | if | 조건에 따라 분기합니다: if (!e.Additive) |
| 514 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null |
| 514 | local-declaration | 지역 변수를 선언합니다: var resultKeys = _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null; |
| 514 | variable-initializer | 변수의 초기값을 지정합니다: resultKeys = _inspectionMode == ResultEditMode ? _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) : null |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsLoadedResultShot).Select(point => point.Key) |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedResultPoints.Where(IsLoadedResultShot) |
| 517 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in e.Keys) |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: resultKeys.Contains(key) |
| 519 | continue | 다음 반복으로 진행합니다: continue; |
| 519 | if | 조건에 따라 분기합니다: if (resultKeys is not null && !resultKeys.Contains(key)) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(key) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Remove(key) |
| 520 | if | 조건에 따라 분기합니다: if (e.Toggle && !_selected.Add(key)) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(key) |
| 521 | else | 앞 조건이 거짓인 경로입니다: else |
| 521 | if | 조건에 따라 분기합니다: if (!e.Toggle) |
| 523 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 523 | if | 조건에 따라 분기합니다: if (e.ClearFocus) |
| 524 | assignment | 값을 대상에 대입합니다: _focusKey = e.FocusKey |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(e.FocusKey) |
| 524 | else | 앞 조건이 거짓인 경로입니다: else |
| 524 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(e.FocusKey)) |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 526 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultMap_SelectionRequested"]
 N0["L504 if"]
 M -->|포함| N0
 N1["L505 if"]
 M -->|포함| N1
 N2["L506 if"]
 M -->|포함| N2
 N3["L507 if"]
 M -->|포함| N3
 N4["L508 if"]
 M -->|포함| N4
 N5["L513 if"]
 M -->|포함| N5
 N6["L517 foreach"]
 M -->|포함| N6
 N7["L519 if"]
 N6 -->|포함| N7
 N8["L520 if"]
 N6 -->|포함| N8
 N9["L521 else"]
 N8 -->|포함| N9
 N10["L521 if"]
 N8 -->|포함| N10
 N11["L523 if"]
 M -->|포함| N11
 N12["L524 else"]
 N11 -->|포함| N12
 N13["L524 if"]
 N11 -->|포함| N13
 N14["L526 if"]
 M -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleReviewResultsChanged` · L529–529

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:529–529](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L529-L529)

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
| 529 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1140 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyScopedSelection` · L531–543

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:531–543](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L531-L543)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:510–510](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L510-L510) | ApplyScopedSelection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 533 | ExpandScopedSelectionKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ExpandScopedSelectionKeys(System.Collections.Generic.IReadOnlyList<string>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:545 |
| 534 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 535 | expanded.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 536 | _selected.ExceptWith | resolved | void System.Collections.Generic.HashSet<string>.ExceptWith(System.Collections.Generic.IEnumerable<string>) |
| 538 | _selected.UnionWith | resolved | void System.Collections.Generic.HashSet<string>.UnionWith(System.Collections.Generic.IEnumerable<string>) |
| 541 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 542 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandScopedSelectionKeys(e.Keys) |
| 533 | local-declaration | 지역 변수를 선언합니다: var expanded = ExpandScopedSelectionKeys(e.Keys); |
| 533 | variable-initializer | 변수의 초기값을 지정합니다: expanded = ExpandScopedSelectionKeys(e.Keys) |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 534 | if | 조건에 따라 분기합니다: if (!e.Additive) |
| 535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: expanded.All(_selected.Contains) |
| 535 | if | 조건에 따라 분기합니다: if (e.Toggle && expanded.Count > 0 && expanded.All(_selected.Contains)) |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.ExceptWith(expanded) |
| 537 | else | 앞 조건이 거짓인 경로입니다: else |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.UnionWith(expanded) |
| 540 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 540 | if | 조건에 따라 분기합니다: if (e.ClearFocus) |
| 541 | assignment | 값을 대상에 대입합니다: _focusKey = e.FocusKey |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(e.FocusKey) |
| 541 | else | 앞 조건이 거짓인 경로입니다: else |
| 541 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(e.FocusKey)) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyScopedSelection"]
 N0["L534 if"]
 M -->|포함| N0
 N1["L535 if"]
 M -->|포함| N1
 N2["L537 else"]
 N1 -->|포함| N2
 N3["L540 if"]
 M -->|포함| N3
 N4["L541 else"]
 N3 -->|포함| N4
 N5["L541 if"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExpandScopedSelectionKeys` · L545–604

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:545–604](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L545-L604)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:533–533](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L533-L533) | ExpandScopedSelectionKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 547 | requestedKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 548 | _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 548 | _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 548 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 549 | IsInspectionCandidate | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsInspectionCandidate(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:886 |
| 552 | candidates.Where(point => requested.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 552 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 552 | requested.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 553 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 555 | BuildCellModelIdentities | resolved | System.Collections.Generic.Dictionary<int, string> Drilling.UI.Views.CManualInspectionSampleView.BuildCellModelIdentities(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:606 |
| 559 | anchors.Select(point => point.Key) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 559 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 563 | anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<(string? Model, int Row, int Column, int BeamNo)>.ToHashSet<(string? Model, int Row, int Column, int BeamNo)>() |
| 563 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (string? Model, int Row, int Column, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (string? Model, int Row, int Column, int BeamNo)>) |
| 564 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 565 | candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 565 | candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 565 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 565 | locations.Contains | resolved | bool System.Collections.Generic.HashSet<(string? Model, int Row, int Column, int BeamNo)>.Contains((string? Model, int Row, int Column, int BeamNo)) |
| 566 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 570 | anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>.ToHashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>() |
| 570 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int Column, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int Column, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int Column, int BeamNo)>) |
| 571 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 572 | candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 572 | candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 572 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 572 | headLocations.Contains | resolved | bool System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int Column, int BeamNo)>.Contains((int HeadNo, string? Model, int Row, int Column, int BeamNo)) |
| 573 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 579 | anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int CellNo, int Row, int BeamNo)>.ToHashSet<(int CellNo, int Row, int BeamNo)>() |
| 579 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int Row, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int Row, int BeamNo)>) |
| 580 | candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 580 | candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 580 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 580 | cellLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int Row, int BeamNo)>.Contains((int CellNo, int Row, int BeamNo)) |
| 585 | anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int BeamNo)>.ToHashSet<(int HeadNo, string? Model, int Row, int BeamNo)>() |
| 585 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<(int HeadNo, string? Model, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int HeadNo, string? Model, int Row, int BeamNo)>) |
| 586 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 587 | candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 587 | candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 587 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 587 | headLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int HeadNo, string? Model, int Row, int BeamNo)>.Contains((int HeadNo, string? Model, int Row, int BeamNo)) |
| 588 | models.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |
| 592 | anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 592 | anchors.Select(point => point.DesignYmm).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<double> System.Collections.Generic.IEnumerable<double>.Order<double>() |
| 592 | anchors.Select(point => point.DesignYmm).Distinct | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Distinct<double>() |
| 592 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double>) |
| 601 | anchors.Select(point => point.BeamNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 601 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 602 | candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 602 | candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 602 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 602 | selectedBeams.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 602 | IsSelectedGlassLine | resolved | bool IsSelectedGlassLine(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:593 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 547 | local-declaration | 지역 변수를 선언합니다: var requested = requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 547 | variable-initializer | 변수의 초기값을 지정합니다: requested = requestedKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 548 | local-declaration | 지역 변수를 선언합니다: var candidates = _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 548 | variable-initializer | 변수의 초기값을 지정합니다: candidates = _snapshot.Points .Where(point => IsInspectionCandidate(point) && !point.IsMasked) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsInspectionCandidate(point) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => requested.Contains(point.Key)).ToArray() |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => requested.Contains(point.Key)) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.Contains(point.Key) |
| 552 | local-declaration | 지역 변수를 선언합니다: var anchors = candidates.Where(point => requested.Contains(point.Key)).ToArray(); |
| 552 | variable-initializer | 변수의 초기값을 지정합니다: anchors = candidates.Where(point => requested.Contains(point.Key)).ToArray() |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 553 | if | 조건에 따라 분기합니다: if (anchors.Length == 0) |
| 553 | return | 호출자에게 값 또는 제어를 반환합니다: return new(StringComparer.OrdinalIgnoreCase); |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCellModelIdentities(candidates) |
| 555 | local-declaration | 지역 변수를 선언합니다: var models = BuildCellModelIdentities(candidates); |
| 555 | variable-initializer | 변수의 초기값을 지정합니다: models = BuildCellModelIdentities(candidates) |
| 556 | if | 조건에 따라 분기합니다: if (_inspectionMode == "SELECT SHOT") |
| 558 | if | 조건에 따라 분기합니다: if (_selectionScope == "CELL") |
| 559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.Key) |
| 559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 559 | return | 호출자에게 값 또는 제어를 반환합니다: return anchors.Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 561 | if | 조건에 따라 분기합니다: if (_selectionScope == "GLASS") |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 563 | local-declaration | 지역 변수를 선언합니다: var locations = anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet(); |
| 563 | variable-initializer | 변수의 초기값을 지정합니다: locations = anchors.Select(point => ( Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key) |
| 565 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => locations.Contains(( models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 570 | local-declaration | 지역 변수를 선언합니다: var headLocations = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet(); |
| 570 | variable-initializer | 변수의 초기값을 지정합니다: headLocations = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)).ToHashSet() |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo)) |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key) |
| 572 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => headLocations.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.Column, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 577 | if | 조건에 따라 분기합니다: if (_selectionScope == "CELL") |
| 579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet() |
| 579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)) |
| 579 | local-declaration | 지역 변수를 선언합니다: var cellLines = anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet(); |
| 579 | variable-initializer | 변수의 초기값을 지정합니다: cellLines = anchors.Select(point => (point.CellNo, point.Row, point.BeamNo)).ToHashSet() |
| 580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) |
| 580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellLines.Contains((point.CellNo, point.Row, point.BeamNo)) |
| 580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key) |
| 580 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => cellLines.Contains((point.CellNo, point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 583 | if | 조건에 따라 분기합니다: if (_selectionScope == "HEAD") |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet() |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)) |
| 585 | local-declaration | 지역 변수를 선언합니다: var headLines = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet(); |
| 585 | variable-initializer | 변수의 초기값을 지정합니다: headLines = anchors.Select(point => ( point.HeadNo, Model: models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)).ToHashSet() |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo)) |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key) |
| 587 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => headLines.Contains(( point.HeadNo, models.GetValueOrDefault(point.CellNo), point.Row, point.BeamNo))) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: models.GetValueOrDefault(point.CellNo) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray() |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct().Order() |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm).Distinct() |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.DesignYmm) |
| 592 | local-declaration | 지역 변수를 선언합니다: var glassLineYs = anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray(); |
| 592 | variable-initializer | 변수의 초기값을 지정합니다: glassLineYs = anchors.Select(point => point.DesignYmm).Distinct().Order().ToArray() |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.BeamNo).ToHashSet() |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.BeamNo) |
| 601 | local-declaration | 지역 변수를 선언합니다: var selectedBeams = anchors.Select(point => point.BeamNo).ToHashSet(); |
| 601 | variable-initializer | 변수의 초기값을 지정합니다: selectedBeams = anchors.Select(point => point.BeamNo).ToHashSet() |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedBeams.Contains(point.BeamNo) |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSelectedGlassLine(point.DesignYmm) |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key) |
| 602 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(point => selectedBeams.Contains(point.BeamNo) && IsSelectedGlassLine(point.DesignYmm)) .Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExpandScopedSelectionKeys"]
 N0["L553 if"]
 M -->|포함| N0
 N1["L556 if"]
 M -->|포함| N1
 N2["L558 if"]
 N1 -->|포함| N2
 N3["L561 if"]
 N1 -->|포함| N3
 N4["L577 if"]
 M -->|포함| N4
 N5["L583 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsSelectedGlassLine` · L593–600

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:593–600](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L593-L600)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:602–602](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L602-L602) | IsSelectedGlassLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 595 | Array.BinarySearch | resolved | int System.Array.BinarySearch<double>(double[], double) |
| 598 | Math.Abs | resolved | double System.Math.Abs(double) |
| 599 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.BinarySearch(glassLineYs, designY) |
| 595 | local-declaration | 지역 변수를 선언합니다: var index = Array.BinarySearch(glassLineYs, designY); |
| 595 | variable-initializer | 변수의 초기값을 지정합니다: index = Array.BinarySearch(glassLineYs, designY) |
| 596 | if | 조건에 따라 분기합니다: if (index >= 0) |
| 596 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 597 | assignment | 값을 대상에 대입합니다: index = ~index |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(glassLineYs[index] - designY) |
| 598 | return | 호출자에게 값 또는 제어를 반환합니다: return index < glassLineYs.Length && Math.Abs(glassLineYs[index] - designY) <= GlassLineToleranceMm &#124;&#124; index > 0 && Math.Abs(glassLineYs[index - 1] - designY) <= GlassLineToleranceMm; |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(glassLineYs[index - 1] - designY) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsSelectedGlassLine"]
 N0["L596 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCellModelIdentities` · L606–622

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:606–622](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L606-L622)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:555–555](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L555-L555) | BuildCellModelIdentities | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 609 | _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary | resolved | System.Collections.Generic.Dictionary<int, string> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, int, string>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>, string>) |
| 609 | _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiCellLayout>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.GroupBy<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 609 | _snapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 612 | group.First | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.First<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 613 | new Dictionary<int, string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary(System.Collections.Generic.IDictionary<int, string>) |
| 614 | points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 616 | result.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<int, string>.ContainsKey(int) |
| 617 | cell.Max | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Max<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 618 | cell.Max | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Max<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}") |
| 609 | local-declaration | 지역 변수를 선언합니다: var explicitModels = _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}"); |
| 609 | variable-initializer | 변수의 초기값을 지정합니다: explicitModels = _snapshot.CellLayouts .Where(layout => layout.CellNo > 0 && layout.ModelType > 0) .GroupBy(layout => layout.CellNo) .ToDictionary(group => group.Key, group => $"MODEL:{group.First().ModelType}") |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, string>(explicitModels) |
| 613 | local-declaration | 지역 변수를 선언합니다: var result = new Dictionary<int, string>(explicitModels); |
| 613 | variable-initializer | 변수의 초기값을 지정합니다: result = new Dictionary<int, string>(explicitModels) |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => point.CellNo) |
| 614 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in points.GroupBy(point => point.CellNo)) |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.ContainsKey(cell.Key) |
| 616 | continue | 다음 반복으로 진행합니다: continue; |
| 616 | if | 조건에 따라 분기합니다: if (result.ContainsKey(cell.Key)) |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.Max(point => point.Row) |
| 617 | local-declaration | 지역 변수를 선언합니다: var rows = cell.Max(point => point.Row) + 1; |
| 617 | variable-initializer | 변수의 초기값을 지정합니다: rows = cell.Max(point => point.Row) + 1 |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.Max(point => point.Column) |
| 618 | local-declaration | 지역 변수를 선언합니다: var columns = cell.Max(point => point.Column) + 1; |
| 618 | variable-initializer | 변수의 초기값을 지정합니다: columns = cell.Max(point => point.Column) + 1 |
| 619 | assignment | 값을 대상에 대입합니다: result[cell.Key] = $"GRID:{rows}x{columns}" |
| 621 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCellModelIdentities"]
 N0["L614 foreach"]
 M -->|포함| N0
 N1["L616 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryBlockFineSelectionChange` · L624–647

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:624–647](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L624-L647)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:506–506](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L506-L506) | TryBlockFineSelectionChange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 629 | e.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 630 | _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 630 | _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 630 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 630 | requestedKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 636 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:775 |
| 637 | candidates.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 637 | fineTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 638 | candidates.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 638 | fineTargets.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 642 | FineSelectionBlockedNotice | resolved · 동적 구현 선택 가능 | void System.Action<string, string>.Invoke(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 626 | if | 조건에 따라 분기합니다: if (_inspectionMode != "FINE" &#124;&#124; e.Keys.Count == 0) |
| 627 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 629 | local-declaration | 지역 변수를 선언합니다: var requestedKeys = e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 629 | variable-initializer | 변수의 초기값을 지정합니다: requestedKeys = e.Keys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requestedKeys.Contains(point.Key) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 630 | local-declaration | 지역 변수를 선언합니다: var candidates = _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 630 | variable-initializer | 변수의 초기값을 지정합니다: candidates = _snapshot.Points.Where(point => requestedKeys.Contains(point.Key)) .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 633 | if | 조건에 따라 분기합니다: if (candidates.Length == 0) |
| 634 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 636 | local-declaration | 지역 변수를 선언합니다: var fineTargets = GetInspectionProjection().TargetKeys; |
| 636 | variable-initializer | 변수의 초기값을 지정합니다: fineTargets = GetInspectionProjection().TargetKeys |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Count(candidate => !fineTargets.Contains(candidate.Key)) |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fineTargets.Contains(candidate.Key) |
| 637 | local-declaration | 지역 변수를 선언합니다: var additions = candidates.Count(candidate => !fineTargets.Contains(candidate.Key)); |
| 637 | variable-initializer | 변수의 초기값을 지정합니다: additions = candidates.Count(candidate => !fineTargets.Contains(candidate.Key)) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Count(candidate => fineTargets.Contains(candidate.Key)) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fineTargets.Contains(candidate.Key) |
| 638 | conditional-expression | 조건에 따라 결과식을 선택합니다: e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0 |
| 638 | local-declaration | 지역 변수를 선언합니다: var removals = e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0; |
| 638 | variable-initializer | 변수의 초기값을 지정합니다: removals = e.Toggle ? candidates.Count(candidate => fineTargets.Contains(candidate.Key)) : 0 |
| 639 | if | 조건에 따라 분기합니다: if (additions == 0 && removals == 0) |
| 640 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FineSelectionBlockedNotice( "FINE 검사 대상 변경 불가", "FINE MODE에서는 검사 대상 SHOT을 추가하거나 해제할 수 없습니다.\n\n" + "검사 대상을 직접 변경하려면 MODE를 SELECT SHOT 또는 SELECT LINE으로 변경해 주세요.") |
| 646 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryBlockFineSelectionChange"]
 N0["L626 if"]
 M -->|포함| N0
 N1["L633 if"]
 M -->|포함| N1
 N2["L639 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryChangeRoughRepresentative` · L649–681

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:649–681](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L649-L681)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:507–507](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L507-L507) | TryChangeRoughRepresentative | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 654 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 655 | point.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 658 | _inspectionPreview.SelectableShots.FirstOrDefault | resolved | Drilling.UI.Views.CSampleInspectionTarget? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.FirstOrDefault<Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, bool>) |
| 659 | PreviewTargetMatchesPoint | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.PreviewTargetMatchesPoint(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:867 |
| 664 | _inspectionPreview.Targets.FirstOrDefault | resolved | Drilling.UI.Views.CSampleInspectionTarget? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.FirstOrDefault<Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, bool>) |
| 666 | SamePreviewTarget | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.SamePreviewTarget(Drilling.UI.Views.CSampleInspectionTarget, Drilling.UI.Views.CSampleInspectionTarget) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:873 |
| 672 | RoughReferenceConfirmation | resolved · 동적 구현 선택 가능 | bool System.Func<string, string, bool>.Invoke(string, string) |
| 677 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 679 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 651 | if | 조건에 따라 분기합니다: if (_inspectionMode != "ROUGH" &#124;&#124; e.Keys.Count != 1 &#124;&#124; e.Additive &#124;&#124; e.Toggle) |
| 652 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)) |
| 654 | local-declaration | 지역 변수를 선언합니다: var requestedPoint = _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)); |
| 654 | variable-initializer | 변수의 초기값을 지정합니다: requestedPoint = _snapshot.Points.FirstOrDefault(point => point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase)) |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.Key.Equals(e.Keys[0], StringComparison.OrdinalIgnoreCase) |
| 656 | if | 조건에 따라 분기합니다: if (requestedPoint is null) |
| 657 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)) |
| 658 | local-declaration | 지역 변수를 선언합니다: var candidate = _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)); |
| 658 | variable-initializer | 변수의 초기값을 지정합니다: candidate = _inspectionPreview.SelectableShots.FirstOrDefault(shot => PreviewTargetMatchesPoint(shot, requestedPoint)) |
| 659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PreviewTargetMatchesPoint(shot, requestedPoint) |
| 660 | if | 조건에 따라 분기합니다: if (candidate is null) |
| 661 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 663 | local-declaration | 지역 변수를 선언합니다: var headCellScope = RoughHeadCellScope.IsChecked == true; |
| 663 | variable-initializer | 변수의 초기값을 지정합니다: headCellScope = RoughHeadCellScope.IsChecked == true |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)) |
| 664 | local-declaration | 지역 변수를 선언합니다: var current = _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)); |
| 664 | variable-initializer | 변수의 초기값을 지정합니다: current = _inspectionPreview.Targets.FirstOrDefault(shot => shot.HeadNo == candidate.HeadNo && (!headCellScope &#124;&#124; shot.CellNo == candidate.CellNo)) |
| 666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamePreviewTarget(current, candidate) |
| 666 | if | 조건에 따라 분기합니다: if (current is null &#124;&#124; SamePreviewTarget(current, candidate)) |
| 667 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 669 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00} {current.Sho |
| 669 | local-declaration | 지역 변수를 선언합니다: var message = headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00 |
| 669 | variable-initializer | 변수의 초기값을 지정합니다: message = headCellScope ? $"H{candidate.HeadNo:00}가 가공하는 CELL {candidate.CellNo:00}의 ROUGH 측정 기준 SHOT을 {current.ShotName} → {candidate.ShotName}로 변경하시겠습니까?" : $"H{candidate.HeadNo:00}의 ROUGH 측정 기준 SHOT을 CELL {current.CellNo:00} {c |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoughReferenceConfirmation("ROUGH 기준 SHOT 변경", message) |
| 672 | if | 조건에 따라 분기합니다: if (!RoughReferenceConfirmation("ROUGH 기준 SHOT 변경", message)) |
| 673 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 675 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? "HEAD_CELL" : "HEAD" |
| 675 | local-declaration | 지역 변수를 선언합니다: var scope = headCellScope ? "HEAD_CELL" : "HEAD"; |
| 675 | variable-initializer | 변수의 초기값을 지정합니다: scope = headCellScope ? "HEAD_CELL" : "HEAD" |
| 676 | assignment | 값을 대상에 대입합니다: _roughRepresentativeOverrides[(scope, candidate.HeadNo, headCellScope ? candidate.CellNo : 0)] = candidate.ShotKey |
| 676 | conditional-expression | 조건에 따라 결과식을 선택합니다: headCellScope ? candidate.CellNo : 0 |
| 677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 678 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 680 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryChangeRoughRepresentative"]
 N0["L651 if"]
 M -->|포함| N0
 N1["L656 if"]
 M -->|포함| N1
 N2["L660 if"]
 M -->|포함| N2
 N3["L666 if"]
 M -->|포함| N3
 N4["L672 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMapMode_Click` · L683–683

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:683–683](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L683-L683)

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
| 683 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:694 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultDispersionMode_Click` · L684–684

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:684–684](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L684-L684)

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
| 684 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:694 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetMapMode_Click` · L685–685

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:685–685](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L685-L685)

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
| 685 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:700 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetDispersionMode_Click` · L686–686

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:686–686](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L686-L686)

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
| 686 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:700 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetCollapse_Click` · L687–687

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:687–687](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L687-L687)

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
| 687 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:706 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetExpand_Click` · L688–688

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:688–688](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L688-L688)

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
| 688 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:706 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultScatterAxisApply_Click` · L689–690

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:689–690](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L689-L690)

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
| 689 | ApplyScatterAxis | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScatterAxis( ResultScatter, ResultScatterMinInput, ResultScatterMaxInput, ResultScatterUnitInput) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetScatterAxisApply_Click` · L691–692

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:691–692](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L691-L692)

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
| 691 | ApplyScatterAxis | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScatterAxis( OffsetScatter, OffsetScatterMinInput, OffsetScatterMaxInput, OffsetScatterUnitInput) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetResultMode` · L694–698

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:694–698](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L694-L698)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L72-L72) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:683–683](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L683-L683) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:684–684](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L684-L684) | SetResultMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1043–1043](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1043-L1043) | SetResultMode | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 697 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:712 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 696 | assignment | 값을 대상에 대입합니다: _resultDispersion = dispersion |
| 697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOffsetMode` · L700–704

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:700–704](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L700-L704)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L133-L133) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L195-L195) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:685–685](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L685-L685) | SetOffsetMode | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:686–686](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L686-L686) | SetOffsetMode | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 703 | UpdateViewModes | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:712 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 702 | assignment | 값을 대상에 대입합니다: _offsetDispersion = dispersion |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateViewModes() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOffsetCollapsed` · L706–710

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:706–710](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L706-L710)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L132-L132) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L194-L194) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:687–687](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L687-L687) | SetOffsetCollapsed | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:688–688](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L688-L688) | SetOffsetCollapsed | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 709 | UpdateOffsetCollapse | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:733 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 708 | assignment | 값을 대상에 대입합니다: _offsetCollapsed = collapsed |
| 709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateOffsetCollapse() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateViewModes` · L712–731

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:712–731](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L712-L731)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateViewModes() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L154-L154) | UpdateViewModes | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:697–697](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L697-L697) | UpdateViewModes | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:703–703](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L703-L703) | UpdateViewModes | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 715 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:763 |
| 729 | UpdateOffsetCollapse | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:733 |
| 730 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1408 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 714 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 714 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 716 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.Visibility = _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 716 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 717 | assignment | 값을 대상에 대입합니다: ResultScatter.Visibility = _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 717 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 718 | assignment | 값을 대상에 대입합니다: OffsetMapScrollViewer.Visibility = _offsetDispersion ? Visibility.Collapsed : Visibility.Visible |
| 718 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Collapsed : Visibility.Visible |
| 719 | assignment | 값을 대상에 대입합니다: OffsetScatter.Visibility = _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 719 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 720 | assignment | 값을 대상에 대입합니다: ResultMapMode.IsChecked = !_resultDispersion |
| 721 | assignment | 값을 대상에 대입합니다: ResultDispersionMode.IsChecked = _resultDispersion |
| 722 | assignment | 값을 대상에 대입합니다: OffsetMapMode.IsChecked = !_offsetDispersion |
| 723 | assignment | 값을 대상에 대입합니다: OffsetDispersionMode.IsChecked = _offsetDispersion |
| 724 | assignment | 값을 대상에 대입합니다: ResultMapHeaderInfo.Visibility = _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 724 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Collapsed : Visibility.Visible |
| 725 | assignment | 값을 대상에 대입합니다: ResultScatterAxisPanel.Visibility = _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 725 | conditional-expression | 조건에 따라 결과식을 선택합니다: _resultDispersion ? Visibility.Visible : Visibility.Collapsed |
| 726 | assignment | 값을 대상에 대입합니다: ResultSummaryText.Visibility = Visibility.Visible |
| 727 | assignment | 값을 대상에 대입합니다: OffsetSummaryText.Visibility = Visibility.Visible |
| 728 | assignment | 값을 대상에 대입합니다: OffsetScatterAxisPanel.Visibility = _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 728 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetDispersion ? Visibility.Visible : Visibility.Collapsed |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateOffsetCollapse() |
| 730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateViewModes"]
 N0["L714 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateOffsetCollapse` · L733–738

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:733–738](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L733-L738)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateOffsetCollapse() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:709–709](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L709-L709) | UpdateOffsetCollapse | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:729–729](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L729-L729) | UpdateOffsetCollapse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 736 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:763 |
| 737 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1408 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 735 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 735 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 737 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateOffsetCollapse"]
 N0["L735 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetScopedPoints` · L740–746

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:740–746](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L740-L746)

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
| 742 | GetBasisPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:748 |
| 744 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:775 |
| 745 | basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 745 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 745 | inspectionKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetBasisPoints() |
| 742 | local-declaration | 지역 변수를 선언합니다: var basisPoints = GetBasisPoints(); |
| 742 | variable-initializer | 변수의 초기값을 지정합니다: basisPoints = GetBasisPoints() |
| 743 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled) |
| 743 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 744 | local-declaration | 지역 변수를 선언합니다: var inspectionKeys = GetInspectionProjection().PointKeys; |
| 744 | variable-initializer | 변수의 초기값을 지정합니다: inspectionKeys = GetInspectionProjection().PointKeys |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray() |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => inspectionKeys.Contains(point.Key)) |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionKeys.Contains(point.Key) |
| 745 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints.Where(point => inspectionKeys.Contains(point.Key)).ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetScopedPoints"]
 N0["L743 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetBasisPoints` · L748–759

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:748–759](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L748-L759)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:742–742](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L742-L742) | GetBasisPoints | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1146–1146](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1146-L1146) | GetBasisPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 751 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 755 | (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 756 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 757 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 750 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 750 | local-declaration | 지역 변수를 선언합니다: var key = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}"; |
| 750 | variable-initializer | 변수의 초기값을 지정합니다: key = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_basisPointSource, _snapshot.Points) |
| 751 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_basisPointSource, _snapshot.Points) && _basisPointCacheKey == key) |
| 752 | return | 호출자에게 값 또는 제어를 반환합니다: return _basisPointCache; |
| 753 | assignment | 값을 대상에 대입합니다: _basisPointSource = _snapshot.Points |
| 754 | assignment | 값을 대상에 대입합니다: _basisPointCacheKey = key |
| 755 | assignment | 값을 대상에 대입합니다: _basisPointCache = (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray() |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (_viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell)).ToArray() |
| 755 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? _snapshot.Points.Where(point => point.HeadNo == _selectedHead) : _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.HeadNo == _selectedHead) |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 757 | conditional-expression | 조건에 따라 결과식을 선택합니다: _selectedCell == 0 ? _snapshot.Points : _snapshot.Points.Where(point => point.CellNo == _selectedCell) |
| 758 | return | 호출자에게 값 또는 제어를 반환합니다: return _basisPointCache; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetBasisPoints"]
 N0["L751 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsAllCellScope` · L761–761

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:761–761](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L761-L761)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1164–1164](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1164-L1164) | IsAllCellScope | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1434–1434](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1434-L1434) | IsAllCellScope | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateGlassCellPreviewVisibility` · L763–773

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:763–773](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L763-L773)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:715–715](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L715-L715) | UpdateGlassCellPreviewVisibility | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:736–736](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L736-L736) | UpdateGlassCellPreviewVisibility | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1165–1165](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1165-L1165) | UpdateGlassCellPreviewVisibility | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 769 | new GridLength | unresolved | None |
| 769 | new GridLength | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 765 | assignment | 값을 대상에 대입합니다: GlassCellPreviewHeaderPanel.Visibility = visible ? Visibility.Visible : Visibility.Collapsed |
| 765 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Visible : Visibility.Collapsed |
| 766 | assignment | 값을 대상에 대입합니다: GlassCellPreviewPanel.Visibility = visible ? Visibility.Visible : Visibility.Collapsed |
| 766 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Visible : Visibility.Collapsed |
| 767 | assignment | 값을 대상에 대입합니다: ResultHeaderPanel.Visibility = visible ? Visibility.Collapsed : Visibility.Visible |
| 767 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Collapsed : Visibility.Visible |
| 768 | assignment | 값을 대상에 대입합니다: ResultMapPanel.Visibility = visible ? Visibility.Collapsed : Visibility.Visible |
| 768 | conditional-expression | 조건에 따라 결과식을 선택합니다: visible ? Visibility.Collapsed : Visibility.Visible |
| 769 | assignment | 값을 대상에 대입합니다: OffsetAreaColumn.Width = _offsetCollapsed ? new GridLength(58) : new GridLength(1, GridUnitType.Star) |
| 769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(58) |
| 769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(1, GridUnitType.Star) |
| 769 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? new GridLength(58) : new GridLength(1, GridUnitType.Star) |
| 770 | assignment | 값을 대상에 대입합니다: OffsetHeaderPanel.Visibility = _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 770 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 771 | assignment | 값을 대상에 대입합니다: OffsetMapPanel.Visibility = _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 771 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Collapsed : Visibility.Visible |
| 772 | assignment | 값을 대상에 대입합니다: OffsetCollapsedRail.Visibility = _offsetCollapsed ? Visibility.Visible : Visibility.Collapsed |
| 772 | conditional-expression | 조건에 따라 결과식을 선택합니다: _offsetCollapsed ? Visibility.Visible : Visibility.Collapsed |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetInspectionProjection` · L775–833

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:775–833](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L775-L833)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:636–636](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L636-L636) | GetInspectionProjection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:744–744](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L744-L744) | GetInspectionProjection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1145–1145](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1145-L1145) | GetInspectionProjection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 779 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:884 |
| 780 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 783 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 784 | _inspectionProjectionSelection.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 789 | _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 789 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 790 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 790 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 792 | layoutPoints.Where(IsInspectionCandidate).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 792 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 797 | BuildPreviewPointIndex | resolved | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex Drilling.UI.Views.CManualInspectionSampleView.BuildPreviewPointIndex(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:835 |
| 798 | ResolvePreviewPointKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:847 |
| 799 | targetKeys.RemoveWhere | resolved | int System.Collections.Generic.HashSet<string>.RemoveWhere(System.Predicate<string>) |
| 799 | index.ByUiKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 802 | layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 802 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 802 | targetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 806 | ResolvePreviewPointKeys | resolved | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionSampleView.ResolvePreviewPointKeys(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:847 |
| 807 | layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 807 | layoutPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 807 | targetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 808 | displayKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 815 | candidates.Where(point => _selected.Contains(point.Key)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 815 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 815 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 818 | points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 818 | points.Where(point => !point.IsMasked).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 818 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 827 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 828 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 829 | new | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection.InspectionProjection(Drilling.UI.Views.CManualInspectionUiPoint[], System.Collections.Generic.HashSet<string>, System.Collections.Generic.HashSet<string>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:44 |
| 830 | points.Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 830 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 777 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 777 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 778 | local-declaration | 지역 변수를 선언합니다: var previewSensitive = _inspectionMode is "ROUGH" or "FINE"; |
| 778 | variable-initializer | 변수의 초기값을 지정합니다: previewSensitive = _inspectionMode is "ROUGH" or "FINE" |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 779 | local-declaration | 지역 변수를 선언합니다: var beam = SelectedBeamNo(); |
| 779 | variable-initializer | 변수의 초기값을 지정합니다: beam = SelectedBeamNo() |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionProjectionSource, _snapshot.Points) |
| 780 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_inspectionProjectionSource, _snapshot.Points) && _inspectionProjectionMode == _inspectionMode && _inspectionProjectionBeam == beam && (!previewSensitive &#124;&#124; ReferenceEquals(_inspectionProjectionPreview, _…) |
| 783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionProjectionPreview, _inspectionPreview) |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionProjectionSelection.SetEquals(_selected) |
| 786 | return | 호출자에게 값 또는 제어를 반환합니다: return _inspectionProjection; |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray() |
| 789 | local-declaration | 지역 변수를 선언합니다: var layoutPoints = _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray(); |
| 789 | variable-initializer | 변수의 초기값을 지정합니다: layoutPoints = _snapshot.Points .Where(point => double.IsFinite(point.DesignXmm) && double.IsFinite(point.DesignYmm)) .ToArray() |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignXmm) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignYmm) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(IsInspectionCandidate).ToArray() |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(IsInspectionCandidate) |
| 792 | local-declaration | 지역 변수를 선언합니다: var candidates = layoutPoints.Where(IsInspectionCandidate).ToArray(); |
| 792 | variable-initializer | 변수의 초기값을 지정합니다: candidates = layoutPoints.Where(IsInspectionCandidate).ToArray() |
| 793 | local-declaration | 지역 변수를 선언합니다: HashSet<string> targetKeys; |
| 794 | local-declaration | 지역 변수를 선언합니다: CManualInspectionUiPoint[] points; |
| 795 | if | 조건에 따라 분기합니다: if (_inspectionMode is "ROUGH" or "FINE") |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildPreviewPointIndex(layoutPoints) |
| 797 | local-declaration | 지역 변수를 선언합니다: var index = BuildPreviewPointIndex(layoutPoints); |
| 797 | variable-initializer | 변수의 초기값을 지정합니다: index = BuildPreviewPointIndex(layoutPoints) |
| 798 | assignment | 값을 대상에 대입합니다: targetKeys = ResolvePreviewPointKeys(_inspectionPreview.Targets, index, beam) |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolvePreviewPointKeys(_inspectionPreview.Targets, index, beam) |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.RemoveWhere(key => index.ByUiKey.TryGetValue(key, out var point) && point.IsMasked) |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByUiKey.TryGetValue(key, out var point) |
| 800 | if | 조건에 따라 분기합니다: if (_inspectionMode == "ROUGH") |
| 802 | assignment | 값을 대상에 대입합니다: points = layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray() |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)).ToArray() |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => !point.IsMasked && targetKeys.Contains(point.Key)) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.Contains(point.Key) |
| 804 | else | 앞 조건이 거짓인 경로입니다: else |
| 806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index, beam) |
| 806 | local-declaration | 지역 변수를 선언합니다: var displayKeys = ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index, beam); |
| 806 | variable-initializer | 변수의 초기값을 지정합니다: displayKeys = ResolvePreviewPointKeys(_inspectionPreview.DisplayShots, index, beam) |
| 807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.Contains(point.Key) |
| 807 | assignment | 값을 대상에 대입합니다: points = layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray() |
| 807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)).ToArray() |
| 807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layoutPoints.Where(point => targetKeys.Contains(point.Key) &#124;&#124; point.IsMasked && displayKeys.Contains(point.Key)) |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayKeys.Contains(point.Key) |
| 811 | else | 앞 조건이 거짓인 경로입니다: else |
| 813 | assignment | 값을 대상에 대입합니다: points = _inspectionMode switch { "SELECT SHOT" or "SELECT LINE" => candidates.Where(point => _selected.Contains(point.Key)).ToArray(), _ => candidates } |
| 813 | switch-expression | 값별 결과식을 선택합니다: _inspectionMode switch { "SELECT SHOT" or "SELECT LINE" => candidates.Where(point => _selected.Contains(point.Key)).ToArray(), _ => candidates } |
| 815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => _selected.Contains(point.Key)).ToArray() |
| 815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(point => _selected.Contains(point.Key)) |
| 815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked).Select(point => point.Key) |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked) |
| 818 | assignment | 값을 대상에 대입합니다: targetKeys = points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => !point.IsMasked).Select(point => point.Key) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 822 | assignment | 값을 대상에 대입합니다: _inspectionProjectionSource = _snapshot.Points |
| 823 | assignment | 값을 대상에 대입합니다: _inspectionProjectionPreview = _inspectionPreview |
| 824 | assignment | 값을 대상에 대입합니다: _inspectionProjectionMode = _inspectionMode |
| 825 | assignment | 값을 대상에 대입합니다: _inspectionProjectionBeam = beam |
| 826 | assignment | 값을 대상에 대입합니다: _inspectionProjectionSelection = selectionSensitive ? new HashSet<string>(_selected, StringComparer.Ordinal) : new HashSet<string>(StringComparer.Ordinal) |
| 826 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive ? new HashSet<string>(_selected, StringComparer.Ordinal) : new HashSet<string>(StringComparer.Ordinal) |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(_selected, StringComparer.Ordinal) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 829 | assignment | 값을 대상에 대입합니다: _inspectionProjection = new(points, points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase), targetKeys) |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(points, points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase), targetKeys) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 832 | return | 호출자에게 값 또는 제어를 반환합니다: return _inspectionProjection; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetInspectionProjection"]
 N0["L780 if"]
 M -->|포함| N0
 N1["L795 if"]
 M -->|포함| N1
 N2["L800 if"]
 N1 -->|포함| N2
 N3["L804 else"]
 N2 -->|포함| N3
 N4["L811 else"]
 N1 -->|포함| N4
 N5["L813 switch-expression"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildPreviewPointIndex` · L835–845

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:835–845](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L835-L845)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:797–797](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L797-L797) | BuildPreviewPointIndex | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 837 | points.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 838 | available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 838 | available .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 841 | available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint[]> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, string, Drilling.UI.Views.CManualInspectionUiPoint[]>(System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, string>, System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CManualInspectionUiPoint[]>, System.Collections.Generic.IEqualityComparer<string>?) |
| 841 | available .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 842 | PlanShotKey | resolved | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:876 |
| 843 | group.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 844 | new | resolved | Drilling.UI.Views.CManualInspectionSampleView.PreviewPointIndex.PreviewPointIndex(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint[]>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:49 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToArray() |
| 837 | local-declaration | 지역 변수를 선언합니다: var available = points.ToArray(); |
| 837 | variable-initializer | 변수의 초기값을 지정합니다: available = points.ToArray() |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 838 | local-declaration | 지역 변수를 선언합니다: var byUiKey = available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(point => point.Key, StringComparer.OrdinalIgnoreCase); |
| 838 | variable-initializer | 변수의 초기값을 지정합니다: byUiKey = available .DistinctBy(point => point.Key, StringComparer.OrdinalIgnoreCase) .ToDictionary(point => point.Key, StringComparer.OrdinalIgnoreCase) |
| 841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) |
| 841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary(group => group.Key, group => group.ToArray(), StringComparer.OrdinalIgnoreCase) |
| 841 | local-declaration | 지역 변수를 선언합니다: var byPlanKey = available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary(group => group.Key, group => group.ToArray(), StringComparer.OrdinalIgnoreCase); |
| 841 | variable-initializer | 변수의 초기값을 지정합니다: byPlanKey = available .GroupBy(point => PlanShotKey(point.CellNo, point.ShotNo), StringComparer.OrdinalIgnoreCase) .ToDictionary(group => group.Key, group => group.ToArray(), StringComparer.OrdinalIgnoreCase) |
| 842 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PlanShotKey(point.CellNo, point.ShotNo) |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToArray() |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(byUiKey, byPlanKey) |
| 844 | return | 호출자에게 값 또는 제어를 반환합니다: return new(byUiKey, byPlanKey); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolvePreviewPointKeys` · L847–865

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:847–865](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L847-L865)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:798–798](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L798-L798) | ResolvePreviewPointKeys | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:806–806](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L806-L806) | ResolvePreviewPointKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 852 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 855 | index.ByUiKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 856 | index.ByPlanKey.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint[]>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint[]) |
| 858 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 859 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 860 | .FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 862 | result.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 852 | local-declaration | 지역 변수를 선언합니다: var result = new HashSet<string>(StringComparer.OrdinalIgnoreCase); |
| 852 | variable-initializer | 변수의 초기값을 지정합니다: result = new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 853 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in targets) |
| 855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByUiKey.TryGetValue(target.ShotKey, out var exact) |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: index.ByPlanKey.TryGetValue(target.ShotKey, out var physicalMatches) |
| 857 | local-declaration | 지역 변수를 선언합니다: var matched = exact ?? physicalMatches? .FirstOrDefault(point => point.BeamNo == beamNo) ?? physicalMatches?.FirstOrDefault(point => point.BeamNo == 11) ?? physicalMatches?.FirstOrDefault(); |
| 857 | variable-initializer | 변수의 초기값을 지정합니다: matched = exact ?? physicalMatches? .FirstOrDefault(point => point.BeamNo == beamNo) ?? physicalMatches?.FirstOrDefault(point => point.BeamNo == 11) ?? physicalMatches?.FirstOrDefault() |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault(point => point.BeamNo == beamNo) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault(point => point.BeamNo == 11) |
| 860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FirstOrDefault() |
| 861 | if | 조건에 따라 분기합니다: if (matched is not null) |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Add(matched.Key) |
| 864 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolvePreviewPointKeys"]
 N0["L853 foreach"]
 M -->|포함| N0
 N1["L861 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PreviewTargetMatchesPoint` · L867–871

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:867–871](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L867-L871)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:659–659](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L659-L659) | PreviewTargetMatchesPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 870 | point.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 871 | target.ShotKey.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 871 | PlanShotKey | resolved | string Drilling.UI.Views.CManualInspectionSampleView.PlanShotKey(int, int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:876 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.Key.Equals(target.ShotKey, StringComparison.OrdinalIgnoreCase) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ShotKey.Equals(PlanShotKey(point.CellNo, point.ShotNo), StringComparison.OrdinalIgnoreCase) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PlanShotKey(point.CellNo, point.ShotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SamePreviewTarget` · L873–874

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:873–874](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L873-L874)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:666–666](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L666-L666) | SamePreviewTarget | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 874 | left.ShotKey.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 874 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: left.ShotKey.Equals(right.ShotKey, StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PlanShotKey` · L876–877

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:876–877](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L876-L877)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:842–842](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L842-L842) | PlanShotKey | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:871–871](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L871-L871) | PlanShotKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 877 | Math.Max | resolved | int System.Math.Max(int, int) |
| 877 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, cellNo) |
| 877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, shotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedFineLineCount` · L879–882

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:879–882](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L879-L882)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:910–910](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L910-L910) | SelectedFineLineCount | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:958–958](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L958-L958) | SelectedFineLineCount | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1130–1130](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1130-L1130) | SelectedFineLineCount | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 879 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine7.IsChecked == true ? 7 : FineLine5.IsChecked == true ? 5 : FineLine3.IsChecked == true ? 3 : 1 |
| 880 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine5.IsChecked == true ? 5 : FineLine3.IsChecked == true ? 3 : 1 |
| 881 | conditional-expression | 조건에 따라 결과식을 선택합니다: FineLine3.IsChecked == true ? 3 : 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedBeamNo` · L884–884

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:884–884](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L884-L884)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:779–779](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L779-L779) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:912–912](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L912-L912) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:960–960](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L960-L960) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1109–1109](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1109-L1109) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1135–1135](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1135-L1135) | SelectedBeamNo | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1340–1340](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1340-L1340) | SelectedBeamNo | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 884 | conditional-expression | 조건에 따라 결과식을 선택합니다: BeamSelector.SelectedItem is int beam ? beam : 11 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectedInspectionMethod` · L885–885

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:885–885](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L885-L885)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:911–911](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L911-L911) | SelectedInspectionMethod | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:959–959](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L959-L959) | SelectedInspectionMethod | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1135–1135](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1135-L1135) | SelectedInspectionMethod | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 885 | conditional-expression | 조건에 따라 결과식을 선택합니다: FlyingMethod.IsChecked == true ? "FLYING" : "PtoP" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsInspectionCandidate` · L886–887

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:886–887](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L886-L887)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:549–549](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L549-L549) | IsInspectionCandidate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 887 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 887 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignXmm) |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignYmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshInspectionPreview` · L889–935

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:889–935](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L889-L935)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1143–1143](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1143-L1143) | RefreshInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 895 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:78 |
| 896 | InvalidateInspectionPreviewCache | resolved | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1118 |
| 900 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:937 |
| 905 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<object?>) |
| 908 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 908 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 910 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:879 |
| 911 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:885 |
| 912 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:884 |
| 913 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 914 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 914 | selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Select<Drilling.UI.Views.CSampleInspectionShot, string>(System.Func<Drilling.UI.Views.CSampleInspectionShot, string>) |
| 914 | selectedShots .OrderBy(shot => shot.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ThenBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |
| 914 | selectedShots .OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.OrderBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |
| 917 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 918 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 926 | provider.BuildSampleInspectionPreview | resolved · 동적 구현 선택 가능 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:101 |
| 930 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:78 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 891 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 891 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 892 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 892 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 893 | if | 조건에 따라 분기합니다: if (provider is null) |
| 895 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty("INSPECTION 계산기를 찾을 수 없습니다.") |
| 895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("INSPECTION 계산기를 찾을 수 없습니다.") |
| 896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateInspectionPreviewCache() |
| 897 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 900 | local-declaration | 지역 변수를 선언합니다: var request = BuildInspectionPreviewRequest(); |
| 900 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildInspectionPreviewRequest() |
| 901 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 901 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 902 | local-declaration | 지역 변수를 선언합니다: var selectedShots = request.SelectedShots; |
| 902 | variable-initializer | 변수의 초기값을 지정합니다: selectedShots = request.SelectedShots |
| 903 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? "HEAD_CELL" : "HEAD" |
| 903 | local-declaration | 지역 변수를 선언합니다: var scope = request.UseHeadCellScope ? "HEAD_CELL" : "HEAD"; |
| 903 | variable-initializer | 변수의 초기값을 지정합니다: scope = request.UseHeadCellScope ? "HEAD_CELL" : "HEAD" |
| 904 | local-declaration | 지역 변수를 선언합니다: var representativeKeys = request.RoughRepresentativeShotKeys; |
| 904 | variable-initializer | 변수의 초기값을 지정합니다: representativeKeys = request.RoughRepresentativeShotKeys |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeKeys), selecti… |
| 905 | local-declaration | 지역 변수를 선언합니다: var requestSignature = string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeK |
| 905 | variable-initializer | 변수의 초기값을 지정합니다: requestSignature = string.Join("&#124;", _snapshot.Version, _inspectionMode, string.Join(",", _inspectionHeads.Order()), scope, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), string.Join(",", representativeKeys) |
| 908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", _inspectionHeads.Order()) |
| 908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 911 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", representativeKeys) |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo) |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}")) |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}") |
| 914 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive ? string.Join(",", selectedShots .OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}")) : "" |
| 917 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionPreviewCacheProvider, provider) |
| 917 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_inspectionPreviewCacheProvider, provider) && ReferenceEquals(_inspectionPreviewCacheSource, _snapshot.Points) && _inspectionPreviewRequestSignature == requestSignature) |
| 918 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_inspectionPreviewCacheSource, _snapshot.Points) |
| 921 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 924 | try | 예외 처리 범위입니다: try |
| 926 | assignment | 값을 대상에 대입합니다: _inspectionPreview = provider.BuildSampleInspectionPreview(request) |
| 926 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.BuildSampleInspectionPreview(request) |
| 928 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 930 | assignment | 값을 대상에 대입합니다: _inspectionPreview = CSampleInspectionPreview.Empty($"INSPECTION 대상을 계산할 수 없습니다. {error.Message}") |
| 930 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty($"INSPECTION 대상을 계산할 수 없습니다. {error.Message}") |
| 932 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheProvider = provider |
| 933 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheSource = _snapshot.Points |
| 934 | assignment | 값을 대상에 대입합니다: _inspectionPreviewRequestSignature = requestSignature |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshInspectionPreview"]
 N0["L891 if"]
 M -->|포함| N0
 N1["L893 if"]
 M -->|포함| N1
 N2["L917 if"]
 M -->|포함| N2
 N3["L924 try"]
 M -->|포함| N3
 N4["L928 catch"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildInspectionPreviewRequest` · L937–965

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:937–965](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L937-L965)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreviewRequest |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:900–900](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L900-L900) | BuildInspectionPreviewRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:975–975](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L975-L975) | BuildInspectionPreviewRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1103–1103](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1103-L1103) | BuildInspectionPreviewRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 942 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToArray | resolved | Drilling.UI.Views.CSampleInspectionShot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ToArray<Drilling.UI.Views.CSampleInspectionShot>() |
| 942 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Distinct<Drilling.UI.Views.CSampleInspectionShot>() |
| 942 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>) |
| 942 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 943 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 944 | new CSampleInspectionShot | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:17 |
| 949 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 949 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.Order<string>(System.Collections.Generic.IComparer<string>?) |
| 949 | _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>.Select<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, string>(System.Func<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, string>) |
| 949 | _roughRepresentativeOverrides .Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>.Where<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>>(System.Func<System.Collections.Generic.KeyValuePair<(string Scope, int HeadNo, int CellNo), string>, bool>) |
| 950 | _inspectionHeads.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 954 | new | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest.CSampleInspectionPreviewRequest(string, System.Collections.Generic.IReadOnlyCollection<int>, bool, int, string, int, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleInspectionShot>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:57 |
| 956 | _inspectionHeads.Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 956 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 958 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:879 |
| 959 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:885 |
| 960 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:884 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 940 | local-declaration | 지역 변수를 선언합니다: var selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE"; |
| 940 | variable-initializer | 변수의 초기값을 지정합니다: selectionSensitive = _inspectionMode is "SELECT SHOT" or "SELECT LINE" |
| 941 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectionSensitive ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToArray() : [] |
| 941 | local-declaration | 지역 변수를 선언합니다: var selectedShots = selectionSensitive ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() . |
| 941 | variable-initializer | 변수의 초기값을 지정합니다: selectedShots = selectionSensitive ? _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToAr |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && point.CellNo > 0 && point.ShotNo > 0) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) .Distinct() .ToArray() |
| 943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleInspectionShot(point.CellNo, point.ShotNo) |
| 948 | conditional-expression | 조건에 따라 결과식을 선택합니다: RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD" |
| 948 | local-declaration | 지역 변수를 선언합니다: var scope = RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD"; |
| 948 | variable-initializer | 변수의 초기값을 지정합니다: scope = RoughHeadCellScope.IsChecked == true ? "HEAD_CELL" : "HEAD" |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray() |
| 949 | local-declaration | 지역 변수를 선언합니다: var representativeKeys = _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 949 | variable-initializer | 변수의 초기값을 지정합니다: representativeKeys = _roughRepresentativeOverrides .Where(item => item.Key.Scope == scope && _inspectionHeads.Contains(item.Key.HeadNo)) .Select(item => item.Value) .Order(StringComparer.OrdinalIgnoreCase) .ToArray() |
| 950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Contains(item.Key.HeadNo) |
| 954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( _inspectionMode, _inspectionHeads.Order().ToArray(), RoughHeadCellScope.IsChecked == true, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), selectedShots) { RoughRepresentativeShotKeys = repres… |
| 954 | return | 호출자에게 값 또는 제어를 반환합니다: return new( _inspectionMode, _inspectionHeads.Order().ToArray(), RoughHeadCellScope.IsChecked == true, SelectedFineLineCount(), SelectedInspectionMethod(), SelectedBeamNo(), selectedShots) { RoughRepresentativeShotKeys = represent |
| 956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().ToArray() |
| 956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 959 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 963 | assignment | 값을 대상에 대입합니다: RoughRepresentativeShotKeys = representativeKeys |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewStartButton_Click` · L967–989

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:967–989](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L967-L989)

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
| 975 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:937 |
| 977 | provider.StartSampleReviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.StartSampleReviewAsync(Drilling.UI.Views.CSampleInspectionPreviewRequest, string, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:112 |
| 978 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 979 | OpenSampleResult | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1011 |
| 983 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 969 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 969 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 970 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode &#124;&#124; _sampleStartClickInProgress &#124;&#124; _sampleResultPending &#124;&#124; provider is null &#124;&#124; provider.IsSampleReviewActive) |
| 971 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 972 | assignment | 값을 대상에 대입합니다: _sampleStartClickInProgress = true |
| 973 | try | 예외 처리 범위입니다: try |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 975 | local-declaration | 지역 변수를 선언합니다: var request = BuildInspectionPreviewRequest(); |
| 975 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildInspectionPreviewRequest() |
| 976 | assignment | 값을 대상에 대입합니다: var (recipeId, runId) = (_snapshot.RecipeId, _snapshot.RunId) |
| 977 | await | 비동기 완료를 기다립니다: await provider.StartSampleReviewAsync(request, recipeId, runId) |
| 977 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.StartSampleReviewAsync(request, recipeId, runId) |
| 977 | local-declaration | 지역 변수를 선언합니다: var path = await provider.StartSampleReviewAsync(request, recipeId, runId); |
| 977 | variable-initializer | 변수의 초기값을 지정합니다: path = await provider.StartSampleReviewAsync(request, recipeId, runId) |
| 978 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 978 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(path) && IsLoaded) |
| 979 | await | 비동기 완료를 기다립니다: await OpenSampleResult(path, recipeId, runId) |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(path, recipeId, runId) |
| 981 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("SAMPLE 검사 확인", error.Message) |
| 985 | finally | 종료 정리 구간입니다: finally |
| 987 | assignment | 값을 대상에 대입합니다: _sampleStartClickInProgress = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReviewStartButton_Click"]
 N0["L970 if"]
 M -->|포함| N0
 N1["L973 try"]
 M -->|포함| N1
 N2["L978 if"]
 N1 -->|포함| N2
 N3["L981 catch"]
 N1 -->|포함| N3
 N4["L985 finally"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewStopButton_Click` · L991–996

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:991–996](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L991-L996)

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
| 994 | provider.StopSampleReview | resolved · 동적 구현 선택 가능 | void Drilling.UI.Views.ISampleInspectionPreviewProvider.StopSampleReview() · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:113 |
| 995 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 993 | if | 조건에 따라 분기합니다: if (InspectionPreviewProvider is not { CanStopSampleReview: true } provider) |
| 993 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 994 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.StopSampleReview() |
| 994 | try | 예외 처리 범위입니다: try |
| 995 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("SAMPLE 검사 중지 확인", error.Message) |
| 995 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReviewStopButton_Click"]
 N0["L993 if"]
 M -->|포함| N0
 N1["L994 try"]
 M -->|포함| N1
 N2["L995 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleResultFile_Click` · L998–1004

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:998–1004](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L998-L1004)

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
| 1001 | new OpenFileDialog | unresolved | None |
| 1002 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 1003 | dialog.ShowDialog | unresolved | None |
| 1003 | Window.GetWindow | unresolved | None |
| 1003 | OpenSampleResult | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1000 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; _sampleStartClickInProgress &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { } provider) |
| 1000 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1001 | assignment | 값을 대상에 대입합니다: Filter = "Review Result (*.csv)&#124;*.csv" |
| 1001 | assignment | 값을 대상에 대입합니다: CheckFileExists = true |
| 1001 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true } |
| 1001 | local-declaration | 지역 변수를 선언합니다: var dialog = new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true }; |
| 1001 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new OpenFileDialog { Filter = "Review Result (*.csv)&#124;*.csv", CheckFileExists = true } |
| 1002 | assignment | 값을 대상에 대입합니다: dialog.InitialDirectory = provider.SampleResultDirectory |
| 1002 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(provider.SampleResultDirectory) |
| 1002 | if | 조건에 따라 분기합니다: if (Directory.Exists(provider.SampleResultDirectory)) |
| 1003 | await | 비동기 완료를 기다립니다: await OpenSampleResult(dialog.FileName, _snapshot.RecipeId, _snapshot.RunId) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog(Window.GetWindow(this)) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(dialog.FileName, _snapshot.RecipeId, _snapshot.RunId) |
| 1003 | if | 조건에 따라 분기합니다: if (dialog.ShowDialog(Window.GetWindow(this)) == true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleResultFile_Click"]
 N0["L1000 if"]
 M -->|포함| N0
 N1["L1002 if"]
 M -->|포함| N1
 N2["L1003 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleLastResult_Click` · L1006–1009

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1006–1009](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1006-L1009)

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
| 1008 | OpenSampleResult | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.OpenSampleResult(string?, string, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1011 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1008 | await | 비동기 완료를 기다립니다: await OpenSampleResult(null, _snapshot.RecipeId, _snapshot.RunId) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResult(null, _snapshot.RecipeId, _snapshot.RunId) |
| 1008 | if | 조건에 따라 분기합니다: if (!_sampleStartClickInProgress) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleLastResult_Click"]
 N0["L1008 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenSampleResult` · L1011–1031

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1011–1031](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1011-L1031)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:979–979](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L979-L979) | OpenSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1008–1008](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1008-L1008) | OpenSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1018 | provider.OpenSampleResultAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:114 |
| 1020 | ShowLoadedSampleResult | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ShowLoadedSampleResult(Drilling.UI.Views.CSampleReviewResultFrame) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1033 |
| 1024 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1013 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { } provider) |
| 1013 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1014 | assignment | 값을 대상에 대입합니다: _sampleResultPending = true |
| 1015 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = false |
| 1016 | try | 예외 처리 범위입니다: try |
| 1018 | await | 비동기 완료를 기다립니다: await provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1018 | local-declaration | 지역 변수를 선언합니다: var frame = await provider.OpenSampleResultAsync(path, recipeId, runId); |
| 1018 | variable-initializer | 변수의 초기값을 지정합니다: frame = await provider.OpenSampleResultAsync(path, recipeId, runId) |
| 1019 | if | 조건에 따라 분기합니다: if (IsLoaded && recipeId == _snapshot.RecipeId && runId == _snapshot.RunId) |
| 1020 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowLoadedSampleResult(frame) |
| 1022 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1024 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("검사 결과 열기 실패", error.Message) |
| 1026 | finally | 종료 정리 구간입니다: finally |
| 1028 | assignment | 값을 대상에 대입합니다: _sampleResultPending = false |
| 1029 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenSampleResult"]
 N0["L1013 if"]
 M -->|포함| N0
 N1["L1016 try"]
 M -->|포함| N1
 N2["L1019 if"]
 N1 -->|포함| N2
 N3["L1022 catch"]
 N1 -->|포함| N3
 N4["L1026 finally"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowLoadedSampleResult` · L1033–1050

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1033–1050](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1033-L1050)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1020–1020](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1020-L1020) | ShowLoadedSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1035 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:100 |
| 1037 | ResetResultEditViewFilters | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ResetResultEditViewFilters() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:369 |
| 1041 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 1043 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:694 |
| 1046 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |
| 1047 | RefreshOpenReviewViewerRequest | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1112 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 1036 | assignment | 값을 대상에 대입합니다: _loadedSampleResult = frame |
| 1037 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetResultEditViewFilters() |
| 1037 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 1038 | assignment | 값을 대상에 대입합니다: _sampleCopyReference = null |
| 1039 | assignment | 값을 대상에 대입합니다: _viewBasis = "CELL" |
| 1040 | assignment | 값을 대상에 대입합니다: _selectedCell = 0 |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 1042 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 1043 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(false) |
| 1044 | if | 조건에 따라 분기합니다: if (_inspectionMode == ResultEditMode) |
| 1046 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshOpenReviewViewerRequest() |
| 1049 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.SelectedItem = ResultEditMode |
| 1049 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowLoadedSampleResult"]
 N0["L1037 if"]
 M -->|포함| N0
 N1["L1044 if"]
 M -->|포함| N1
 N2["L1049 else"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SamplePointId` · L1052–1053

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1052–1053](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1052-L1053)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L213-L213) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L226-L226) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L20-L20) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L27-L27) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L37-L37) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L47-L47) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L82-L82) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L111-L111) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1059–1059](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1059-L1059) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1106–1106](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1106-L1106) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1290–1290](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1290-L1290) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1313–1313](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1313-L1313) | SamplePointId | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1345–1345](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1345-L1345) | SamplePointId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1053 | new | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:21 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo, point.ShotNo, point.HeadNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentLoadedSampleResult` · L1055–1056

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055–1056](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1055-L1056)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L21-L21) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L59-L59) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L69-L69) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L117-L117) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L130-L130) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L150-L150) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L162-L162) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L188-L188) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L16-L16) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L49-L49) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L117-L117) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L130-L130) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L136-L136) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1059–1059](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1059-L1059) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1104–1104](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1104-L1104) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1283–1283](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1283-L1283) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1309–1309](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1309-L1309) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1323–1323](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1323-L1323) | CurrentLoadedSampleResult | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1333–1333](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1333-L1333) | CurrentLoadedSampleResult | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1055 | conditional-expression | 조건에 따라 결과식을 선택합니다: _loadedSampleResult is { } frame && frame.RecipeId == _snapshot.RecipeId && frame.RunId == _snapshot.RunId ? frame : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsLoadedResultShot` · L1058–1059

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1058–1059](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1058-L1059)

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
| 1059 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 1059 | .Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 1059 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1052 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1059 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1059 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.ContainsKey(SamplePointId(point)) |
| 1059 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReviewViewerButton_Click` · L1061–1099

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1061–1099](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1061-L1099)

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
| 1066 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 1072 | provider.PrepareSampleInspectionPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:100 |
| 1073 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1074 | BuildReviewViewerRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101 |
| 1077 | _reviewViewerWindow.UpdateRequest | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.UpdateRequest(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:65 |
| 1080 | _reviewViewerWindow.Activate | unresolved | None |
| 1084 | new CManualInspectionReviewViewerWindow | resolved | Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CManualInspectionReviewViewerWindow(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:30 |
| 1086 | Window.GetWindow | unresolved | None |
| 1091 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1093 | viewer.Show | unresolved | None |
| 1097 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1063 | local-declaration | 지역 변수를 선언합니다: var provider = InspectionPreviewProvider; |
| 1063 | variable-initializer | 변수의 초기값을 지정합니다: provider = InspectionPreviewProvider |
| 1064 | if | 조건에 따라 분기합니다: if (provider is null) |
| 1066 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("REVIEW VIEWER", "INSPECTION 도면을 준비할 수 없습니다.") |
| 1067 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1070 | try | 예외 처리 범위입니다: try |
| 1072 | await | 비동기 완료를 기다립니다: await provider.PrepareSampleInspectionPreviewAsync() |
| 1072 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.PrepareSampleInspectionPreviewAsync() |
| 1073 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(InspectionPreviewProvider, provider) |
| 1073 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !ReferenceEquals(InspectionPreviewProvider, provider)) |
| 1073 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1074 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildReviewViewerRequest() |
| 1074 | local-declaration | 지역 변수를 선언합니다: var request = BuildReviewViewerRequest(); |
| 1074 | variable-initializer | 변수의 초기값을 지정합니다: request = BuildReviewViewerRequest() |
| 1075 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow is { IsLoaded: true }) |
| 1077 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewViewerWindow.UpdateRequest(request, _selectedCell) |
| 1078 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow.WindowState == WindowState.Minimized) |
| 1079 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow.WindowState = WindowState.Normal |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewViewerWindow.Activate() |
| 1081 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1084 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) } |
| 1084 | local-declaration | 지역 변수를 선언합니다: var viewer = new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) }; |
| 1084 | variable-initializer | 변수의 초기값을 지정합니다: viewer = new CManualInspectionReviewViewerWindow(provider, request, _selectedCell) { Owner = Window.GetWindow(this) } |
| 1086 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 1086 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1088 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = viewer |
| 1089 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: viewer.Closed += (_, _) => { if (ReferenceEquals(_reviewViewerWindow, viewer)) _reviewViewerWindow = null; } |
| 1091 | assignment | 값을 대상에 대입합니다: _reviewViewerWindow = null |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_reviewViewerWindow, viewer) |
| 1091 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_reviewViewerWindow, viewer)) |
| 1093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewer.Show() |
| 1095 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1097 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("REVIEW VIEWER", $"Viewer를 열 수 없습니다.\n{error.Message}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReviewViewerButton_Click"]
 N0["L1064 if"]
 M -->|포함| N0
 N1["L1070 try"]
 M -->|포함| N1
 N2["L1073 if"]
 N1 -->|포함| N2
 N3["L1075 if"]
 N1 -->|포함| N3
 N4["L1078 if"]
 N3 -->|포함| N4
 N5["L1091 if"]
 N1 -->|포함| N5
 N6["L1095 catch"]
 N1 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildReviewViewerRequest` · L1101–1110

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101–1110](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1101-L1110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreviewRequest |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1074–1074](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1074-L1074) | BuildReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1115–1115](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1115-L1115) | BuildReviewViewerRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1103 | BuildInspectionPreviewRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildInspectionPreviewRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:937 |
| 1104 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 1105 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray | resolved | Drilling.UI.Views.CSampleInspectionShot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ToArray<Drilling.UI.Views.CSampleInspectionShot>() |
| 1105 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Distinct<Drilling.UI.Views.CSampleInspectionShot>() |
| 1105 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleInspectionShot>) |
| 1105 | _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderByDescending<Drilling.UI.Views.CManualInspectionUiPoint, bool>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1105 | _snapshot.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1106 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1106 | frame.Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 1106 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1052 |
| 1108 | new CSampleInspectionShot | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:17 |
| 1109 | new | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest.CSampleInspectionPreviewRequest(string, System.Collections.Generic.IReadOnlyCollection<int>, bool, int, string, int, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleInspectionShot>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:57 |
| 1109 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:884 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildInspectionPreviewRequest() |
| 1103 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode) |
| 1103 | return | 호출자에게 값 또는 제어를 반환합니다: return BuildInspectionPreviewRequest(); |
| 1104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1104 | local-declaration | 지역 변수를 선언합니다: var frame = CurrentLoadedSampleResult(); |
| 1104 | variable-initializer | 변수의 초기값을 지정합니다: frame = CurrentLoadedSampleResult() |
| 1105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) |
| 1105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) |
| 1105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) .Select(point => new CSampleInspecti… |
| 1105 | conditional-expression | 조건에 따라 결과식을 선택합니다: frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _focusKey) . |
| 1105 | local-declaration | 지역 변수를 선언합니다: var points = frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == |
| 1105 | variable-initializer | 변수의 초기값을 지정합니다: points = frame is null &#124;&#124; _selected.Count == 0 ? [] : _snapshot.Points .Where(point => _selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) .OrderByDescending(point => point.Key == _fo |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.ContainsKey(SamplePointId(point)) |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleInspectionShot(point.CellNo, point.ShotNo) |
| 1109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ResultEditMode, [], false, 1, "PtoP", frame?.BeamNo ?? SelectedBeamNo(), points) |
| 1109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1109 | return | 호출자에게 값 또는 제어를 반환합니다: return new(ResultEditMode, [], false, 1, "PtoP", frame?.BeamNo ?? SelectedBeamNo(), points); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildReviewViewerRequest"]
 N0["L1103 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshOpenReviewViewerRequest` · L1112–1116

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1112–1116](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1112-L1116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshOpenReviewViewerRequest() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L366-L366) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L409-L409) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:526–526](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L526-L526) | RefreshOpenReviewViewerRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1047–1047](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1047-L1047) | RefreshOpenReviewViewerRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1115 | viewer.UpdateRequest | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.UpdateRequest(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:65 |
| 1115 | BuildReviewViewerRequest | resolved | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Views.CManualInspectionSampleView.BuildReviewViewerRequest() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1101 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1114 | if | 조건에 따라 분기합니다: if (_reviewViewerWindow is { IsLoaded: true } viewer) |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: viewer.UpdateRequest(BuildReviewViewerRequest(), _selectedCell) |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildReviewViewerRequest() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshOpenReviewViewerRequest"]
 N0["L1114 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InvalidateInspectionPreviewCache` · L1118–1123

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1118–1123](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1118-L1123)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.InvalidateInspectionPreviewCache() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L144-L144) | view.InvalidateInspectionPreviewCache | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L186-L186) | InvalidateInspectionPreviewCache | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:896–896](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L896-L896) | InvalidateInspectionPreviewCache | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1120 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheProvider = null |
| 1121 | assignment | 값을 대상에 대입합니다: _inspectionPreviewCacheSource = null |
| 1122 | assignment | 값을 대상에 대입합니다: _inspectionPreviewRequestSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InspectionConditionSummary` · L1125–1136

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1125–1136](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1125-L1136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1169–1169](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1169-L1169) | InspectionConditionSummary | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1258–1258](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1258-L1258) | InspectionConditionSummary | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1129 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1129 | _inspectionHeads.Order().Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 1129 | _inspectionHeads.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 1130 | SelectedFineLineCount | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedFineLineCount() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:879 |
| 1135 | SelectedInspectionMethod | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SelectedInspectionMethod() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:885 |
| 1135 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:884 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1127 | local-declaration | 지역 변수를 선언합니다: var option = _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL"  |
| 1127 | switch-expression | 값별 결과식을 선택합니다: _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "HEAD")}",  |
| 1127 | variable-initializer | 변수의 초기값을 지정합니다: option = _inspectionMode switch { "ROUGH" => $"{(_inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")))} · {(RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "H |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")) |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order().Select(head => $"H{head:00}") |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _inspectionHeads.Order() |
| 1129 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionHeads.Count == 0 ? "HEAD 선택 없음" : string.Join(",", _inspectionHeads.Order().Select(head => $"H{head:00}")) |
| 1129 | conditional-expression | 조건에 따라 결과식을 선택합니다: RoughHeadCellScope.IsChecked == true ? "HEAD + CELL" : "HEAD" |
| 1130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedFineLineCount() |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedInspectionMethod() |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1135 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{_inspectionMode} · {option} · {SelectedInspectionMethod()} · Beam{SelectedBeamNo()}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InspectionConditionSummary"]
 N0["L1127 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMaps` · L1138–1138

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138–1138](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1138-L1138)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L85-L85) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L97-L97) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L122-L122) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L142-L142) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L52-L52) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L139-L139) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:299–299](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L299-L299) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:319–319](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L319-L319) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:470–470](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L470-L470) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:483–483](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L483-L483) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:525–525](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L525-L525) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:542–542](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L542-L542) | RefreshMaps | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:679–679](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L679-L679) | RefreshMaps | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1138 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1140 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMapsCore` · L1140–1294

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1140–1294](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1140-L1294)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L365-L365) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:529–529](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L529-L529) | RefreshMapsCore | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138–1138](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1138-L1138) | RefreshMapsCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1143 | RefreshInspectionPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshInspectionPreview() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:889 |
| 1145 | GetInspectionProjection | resolved | Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection Drilling.UI.Views.CManualInspectionSampleView.GetInspectionProjection() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:775 |
| 1146 | GetBasisPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetBasisPoints() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:748 |
| 1147 | CurrentSampleOffsetWritePreview | resolved | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:24 |
| 1148 | OverlaySampleOffsetWritePreview | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetWritePreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CSampleOffsetApplyPreview) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:210 |
| 1155 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20 |
| 1157 | OverlaySampleReviewResults | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleReviewResults(Drilling.UI.Views.CManualInspectionUiPoint[]) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1330 |
| 1157 | FilterEditedResultPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.FilterEditedResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1305 |
| 1158 | GetResultPoints | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetResultPoints(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionSampleView.InspectionProjection) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1369 |
| 1159 | OverlaySampleOffsetPreview | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetPreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:223 |
| 1161 | AddEditedFineLineMasks | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.AddEditedFineLineMasks(Drilling.UI.Views.CManualInspectionUiPoint[], Drilling.UI.Views.CManualInspectionUiPoint[]) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1319 |
| 1164 | IsAllCellScope | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:761 |
| 1165 | UpdateGlassCellPreviewVisibility | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateGlassCellPreviewVisibility(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:763 |
| 1169 | InspectionConditionSummary | resolved | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1125 |
| 1174 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1509 |
| 1175 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1509 |
| 1176 | points.Select(point => point.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1176 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1177 | offsetPoints.Select(point => point.CellNo).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1177 | offsetPoints.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1181 | displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 1181 | displaySnapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1182 | headCellNumbers.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1189 | displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 1189 | displaySnapshot.CellLayouts .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 1190 | offsetHeadCellNumbers.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 1194 | points.Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1194 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1196 | _selected.RemoveWhere | resolved | int System.Collections.Generic.HashSet<string>.RemoveWhere(System.Predicate<string>) |
| 1196 | keys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1197 | keys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1208 | OffsetMap.Configure | unresolved | None |
| 1214 | OffsetScatter.Configure | unresolved | None |
| 1214 | OffsetScatterPoints | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionSampleView.OffsetScatterPoints(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1526 |
| 1219 | SeedScatterAxis | candidate | OverloadResolutionFailure |
| 1226 | Enumerable.Empty<string> | resolved | System.Collections.Generic.IEnumerable<string> System.Linq.Enumerable.Empty<string>() |
| 1227 | points.Where(point => projection.TargetKeys.Contains(point.Key)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1227 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1227 | projection.TargetKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 1228 | ResultMap.Configure | unresolved | None |
| 1234 | ResultScatter.Configure | unresolved | None |
| 1239 | SeedScatterAxis | candidate | OverloadResolutionFailure |
| 1246 | RefreshLevelLegend | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1549 |
| 1249 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1408 |
| 1251 | points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)>.Count<(int CellNo, int ShotNo)>() |
| 1251 | points.Select(point => (point.CellNo, point.ShotNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)> System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)>.Distinct<(int CellNo, int ShotNo)>() |
| 1251 | points.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int ShotNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int ShotNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int ShotNo)>) |
| 1252 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1253 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1254 | points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1254 | HasDisplayedResult | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.HasDisplayedResult(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1302 |
| 1255 | offsetPoints.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1256 | offsetPoints.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1258 | InspectionConditionSummary | resolved | string Drilling.UI.Views.CManualInspectionSampleView.InspectionConditionSummary() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1125 |
| 1261 | points.Select(point => point.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1261 | points.Select(point => point.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1261 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1263 | points.Select(point => point.CellNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1263 | points.Select(point => point.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1263 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1264 | points.Select(point => point.HeadNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1264 | points.Select(point => point.HeadNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1264 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1268 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1269 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1278 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1280 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1282 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1283 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 1284 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:27 |
| 1286 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1287 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1287 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 1290 | .Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1290 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1052 |
| 1291 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:101 |
| 1292 | FormatReferenceAxis | resolved | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1296 |
| 1293 | FormatReferenceAxis | resolved | string Drilling.UI.Views.CManualInspectionSampleView.FormatReferenceAxis(double?) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1296 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1142 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 1142 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshInspectionPreview() |
| 1143 | if | 조건에 따라 분기합니다: if (!resultOnly) |
| 1144 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 1144 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 1145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInspectionProjection() |
| 1145 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? null : GetInspectionProjection() |
| 1145 | local-declaration | 지역 변수를 선언합니다: var projection = editing ? null : GetInspectionProjection(); |
| 1145 | variable-initializer | 변수의 초기값을 지정합니다: projection = editing ? null : GetInspectionProjection() |
| 1146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetBasisPoints() |
| 1146 | local-declaration | 지역 변수를 선언합니다: var basisPoints = GetBasisPoints(); |
| 1146 | variable-initializer | 변수의 초기값을 지정합니다: basisPoints = GetBasisPoints() |
| 1147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetWritePreview() |
| 1147 | local-declaration | 지역 변수를 선언합니다: var writePreview = CurrentSampleOffsetWritePreview(); |
| 1147 | variable-initializer | 변수의 초기값을 지정합니다: writePreview = CurrentSampleOffsetWritePreview() |
| 1148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1148 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1148 | local-declaration | 지역 변수를 선언합니다: var offsetPoints = writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview); |
| 1148 | variable-initializer | 변수의 초기값을 지정합니다: offsetPoints = writePreview is null ? basisPoints : OverlaySampleOffsetWritePreview(basisPoints, writePreview) |
| 1149 | local-declaration | 지역 변수를 선언합니다: var displaySnapshot = _snapshot with { LevelMetric = "MAX_AXIS", LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm, LevelColors = _snapshot.CommonReviewLevelColors }; |
| 1149 | variable-initializer | 변수의 초기값을 지정합니다: displaySnapshot = _snapshot with { LevelMetric = "MAX_AXIS", LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm, LevelColors = _snapshot.CommonReviewLevelColors } |
| 1151 | assignment | 값을 대상에 대입합니다: LevelMetric = "MAX_AXIS" |
| 1152 | assignment | 값을 대상에 대입합니다: LevelBoundsUm = _snapshot.CommonReviewLevelBoundsUm |
| 1153 | assignment | 값을 대상에 대입합니다: LevelColors = _snapshot.CommonReviewLevelColors |
| 1155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 1155 | local-declaration | 지역 변수를 선언합니다: var preview = CurrentSampleOffsetPreview(); |
| 1155 | variable-initializer | 변수의 초기값을 지정합니다: preview = CurrentSampleOffsetPreview() |
| 1156 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints, displaySnapshot) : GetResultPoints(basisPoints, projection)) : OverlaySampleOffsetPreview(basisPoints, preview) |
| 1156 | local-declaration | 지역 변수를 선언합니다: var points = preview is null ? OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints, displaySnapshot) : GetResultPoints(basisPoints, projection)) : OverlaySampleOffsetPreview(basisPoints, preview); |
| 1156 | variable-initializer | 변수의 초기값을 지정합니다: points = preview is null ? OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints, displaySnapshot) : GetResultPoints(basisPoints, projection)) : OverlaySampleOffsetPreview(basisPoints, preview) |
| 1157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FilterEditedResultPoints(basisPoints, displaySnapshot) |
| 1157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleReviewResults(projection is null ? FilterEditedResultPoints(basisPoints, displaySnapshot) : GetResultPoints(basisPoints, projection)) |
| 1157 | conditional-expression | 조건에 따라 결과식을 선택합니다: projection is null ? FilterEditedResultPoints(basisPoints, displaySnapshot) : GetResultPoints(basisPoints, projection) |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetResultPoints(basisPoints, projection) |
| 1159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverlaySampleOffsetPreview(basisPoints, preview) |
| 1160 | local-declaration | 지역 변수를 선언합니다: var fitResultTiles = editing && HasResultViewFilter; |
| 1160 | variable-initializer | 변수의 초기값을 지정합니다: fitResultTiles = editing && HasResultViewFilter |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddEditedFineLineMasks(offsetPoints, points) |
| 1161 | conditional-expression | 조건에 따라 결과식을 선택합니다: fitResultTiles ? AddEditedFineLineMasks(offsetPoints, points) : points |
| 1161 | local-declaration | 지역 변수를 선언합니다: var resultMapPoints = fitResultTiles ? AddEditedFineLineMasks(offsetPoints, points) : points; |
| 1161 | variable-initializer | 변수의 초기값을 지정합니다: resultMapPoints = fitResultTiles ? AddEditedFineLineMasks(offsetPoints, points) : points |
| 1162 | assignment | 값을 대상에 대입합니다: _renderedResultPoints = points |
| 1163 | assignment | 값을 대상에 대입합니다: _renderedOffsetPoints = offsetPoints |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAllCellScope() |
| 1164 | local-declaration | 지역 변수를 선언합니다: var allCellScope = IsAllCellScope(); |
| 1164 | variable-initializer | 변수의 초기값을 지정합니다: allCellScope = IsAllCellScope() |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateGlassCellPreviewVisibility(false) |
| 1166 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 1166 | local-declaration | 지역 변수를 선언합니다: var basisScope = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}"; |
| 1166 | variable-initializer | 변수의 초기값을 지정합니다: basisScope = _viewBasis == "HEAD" ? $"HEAD:{_selectedHead}" : $"CELL:{_selectedCell}" |
| 1167 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}:{ResultEditLevel}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1167 | local-declaration | 지역 변수를 선언합니다: var scope = editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}:{ResultEditLevel}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope; |
| 1167 | variable-initializer | 변수의 초기값을 지정합니다: scope = editing ? $"{basisScope}:{ResultEditMode}:{_inspectionFilterEnabled}:{ResultEditOnlyNg}:{ResultEditLevel}" : _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1168 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionFilterEnabled ? $"{basisScope}:INSPECTION:{InspectionConditionSummary()}" : basisScope |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InspectionConditionSummary() |
| 1171 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1171 | conditional-expression | 조건에 따라 결과식을 선택합니다: allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1171 | local-declaration | 지역 변수를 선언합니다: var scopeLabel = _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}"; |
| 1171 | variable-initializer | 변수의 초기값을 지정합니다: scopeLabel = _viewBasis == "HEAD" ? $"HEAD H{_selectedHead:00}" : allCellScope ? editing ? "ALL" : "ALL INSPECTION" : $"CELL {_selectedCell:00}" |
| 1172 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? "ALL" : "ALL INSPECTION" |
| 1174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(points, out _, out _) |
| 1174 | local-declaration | 지역 변수를 선언합니다: var preserveHeadCellPlacement = TryGetHeadCellGrid(points, out _, out _); |
| 1174 | variable-initializer | 변수의 초기값을 지정합니다: preserveHeadCellPlacement = TryGetHeadCellGrid(points, out _, out _) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(offsetPoints, out _, out _) |
| 1175 | local-declaration | 지역 변수를 선언합니다: var preserveOffsetHeadCellPlacement = TryGetHeadCellGrid(offsetPoints, out _, out _); |
| 1175 | variable-initializer | 변수의 초기값을 지정합니다: preserveOffsetHeadCellPlacement = TryGetHeadCellGrid(offsetPoints, out _, out _) |
| 1176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).ToHashSet() |
| 1176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1176 | local-declaration | 지역 변수를 선언합니다: var headCellNumbers = points.Select(point => point.CellNo).ToHashSet(); |
| 1176 | variable-initializer | 변수의 초기값을 지정합니다: headCellNumbers = points.Select(point => point.CellNo).ToHashSet() |
| 1177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Select(point => point.CellNo).ToHashSet() |
| 1177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Select(point => point.CellNo) |
| 1177 | local-declaration | 지역 변수를 선언합니다: var offsetHeadCellNumbers = offsetPoints.Select(point => point.CellNo).ToHashSet(); |
| 1177 | variable-initializer | 변수의 초기값을 지정합니다: offsetHeadCellNumbers = offsetPoints.Select(point => point.CellNo).ToHashSet() |
| 1178 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1178 | local-declaration | 지역 변수를 선언합니다: var mapSnapshot = preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot; |
| 1178 | variable-initializer | 변수의 초기값을 지정합니다: mapSnapshot = preserveHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) |
| 1181 | assignment | 값을 대상에 대입합니다: CellLayouts = displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => headCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headCellNumbers.Contains(layout.CellNo) |
| 1186 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1186 | local-declaration | 지역 변수를 선언합니다: var offsetMapSnapshot = preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot; |
| 1186 | variable-initializer | 변수의 초기값을 지정합니다: offsetMapSnapshot = preserveOffsetHeadCellPlacement ? displaySnapshot with { CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() } : displaySnapshot |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) |
| 1189 | assignment | 값을 대상에 대입합니다: CellLayouts = displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displaySnapshot.CellLayouts .Where(layout => offsetHeadCellNumbers.Contains(layout.CellNo)) .ToArray() |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetHeadCellNumbers.Contains(layout.CellNo) |
| 1194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 1194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 1194 | local-declaration | 지역 변수를 선언합니다: var keys = points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal); |
| 1194 | variable-initializer | 변수의 초기값을 지정합니다: keys = points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 1195 | if | 조건에 따라 분기합니다: if (_inspectionMode is not ("SELECT SHOT" or "SELECT LINE")) |
| 1196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.RemoveWhere(key => !keys.Contains(key)) |
| 1196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(key) |
| 1197 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 1197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(_focusKey) |
| 1197 | if | 조건에 따라 분기합니다: if (_focusKey is not null && !keys.Contains(_focusKey)) |
| 1199 | local-declaration | 지역 변수를 선언합니다: var arrangeHeadGroupsHorizontally = _viewBasis == "CELL"; |
| 1199 | variable-initializer | 변수의 초기값을 지정합니다: arrangeHeadGroupsHorizontally = _viewBasis == "CELL" |
| 1200 | local-declaration | 지역 변수를 선언합니다: var singleCellScope = _viewBasis == "CELL" && _selectedCell > 0; |
| 1200 | variable-initializer | 변수의 초기값을 지정합니다: singleCellScope = _viewBasis == "CELL" && _selectedCell > 0 |
| 1201 | assignment | 값을 대상에 대입합니다: ResultMap.ShowTileValues = preview is not null &#124;&#124; fitResultTiles &#124;&#124; !allCellScope &#124;&#124; _inspectionMode is "ROUGH" or "ALL SHOT" |
| 1202 | assignment | 값을 대상에 대입합니다: ResultMap.ShowMeasuredTileValues = editing &#124;&#124; InspectionPreviewProvider?.IsSampleReviewActive == true |
| 1203 | assignment | 값을 대상에 대입합니다: ResultMap.LimitShotTileSize = fitResultTiles |
| 1204 | assignment | 값을 대상에 대입합니다: ResultMap.MaximumTileHeight = HasResultViewFilter ? 64 : double.PositiveInfinity |
| 1204 | conditional-expression | 조건에 따라 결과식을 선택합니다: HasResultViewFilter ? 64 : double.PositiveInfinity |
| 1205 | assignment | 값을 대상에 대입합니다: OffsetMap.MaximumTileHeight = double.PositiveInfinity |
| 1206 | if | 조건에 따라 분기합니다: if (!resultOnly) |
| 1208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMap.Configure(offsetMapSnapshot, offsetPoints, offsetPoints, [], null, null, "offsetplain", $"SAMPLE&#124;OFFSET&#124;{basisScope}", preserveCellPlacement: preserveOffsetHeadCellPlacement, arrangeHeadGroupsHorizontally: arra… |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetScatterPoints(offsetPoints, basisScope) |
| 1214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetScatter.Configure(OffsetScatterPoints(offsetPoints, basisScope), [], singleCellScope, _snapshot.ToleranceXUm, _snapshot.ToleranceYUm, $"{scopeLabel}에 저장된 Review Offset이 없습니다.", null, $"{_snapshot.RecipeId}&#124;{_snapsh… |
| 1217 | if | 조건에 따라 분기합니다: if (!_offsetAxisInitialized) |
| 1219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SeedScatterAxis(OffsetScatter, OffsetScatterMinInput, OffsetScatterMaxInput, OffsetScatterUnitInput) |
| 1220 | assignment | 값을 대상에 대입합니다: _offsetAxisInitialized = true |
| 1225 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key) |
| 1225 | local-declaration | 지역 변수를 선언합니다: var inspectionOutlineKeys = _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key); |
| 1225 | variable-initializer | 변수의 초기값을 지정합니다: inspectionOutlineKeys = _inspectionFilterEnabled &#124;&#124; projection is null ? Enumerable.Empty<string>() : points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key) |
| 1226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Empty<string>() |
| 1227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => projection.TargetKeys.Contains(point.Key)).Select(point => point.Key) |
| 1227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => projection.TargetKeys.Contains(point.Key)) |
| 1227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projection.TargetKeys.Contains(point.Key) |
| 1228 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? _sampleCopyReference?.Key : null |
| 1228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMap.Configure(mapSnapshot, resultMapPoints, resultMapPoints, _selected, _focusKey, editing ? _sampleCopyReference?.Key : null, preview is null ? "level" : "offsetpreview", $"SAMPLE&#124;RESULT&#124;{scope}", preserveCellPlac… |
| 1229 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? "level" : "offsetpreview" |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultScatter.Configure(points, _selected, singleCellScope, _snapshot.ToleranceXUm, _snapshot.ToleranceYUm, $"{scopeLabel}에 유효한 검사 결과가 없습니다.", _focusKey, $"{_snapshot.RecipeId}&#124;{_snapshot.RunId}", $"SAMPLE&#124;RESULT&#124;{scope}… |
| 1237 | if | 조건에 따라 분기합니다: if (!_resultAxisInitialized) |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SeedScatterAxis(ResultScatter, ResultScatterMinInput, ResultScatterMaxInput, ResultScatterUnitInput) |
| 1240 | assignment | 값을 대상에 대입합니다: _resultAxisInitialized = true |
| 1242 | assignment | 값을 대상에 대입합니다: GlassCellPreviewImage.Source = null |
| 1243 | assignment | 값을 대상에 대입합니다: GlassCellPreviewOverlayImage.Source = null |
| 1244 | assignment | 값을 대상에 대입합니다: GlassCellPreviewLabels.ItemsSource = null |
| 1245 | assignment | 값을 대상에 대입합니다: GlassCellPreviewSummary.Text = "" |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshLevelLegend() |
| 1247 | local-declaration | 지역 변수를 선언합니다: var resetMapScroll = _mapCanvasScope != scope; |
| 1247 | variable-initializer | 변수의 초기값을 지정합니다: resetMapScroll = _mapCanvasScope != scope |
| 1248 | assignment | 값을 대상에 대입합니다: _mapCanvasScope = scope |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(resetMapScroll) |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count() |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)).Distinct() |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.ShotNo)) |
| 1251 | local-declaration | 지역 변수를 선언합니다: var shotCount = points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count(); |
| 1251 | variable-initializer | 변수의 초기값을 지정합니다: shotCount = points.Select(point => (point.CellNo, point.ShotNo)).Distinct().Count() |
| 1252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(HasDisplayedResult) |
| 1252 | local-declaration | 지역 변수를 선언합니다: var measured = points.Count(HasDisplayedResult); |
| 1252 | variable-initializer | 변수의 초기값을 지정합니다: measured = points.Count(HasDisplayedResult) |
| 1253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK") |
| 1253 | local-declaration | 지역 변수를 선언합니다: var ok = points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK"); |
| 1253 | variable-initializer | 변수의 초기값을 지정합니다: ok = points.Count(point => point.HasMeasurementHistory && point.WorkingJudge == "OK") |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG") |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasDisplayedResult(point) |
| 1254 | local-declaration | 지역 변수를 선언합니다: var ng = points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG"); |
| 1254 | variable-initializer | 변수의 초기값을 지정합니다: ng = points.Count(point => HasDisplayedResult(point) && point.WorkingJudge == "NG") |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized) |
| 1255 | local-declaration | 지역 변수를 선언합니다: var offsets = offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized); |
| 1255 | variable-initializer | 변수의 초기값을 지정합니다: offsets = offsetPoints.Count(point => point.HasAppliedOffset && !point.IsMeasurementOffsetInitialized) |
| 1256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetPoints.Count(point => point.IsMeasurementOffsetInitialized) |
| 1256 | local-declaration | 지역 변수를 선언합니다: var initialized = offsetPoints.Count(point => point.IsMeasurementOffsetInitialized); |
| 1256 | variable-initializer | 변수의 초기값을 지정합니다: initialized = offsetPoints.Count(point => point.IsMeasurementOffsetInitialized) |
| 1258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InspectionConditionSummary() |
| 1258 | conditional-expression | 조건에 따라 결과식을 선택합니다: !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : "" |
| 1258 | local-declaration | 지역 변수를 선언합니다: var inspectionSummary = !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : ""; |
| 1258 | variable-initializer | 변수의 초기값을 지정합니다: inspectionSummary = !editing && _inspectionFilterEnabled ? $" · INSPECTION · {InspectionConditionSummary()}" : "" |
| 1259 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1259 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1259 | local-declaration | 지역 변수를 선언합니다: var allScopeMapName = preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP"; |
| 1259 | variable-initializer | 변수의 초기값을 지정합니다: allScopeMapName = preview is not null ? "계산된 OFFSET MAP" : editing ? "검사 결과 MAP" : "검사 대상 SHOT MAP" |
| 1260 | conditional-expression | 조건에 따라 결과식을 선택합니다: _viewBasis == "HEAD" ? $"H{_selectedHead:00} 기준 · {(preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음")} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shotCount:N0}개" : allCellScope ? $"ALL · |
| 1260 | assignment | 값을 대상에 대입합니다: CellBasisText.Text = (_viewBasis == "HEAD" ? $"H{_selectedHead:00} 기준 · {(preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음")} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shotCount:N0}개" :  |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct().Count() |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct() |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1261 | conditional-expression | 조건에 따라 결과식을 선택합니다: preserveHeadCellPlacement ? "실제 CELL 행열" : "CELL 배치 정보 없음" |
| 1262 | conditional-expression | 조건에 따라 결과식을 선택합니다: allCellScope ? $"ALL · {allScopeMapName} · CELL {points.Select(point => point.CellNo).Distinct().Count():N0}개 · SHOT {shotCount:N0}개" : $"CELL {_selectedCell:00} 기준 · HEAD {points.Select(point => point.HeadNo).Distinct().Count():N |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct().Count() |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Distinct() |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo).Distinct().Count() |
| 1264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo).Distinct() |
| 1264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.HeadNo) |
| 1266 | assignment | 값을 대상에 대입합니다: ResultMapTitle.Text = preview is null ? "검사 결과" : "계산된 OFFSET" |
| 1266 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? "검사 결과" : "계산된 OFFSET" |
| 1267 | assignment | 값을 대상에 대입합니다: ResultSummaryText.Text = preview is null ? $"측정 {measured:N0} · OK {ok:N0} · NG {ng:N0} · 미측정 {Math.Max(0, points.Length - measured):N0}" : $"계산 {measured:N0} · 값 없음 {Math.Max(0, points.Length - measured):N0}" |
| 1267 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview is null ? $"측정 {measured:N0} · OK {ok:N0} · NG {ng:N0} · 미측정 {Math.Max(0, points.Length - measured):N0}" : $"계산 {measured:N0} · 값 없음 {Math.Max(0, points.Length - measured):N0}" |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, points.Length - measured) |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, points.Length - measured) |
| 1270 | local-declaration | 지역 변수를 선언합니다: var offsetTitle = writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" }; |
| 1270 | switch-expression | 값별 결과식을 선택합니다: writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" } |
| 1270 | variable-initializer | 변수의 초기값을 지정합니다: offsetTitle = writePreview?.Mode switch { ENSampleOffsetApplyMode.Replace => "갱신 OFFSET 미리보기", ENSampleOffsetApplyMode.Accumulate => "누적 OFFSET 미리보기", _ => "현재 REVIEW OFFSET" } |
| 1276 | assignment | 값을 대상에 대입합니다: OffsetMapTitle.Text = OffsetCollapsedTitle.Text = offsetTitle |
| 1276 | assignment | 값을 대상에 대입합니다: OffsetCollapsedTitle.Text = offsetTitle |
| 1277 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is null ? "현재값" : "미리보기" |
| 1277 | local-declaration | 지역 변수를 선언합니다: var offsetCountLabel = writePreview is null ? "현재값" : "미리보기"; |
| 1277 | variable-initializer | 변수의 초기값을 지정합니다: offsetCountLabel = writePreview is null ? "현재값" : "미리보기" |
| 1278 | assignment | 값을 대상에 대입합니다: OffsetSummaryText.Text = $"{offsetCountLabel} {offsets:N0} · 초기화 {initialized:N0} · 값 없음 {Math.Max(0, offsetPoints.Length - offsets - initialized):N0}" |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, offsetPoints.Length - offsets - initialized) |
| 1279 | local-declaration | 지역 변수를 선언합니다: var offsetFileName = writePreview?.BasisFileName ?? _snapshot.FinalOffsetFileName; |
| 1279 | variable-initializer | 변수의 초기값을 지정합니다: offsetFileName = writePreview?.BasisFileName ?? _snapshot.FinalOffsetFileName |
| 1280 | assignment | 값을 대상에 대입합니다: OffsetFileNameText.Text = !string.IsNullOrWhiteSpace(offsetFileName) ? offsetFileName : "Review Offset 파일 없음" |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(offsetFileName) |
| 1280 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(offsetFileName) ? offsetFileName : "Review Offset 파일 없음" |
| 1281 | assignment | 값을 대상에 대입합니다: OffsetFileNameText.ToolTip = writePreview is not null ? OffsetFileNameText.Text : !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1281 | conditional-expression | 조건에 따라 결과식을 선택합니다: writePreview is not null ? OffsetFileNameText.Text : !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) |
| 1282 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) ? _snapshot.FinalOffsetFilePath : _snapshot.FinalOffsetStatusText |
| 1283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1283 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? CurrentLoadedSampleResult() : null |
| 1283 | local-declaration | 지역 변수를 선언합니다: var loadedResult = editing ? CurrentLoadedSampleResult() : null; |
| 1283 | variable-initializer | 변수의 초기값을 지정합니다: loadedResult = editing ? CurrentLoadedSampleResult() : null |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(loadedResult, preview is not null) |
| 1285 | local-declaration | 지역 변수를 선언합니다: var resultPath = loadedResult?.FilePath; |
| 1285 | variable-initializer | 변수의 초기값을 지정합니다: resultPath = loadedResult?.FilePath |
| 1286 | assignment | 값을 대상에 대입합니다: SampleResultInspectionText.Text = string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) ? "-" : loadedResult.InspectionSummary |
| 1286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) |
| 1286 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(loadedResult?.InspectionSummary) ? "-" : loadedResult.InspectionSummary |
| 1287 | assignment | 값을 대상에 대입합니다: SampleResultFileText.Text = string.IsNullOrWhiteSpace(resultPath) ? "-" : Path.GetFileName(resultPath) |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(resultPath) |
| 1287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(resultPath) |
| 1287 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(resultPath) ? "-" : Path.GetFileName(resultPath) |
| 1288 | assignment | 값을 대상에 대입합니다: SampleResultFileText.ToolTip = resultPath |
| 1289 | conditional-expression | 조건에 따라 결과식을 선택합니다: loadedResult is not null ? _sampleCopyReference : null |
| 1289 | local-declaration | 지역 변수를 선언합니다: var reference = loadedResult is not null ? _sampleCopyReference : null; |
| 1289 | variable-initializer | 변수의 초기값을 지정합니다: reference = loadedResult is not null ? _sampleCopyReference : null |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(reference) |
| 1290 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1290 | local-declaration | 지역 변수를 선언합니다: var referenceResult = reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)); |
| 1290 | variable-initializer | 변수의 초기값을 지정합니다: referenceResult = reference is null ? null : loadedResult?.Shots.GetValueOrDefault(SamplePointId(reference)) |
| 1291 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceText.Text = reference is null ? "-" : SampleResultShotLabel(reference) |
| 1291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(reference) |
| 1291 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference is null ? "-" : SampleResultShotLabel(reference) |
| 1292 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceXText.Text = FormatReferenceAxis(referenceResult?.XUm) |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatReferenceAxis(referenceResult?.XUm) |
| 1293 | assignment | 값을 대상에 대입합니다: SampleCopyReferenceYText.Text = FormatReferenceAxis(referenceResult?.YUm) |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatReferenceAxis(referenceResult?.YUm) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshMapsCore"]
 N0["L1142 if"]
 M -->|포함| N0
 N1["L1143 if"]
 M -->|포함| N1
 N2["L1195 if"]
 M -->|포함| N2
 N3["L1197 if"]
 M -->|포함| N3
 N4["L1206 if"]
 M -->|포함| N4
 N5["L1217 if"]
 N4 -->|포함| N5
 N6["L1237 if"]
 M -->|포함| N6
 N7["L1270 switch-expression"]
 M -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatReferenceAxis` · L1296–1298

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1296–1298](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1296-L1298)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1292–1292](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1292-L1292) | FormatReferenceAxis | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1293–1293](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1293-L1293) | FormatReferenceAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1296 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1297 | (value / 1000.0).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1296 | conditional-expression | 조건에 따라 결과식을 선택합니다: valueUm is double value && double.IsFinite(value) ? (value / 1000.0).ToString("+0.0000;-0.0000;0.0000", CultureInfo.InvariantCulture) + " mm" : "-" |
| 1297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (value / 1000.0).ToString("+0.0000;-0.0000;0.0000", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SampleReviewMeasurementSource` · L1300–1300

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1300–1300](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1300-L1300)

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
| 1300 | variable-initializer | 변수의 초기값을 지정합니다: SampleReviewMeasurementSource = "SAMPLE_REVIEW" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasDisplayedResult` · L1302–1303

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1302–1303](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1302-L1303)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1254–1254](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1254-L1254) | HasDisplayedResult | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FilterEditedResultPoints` · L1305–1317

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1305–1317](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1305-L1317)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1157–1157](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1157-L1157) | FilterEditedResultPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1309 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 1312 | basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!onlyNg &#124;&#124; result.Judge == "NG") && (level < 0 &#124;&#124; CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric, displaySnapshot.LevelBoundsUm) == level)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1312 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1313 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1313 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1052 |
| 1315 | CManualInspectionLevels.Evaluate | resolved | int? Drilling.UI.Views.CManualInspectionLevels.Evaluate(double?, double?, string, System.Collections.Generic.IReadOnlyList<double>) · Drilling.UI/Views/CManualInspectionUiContract.cs:170 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1308 | if | 조건에 따라 분기합니다: if (!HasResultViewFilter) |
| 1308 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 1309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1309 | if | 조건에 따라 분기합니다: if (CurrentLoadedSampleResult() is not { } frame) |
| 1309 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 1310 | local-declaration | 지역 변수를 선언합니다: var onlyNg = ResultEditOnlyNg; |
| 1310 | variable-initializer | 변수의 초기값을 지정합니다: onlyNg = ResultEditOnlyNg |
| 1311 | local-declaration | 지역 변수를 선언합니다: var level = ResultEditLevel; |
| 1311 | variable-initializer | 변수의 초기값을 지정합니다: level = ResultEditLevel |
| 1312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!onlyNg &#124;&#124; result.Judge == "NG") && (level < 0 &#124;&#124; CManualInspectionLevels.Evaluate(r… |
| 1312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!onlyNg &#124;&#124; result.Judge == "NG") && (level < 0 &#124;&#124; CManualInspectionLevels.Evaluate(r… |
| 1312 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints.Where(point => !point.IsMasked && frame.Shots.GetValueOrDefault(SamplePointId(point)) is { Judge: "OK" or "NG" } result && (!onlyNg &#124;&#124; result.Judge == "NG") && (level < 0 &#124;&#124; CManualInspectionLevels.Evaluate(resu |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(point)) |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Evaluate(result.XUm, result.YUm, displaySnapshot.LevelMetric, displaySnapshot.LevelBoundsUm) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FilterEditedResultPoints"]
 N0["L1308 if"]
 M -->|포함| N0
 N1["L1309 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddEditedFineLineMasks` · L1319–1328

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1319–1328](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1319-L1328)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1161–1161](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1161-L1161) | AddEditedFineLineMasks | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1323 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 1323 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 1324 | results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row)>.ToHashSet<(int CellNo, int HeadNo, int Row)>() |
| 1324 | results.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo, int Row)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo, int Row)>) |
| 1325 | basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 1325 | basisPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1326 | measuredLines.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row)>.Contains((int CellNo, int HeadNo, int Row)) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1322 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled &#124;&#124; ResultEditOnlyNg &#124;&#124; ResultEditLevel >= 0 &#124;&#124; results.Length == 0 &#124;&#124; !string.Equals(CurrentLoadedSampleResult()?.Mode, "FINE", StringComparison.OrdinalIgnoreCase)) |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(CurrentLoadedSampleResult()?.Mode, "FINE", StringComparison.OrdinalIgnoreCase) |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1323 | return | 호출자에게 값 또는 제어를 반환합니다: return results; |
| 1324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet() |
| 1324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Select(point => (point.CellNo, point.HeadNo, point.Row)) |
| 1324 | local-declaration | 지역 변수를 선언합니다: var measuredLines = results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet(); |
| 1324 | variable-initializer | 변수의 초기값을 지정합니다: measuredLines = results.Select(point => (point.CellNo, point.HeadNo, point.Row)).ToHashSet() |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select(point => point with { WorkingJudge = "UNMEASURED", WorkingXUm = null, WorkingYUm = null }) |
| 1325 | return | 호출자에게 값 또는 제어를 반환합니다: return [..results, ..basisPoints.Where(point => point.IsMasked && measuredLines.Contains((point.CellNo, point.HeadNo, point.Row))) .Select(point => point with { WorkingJudge = "UNMEASURED", WorkingXUm = null, WorkingYUm = null })] |
| 1326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measuredLines.Contains((point.CellNo, point.HeadNo, point.Row)) |
| 1327 | assignment | 값을 대상에 대입합니다: WorkingJudge = "UNMEASURED" |
| 1327 | assignment | 값을 대상에 대입합니다: WorkingXUm = null |
| 1327 | assignment | 값을 대상에 대입합니다: WorkingYUm = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddEditedFineLineMasks"]
 N0["L1322 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OverlaySampleReviewResults` · L1330–1367

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1330–1367](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1330-L1367)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1157–1158](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1157-L1158) | OverlaySampleReviewResults | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1333 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 1334 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1337 | _sampleDisplayPoints.Clear | resolved | void System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.Clear() |
| 1339 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1340 | SelectedBeamNo | resolved | int Drilling.UI.Views.CManualInspectionSampleView.SelectedBeamNo() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:884 |
| 1343 | points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.TryGetValue(point.Key, out var cached) && ReferenceEquals(point, cached.Source) && Equals(cached.Result, result)) return cached.Disp… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1343 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 1345 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1052 |
| 1346 | .Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 1347 | .Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 1348 | _sampleDisplayPoints.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)>.TryGetValue(string, out (Drilling.UI.Views.CManualInspectionUiPoint Source, Drilling.UI.Views.CSampleReviewMeasurement? Result, Drilling.UI.Views.CManualInspectionUiPoint Display)) |
| 1349 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1349 | Equals | resolved | bool object.Equals(object?, object?) |
| 1356 | frame!.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47 |
| 1362 | frame.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1332 | local-declaration | 지역 변수를 선언합니다: var editing = _inspectionMode == ResultEditMode; |
| 1332 | variable-initializer | 변수의 초기값을 지정합니다: editing = _inspectionMode == ResultEditMode |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 1333 | conditional-expression | 조건에 따라 결과식을 선택합니다: editing ? CurrentLoadedSampleResult() : InspectionPreviewProvider?.SampleReviewResults |
| 1333 | local-declaration | 지역 변수를 선언합니다: var frame = editing ? CurrentLoadedSampleResult() : InspectionPreviewProvider?.SampleReviewResults; |
| 1333 | variable-initializer | 변수의 초기값을 지정합니다: frame = editing ? CurrentLoadedSampleResult() : InspectionPreviewProvider?.SampleReviewResults |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, _sampleDisplayFrame) |
| 1334 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(frame, _sampleDisplayFrame)) |
| 1336 | assignment | 값을 대상에 대입합니다: _sampleDisplayFrame = frame |
| 1337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleDisplayPoints.Clear() |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_snapshot.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 1339 | if | 조건에 따라 분기합니다: if (!editing && (frame is null &#124;&#124; !frame.RecipeId.Equals(_snapshot.RecipeId, StringComparison.OrdinalIgnoreCase) &#124;&#124; frame.RunId != _snapshot.RunId &#124;&#124; frame.BeamNo != SelectedBeamNo())) |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectedBeamNo() |
| 1341 | return | 호출자에게 값 또는 제어를 반환합니다: return points; |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.Tr… |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.Tr… |
| 1343 | return | 호출자에게 값 또는 제어를 반환합니다: return points.Select(point => { var id = SamplePointId(point); var result = frame?.Shots.GetValueOrDefault(id); if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) return point; if (_sampleDisplayPoints.TryGe |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 1345 | local-declaration | 지역 변수를 선언합니다: var id = SamplePointId(point); |
| 1345 | variable-initializer | 변수의 초기값을 지정합니다: id = SamplePointId(point) |
| 1346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.GetValueOrDefault(id) |
| 1346 | local-declaration | 지역 변수를 선언합니다: var result = frame?.Shots.GetValueOrDefault(id); |
| 1346 | variable-initializer | 변수의 초기값을 지정합니다: result = frame?.Shots.GetValueOrDefault(id) |
| 1347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Shots.ContainsKey(id) |
| 1347 | if | 조건에 따라 분기합니다: if (point.IsMasked &#124;&#124; (!editing && frame?.Shots.ContainsKey(id) != true)) |
| 1347 | return | 호출자에게 값 또는 제어를 반환합니다: return point; |
| 1348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleDisplayPoints.TryGetValue(point.Key, out var cached) |
| 1348 | if | 조건에 따라 분기합니다: if (_sampleDisplayPoints.TryGetValue(point.Key, out var cached) && ReferenceEquals(point, cached.Source) && Equals(cached.Result, result)) |
| 1349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(point, cached.Source) |
| 1349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(cached.Result, result) |
| 1350 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.Display; |
| 1351 | local-declaration | 지역 변수를 선언합니다: var display = point with { WorkingJudge = result?.Judge ?? "UNMEASURED", WorkingXUm = result?.XUm, WorkingYUm = result?.YUm, BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id), IsMeasurementOffsetInitialized = false,  |
| 1351 | variable-initializer | 변수의 초기값을 지정합니다: display = point with { WorkingJudge = result?.Judge ?? "UNMEASURED", WorkingXUm = result?.XUm, WorkingYUm = result?.YUm, BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id), IsMeasurementOffsetInitialized = false, IsMe |
| 1353 | assignment | 값을 대상에 대입합니다: WorkingJudge = result?.Judge ?? "UNMEASURED" |
| 1354 | assignment | 값을 대상에 대입합니다: WorkingXUm = result?.XUm |
| 1355 | assignment | 값을 대상에 대입합니다: WorkingYUm = result?.YUm |
| 1356 | assignment | 값을 대상에 대입합니다: BeamNo = result is null ? point.BeamNo : frame!.GetShotBeam(id) |
| 1356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame!.GetShotBeam(id) |
| 1356 | conditional-expression | 조건에 따라 결과식을 선택합니다: result is null ? point.BeamNo : frame!.GetShotBeam(id) |
| 1357 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 1358 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = result is { Judge: "NG", XUm: null } |
| 1359 | assignment | 값을 대상에 대입합니다: Source = SampleReviewMeasurementSource |
| 1360 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 1361 | assignment | 값을 대상에 대입합니다: ReferenceKey = "" |
| 1362 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin = result is null ? "" : $"SAMPLE {frame!.Mode} · Beam {frame.GetShotBeam(id)}" |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.GetShotBeam(id) |
| 1362 | conditional-expression | 조건에 따라 결과식을 선택합니다: result is null ? "" : $"SAMPLE {frame!.Mode} · Beam {frame.GetShotBeam(id)}" |
| 1364 | assignment | 값을 대상에 대입합니다: _sampleDisplayPoints[point.Key] = (point, result, display) |
| 1365 | return | 호출자에게 값 또는 제어를 반환합니다: return display; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OverlaySampleReviewResults"]
 N0["L1334 if"]
 M -->|포함| N0
 N1["L1339 if"]
 M -->|포함| N1
 N2["L1347 if"]
 M -->|포함| N2
 N3["L1348 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetResultPoints` · L1369–1386

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1369–1386](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1369-L1386)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1158–1158](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1158-L1158) | GetResultPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1374 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1375 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1382 | basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1382 | basisPoints .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1383 | projection.PointKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1373 | if | 조건에 따라 분기합니다: if (!_inspectionFilterEnabled) |
| 1373 | return | 호출자에게 값 또는 제어를 반환합니다: return basisPoints; |
| 1374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_resultPointBasisSource, basisPoints) |
| 1374 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_resultPointBasisSource, basisPoints) && ReferenceEquals(_resultPointProjection, projection)) |
| 1375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_resultPointProjection, projection) |
| 1377 | return | 호출자에게 값 또는 제어를 반환합니다: return _filteredResultPointCache; |
| 1380 | assignment | 값을 대상에 대입합니다: _resultPointBasisSource = basisPoints |
| 1381 | assignment | 값을 대상에 대입합니다: _resultPointProjection = projection |
| 1382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) |
| 1382 | assignment | 값을 대상에 대입합니다: _filteredResultPointCache = basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray() |
| 1382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basisPoints .Where(point => projection.PointKeys.Contains(point.Key)) .ToArray() |
| 1383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projection.PointKeys.Contains(point.Key) |
| 1385 | return | 호출자에게 값 또는 제어를 반환합니다: return _filteredResultPointCache; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetResultPoints"]
 N0["L1373 if"]
 M -->|포함| N0
 N1["L1374 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MapViewport_SizeChanged` · L1388–1388

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1388–1388](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1388-L1388)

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
| 1388 | QueueMapCanvasUpdate | resolved | void Drilling.UI.Views.CManualInspectionSampleView.QueueMapCanvasUpdate(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1408 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueMapCanvasUpdate(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultMapScrollViewer_ScrollChanged` · L1390–1391

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1390–1391](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1390-L1391)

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
| 1391 | SynchronizeMapScroll | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeMapScroll(ResultMapScrollViewer, OffsetMapScrollViewer) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetMapScrollViewer_ScrollChanged` · L1393–1394

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1393–1394](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1393-L1394)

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
| 1394 | SynchronizeMapScroll | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizeMapScroll(OffsetMapScrollViewer, ResultMapScrollViewer) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SynchronizeMapScroll` · L1396–1406

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1396–1406](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1396-L1406)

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
| 1402 | target.ScrollToHorizontalOffset | unresolved | None |
| 1403 | target.ScrollToVerticalOffset | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1398 | if | 조건에 따라 분기합니다: if (_syncingMapScroll &#124;&#124; _viewBasis != "HEAD" &#124;&#124; HasResultViewFilter) |
| 1398 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1399 | try | 예외 처리 범위입니다: try |
| 1401 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = true |
| 1402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ScrollToHorizontalOffset(source.HorizontalOffset) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ScrollToVerticalOffset(source.VerticalOffset) |
| 1405 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = false |
| 1405 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SynchronizeMapScroll"]
 N0["L1398 if"]
 M -->|포함| N0
 N1["L1399 try"]
 M -->|포함| N1
 N2["L1405 finally"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `QueueMapCanvasUpdate` · L1408–1420

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1408–1420](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1408-L1420)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:730–730](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L730-L730) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:737–737](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L737-L737) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1249–1249](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1249-L1249) | QueueMapCanvasUpdate | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1388–1388](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1388-L1388) | QueueMapCanvasUpdate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1411 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 1412 | Dispatcher.BeginInvoke | unresolved | None |
| 1412 | new Action | unresolved | None |
| 1414 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 1418 | UpdateMapCanvasSize | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateMapCanvasSize(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1422 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1410 | assignment | 값을 대상에 대입합니다: _resetMapScrollPending &#124;= resetScroll |
| 1411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _mapCanvasUpdatePending, 1) |
| 1411 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; Interlocked.Exchange(ref _mapCanvasUpdatePending, 1) != 0) |
| 1411 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Loaded, new Action(() => { Interlocked.Exchange(ref _mapCanvasUpdatePending, 0); if (!IsLoaded) return; var reset = _resetMapScrollPending; _resetMapScrollPending = false; Update… |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(() => { Interlocked.Exchange(ref _mapCanvasUpdatePending, 0); if (!IsLoaded) return; var reset = _resetMapScrollPending; _resetMapScrollPending = false; UpdateMapCanvasSize(reset); }) |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _mapCanvasUpdatePending, 0) |
| 1415 | if | 조건에 따라 분기합니다: if (!IsLoaded) |
| 1415 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1416 | local-declaration | 지역 변수를 선언합니다: var reset = _resetMapScrollPending; |
| 1416 | variable-initializer | 변수의 초기값을 지정합니다: reset = _resetMapScrollPending |
| 1417 | assignment | 값을 대상에 대입합니다: _resetMapScrollPending = false |
| 1418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateMapCanvasSize(reset) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["QueueMapCanvasUpdate"]
 N0["L1411 if"]
 M -->|포함| N0
 N1["L1415 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateMapCanvasSize` · L1422–1483

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1422–1483](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1422-L1483)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1418–1418](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1418-L1418) | UpdateMapCanvasSize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1426 | ViewportSize | candidate | OverloadResolutionFailure |
| 1427 | ViewportSize | candidate | OverloadResolutionFailure |
| 1428 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1509 |
| 1429 | TryGetHeadCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetHeadCellGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1509 |
| 1430 | TryGetAllCellCardGrid | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.TryGetAllCellCardGrid(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, out int, out int) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1517 |
| 1434 | IsAllCellScope | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsAllCellScope() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:761 |
| 1443 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1447 | HeadCardHeight | resolved | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1485 |
| 1448 | Math.Max | candidate | OverloadResolutionFailure |
| 1449 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1450 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1453 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1459 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1463 | HeadCardHeight | resolved | double Drilling.UI.Views.CManualInspectionSampleView.HeadCardHeight(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1485 |
| 1464 | Math.Max | candidate | OverloadResolutionFailure |
| 1465 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1466 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1469 | SetMapCanvasSize | candidate | OverloadResolutionFailure |
| 1471 | ResultMapScrollViewer.UpdateLayout | unresolved | None |
| 1472 | OffsetMapScrollViewer.UpdateLayout | unresolved | None |
| 1477 | ResultMapScrollViewer.ScrollToHorizontalOffset | unresolved | None |
| 1478 | ResultMapScrollViewer.ScrollToVerticalOffset | unresolved | None |
| 1479 | OffsetMapScrollViewer.ScrollToHorizontalOffset | unresolved | None |
| 1480 | OffsetMapScrollViewer.ScrollToVerticalOffset | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1424 | local-declaration | 지역 변수를 선언합니다: var resultLayoutPoints = _renderedResultPoints; |
| 1424 | variable-initializer | 변수의 초기값을 지정합니다: resultLayoutPoints = _renderedResultPoints |
| 1425 | local-declaration | 지역 변수를 선언합니다: var offsetPoints = _renderedOffsetPoints; |
| 1425 | variable-initializer | 변수의 초기값을 지정합니다: offsetPoints = _renderedOffsetPoints |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ViewportSize(ResultMapScrollViewer) |
| 1426 | local-declaration | 지역 변수를 선언합니다: var resultViewport = ViewportSize(ResultMapScrollViewer); |
| 1426 | variable-initializer | 변수의 초기값을 지정합니다: resultViewport = ViewportSize(ResultMapScrollViewer) |
| 1427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ViewportSize(OffsetMapScrollViewer) |
| 1427 | local-declaration | 지역 변수를 선언합니다: var offsetViewport = ViewportSize(OffsetMapScrollViewer); |
| 1427 | variable-initializer | 변수의 초기값을 지정합니다: offsetViewport = ViewportSize(OffsetMapScrollViewer) |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows) |
| 1428 | local-declaration | 지역 변수를 선언합니다: var resultCompact = TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows); |
| 1428 | variable-initializer | 변수의 초기값을 지정합니다: resultCompact = TryGetHeadCellGrid(resultLayoutPoints, out _, out var resultRows) |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows) |
| 1429 | local-declaration | 지역 변수를 선언합니다: var offsetCompact = TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows); |
| 1429 | variable-initializer | 변수의 초기값을 지정합니다: offsetCompact = TryGetHeadCellGrid(offsetPoints, out _, out var offsetRows) |
| 1430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAllCellCardGrid(offsetPoints, out _, out _) |
| 1430 | local-declaration | 지역 변수를 선언합니다: var offsetPhysical = TryGetAllCellCardGrid(offsetPoints, out _, out _); |
| 1430 | variable-initializer | 변수의 초기값을 지정합니다: offsetPhysical = TryGetAllCellCardGrid(offsetPoints, out _, out _) |
| 1431 | assignment | 값을 대상에 대입합니다: OffsetMapScrollViewer.VerticalScrollBarVisibility = offsetPhysical ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1431 | conditional-expression | 조건에 따라 결과식을 선택합니다: offsetPhysical ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAllCellScope() |
| 1434 | local-declaration | 지역 변수를 선언합니다: var allInspectionMap = IsAllCellScope() && HasResultViewFilter; |
| 1434 | variable-initializer | 변수의 초기값을 지정합니다: allInspectionMap = IsAllCellScope() && HasResultViewFilter |
| 1435 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.HorizontalScrollBarVisibility = ScrollBarVisibility.Disabled |
| 1436 | assignment | 값을 대상에 대입합니다: ResultMapScrollViewer.VerticalScrollBarVisibility = allInspectionMap ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1436 | conditional-expression | 조건에 따라 결과식을 선택합니다: allInspectionMap ? ScrollBarVisibility.Disabled : ScrollBarVisibility.Auto |
| 1439 | if | 조건에 따라 분기합니다: if (allInspectionMap) |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, resultViewport.Height) |
| 1445 | else | 앞 조건이 거짓인 경로입니다: else |
| 1445 | if | 조건에 따라 분기합니다: if (resultCompact) |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HeadCardHeight(resultLayoutPoints) |
| 1447 | local-declaration | 지역 변수를 선언합니다: var cardHeight = HeadCardHeight(resultLayoutPoints); |
| 1447 | variable-initializer | 변수의 초기값을 지정합니다: cardHeight = HeadCardHeight(resultLayoutPoints) |
| 1448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16) |
| 1448 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16); |
| 1448 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(resultViewport.Height, resultRows * cardHeight + Math.Max(0, resultRows - 1) * 17 + 16) |
| 1449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, resultRows - 1) |
| 1450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, height) |
| 1452 | else | 앞 조건이 거짓인 경로입니다: else |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(ResultMap, resultViewport.Width, resultViewport.Height) |
| 1455 | if | 조건에 따라 분기합니다: if (offsetPhysical) |
| 1459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, offsetViewport.Height) |
| 1461 | else | 앞 조건이 거짓인 경로입니다: else |
| 1461 | if | 조건에 따라 분기합니다: if (offsetCompact) |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HeadCardHeight(offsetPoints) |
| 1463 | local-declaration | 지역 변수를 선언합니다: var cardHeight = HeadCardHeight(offsetPoints); |
| 1463 | variable-initializer | 변수의 초기값을 지정합니다: cardHeight = HeadCardHeight(offsetPoints) |
| 1464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16) |
| 1464 | local-declaration | 지역 변수를 선언합니다: var height = Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16); |
| 1464 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Max(offsetViewport.Height, offsetRows * cardHeight + Math.Max(0, offsetRows - 1) * 17 + 16) |
| 1465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, offsetRows - 1) |
| 1466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, height) |
| 1468 | else | 앞 조건이 거짓인 경로입니다: else |
| 1469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCanvasSize(OffsetMap, offsetViewport.Width, offsetViewport.Height) |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.UpdateLayout() |
| 1472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.UpdateLayout() |
| 1473 | if | 조건에 따라 분기합니다: if (!resetScroll) |
| 1473 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1474 | try | 예외 처리 범위입니다: try |
| 1476 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = true |
| 1477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.ScrollToHorizontalOffset(0) |
| 1478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultMapScrollViewer.ScrollToVerticalOffset(0) |
| 1479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.ScrollToHorizontalOffset(0) |
| 1480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetMapScrollViewer.ScrollToVerticalOffset(0) |
| 1482 | assignment | 값을 대상에 대입합니다: _syncingMapScroll = false |
| 1482 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateMapCanvasSize"]
 N0["L1439 if"]
 M -->|포함| N0
 N1["L1445 else"]
 N0 -->|포함| N1
 N2["L1445 if"]
 N0 -->|포함| N2
 N3["L1452 else"]
 N1 -->|포함| N3
 N4["L1455 if"]
 M -->|포함| N4
 N5["L1461 else"]
 N4 -->|포함| N5
 N6["L1461 if"]
 N4 -->|포함| N6
 N7["L1468 else"]
 N5 -->|포함| N7
 N8["L1473 if"]
 M -->|포함| N8
 N9["L1474 try"]
 M -->|포함| N9
 N10["L1482 finally"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HeadCardHeight` · L1485–1492

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1485–1492](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1485-L1492)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1447–1447](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1447-L1447) | HeadCardHeight | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1463–1463](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1463-L1463) | HeadCardHeight | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1487 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max | resolved | int System.Collections.Generic.IEnumerable<int>.Max() |
| 1487 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.DefaultIfEmpty<int>(int) |
| 1487 | points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 1487 | points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int HeadNo), Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 1488 | group.Select(point => point.Row).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 1488 | group.Select(point => point.Row).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1488 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1491 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max() |
| 1487 | local-declaration | 지역 변수를 선언합니다: var maximumShotRows = points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max(); |
| 1487 | variable-initializer | 변수의 초기값을 지정합니다: maximumShotRows = points.GroupBy(point => (point.CellNo, point.HeadNo)) .Select(group => group.Select(point => point.Row).Distinct().Count()) .DefaultIfEmpty(1) .Max() |
| 1488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row).Distinct().Count() |
| 1488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row).Distinct() |
| 1488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Row) |
| 1491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(280, 24 + maximumShotRows * 20) |
| 1491 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Max(280, 24 + maximumShotRows * 20); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ViewportSize` · L1494–1499

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1494–1499](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1494-L1499)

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
| 1498 | new Size | unresolved | None |
| 1498 | Math.Max | candidate | OverloadResolutionFailure |
| 1498 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1496 | conditional-expression | 조건에 따라 결과식을 선택합니다: viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth |
| 1496 | local-declaration | 지역 변수를 선언합니다: var width = viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth; |
| 1496 | variable-initializer | 변수의 초기값을 지정합니다: width = viewer.ViewportWidth > 1 ? viewer.ViewportWidth : viewer.ActualWidth |
| 1497 | conditional-expression | 조건에 따라 결과식을 선택합니다: viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight |
| 1497 | local-declaration | 지역 변수를 선언합니다: var height = viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight; |
| 1497 | variable-initializer | 변수의 초기값을 지정합니다: height = viewer.ViewportHeight > 1 ? viewer.ViewportHeight : viewer.ActualHeight |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(Math.Max(80, width), Math.Max(160, height)) |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, width) |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(160, height) |
| 1498 | return | 호출자에게 값 또는 제어를 반환합니다: return new Size(Math.Max(80, width), Math.Max(160, height)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetMapCanvasSize` · L1501–1507

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1501–1507](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1501-L1507)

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
| 1503 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1503 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 1504 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1504 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 1505 | Math.Abs | candidate | OverloadResolutionFailure |
| 1505 | double.IsNaN | candidate | OverloadResolutionFailure |
| 1506 | Math.Abs | candidate | OverloadResolutionFailure |
| 1506 | double.IsNaN | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1503 | assignment | 값을 대상에 대입합니다: width = Math.Max(80, Math.Ceiling(width)) |
| 1503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(80, Math.Ceiling(width)) |
| 1503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(width) |
| 1504 | assignment | 값을 대상에 대입합니다: height = Math.Max(160, Math.Ceiling(height)) |
| 1504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(160, Math.Ceiling(height)) |
| 1504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(height) |
| 1505 | assignment | 값을 대상에 대입합니다: map.Width = width |
| 1505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(map.Width - width) |
| 1505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(map.Width) |
| 1505 | if | 조건에 따라 분기합니다: if (Math.Abs(map.Width - width) > .5 &#124;&#124; double.IsNaN(map.Width)) |
| 1506 | assignment | 값을 대상에 대입합니다: map.Height = height |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(map.Height - height) |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(map.Height) |
| 1506 | if | 조건에 따라 분기합니다: if (Math.Abs(map.Height - height) > .5 &#124;&#124; double.IsNaN(map.Height)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetMapCanvasSize"]
 N0["L1505 if"]
 M -->|포함| N0
 N1["L1506 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetHeadCellGrid` · L1509–1515

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1509–1515](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1509-L1515)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1174–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1174-L1174) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1175–1175](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1175-L1175) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1428–1428](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1428-L1428) | TryGetHeadCellGrid | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1429–1429](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1429-L1429) | TryGetHeadCellGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1513 | points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 1513 | points.Select(point => point.CellNo).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 1513 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 1514 | CManualInspectionMapControl.TryGetCompactCellGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetCompactCellGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<int>, out System.Collections.Generic.Dictionary<int, (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:604 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1511 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 1511 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 1512 | if | 조건에 따라 분기합니다: if (_viewBasis != "HEAD" &#124;&#124; points.Count == 0 &#124;&#124; _snapshot.CellLayouts.Count == 0) |
| 1512 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet() |
| 1513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo).Where(cell => cell > 0) |
| 1513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.CellNo) |
| 1513 | local-declaration | 지역 변수를 선언합니다: var cellNumbers = points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet(); |
| 1513 | variable-initializer | 변수의 초기값을 지정합니다: cellNumbers = points.Select(point => point.CellNo).Where(cell => cell > 0).ToHashSet() |
| 1514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.TryGetCompactCellGrid(_snapshot, cellNumbers, out _, out columns, out rows) |
| 1514 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionMapControl.TryGetCompactCellGrid(_snapshot, cellNumbers, out _, out columns, out rows); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetHeadCellGrid"]
 N0["L1512 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetAllCellCardGrid` · L1517–1524

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1517–1524](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1517-L1524)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1430–1430](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1430-L1430) | TryGetAllCellCardGrid | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1522 | points.Select(point => (point.CellNo, point.HeadNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>.Distinct<(int CellNo, int HeadNo)>() |
| 1522 | points.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo)>) |
| 1523 | CManualInspectionMapControl.TryGetPhysicalCellGroupGrid | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo)>, out System.Collections.Generic.Dictionary<(int CellNo, int HeadNo), (int Column, int Row)>, out int, out int) · Drilling.UI/Views/CManualInspectionMapControl.cs:639 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1519 | assignment | 값을 대상에 대입합니다: columns = rows = 0 |
| 1519 | assignment | 값을 대상에 대입합니다: rows = 0 |
| 1520 | if | 조건에 따라 분기합니다: if (_viewBasis != "CELL" &#124;&#124; _selectedCell != 0 &#124;&#124; points.Count == 0 &#124;&#124; _snapshot.CellLayouts.Count == 0) |
| 1521 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.HeadNo)).Distinct() |
| 1522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => (point.CellNo, point.HeadNo)) |
| 1522 | local-declaration | 지역 변수를 선언합니다: var groups = points.Select(point => (point.CellNo, point.HeadNo)).Distinct(); |
| 1522 | variable-initializer | 변수의 초기값을 지정합니다: groups = points.Select(point => (point.CellNo, point.HeadNo)).Distinct() |
| 1523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(_snapshot, groups, out _, out columns, out rows) |
| 1523 | return | 호출자에게 값 또는 제어를 반환합니다: return CManualInspectionMapControl.TryGetPhysicalCellGroupGrid(_snapshot, groups, out _, out columns, out rows); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetAllCellCardGrid"]
 N0["L1520 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetScatterPoints` · L1526–1547

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1526–1547](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1526-L1547)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1214–1214](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1214-L1214) | OffsetScatterPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1528 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1532 | points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, WorkingYUm = hasValue ? point.BaseYUm : null, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = false, IsOperatorRe… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 1532 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_offsetScatterSource, points) |
| 1528 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_offsetScatterSource, points) && _offsetScatterScope == scope) |
| 1529 | return | 호출자에게 값 또는 제어를 반환합니다: return _offsetScatterPoints; |
| 1530 | assignment | 값을 대상에 대입합니다: _offsetScatterSource = points |
| 1531 | assignment | 값을 대상에 대입합니다: _offsetScatterScope = scope |
| 1532 | assignment | 값을 대상에 대입합니다: _offsetScatterPoints = points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXU |
| 1532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, Wor… |
| 1532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, Wor… |
| 1534 | local-declaration | 지역 변수를 선언합니다: var hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized; |
| 1534 | variable-initializer | 변수의 초기값을 지정합니다: hasValue = point.HasAppliedOffset &#124;&#124; point.IsMeasurementOffsetInitialized |
| 1535 | return | 호출자에게 값 또는 제어를 반환합니다: return point with { WorkingJudge = hasValue ? "OK" : "UNMEASURED", WorkingXUm = hasValue ? point.BaseXUm : null, WorkingYUm = hasValue ? point.BaseYUm : null, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = fal |
| 1537 | assignment | 값을 대상에 대입합니다: WorkingJudge = hasValue ? "OK" : "UNMEASURED" |
| 1537 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? "OK" : "UNMEASURED" |
| 1538 | assignment | 값을 대상에 대입합니다: WorkingXUm = hasValue ? point.BaseXUm : null |
| 1538 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseXUm : null |
| 1539 | assignment | 값을 대상에 대입합니다: WorkingYUm = hasValue ? point.BaseYUm : null |
| 1539 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasValue ? point.BaseYUm : null |
| 1540 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 1541 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = false |
| 1542 | assignment | 값을 대상에 대입합니다: IsOperatorResult = false |
| 1543 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 1546 | return | 호출자에게 값 또는 제어를 반환합니다: return _offsetScatterPoints; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OffsetScatterPoints"]
 N0["L1528 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshLevelLegend` · L1549–1602

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1549–1602](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1549-L1602)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.RefreshLevelLegend() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:262:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1246–1246](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1246-L1246) | RefreshLevelLegend | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1553 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1553 | bounds.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<double>.Select<double, string>(System.Func<double, string>) |
| 1553 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1554 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1557 | ResultLevelLegend.Children.Clear | unresolved | None |
| 1568 | new StackPanel | unresolved | None |
| 1574 | content.Children.Add | unresolved | None |
| 1574 | new Border | unresolved | None |
| 1578 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 1579 | new Thickness | unresolved | None |
| 1582 | new TextBlock | unresolved | None |
| 1589 | text.SetResourceReference | unresolved | None |
| 1590 | content.Children.Add | unresolved | None |
| 1591 | new Border | unresolved | None |
| 1593 | new Thickness | unresolved | None |
| 1594 | new Thickness | unresolved | None |
| 1595 | new Thickness | unresolved | None |
| 1598 | chip.SetResourceReference | unresolved | None |
| 1599 | chip.SetResourceReference | unresolved | None |
| 1600 | ResultLevelLegend.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1551 | local-declaration | 지역 변수를 선언합니다: var bounds = _snapshot.CommonReviewLevelBoundsUm; |
| 1551 | variable-initializer | 변수의 초기값을 지정합니다: bounds = _snapshot.CommonReviewLevelBoundsUm |
| 1552 | local-declaration | 지역 변수를 선언합니다: var colors = _snapshot.CommonReviewLevelColors; |
| 1552 | variable-initializer | 변수의 초기값을 지정합니다: colors = _snapshot.CommonReviewLevelColors |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture)) |
| 1553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("R", CultureInfo.InvariantCulture) |
| 1553 | local-declaration | 지역 변수를 선언합니다: var signature = string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) + "&#124;" + string.Join("&#124;", colors); |
| 1553 | variable-initializer | 변수의 초기값을 지정합니다: signature = string.Join("&#124;", bounds.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) + "&#124;" + string.Join("&#124;", colors) |
| 1554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", colors) |
| 1555 | if | 조건에 따라 분기합니다: if (_levelLegendSignature == signature) |
| 1555 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1556 | assignment | 값을 대상에 대입합니다: _levelLegendSignature = signature |
| 1557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultLevelLegend.Children.Clear() |
| 1558 | if | 조건에 따라 분기합니다: if (bounds.Count < 3 &#124;&#124; colors.Count < 4) |
| 1558 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1559 | local-declaration | 지역 변수를 선언합니다: var ranges = new[] { $"0.0000 ~ {bounds[0] / 1000.0:0.0000} mm", $"> {bounds[0] / 1000.0:0.0000} ~ {bounds[1] / 1000.0:0.0000} mm", $"> {bounds[1] / 1000.0:0.0000} ~ {bounds[2] / 1000.0:0.0000} mm", $"> {bounds[2] / 1000.0:0.0000} |
| 1559 | variable-initializer | 변수의 초기값을 지정합니다: ranges = new[] { $"0.0000 ~ {bounds[0] / 1000.0:0.0000} mm", $"> {bounds[0] / 1000.0:0.0000} ~ {bounds[1] / 1000.0:0.0000} mm", $"> {bounds[1] / 1000.0:0.0000} ~ {bounds[2] / 1000.0:0.0000} mm", $"> {bounds[2] / 1000.0:0.0000} mm" |
| 1566 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 1566 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < 4; i++) |
| 1568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center } |
| 1568 | local-declaration | 지역 변수를 선언합니다: var content = new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center }; |
| 1568 | variable-initializer | 변수의 초기값을 지정합니다: content = new StackPanel { Orientation = Orientation.Horizontal, HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center } |
| 1570 | assignment | 값을 대상에 대입합니다: Orientation = Orientation.Horizontal |
| 1571 | assignment | 값을 대상에 대입합니다: HorizontalAlignment = HorizontalAlignment.Center |
| 1572 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: content.Children.Add(new Border { Width = 9, Height = 9, Background = CManualInspectionDrawing.Color(colors[i]), Margin = new Thickness(0, 0, 5, 0), VerticalAlignment = VerticalAlignment.Center }) |
| 1574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Border { Width = 9, Height = 9, Background = CManualInspectionDrawing.Color(colors[i]), Margin = new Thickness(0, 0, 5, 0), VerticalAlignment = VerticalAlignment.Center } |
| 1576 | assignment | 값을 대상에 대입합니다: Width = 9 |
| 1577 | assignment | 값을 대상에 대입합니다: Height = 9 |
| 1578 | assignment | 값을 대상에 대입합니다: Background = CManualInspectionDrawing.Color(colors[i]) |
| 1578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(colors[i]) |
| 1579 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(0, 0, 5, 0) |
| 1579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 0, 5, 0) |
| 1580 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center } |
| 1582 | local-declaration | 지역 변수를 선언합니다: var text = new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center }; |
| 1582 | variable-initializer | 변수의 초기값을 지정합니다: text = new TextBlock { Text = $"L{i + 1} {ranges[i]}", FontSize = 9, FontWeight = FontWeights.SemiBold, VerticalAlignment = VerticalAlignment.Center } |
| 1584 | assignment | 값을 대상에 대입합니다: Text = $"L{i + 1} {ranges[i]}" |
| 1585 | assignment | 값을 대상에 대입합니다: FontSize = 9 |
| 1586 | assignment | 값을 대상에 대입합니다: FontWeight = FontWeights.SemiBold |
| 1587 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 1589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.SetResourceReference(TextBlock.ForegroundProperty, "TextMutedBrush") |
| 1590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: content.Children.Add(text) |
| 1591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content } |
| 1591 | local-declaration | 지역 변수를 선언합니다: var chip = new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content }; |
| 1591 | variable-initializer | 변수의 초기값을 지정합니다: chip = new Border { Margin = new Thickness(2, 0, 2, 0), Padding = new Thickness(5, 2, 5, 2), BorderThickness = new Thickness(1), Child = content } |
| 1593 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(2, 0, 2, 0) |
| 1593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(2, 0, 2, 0) |
| 1594 | assignment | 값을 대상에 대입합니다: Padding = new Thickness(5, 2, 5, 2) |
| 1594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(5, 2, 5, 2) |
| 1595 | assignment | 값을 대상에 대입합니다: BorderThickness = new Thickness(1) |
| 1595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(1) |
| 1596 | assignment | 값을 대상에 대입합니다: Child = content |
| 1598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: chip.SetResourceReference(Border.BorderBrushProperty, "PanelBorderBrush") |
| 1599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: chip.SetResourceReference(Border.BackgroundProperty, "GridBackgroundBrush") |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResultLevelLegend.Children.Add(chip) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshLevelLegend"]
 N0["L1555 if"]
 M -->|포함| N0
 N1["L1558 if"]
 M -->|포함| N1
 N2["L1566 for"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SeedScatterAxis` · L1604–1613

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1604–1613](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1604-L1613)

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
| 1607 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1608 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1610 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1638 |
| 1611 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1638 |
| 1612 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1638 |
| 1612 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1606 | conditional-expression | 조건에 따라 결과식을 선택합니다: scatter.DisplayValuesInMm ? 0.001 : 1.0 |
| 1606 | local-declaration | 지역 변수를 선언합니다: var displayScale = scatter.DisplayValuesInMm ? 0.001 : 1.0; |
| 1606 | variable-initializer | 변수의 초기값을 지정합니다: displayScale = scatter.DisplayValuesInMm ? 0.001 : 1.0 |
| 1607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(scatter.MinXUm, scatter.MinYUm) |
| 1607 | local-declaration | 지역 변수를 선언합니다: var min = Math.Min(scatter.MinXUm, scatter.MinYUm) * displayScale; |
| 1607 | variable-initializer | 변수의 초기값을 지정합니다: min = Math.Min(scatter.MinXUm, scatter.MinYUm) * displayScale |
| 1608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(scatter.MaxXUm, scatter.MaxYUm) |
| 1608 | local-declaration | 지역 변수를 선언합니다: var max = Math.Max(scatter.MaxXUm, scatter.MaxYUm) * displayScale; |
| 1608 | variable-initializer | 변수의 초기값을 지정합니다: max = Math.Max(scatter.MaxXUm, scatter.MaxYUm) * displayScale |
| 1609 | local-declaration | 지역 변수를 선언합니다: var step = (max - min) / 4; |
| 1609 | variable-initializer | 변수의 초기값을 지정합니다: step = (max - min) / 4 |
| 1610 | assignment | 값을 대상에 대입합니다: minimum.Text = AxisText(min) |
| 1610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(min) |
| 1611 | assignment | 값을 대상에 대입합니다: maximum.Text = AxisText(max) |
| 1611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(max) |
| 1612 | assignment | 값을 대상에 대입합니다: unit.Text = AxisText(step > 0 && double.IsFinite(step) ? step : 1) |
| 1612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(step > 0 && double.IsFinite(step) ? step : 1) |
| 1612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(step) |
| 1612 | conditional-expression | 조건에 따라 결과식을 선택합니다: step > 0 && double.IsFinite(step) ? step : 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyScatterAxis` · L1615–1630

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1615–1630](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1615-L1630)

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
| 1617 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1617 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1618 | TryAxisValue | candidate | OverloadResolutionFailure |
| 1621 | ShowAxisError | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ShowAxisError(string) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1640 |
| 1625 | scatter.SetFixedRange | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedRange(double, double, double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:192 |
| 1626 | scatter.SetGridUnit | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetGridUnit(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:205 |
| 1627 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1638 |
| 1628 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1638 |
| 1629 | AxisText | resolved | string Drilling.UI.Views.CManualInspectionSampleView.AxisText(double) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1638 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(minimumBox.Text, out var minimum) |
| 1617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(maximumBox.Text, out var maximum) |
| 1617 | if | 조건에 따라 분기합니다: if (!TryAxisValue(minimumBox.Text, out var minimum) &#124;&#124; !TryAxisValue(maximumBox.Text, out var maximum) &#124;&#124; !TryAxisValue(unitBox.Text, out var unit) &#124;&#124; minimum >= maximum &#124;&#124; unit <= 0 &#124;&#124; (maximum - minimum) / unit > 40) |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryAxisValue(unitBox.Text, out var unit) |
| 1621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowAxisError("최소값은 최대값보다 작아야 하고, 한 칸 간격은 0보다 커야 합니다. 격자 수는 최대 40칸입니다. (단위: mm)") |
| 1622 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1624 | conditional-expression | 조건에 따라 결과식을 선택합니다: scatter.DisplayValuesInMm ? 1000.0 : 1.0 |
| 1624 | local-declaration | 지역 변수를 선언합니다: var internalScale = scatter.DisplayValuesInMm ? 1000.0 : 1.0; |
| 1624 | variable-initializer | 변수의 초기값을 지정합니다: internalScale = scatter.DisplayValuesInMm ? 1000.0 : 1.0 |
| 1625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.SetFixedRange(minimum * internalScale, maximum * internalScale, minimum * internalScale, maximum * internalScale) |
| 1626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.SetGridUnit(unit * internalScale) |
| 1627 | assignment | 값을 대상에 대입합니다: minimumBox.Text = AxisText(minimum) |
| 1627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(minimum) |
| 1628 | assignment | 값을 대상에 대입합니다: maximumBox.Text = AxisText(maximum) |
| 1628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(maximum) |
| 1629 | assignment | 값을 대상에 대입합니다: unitBox.Text = AxisText(unit) |
| 1629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisText(unit) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyScatterAxis"]
 N0["L1617 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryAxisValue` · L1632–1636

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1632–1636](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1632-L1636)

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
| 1634 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1634 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1635 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1635 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.CurrentCulture, out value) |
| 1634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1634 | if | 조건에 따라 분기합니다: if (double.TryParse(text, NumberStyles.Float, CultureInfo.CurrentCulture, out value) && double.IsFinite(value)) |
| 1634 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) |
| 1635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1635 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) && double.IsFinite(value); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryAxisValue"]
 N0["L1634 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisText` · L1638–1638

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1638–1638](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1638-L1638)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1610–1610](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1610-L1610) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1611–1611](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1611-L1611) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1612–1612](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1612-L1612) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1627–1627](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1627-L1627) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1628–1628](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1628-L1628) | AxisText | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1629–1629](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1629-L1629) | AxisText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1638 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.######", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowAxisError` · L1640–1645

[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1640–1645](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1640-L1645)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1621–1621](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1621-L1621) | ShowAxisError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1642 | Window.GetWindow | unresolved | None |
| 1643 | MessageBox.Show | unresolved | None |
| 1644 | MessageBox.Show | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1642 | if | 조건에 따라 분기합니다: if (Window.GetWindow(this) is { } owner) |
| 1643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(owner, message, "산포도 축 설정", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 1644 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(message, "산포도 축 설정", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 1644 | else | 앞 조건이 거짓인 경로입니다: else |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowAxisError"]
 N0["L1642 if"]
 M -->|포함| N0
 N1["L1644 else"]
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
