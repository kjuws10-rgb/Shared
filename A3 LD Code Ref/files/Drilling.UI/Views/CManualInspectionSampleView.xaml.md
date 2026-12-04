# Drilling.UI/Views/CManualInspectionSampleView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 62c64bfcc68ce19c3f952505a74d96b91f455ddc5c1330d4f1a0ebef548c052c |
| 파일 분류 | code |
| 원본 크기/행 | 65,563 bytes / 856 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/2ccf63694ba1378861a2.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CManualInspectionSampleView.xaml.cs |
| 이름 있는 요소 | ModeSurface, FilterSurface, HeadSurface, Circle, ItemBorder, ToggleButton, Shell, PART_Popup, CommandSurface, InspectionPanel, InspectionModeSelector, ResultEditFilesPanel, SampleResultFileButton, SampleLastResultButton, RoughOptionsPanel, InspectionHeadItems, InspectionHeadSelectionText, RoughHeadScope, RoughHeadCellScope, FineOptionsPanel, FineLine1, FineLine3, FineLine5, FineLine7, SelectionOptionsPanel, SelectionCellScope, SelectionGlassScope, SelectionHeadScope, ResultEditDetailsPanel, SampleResultInspectionText, SampleResultFileText, InspectionMethodPanel, PtoPMethod, FlyingMethod, BeamSelector, ResultEditCopyReferencePanel, SampleCopyReferenceText, SampleCopyReferenceXText, SampleCopyReferenceYText, InspectionCommandDivider, InspectionCommandPanel, ReviewStartButton, ReviewStopButton, ReviewViewerButton, OffsetActionPanel, OffsetActionTitle, OffsetCalculationMethodSelector, OffsetCalculateButton, OffsetCalculateCancelButton, OffsetReplacePreviewButton, OffsetAccumulatePreviewButton, OffsetApplyButton, OffsetRollbackButton, OffsetInitButton, LowerAreaGrid, ResultAreaColumn, OffsetAreaColumn, ViewBasisPanel, CellBasisMode, HeadBasisMode, InspectionBasisMode, CellSelector, ResultEditViewFilters, OnlyNgBasisMode, ResultLevelBasisMode, ResultLevelSelector, CellBasisText, ResultHeaderPanel, ResultMapTitle, ResultMapMode, ResultDispersionMode, ResultMapHeaderInfo, ResultLevelLegend, ResultSummaryText, GlassCellPreviewHeaderPanel, GlassCellPreviewSummary, OffsetHeaderPanel, OffsetMapTitle, OffsetMapMode, OffsetDispersionMode, OffsetFileNameText, OffsetSummaryText, OffsetCollapseButton, ResultMapPanel, ResultScatterAxisPanel, ResultScatterMinInput, ResultScatterMaxInput, ResultScatterUnitInput, ResultScatterAxisApplyButton, ResultMapScrollViewer, ResultMap, ResultScatter, OffsetMapPanel, OffsetScatterAxisPanel, OffsetScatterMinInput, OffsetScatterMaxInput, OffsetScatterUnitInput, OffsetScatterAxisApplyButton, OffsetMapScrollViewer, OffsetMap, OffsetScatter, OffsetCollapsedRail, OffsetExpandButton, OffsetCollapsedTitle, GlassCellPreviewPanel, GlassCellPreviewViewport, GlassCellPreviewImage, GlassCellPreviewLabels, GlassCellPreviewOverlayImage |
| 이벤트 개수 | 50 |
| Binding 표현 개수 | 25 |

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
| InspectionPanel | L395–395 |
| InspectionModeSelector | L413–413 |
| ResultEditFilesPanel | L418–418 |
| SampleResultFileButton | L419–419 |
| SampleLastResultButton | L420–420 |
| RoughOptionsPanel | L422–422 |
| InspectionHeadItems | L424–424 |
| InspectionHeadSelectionText | L437–437 |
| RoughHeadScope | L440–440 |
| RoughHeadCellScope | L442–442 |
| FineOptionsPanel | L445–445 |
| FineLine1 | L447–447 |
| FineLine3 | L448–448 |
| FineLine5 | L449–449 |
| FineLine7 | L450–450 |
| SelectionOptionsPanel | L452–452 |
| SelectionCellScope | L454–454 |
| SelectionGlassScope | L456–456 |
| SelectionHeadScope | L458–458 |
| ResultEditDetailsPanel | L463–463 |
| SampleResultInspectionText | L473–473 |
| SampleResultFileText | L477–477 |
| InspectionMethodPanel | L481–481 |
| PtoPMethod | L483–483 |
| FlyingMethod | L485–485 |
| BeamSelector | L488–488 |
| ResultEditCopyReferencePanel | L492–492 |
| SampleCopyReferenceText | L496–496 |
| SampleCopyReferenceXText | L509–509 |
| SampleCopyReferenceYText | L512–512 |
| InspectionCommandDivider | L517–517 |
| InspectionCommandPanel | L519–519 |
| ReviewStartButton | L521–521 |
| ReviewStopButton | L537–537 |
| ReviewViewerButton | L542–542 |
| OffsetActionPanel | L551–551 |
| OffsetActionTitle | L557–557 |
| OffsetCalculationMethodSelector | L576–576 |
| OffsetCalculateButton | L580–580 |
| OffsetCalculateCancelButton | L582–582 |
| OffsetReplacePreviewButton | L586–586 |
| OffsetAccumulatePreviewButton | L588–588 |
| OffsetApplyButton | L590–590 |
| OffsetRollbackButton | L595–595 |
| OffsetInitButton | L597–597 |
| LowerAreaGrid | L605–605 |
| ResultAreaColumn | L612–612 |
| OffsetAreaColumn | L613–613 |
| ViewBasisPanel | L616–616 |
| CellBasisMode | L628–628 |
| HeadBasisMode | L630–630 |
| InspectionBasisMode | L632–632 |
| CellSelector | L636–636 |
| ResultEditViewFilters | L638–638 |
| OnlyNgBasisMode | L640–640 |
| ResultLevelBasisMode | L642–642 |
| ResultLevelSelector | L644–644 |
| CellBasisText | L648–648 |
| ResultHeaderPanel | L653–653 |
| ResultMapTitle | L661–661 |
| ResultMapMode | L663–663 |
| ResultDispersionMode | L665–665 |
| ResultMapHeaderInfo | L668–668 |
| ResultLevelLegend | L670–670 |
| ResultSummaryText | L672–672 |
| GlassCellPreviewHeaderPanel | L677–677 |
| GlassCellPreviewSummary | L685–685 |
| OffsetHeaderPanel | L691–691 |
| OffsetMapTitle | L697–697 |
| OffsetMapMode | L699–699 |
| OffsetDispersionMode | L701–701 |
| OffsetFileNameText | L704–704 |
| OffsetSummaryText | L707–707 |
| OffsetCollapseButton | L709–709 |
| ResultMapPanel | L719–719 |
| ResultScatterAxisPanel | L725–725 |
| ResultScatterMinInput | L729–729 |
| ResultScatterMaxInput | L732–732 |
| ResultScatterUnitInput | L735–735 |
| ResultScatterAxisApplyButton | L737–737 |
| ResultMapScrollViewer | L740–740 |
| ResultMap | L745–745 |
| ResultScatter | L751–751 |
| OffsetMapPanel | L757–757 |
| OffsetScatterAxisPanel | L763–763 |
| OffsetScatterMinInput | L767–767 |
| OffsetScatterMaxInput | L770–770 |
| OffsetScatterUnitInput | L773–773 |
| OffsetScatterAxisApplyButton | L775–775 |
| OffsetMapScrollViewer | L778–778 |
| OffsetMap | L783–783 |
| OffsetScatter | L789–789 |
| OffsetCollapsedRail | L794–794 |
| OffsetExpandButton | L801–801 |
| OffsetCollapsedTitle | L809–809 |
| GlassCellPreviewPanel | L818–818 |
| GlassCellPreviewViewport | L820–820 |
| GlassCellPreviewImage | L821–821 |
| GlassCellPreviewLabels | L823–823 |
| GlassCellPreviewOverlayImage | L849–849 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| Loaded | View_Loaded | L6–6 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Unloaded | View_Unloaded | L7–7 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| DataContextChanged | View_DataContextChanged | L8–8 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | InspectionModeSelector_SelectionChanged | L414–414 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SampleResultFile_Click | L419–419 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SampleLastResult_Click | L420–420 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionHeadToggle_Click | L433–433 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | RoughScope_Click | L441–441 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | RoughScope_Click | L443–443 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L447–447 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L448–448 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L449–449 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L450–450 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SelectionScope_Click | L455–455 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SelectionScope_Click | L457–457 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SelectionScope_Click | L459–459 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L484–484 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionOption_Click | L486–486 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | BeamSelector_SelectionChanged | L489–489 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ReviewStartButton_Click | L523–523 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ReviewStopButton_Click | L541–541 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ReviewViewerButton_Click | L546–546 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | OffsetCalculationMethod_SelectionChanged | L578–578 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetCalculate_Click | L581–581 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetCalculateCancel_Click | L583–583 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetReplacePreview_Click | L587–587 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetAccumulatePreview_Click | L589–589 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetApply_Click | L593–593 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetRollback_Click | L596–596 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetInit_Click | L598–598 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | CellBasisMode_Click | L629–629 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | HeadBasisMode_Click | L631–631 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | InspectionBasisMode_Click | L633–633 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | CellSelector_SelectionChanged | L637–637 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultEditViewFilter_Click | L641–641 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultEditViewFilter_Click | L643–643 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | ResultLevelSelector_SelectionChanged | L646–646 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultMapMode_Click | L664–664 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultDispersionMode_Click | L666–666 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetMapMode_Click | L700–700 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetDispersionMode_Click | L702–702 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetCollapse_Click | L710–710 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResultScatterAxisApply_Click | L738–738 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MapViewport_SizeChanged | L743–743 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| ScrollChanged | ResultMapScrollViewer_ScrollChanged | L744–744 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetScatterAxisApply_Click | L776–776 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MapViewport_SizeChanged | L781–781 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| ScrollChanged | OffsetMapScrollViewer_ScrollChanged | L782–782 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OffsetExpand_Click | L802–802 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | GlassCellPreviewLabel_Click | L844–844 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding InspectionPreviewProvider.IsSampleReviewActive, RelativeSource={RelativeSource AncestorType=views:CManualInspectionSampleView}} | L12–12 |
| {Binding IsDropDownOpen, RelativeSource={RelativeSource TemplatedParent}, Mode=TwoWay} | L264–264 |
| {Binding SelectionBoxItem, RelativeSource={RelativeSource AncestorType=ComboBox}} | L273–273 |
| {Binding SelectionBoxItemTemplate, RelativeSource={RelativeSource AncestorType=ComboBox}} | L274–274 |
| {Binding SelectionBoxItemStringFormat, RelativeSource={RelativeSource AncestorType=ComboBox}} | L275–275 |
| {Binding ActualWidth, ElementName=ToggleButton} | L300–300 |
| {Binding Label} | L430–430 |
| {Binding Number} | L430–430 |
| {Binding IsSelected, Mode=TwoWay} | L431–431 |
| {Binding Text, RelativeSource={RelativeSource Self}} | L475–475 |
| {Binding Text, RelativeSource={RelativeSource Self}} | L498–498 |
| {Binding SelectedItem, ElementName=InspectionModeSelector} | L527–527 |
| {Binding InspectionPreviewProvider.IsSampleReviewActive, RelativeSource={RelativeSource AncestorType=views:CManualInspectionSampleView}} | L530–530 |
| {Binding InspectionPreviewProvider.CanStopSampleReview, RelativeSource={RelativeSource AncestorType=views:CManualInspectionSampleView}, FallbackValue=False} | L540–540 |
| {Binding CanvasCenterX} | L829–829 |
| {Binding CanvasCenterY} | L830–830 |
| {Binding RelativeSource={RelativeSource AncestorType=ItemsControl}, Path=ActualWidth} | L831–831 |
| {Binding RelativeSource={RelativeSource AncestorType=ItemsControl}, Path=ActualHeight} | L832–832 |
| {Binding DesignWidth} | L833–833 |
| {Binding DesignHeight} | L834–834 |
| {Binding Height} | L836–836 |
| {Binding CellNo} | L841–841 |
| {Binding CellNo} | L841–841 |
| {Binding Height} | L842–842 |
| {Binding CellNo, StringFormat=CELL {0}} | L843–843 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionSampleView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
