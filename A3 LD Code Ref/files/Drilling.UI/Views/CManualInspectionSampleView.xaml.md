# Drilling.UI/Views/CManualInspectionSampleView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | d94dda0fdedeab459ede21e5a6740da23536b9023a3a294fe08062fb1574c225 |
| 파일 분류 | code |
| 원본 크기/행 | 68,392 bytes / 889 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CManualInspectionSampleView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/2ccf63694ba1378861a2.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CManualInspectionSampleView.xaml.cs |
| 이름 있는 요소 | ModeSurface, FilterSurface, HeadSurface, Circle, ItemBorder, ToggleButton, Shell, PART_Popup, CommandSurface, InspectionPanel, InspectionLoadingNotice, InspectionModeSelector, ResultEditFilesPanel, SampleResultFileButton, SampleLastResultButton, RoughOptionsPanel, InspectionHeadItems, InspectionHeadSelectionText, RoughHeadScope, RoughHeadCellScope, FineOptionsPanel, FineLine1, FineLine3, FineLine5, FineLine7, SelectionOptionsPanel, SelectionCellScope, SelectionGlassScope, SelectionHeadScope, ResultEditDetailsPanel, SampleResultInspectionText, SampleResultFileText, InspectionMethodPanel, PtoPMethod, FlyingMethod, BeamSelector, ResultEditCopyReferencePanel, SampleCopyReferenceText, SampleCopyReferenceXText, SampleCopyReferenceYText, SampleSelectedShotCountText, SampleSelectedShotListButton, InspectionCommandDivider, InspectionCommandPanel, ReviewStartButton, ReviewStopButton, ReviewViewerButton, FindMarkButton, OffsetActionPanel, OffsetActionTitle, OffsetCalculationMethodText, OffsetReplacePreviewButton, OffsetAccumulatePreviewButton, OffsetApplyButton, OffsetRollbackButton, OffsetInitButton, LowerAreaGrid, OffsetAreaColumn, ResultAreaColumn, ViewBasisPanel, CellBasisMode, HeadBasisMode, InspectionBasisMode, CellSelector, ResultEditViewFilters, OnlyNgBasisMode, ResultLevelBasisMode, ResultLevelSelector, CellBasisText, ResultHeaderPanel, ResultMapTitle, ResultMapMode, ResultDispersionMode, ResultMapHeaderInfo, ResultLevelLegend, ResultSummaryText, GlassCellPreviewHeaderPanel, GlassCellPreviewSummary, OffsetHeaderPanel, OffsetMapTitle, OffsetMapMode, OffsetDispersionMode, OffsetFileNameText, OffsetSummaryText, OffsetCollapseButton, ResultMapPanel, ResultScatterAxisPanel, ResultScatterMinInput, ResultScatterMaxInput, ResultScatterUnitInput, ResultScatterAxisApplyButton, ResultMapScrollViewer, ResultMap, ResultScatter, OffsetMapPanel, OffsetScatterAxisPanel, OffsetScatterMinInput, OffsetScatterMaxInput, OffsetScatterUnitInput, OffsetScatterAxisApplyButton, OffsetMapScrollViewer, OffsetMap, OffsetScatter, OffsetCollapsedRail, OffsetExpandButton, OffsetCollapsedTitle, GlassCellPreviewPanel, GlassCellPreviewViewport, GlassCellPreviewImage, GlassCellPreviewLabels, GlassCellPreviewOverlayImage |
| 이벤트 개수 | 49 |
| Binding 표현 개수 | 29 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| ModeSurface | L71–71 |
| FilterSurface | L112–112 |
| HeadSurface | L145–145 |
| Circle | L175–175 |
| ItemBorder | L226–226 |
| ToggleButton | L263–263 |
| Shell | L267–267 |
| PART_Popup | L296–296 |
| CommandSurface | L335–335 |
| InspectionPanel | L397–397 |
| InspectionLoadingNotice | L413–413 |
| InspectionModeSelector | L424–424 |
| ResultEditFilesPanel | L429–429 |
| SampleResultFileButton | L430–430 |
| SampleLastResultButton | L431–431 |
| RoughOptionsPanel | L433–433 |
| InspectionHeadItems | L435–435 |
| InspectionHeadSelectionText | L448–448 |
| RoughHeadScope | L451–451 |
| RoughHeadCellScope | L453–453 |
| FineOptionsPanel | L456–456 |
| FineLine1 | L458–458 |
| FineLine3 | L459–459 |
| FineLine5 | L460–460 |
| FineLine7 | L461–461 |
| SelectionOptionsPanel | L463–463 |
| SelectionCellScope | L465–465 |
| SelectionGlassScope | L467–467 |
| SelectionHeadScope | L469–469 |
| ResultEditDetailsPanel | L474–474 |
| SampleResultInspectionText | L484–484 |
| SampleResultFileText | L488–488 |
| InspectionMethodPanel | L492–492 |
| PtoPMethod | L494–494 |
| FlyingMethod | L496–496 |
| BeamSelector | L499–499 |
| ResultEditCopyReferencePanel | L503–503 |
| SampleCopyReferenceText | L512–512 |
| SampleCopyReferenceXText | L525–525 |
| SampleCopyReferenceYText | L528–528 |
| SampleSelectedShotCountText | L534–534 |
| SampleSelectedShotListButton | L536–536 |
| InspectionCommandDivider | L544–544 |
| InspectionCommandPanel | L546–546 |
| ReviewStartButton | L548–548 |
| ReviewStopButton | L564–564 |
| ReviewViewerButton | L569–569 |
| FindMarkButton | L574–574 |
| OffsetActionPanel | L595–595 |
| OffsetActionTitle | L601–601 |
| OffsetCalculationMethodText | L614–614 |
| OffsetReplacePreviewButton | L619–619 |
| OffsetAccumulatePreviewButton | L621–621 |
| OffsetApplyButton | L623–623 |
| OffsetRollbackButton | L628–628 |
| OffsetInitButton | L630–630 |
| LowerAreaGrid | L638–638 |
| OffsetAreaColumn | L645–645 |
| ResultAreaColumn | L646–646 |
| ViewBasisPanel | L649–649 |
| CellBasisMode | L661–661 |
| HeadBasisMode | L663–663 |
| InspectionBasisMode | L665–665 |
| CellSelector | L669–669 |
| ResultEditViewFilters | L671–671 |
| OnlyNgBasisMode | L673–673 |
| ResultLevelBasisMode | L675–675 |
| ResultLevelSelector | L677–677 |
| CellBasisText | L681–681 |
| ResultHeaderPanel | L686–686 |
| ResultMapTitle | L694–694 |
| ResultMapMode | L696–696 |
| ResultDispersionMode | L698–698 |
| ResultMapHeaderInfo | L701–701 |
| ResultLevelLegend | L703–703 |
| ResultSummaryText | L705–705 |
| GlassCellPreviewHeaderPanel | L710–710 |
| GlassCellPreviewSummary | L718–718 |
| OffsetHeaderPanel | L724–724 |
| OffsetMapTitle | L730–730 |
| OffsetMapMode | L732–732 |
| OffsetDispersionMode | L734–734 |
| OffsetFileNameText | L737–737 |
| OffsetSummaryText | L740–740 |
| OffsetCollapseButton | L742–742 |
| ResultMapPanel | L752–752 |
| ResultScatterAxisPanel | L758–758 |
| ResultScatterMinInput | L762–762 |
| ResultScatterMaxInput | L765–765 |
| ResultScatterUnitInput | L768–768 |
| ResultScatterAxisApplyButton | L770–770 |
| ResultMapScrollViewer | L773–773 |
| ResultMap | L778–778 |
| ResultScatter | L784–784 |
| OffsetMapPanel | L790–790 |
| OffsetScatterAxisPanel | L796–796 |
| OffsetScatterMinInput | L800–800 |
| OffsetScatterMaxInput | L803–803 |
| OffsetScatterUnitInput | L806–806 |
| OffsetScatterAxisApplyButton | L808–808 |
| OffsetMapScrollViewer | L811–811 |
| OffsetMap | L816–816 |
| OffsetScatter | L822–822 |
| OffsetCollapsedRail | L827–827 |
| OffsetExpandButton | L834–834 |
| OffsetCollapsedTitle | L842–842 |
| GlassCellPreviewPanel | L851–851 |
| GlassCellPreviewViewport | L853–853 |
| GlassCellPreviewImage | L854–854 |
| GlassCellPreviewLabels | L856–856 |
| GlassCellPreviewOverlayImage | L882–882 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| Loaded | View_Loaded | L6–6 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Unloaded | View_Unloaded | L7–7 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| DataContextChanged | View_DataContextChanged | L8–8 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | InspectionModeSelector_SelectionChanged | L425–425 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SampleResultFile_Click | L430–430 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SampleLastResult_Click | L431–431 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionHeadToggle_Click | L444–444 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | RoughScope_Click | L452–452 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | RoughScope_Click | L454–454 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L458–458 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L459–459 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L460–460 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L461–461 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SelectionScope_Click | L466–466 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SelectionScope_Click | L468–468 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SelectionScope_Click | L470–470 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L495–495 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L497–497 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | BeamSelector_SelectionChanged | L500–500 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SampleSelectedShotList_Click | L539–539 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ReviewStartButton_Click | L550–550 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ReviewStopButton_Click | L568–568 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ReviewViewerButton_Click | L573–573 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | FindMarkButton_Click | L574–574 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetReplacePreview_Click | L620–620 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetAccumulatePreview_Click | L622–622 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetApply_Click | L626–626 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetRollback_Click | L629–629 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetInit_Click | L631–631 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | CellBasisMode_Click | L662–662 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | HeadBasisMode_Click | L664–664 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionBasisMode_Click | L666–666 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | CellSelector_SelectionChanged | L670–670 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultEditViewFilter_Click | L674–674 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultEditViewFilter_Click | L676–676 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | ResultLevelSelector_SelectionChanged | L679–679 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultMapMode_Click | L697–697 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultDispersionMode_Click | L699–699 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetMapMode_Click | L733–733 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetDispersionMode_Click | L735–735 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetCollapse_Click | L743–743 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultScatterAxisApply_Click | L771–771 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MapViewport_SizeChanged | L776–776 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| ScrollChanged | ResultMapScrollViewer_ScrollChanged | L777–777 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetScatterAxisApply_Click | L809–809 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MapViewport_SizeChanged | L814–814 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| ScrollChanged | OffsetMapScrollViewer_ScrollChanged | L815–815 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetExpand_Click | L835–835 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | GlassCellPreviewLabel_Click | L877–877 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding InspectionPreviewProvider.IsSampleReviewActive, RelativeSource={RelativeSource AncestorType=views:CManualInspectionSampleView}} | L12–12 |
| {Binding IsDropDownOpen, RelativeSource={RelativeSource TemplatedParent}, Mode=TwoWay} | L264–264 |
| {Binding SelectionBoxItem, RelativeSource={RelativeSource AncestorType=ComboBox}} | L273–273 |
| {Binding SelectionBoxItemTemplate, RelativeSource={RelativeSource AncestorType=ComboBox}} | L274–274 |
| {Binding SelectionBoxItemStringFormat, RelativeSource={RelativeSource AncestorType=ComboBox}} | L275–275 |
| {Binding ActualWidth, ElementName=ToggleButton} | L300–300 |
| {Binding IsRefreshingData, Converter={StaticResource BooleanToVisibilityConverter}, FallbackValue=Collapsed} | L414–414 |
| {Binding IsVisible, RelativeSource={RelativeSource Self}} | L416–416 |
| {Binding Label} | L441–441 |
| {Binding Number} | L441–441 |
| {Binding IsSelected, Mode=TwoWay} | L442–442 |
| {Binding Text, RelativeSource={RelativeSource Self}} | L486–486 |
| {Binding Text, RelativeSource={RelativeSource Self}} | L514–514 |
| {Binding SelectedItem, ElementName=InspectionModeSelector} | L554–554 |
| {Binding InspectionPreviewProvider.IsSampleReviewActive, RelativeSource={RelativeSource AncestorType=views:CManualInspectionSampleView}} | L557–557 |
| {Binding InspectionPreviewProvider.CanStopSampleReview, RelativeSource={RelativeSource AncestorType=views:CManualInspectionSampleView}, FallbackValue=False} | L567–567 |
| {Binding SelectedItem, ElementName=InspectionModeSelector} | L581–581 |
| {Binding InspectionPreviewProvider.IsSampleReviewActive, RelativeSource={RelativeSource AncestorType=views:CManualInspectionSampleView}} | L584–584 |
| {Binding CanvasCenterX} | L862–862 |
| {Binding CanvasCenterY} | L863–863 |
| {Binding RelativeSource={RelativeSource AncestorType=ItemsControl}, Path=ActualWidth} | L864–864 |
| {Binding RelativeSource={RelativeSource AncestorType=ItemsControl}, Path=ActualHeight} | L865–865 |
| {Binding DesignWidth} | L866–866 |
| {Binding DesignHeight} | L867–867 |
| {Binding Height} | L869–869 |
| {Binding CellNo} | L874–874 |
| {Binding CellNo} | L874–874 |
| {Binding Height} | L875–875 |
| {Binding CellNo, StringFormat=CELL {0}} | L876–876 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionSampleView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
