# Drilling.UI/Views/CManualInspectionView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 9cd7fb588f73b61e05d1a00b5a69c4bb9aaab161198fc1b419b38893656b71a6 |
| 파일 분류 | code |
| 원본 크기/행 | 58,654 bytes / 609 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/8468012b498ae8d28e85.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CManualInspectionView.xaml.cs |
| 이름 있는 요소 | Shell, ItemBorder, ToggleButton, Shell, PART_Popup, SideTabSurface, PART_SelectedContentHost, SideSectionContent, ToolbarPanel, FinalCsvSourceBadge, FinalCsvSourceText, ZoomResetButton, FilesButton, LoadRecipeButton, StopButton, ContextText, StatusText, JobProgressPanel, JobProgressText, JobProgressBar, SelectionCountText, MessageText, EditorBody, LeftInspectorColumn, InspectorColumn, LeftInspectorSection, LeftInspectorScroll, FilterNoticeText, LeftPaneTabs, LeftFiltersTab, WorkInfoSection, CellFilter, MeasurementLevelLabel, JudgeFilter, HeadFilter, SourceFilter, SearchSection, SearchBox, SortFilter, LeftLegendTab, ColorDescriptionText, MapLegendItems, MapLegendText, LeftInfoTab, FinalOffsetFileText, FinalOffsetInfoText, StagePositionText, PersistenceText, LeftScatterTab, ScatterSection, ScatterSectionContent, ScatterPaneTabs, ScatterGraphTab, ScatterQuickControls, ScatterDataCombo, ScatterCellButton, ScatterHeadButton, ScatterCellsButton, ScatterPlotRow, ScatterPlot, ScatterStatsTab, ScatterStatisticsScroll, ScatterMetricsText, ScatterExcludedText, ScatterGroupsGrid, ScatterLegendItems, ScatterLegendText, ScatterAxisTab, ScatterSettingsSection, ScatterAutoButton, ScatterZoomOutButton, ScatterFitButton, ScatterZoomInButton, ScatterRangeInput, ScatterRangeApplyButton, ScatterAxisText, ScatterTargetsTab, ScatterScopeControls, LeftSettingsTab, SettingsSection, SettingsPaneTabs, SettingsMeasureTab, MeasurementModeCombo, LevelsButton, SettingsLimitsTab, DeltaLimitInput, TotalLimitInput, FieldLimitInput, SaveLimitsButton, SettingsLevelsTab, LevelSettingsPanel, LeftHistoryTab, OffsetHistoryText, HistoryItemsScroll, RevisionItems, WorkspaceScroll, WorkspaceBody, MapPanel, MapViewportFrame, PositionMap, ResultsSection, ResultsSectionContent, ResultStatsText, ResultGrid, PreviousPageButton, PageText, NextPageButton, InspectorSection, InspectorScroll, PointSummaryPanel, PointScopeText, PointTitleText, PointIdentityText, LastMeasurementText, PointJudgesText, MeasureCurrentButton, LocateCurrentButton, PointErrorText, PointFinalOffsetText, RetryButton, RightPaneTabs, RightDetailsTab, PointDetailsSection, PointDetailsText, SelectionSummaryText, SelectionLevelsText, RightReferenceTab, ReferenceSection, ReferenceText, SetReferenceButton, CopyReasonInput, CopyReferenceButton, ClearReferenceButton, UndoCopyButton, RightCorrectionTab, CorrectionSection, SaveStatusText, BulkSummaryText, BulkApplyButton, OffsetInitButton, RollbackButton, RedoOffsetsButton |
| 이벤트 개수 | 61 |
| Binding 표현 개수 | 21 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| Shell | L11–11 |
| ItemBorder | L30–30 |
| ToggleButton | L69–69 |
| Shell | L76–76 |
| PART_Popup | L115–115 |
| SideTabSurface | L195–195 |
| PART_SelectedContentHost | L209–209 |
| SideSectionContent | L216–216 |
| ToolbarPanel | L223–223 |
| FinalCsvSourceBadge | L229–229 |
| FinalCsvSourceText | L230–230 |
| ZoomResetButton | L235–235 |
| FilesButton | L237–237 |
| LoadRecipeButton | L238–238 |
| StopButton | L239–239 |
| ContextText | L242–242 |
| StatusText | L244–244 |
| JobProgressPanel | L245–245 |
| JobProgressText | L246–246 |
| JobProgressBar | L247–247 |
| SelectionCountText | L250–250 |
| MessageText | L254–254 |
| EditorBody | L255–255 |
| LeftInspectorColumn | L257–257 |
| InspectorColumn | L261–261 |
| LeftInspectorSection | L264–264 |
| LeftInspectorScroll | L272–272 |
| FilterNoticeText | L278–278 |
| LeftPaneTabs | L280–280 |
| LeftFiltersTab | L281–281 |
| WorkInfoSection | L282–282 |
| CellFilter | L285–285 |
| MeasurementLevelLabel | L286–286 |
| JudgeFilter | L294–294 |
| HeadFilter | L298–298 |
| SourceFilter | L302–302 |
| SearchSection | L303–303 |
| SearchBox | L306–306 |
| SortFilter | L308–308 |
| LeftLegendTab | L319–319 |
| ColorDescriptionText | L321–321 |
| MapLegendItems | L324–324 |
| MapLegendText | L325–325 |
| LeftInfoTab | L328–328 |
| FinalOffsetFileText | L331–331 |
| FinalOffsetInfoText | L332–332 |
| StagePositionText | L333–333 |
| PersistenceText | L334–334 |
| LeftScatterTab | L341–341 |
| ScatterSection | L342–342 |
| ScatterSectionContent | L343–343 |
| ScatterPaneTabs | L344–344 |
| ScatterGraphTab | L345–345 |
| ScatterQuickControls | L347–347 |
| ScatterDataCombo | L348–348 |
| ScatterCellButton | L350–350 |
| ScatterHeadButton | L351–351 |
| ScatterCellsButton | L352–352 |
| ScatterPlotRow | L355–355 |
| ScatterPlot | L356–356 |
| ScatterStatsTab | L360–360 |
| ScatterStatisticsScroll | L361–361 |
| ScatterMetricsText | L363–363 |
| ScatterExcludedText | L364–364 |
| ScatterGroupsGrid | L365–365 |
| ScatterLegendItems | L372–372 |
| ScatterLegendText | L373–373 |
| ScatterAxisTab | L377–377 |
| ScatterSettingsSection | L378–378 |
| ScatterAutoButton | L381–381 |
| ScatterZoomOutButton | L382–382 |
| ScatterFitButton | L383–383 |
| ScatterZoomInButton | L384–384 |
| ScatterRangeInput | L392–392 |
| ScatterRangeApplyButton | L393–393 |
| ScatterAxisText | L395–395 |
| ScatterTargetsTab | L399–399 |
| ScatterScopeControls | L401–401 |
| LeftSettingsTab | L408–408 |
| SettingsSection | L409–409 |
| SettingsPaneTabs | L410–410 |
| SettingsMeasureTab | L411–411 |
| MeasurementModeCombo | L414–414 |
| LevelsButton | L416–416 |
| SettingsLimitsTab | L419–419 |
| DeltaLimitInput | L422–422 |
| TotalLimitInput | L424–424 |
| FieldLimitInput | L426–426 |
| SaveLimitsButton | L427–427 |
| SettingsLevelsTab | L430–430 |
| LevelSettingsPanel | L432–432 |
| LeftHistoryTab | L438–438 |
| OffsetHistoryText | L441–441 |
| HistoryItemsScroll | L442–442 |
| RevisionItems | L443–443 |
| WorkspaceScroll | L459–459 |
| WorkspaceBody | L460–460 |
| MapPanel | L465–465 |
| MapViewportFrame | L467–467 |
| PositionMap | L468–468 |
| ResultsSection | L473–473 |
| ResultsSectionContent | L474–474 |
| ResultStatsText | L476–476 |
| ResultGrid | L477–477 |
| PreviousPageButton | L507–507 |
| PageText | L508–508 |
| NextPageButton | L509–509 |
| InspectorSection | L518–518 |
| InspectorScroll | L526–526 |
| PointSummaryPanel | L532–532 |
| PointScopeText | L534–534 |
| PointTitleText | L535–535 |
| PointIdentityText | L536–536 |
| LastMeasurementText | L537–537 |
| PointJudgesText | L544–544 |
| MeasureCurrentButton | L547–547 |
| LocateCurrentButton | L548–548 |
| PointErrorText | L551–551 |
| PointFinalOffsetText | L552–552 |
| RetryButton | L553–553 |
| RightPaneTabs | L557–557 |
| RightDetailsTab | L558–558 |
| PointDetailsSection | L560–560 |
| PointDetailsText | L561–561 |
| SelectionSummaryText | L563–563 |
| SelectionLevelsText | L564–564 |
| RightReferenceTab | L567–567 |
| ReferenceSection | L568–568 |
| ReferenceText | L570–570 |
| SetReferenceButton | L571–571 |
| CopyReasonInput | L572–572 |
| CopyReferenceButton | L573–573 |
| ClearReferenceButton | L579–579 |
| UndoCopyButton | L580–580 |
| RightCorrectionTab | L586–586 |
| CorrectionSection | L587–587 |
| SaveStatusText | L589–589 |
| BulkSummaryText | L590–590 |
| BulkApplyButton | L591–591 |
| OffsetInitButton | L592–592 |
| RollbackButton | L595–595 |
| RedoOffsetsButton | L596–596 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| Loaded | View_Loaded | L5–5 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Unloaded | View_Unloaded | L5–5 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| DataContextChanged | View_DataContextChanged | L6–6 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewKeyDown | View_PreviewKeyDown | L6–6 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LayoutUpdated | View_LayoutUpdated | L6–6 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ZoomReset_Click | L235–235 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SelectionTools_Click | L236–236 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Files_Click | L237–237 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Action_Click | L238–238 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Action_Click | L239–239 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Expanded | SideSection_Expanded | L264–264 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | LeftPane_SelectionChanged | L280–280 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Expanded | SideSection_Expanded | L282–282 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | Filter_Changed | L285–285 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | Filter_Changed | L294–294 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | Filter_Changed | L298–298 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | Filter_Changed | L302–302 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Expanded | SideSection_Expanded | L303–303 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| TextChanged | Search_Changed | L306–306 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | Filter_Changed | L308–308 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ResetFilters_Click | L312–312 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ZoomOut_Click | L313–313 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ZoomIn_Click | L314–314 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Expanded | SideSection_Expanded | L342–342 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | ScatterPane_SelectionChanged | L344–344 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | Scatter_Changed | L348–348 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ScatterScope_Click | L350–350 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ScatterScope_Click | L351–351 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ScatterScope_Click | L352–352 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Expanded | SideSection_Expanded | L378–378 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ScatterAuto_Click | L381–381 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ScatterZoomOut_Click | L382–382 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ScatterAuto_Click | L383–383 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ScatterZoomIn_Click | L384–384 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| KeyDown | ScatterRange_KeyDown | L392–392 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ScatterRangeApply_Click | L393–393 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Expanded | SideSection_Expanded | L409–409 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | SettingsPane_SelectionChanged | L410–410 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Levels_Click | L416–416 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Limits_Click | L427–427 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | ResultGrid_SelectionChanged | L477–477 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | ResultGrid_LeftButtonDown | L477–477 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseRightButtonDown | ResultGrid_RightButtonDown | L477–477 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | PreviousPage_Click | L507–507 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | NextPage_Click | L509–509 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Expanded | SideSection_Expanded | L518–518 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Action_Click | L547–547 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | LocateCurrent_Click | L548–548 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Action_Click | L553–553 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | RightPane_SelectionChanged | L557–557 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Expanded | SideSection_Expanded | L560–560 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Expanded | SideSection_Expanded | L568–568 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | SetReference_Click | L571–571 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | CopyReference_Click | L573–573 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ClearReference_Click | L579–579 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Action_Click | L580–580 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Expanded | SideSection_Expanded | L587–587 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Action_Click | L591–591 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Action_Click | L592–592 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Rollback_Click | L595–595 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | Action_Click | L596–596 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding IsDropDownOpen, RelativeSource={RelativeSource TemplatedParent}, Mode=TwoWay} | L73–73 |
| {Binding SelectionBoxItem, RelativeSource={RelativeSource AncestorType=ComboBox}} | L87–87 |
| {Binding SelectionBoxItemTemplate, RelativeSource={RelativeSource AncestorType=ComboBox}} | L88–88 |
| {Binding SelectionBoxItemStringFormat, RelativeSource={RelativeSource AncestorType=ComboBox}} | L89–89 |
| {Binding ActualWidth, ElementName=ToggleButton} | L124–124 |
| {Binding Group} | L367–367 |
| {Binding Count} | L368–368 |
| {Binding Mean} | L369–369 |
| {Binding DisplayText} | L446–446 |
| {Binding DisplayText} | L446–446 |
| {Binding ViewportHeight,ElementName=WorkspaceScroll} | L460–460 |
| {Binding IsSelected} | L483–483 |
| {Binding IsSelected,Mode=TwoWay,UpdateSourceTrigger=PropertyChanged} | L493–493 |
| {Binding IsSelectable} | L493–493 |
| {Binding Point.Identity} | L497–497 |
| {Binding Point.MeasurementStatusText} | L498–498 |
| {Binding Point.MeasurementErrorText} | L499–499 |
| {Binding MeasurementLevelText} | L500–500 |
| {Binding AppliedLevelText} | L501–501 |
| {Binding MeasurementOriginText} | L502–502 |
| {Binding Point.SourceText} | L503–503 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
