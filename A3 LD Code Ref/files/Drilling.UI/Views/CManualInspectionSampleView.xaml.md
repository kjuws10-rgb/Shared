# Drilling.UI/Views/CManualInspectionSampleView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | fa438334495ccb0be5e7bb64abf4297d7aa4e6821ae075028308f04edd0fb246 |
| 파일 분류 | code |
| 원본 크기/행 | 67,509 bytes / 880 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/2ccf63694ba1378861a2.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CManualInspectionSampleView.xaml.cs |
| 이름 있는 요소 | ModeSurface, FilterSurface, HeadSurface, Circle, ItemBorder, ToggleButton, Shell, PART_Popup, CommandSurface, InspectionPanel, InspectionModeSelector, ResultEditFilesPanel, SampleResultFileButton, SampleLastResultButton, RoughOptionsPanel, InspectionHeadItems, InspectionHeadSelectionText, RoughHeadScope, RoughHeadCellScope, FineOptionsPanel, FineLine1, FineLine3, FineLine5, FineLine7, SelectionOptionsPanel, SelectionCellScope, SelectionGlassScope, SelectionHeadScope, ResultEditDetailsPanel, SampleResultInspectionText, SampleResultFileText, InspectionMethodPanel, PtoPMethod, FlyingMethod, BeamSelector, ResultEditCopyReferencePanel, SampleCopyReferenceText, SampleCopyReferenceXText, SampleCopyReferenceYText, SampleSelectedShotCountText, SampleSelectedShotListButton, InspectionCommandDivider, InspectionCommandPanel, ReviewStartButton, ReviewStopButton, ReviewViewerButton, FindMarkButton, OffsetActionPanel, OffsetActionTitle, OffsetCalculationMethodText, OffsetReplacePreviewButton, OffsetAccumulatePreviewButton, OffsetApplyButton, OffsetRollbackButton, OffsetInitButton, LowerAreaGrid, ResultAreaColumn, OffsetAreaColumn, ViewBasisPanel, CellBasisMode, HeadBasisMode, InspectionBasisMode, CellSelector, ResultEditViewFilters, OnlyNgBasisMode, ResultLevelBasisMode, ResultLevelSelector, CellBasisText, ResultHeaderPanel, ResultMapTitle, ResultMapMode, ResultDispersionMode, ResultMapHeaderInfo, ResultLevelLegend, ResultSummaryText, GlassCellPreviewHeaderPanel, GlassCellPreviewSummary, OffsetHeaderPanel, OffsetMapTitle, OffsetMapMode, OffsetDispersionMode, OffsetFileNameText, OffsetSummaryText, OffsetCollapseButton, ResultMapPanel, ResultScatterAxisPanel, ResultScatterMinInput, ResultScatterMaxInput, ResultScatterUnitInput, ResultScatterAxisApplyButton, ResultMapScrollViewer, ResultMap, ResultScatter, OffsetMapPanel, OffsetScatterAxisPanel, OffsetScatterMinInput, OffsetScatterMaxInput, OffsetScatterUnitInput, OffsetScatterAxisApplyButton, OffsetMapScrollViewer, OffsetMap, OffsetScatter, OffsetCollapsedRail, OffsetExpandButton, OffsetCollapsedTitle, GlassCellPreviewPanel, GlassCellPreviewViewport, GlassCellPreviewImage, GlassCellPreviewLabels, GlassCellPreviewOverlayImage |
| 이벤트 개수 | 49 |
| Binding 표현 개수 | 27 |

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
| InspectionModeSelector | L415–415 |
| ResultEditFilesPanel | L420–420 |
| SampleResultFileButton | L421–421 |
| SampleLastResultButton | L422–422 |
| RoughOptionsPanel | L424–424 |
| InspectionHeadItems | L426–426 |
| InspectionHeadSelectionText | L439–439 |
| RoughHeadScope | L442–442 |
| RoughHeadCellScope | L444–444 |
| FineOptionsPanel | L447–447 |
| FineLine1 | L449–449 |
| FineLine3 | L450–450 |
| FineLine5 | L451–451 |
| FineLine7 | L452–452 |
| SelectionOptionsPanel | L454–454 |
| SelectionCellScope | L456–456 |
| SelectionGlassScope | L458–458 |
| SelectionHeadScope | L460–460 |
| ResultEditDetailsPanel | L465–465 |
| SampleResultInspectionText | L475–475 |
| SampleResultFileText | L479–479 |
| InspectionMethodPanel | L483–483 |
| PtoPMethod | L485–485 |
| FlyingMethod | L487–487 |
| BeamSelector | L490–490 |
| ResultEditCopyReferencePanel | L494–494 |
| SampleCopyReferenceText | L503–503 |
| SampleCopyReferenceXText | L516–516 |
| SampleCopyReferenceYText | L519–519 |
| SampleSelectedShotCountText | L525–525 |
| SampleSelectedShotListButton | L527–527 |
| InspectionCommandDivider | L535–535 |
| InspectionCommandPanel | L537–537 |
| ReviewStartButton | L539–539 |
| ReviewStopButton | L555–555 |
| ReviewViewerButton | L560–560 |
| FindMarkButton | L565–565 |
| OffsetActionPanel | L586–586 |
| OffsetActionTitle | L592–592 |
| OffsetCalculationMethodText | L605–605 |
| OffsetReplacePreviewButton | L610–610 |
| OffsetAccumulatePreviewButton | L612–612 |
| OffsetApplyButton | L614–614 |
| OffsetRollbackButton | L619–619 |
| OffsetInitButton | L621–621 |
| LowerAreaGrid | L629–629 |
| ResultAreaColumn | L636–636 |
| OffsetAreaColumn | L637–637 |
| ViewBasisPanel | L640–640 |
| CellBasisMode | L652–652 |
| HeadBasisMode | L654–654 |
| InspectionBasisMode | L656–656 |
| CellSelector | L660–660 |
| ResultEditViewFilters | L662–662 |
| OnlyNgBasisMode | L664–664 |
| ResultLevelBasisMode | L666–666 |
| ResultLevelSelector | L668–668 |
| CellBasisText | L672–672 |
| ResultHeaderPanel | L677–677 |
| ResultMapTitle | L685–685 |
| ResultMapMode | L687–687 |
| ResultDispersionMode | L689–689 |
| ResultMapHeaderInfo | L692–692 |
| ResultLevelLegend | L694–694 |
| ResultSummaryText | L696–696 |
| GlassCellPreviewHeaderPanel | L701–701 |
| GlassCellPreviewSummary | L709–709 |
| OffsetHeaderPanel | L715–715 |
| OffsetMapTitle | L721–721 |
| OffsetMapMode | L723–723 |
| OffsetDispersionMode | L725–725 |
| OffsetFileNameText | L728–728 |
| OffsetSummaryText | L731–731 |
| OffsetCollapseButton | L733–733 |
| ResultMapPanel | L743–743 |
| ResultScatterAxisPanel | L749–749 |
| ResultScatterMinInput | L753–753 |
| ResultScatterMaxInput | L756–756 |
| ResultScatterUnitInput | L759–759 |
| ResultScatterAxisApplyButton | L761–761 |
| ResultMapScrollViewer | L764–764 |
| ResultMap | L769–769 |
| ResultScatter | L775–775 |
| OffsetMapPanel | L781–781 |
| OffsetScatterAxisPanel | L787–787 |
| OffsetScatterMinInput | L791–791 |
| OffsetScatterMaxInput | L794–794 |
| OffsetScatterUnitInput | L797–797 |
| OffsetScatterAxisApplyButton | L799–799 |
| OffsetMapScrollViewer | L802–802 |
| OffsetMap | L807–807 |
| OffsetScatter | L813–813 |
| OffsetCollapsedRail | L818–818 |
| OffsetExpandButton | L825–825 |
| OffsetCollapsedTitle | L833–833 |
| GlassCellPreviewPanel | L842–842 |
| GlassCellPreviewViewport | L844–844 |
| GlassCellPreviewImage | L845–845 |
| GlassCellPreviewLabels | L847–847 |
| GlassCellPreviewOverlayImage | L873–873 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| Loaded | View_Loaded | L6–6 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Unloaded | View_Unloaded | L7–7 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| DataContextChanged | View_DataContextChanged | L8–8 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | InspectionModeSelector_SelectionChanged | L416–416 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SampleResultFile_Click | L421–421 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SampleLastResult_Click | L422–422 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionHeadToggle_Click | L435–435 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | RoughScope_Click | L443–443 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | RoughScope_Click | L445–445 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L449–449 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L450–450 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L451–451 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L452–452 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SelectionScope_Click | L457–457 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SelectionScope_Click | L459–459 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SelectionScope_Click | L461–461 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L486–486 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L488–488 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | BeamSelector_SelectionChanged | L491–491 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SampleSelectedShotList_Click | L530–530 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ReviewStartButton_Click | L541–541 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ReviewStopButton_Click | L559–559 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ReviewViewerButton_Click | L564–564 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | FindMarkButton_Click | L565–565 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetReplacePreview_Click | L611–611 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetAccumulatePreview_Click | L613–613 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetApply_Click | L617–617 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetRollback_Click | L620–620 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetInit_Click | L622–622 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | CellBasisMode_Click | L653–653 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | HeadBasisMode_Click | L655–655 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionBasisMode_Click | L657–657 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | CellSelector_SelectionChanged | L661–661 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultEditViewFilter_Click | L665–665 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultEditViewFilter_Click | L667–667 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | ResultLevelSelector_SelectionChanged | L670–670 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultMapMode_Click | L688–688 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultDispersionMode_Click | L690–690 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetMapMode_Click | L724–724 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetDispersionMode_Click | L726–726 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetCollapse_Click | L734–734 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultScatterAxisApply_Click | L762–762 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MapViewport_SizeChanged | L767–767 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| ScrollChanged | ResultMapScrollViewer_ScrollChanged | L768–768 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetScatterAxisApply_Click | L800–800 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MapViewport_SizeChanged | L805–805 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| ScrollChanged | OffsetMapScrollViewer_ScrollChanged | L806–806 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetExpand_Click | L826–826 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | GlassCellPreviewLabel_Click | L868–868 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding InspectionPreviewProvider.IsSampleReviewActive, RelativeSource={RelativeSource AncestorType=views:CManualInspectionSampleView}} | L12–12 |
| {Binding IsDropDownOpen, RelativeSource={RelativeSource TemplatedParent}, Mode=TwoWay} | L264–264 |
| {Binding SelectionBoxItem, RelativeSource={RelativeSource AncestorType=ComboBox}} | L273–273 |
| {Binding SelectionBoxItemTemplate, RelativeSource={RelativeSource AncestorType=ComboBox}} | L274–274 |
| {Binding SelectionBoxItemStringFormat, RelativeSource={RelativeSource AncestorType=ComboBox}} | L275–275 |
| {Binding ActualWidth, ElementName=ToggleButton} | L300–300 |
| {Binding Label} | L432–432 |
| {Binding Number} | L432–432 |
| {Binding IsSelected, Mode=TwoWay} | L433–433 |
| {Binding Text, RelativeSource={RelativeSource Self}} | L477–477 |
| {Binding Text, RelativeSource={RelativeSource Self}} | L505–505 |
| {Binding SelectedItem, ElementName=InspectionModeSelector} | L545–545 |
| {Binding InspectionPreviewProvider.IsSampleReviewActive, RelativeSource={RelativeSource AncestorType=views:CManualInspectionSampleView}} | L548–548 |
| {Binding InspectionPreviewProvider.CanStopSampleReview, RelativeSource={RelativeSource AncestorType=views:CManualInspectionSampleView}, FallbackValue=False} | L558–558 |
| {Binding SelectedItem, ElementName=InspectionModeSelector} | L572–572 |
| {Binding InspectionPreviewProvider.IsSampleReviewActive, RelativeSource={RelativeSource AncestorType=views:CManualInspectionSampleView}} | L575–575 |
| {Binding CanvasCenterX} | L853–853 |
| {Binding CanvasCenterY} | L854–854 |
| {Binding RelativeSource={RelativeSource AncestorType=ItemsControl}, Path=ActualWidth} | L855–855 |
| {Binding RelativeSource={RelativeSource AncestorType=ItemsControl}, Path=ActualHeight} | L856–856 |
| {Binding DesignWidth} | L857–857 |
| {Binding DesignHeight} | L858–858 |
| {Binding Height} | L860–860 |
| {Binding CellNo} | L865–865 |
| {Binding CellNo} | L865–865 |
| {Binding Height} | L866–866 |
| {Binding CellNo, StringFormat=CELL {0}} | L867–867 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionSampleView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
