# Drilling.UI/Views/CReviewView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | e70b6e2185f541ed47c0bef7926c2103936469ab6c41a475399e76b4b0880ded |
| 파일 분류 | code |
| 원본 크기/행 | 156,775 bytes / 2,124 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CReviewView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/9762c03574040d10af3e.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CReviewView.xaml.cs |
| 이름 있는 요소 | ButtonChrome, ButtonContent, ItemBorder, ToggleButton, Shell, PART_Popup, ReviewCurrentShotBlink, RunWorkspace, StandardInspectionRunWorkspace, OpenReviewCorrectionButton, ShotHeaderOngoingBlink, ReviewHeadCards, RunGlassPreviewViewport, RunGlassPreviewHoverTip, RunGlassPreviewHoverTipTranslateTransform, RunGlassPreviewHoverTipText, SelectedShotStatusBlink, ReviewBeamSelectionPanel, BeamInspectionSelectionPanel, BeamResultOngoingBlink, BeamInspectionRunCommands, BeamInspectionStartButton, BeamInspectionStopButton, BeamInspectionLoadCommands, OneShotActionPanel, OneShotSelectionText, OneShotMethodCombo, OneShotMoveButton, OneShotInspectionButton, OneShotMoveInspectionButton, OneShotStopButton, AllShotRunCommands, AllShotStartButton, AllShotStopButton, InspectionResultWorkspace, ReviewResultsPanel, OneShotResultText, ReviewResultGrid |
| 이벤트 개수 | 6 |
| Binding 표현 개수 | 241 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| ButtonChrome | L162–162 |
| ButtonContent | L167–167 |
| ItemBorder | L280–280 |
| ToggleButton | L320–320 |
| Shell | L326–326 |
| PART_Popup | L365–365 |
| ReviewCurrentShotBlink | L426–426 |
| RunWorkspace | L557–557 |
| StandardInspectionRunWorkspace | L560–560 |
| OpenReviewCorrectionButton | L641–641 |
| ShotHeaderOngoingBlink | L760–760 |
| ReviewHeadCards | L799–799 |
| RunGlassPreviewViewport | L861–861 |
| RunGlassPreviewHoverTip | L902–902 |
| RunGlassPreviewHoverTipTranslateTransform | L914–914 |
| RunGlassPreviewHoverTipText | L916–916 |
| SelectedShotStatusBlink | L1159–1159 |
| ReviewBeamSelectionPanel | L1412–1412 |
| BeamInspectionSelectionPanel | L1598–1598 |
| BeamResultOngoingBlink | L1757–1757 |
| BeamInspectionRunCommands | L1854–1854 |
| BeamInspectionStartButton | L1858–1858 |
| BeamInspectionStopButton | L1861–1861 |
| BeamInspectionLoadCommands | L1865–1865 |
| OneShotActionPanel | L1958–1958 |
| OneShotSelectionText | L1961–1961 |
| OneShotMethodCombo | L1964–1964 |
| OneShotMoveButton | L1969–1969 |
| OneShotInspectionButton | L1971–1971 |
| OneShotMoveInspectionButton | L1974–1974 |
| OneShotStopButton | L1976–1976 |
| AllShotRunCommands | L2021–2021 |
| AllShotStartButton | L2028–2028 |
| AllShotStopButton | L2031–2031 |
| InspectionResultWorkspace | L2080–2080 |
| ReviewResultsPanel | L2086–2086 |
| OneShotResultText | L2099–2099 |
| ReviewResultGrid | L2103–2103 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| IsVisibleChanged | ReviewView_IsVisibleChanged | L10–10 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | ReviewPreview_SizeChanged | L861–861 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseMove | RunCellPreviewLabel_MouseMove | L888–888 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | RunCellPreviewLabel_MouseLeave | L889–889 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | CellPreviewLabel_PreviewMouseLeftButtonDown | L890–890 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| AutoGeneratingColumn | ReviewResultDataGrid_AutoGeneratingColumn | L2108–2108 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding RelativeSource={RelativeSource Self}, Path=Tag} | L114–114 |
| {Binding HasSelectedShots} | L222–222 |
| {Binding IsSelected} | L228–228 |
| {Binding IsDropDownOpen, RelativeSource={RelativeSource TemplatedParent}, Mode=TwoWay} | L323–323 |
| {Binding SelectionBoxItem, RelativeSource={RelativeSource AncestorType=ComboBox}} | L337–337 |
| {Binding SelectionBoxItemTemplate, RelativeSource={RelativeSource AncestorType=ComboBox}} | L338–338 |
| {Binding SelectionBoxItemStringFormat, RelativeSource={RelativeSource AncestorType=ComboBox}} | L339–339 |
| {Binding ActualWidth, ElementName=ToggleButton} | L374–374 |
| {Binding BackgroundBrush} | L394–394 |
| {Binding BorderBrush} | L395–395 |
| {Binding IsCurrent} | L423–423 |
| {Binding IsSelected} | L441–441 |
| {Binding DataContext.CurrentScreen.Review.IsShotSelectionMode, RelativeSource={RelativeSource AncestorType=UserControl}} | L442–442 |
| {Binding Use} | L477–477 |
| {Binding IsExcluded} | L495–495 |
| {Binding ExclusionReason} | L501–501 |
| {Binding CurrentScreen.Review.SelectWorkspaceCommand} | L542–542 |
| {Binding CurrentScreen.Review.IsInspectionRunWorkspace} | L544–544 |
| {Binding CurrentScreen.Review.SelectWorkspaceCommand} | L550–550 |
| {Binding CurrentScreen.Review.IsInspectionResultWorkspace} | L552–552 |
| {Binding CurrentScreen.Review.IsInspectionRunWorkspace, Converter={StaticResource BooleanToVisibilityConverter}} | L559–559 |
| {Binding CurrentScreen.Review.IsStandardInspectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L561–561 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L569–569 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L581–581 |
| {Binding CurrentScreen.Review.Modes} | L608–608 |
| {Binding SelectCommand} | L616–616 |
| {Binding Name} | L617–617 |
| {Binding IsSelected} | L621–621 |
| {Binding DisplayName} | L630–630 |
| {Binding RelativeSource={RelativeSource AncestorType=Button}, Path=Foreground} | L631–631 |
| {Binding CurrentScreen.Review.OpenCorrectionReviewCommand} | L643–643 |
| {Binding CurrentScreen.Review.TargetItems} | L663–663 |
| {Binding Name} | L671–671 |
| {Binding Value} | L676–676 |
| {Binding Value} | L682–682 |
| {Binding CurrentScreen.Review.RunWorkspaceTitle} | L729–729 |
| {Binding CurrentScreen.Review.RunGlassPreviewSummary} | L732–732 |
| {Binding CurrentScreen.Review.IsShotInspectionOngoing} | L758–758 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L788–788 |
| {Binding CurrentScreen.Review.InspectionHeadRows} | L802–802 |
| {Binding CurrentScreen.Review.IsReviewHeadCardsVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L804–804 |
| {Binding Summary} | L813–813 |
| {Binding HasSelectedShots} | L819–819 |
| {Binding Name} | L825–825 |
| {Binding HasSelectedShots} | L831–831 |
| {Binding CurrentScreen.Review.IsRunGlassPreviewVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L843–843 |
| {Binding CurrentScreen.Review.IsRunStageStatusVisible} | L855–855 |
| {Binding CurrentScreen.Review.RunGlassPreviewImage} | L862–862 |
| {Binding CurrentScreen.Review.RunCellPreviewLabels} | L866–866 |
| {Binding CanvasCenterX} | L871–871 |
| {Binding CanvasCenterY} | L872–872 |
| {Binding RelativeSource={RelativeSource AncestorType=ItemsControl}, Path=ActualWidth} | L873–873 |
| {Binding RelativeSource={RelativeSource AncestorType=ItemsControl}, Path=ActualHeight} | L874–874 |
| {Binding DesignWidth} | L875–875 |
| {Binding DesignHeight} | L876–876 |
| {Binding Height} | L878–878 |
| {Binding CellNo} | L883–883 |
| {Binding Height} | L885–885 |
| {Binding DataContext.CurrentScreen.Review.SelectRunCellCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L886–886 |
| {Binding CellNo} | L887–887 |
| {Binding CurrentScreen.Review.RunGlassPreviewInspectionOverlayImage} | L895–895 |
| {Binding CurrentScreen.Review.Camera} | L901–901 |
| {Binding CurrentScreen.Review.IsRunStageStatusVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L933–933 |
| {Binding CurrentScreen.Review.Camera.StageY} | L944–944 |
| {Binding CurrentScreen.Review.Camera.StageYSpeed} | L948–948 |
| {Binding CurrentScreen.Review.Camera.ReviewX} | L952–952 |
| {Binding CurrentScreen.Review.Camera.ReviewXSpeed} | L956–956 |
| {Binding CurrentScreen.Review.Camera.Mode} | L959–959 |
| {Binding CurrentScreen.Review.IsRunCellDetailVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L970–970 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L978–978 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L990–990 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1013–1013 |
| {Binding CurrentScreen.Review.IsRunShotMapVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L1026–1026 |
| {Binding CurrentScreen.Review.RunCellShotMatrixRows} | L1028–1028 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1029–1029 |
| {Binding CurrentScreen.Review.ReviewLevelLegendItems} | L1051–1051 |
| {Binding ColorBrush} | L1071–1071 |
| {Binding Name} | L1074–1074 |
| {Binding RangeText} | L1079–1079 |
| {Binding RangeText} | L1080–1080 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1104–1104 |
| {Binding CurrentScreen.Review.SelectedShotInspection.Caption} | L1132–1132 |
| {Binding CurrentScreen.Review.SelectedShotInspection.ShotText} | L1139–1139 |
| {Binding CurrentScreen.Review.SelectedShotInspection.ShotText} | L1140–1140 |
| {Binding CurrentScreen.Review.SelectedShotInspection.StatusText} | L1148–1148 |
| {Binding CurrentScreen.Review.SelectedShotInspection.StatusBrush} | L1149–1149 |
| {Binding CurrentScreen.Review.SelectedShotInspection.IsInspecting} | L1157–1157 |
| {Binding CurrentScreen.Review.SelectedShotInspection.PositionXText} | L1208–1208 |
| {Binding CurrentScreen.Review.SelectedShotInspection.PositionYText} | L1209–1209 |
| {Binding CurrentScreen.Review.SelectedShotInspection.ResultXText} | L1210–1210 |
| {Binding CurrentScreen.Review.SelectedShotInspection.StatusBrush} | L1210–1210 |
| {Binding CurrentScreen.Review.SelectedShotInspection.ResultYText} | L1211–1211 |
| {Binding CurrentScreen.Review.SelectedShotInspection.StatusBrush} | L1211–1211 |
| {Binding CurrentScreen.Review.SelectedShotInspection.JudgeText} | L1213–1213 |
| {Binding CurrentScreen.Review.SelectedShotInspection.StatusBrush} | L1213–1213 |
| {Binding CurrentScreen.Review.SelectedShotInspection.LevelText} | L1214–1214 |
| {Binding CurrentScreen.Review.SelectedShotInspection.LevelBrush} | L1214–1214 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1225–1225 |
| {Binding CurrentScreen.Review.BeamSelectionSummary} | L1237–1237 |
| {Binding CurrentScreen.Review.ActiveInspectionShotText} | L1243–1243 |
| {Binding CurrentScreen.Review.ActiveInspectionShotText} | L1249–1249 |
| {Binding CurrentScreen.Review.RunBeamRows} | L1280–1280 |
| {Binding Beams} | L1284–1284 |
| {Binding SelectCommand} | L1288–1288 |
| {Binding BeamNo} | L1289–1289 |
| {Binding BackgroundBrush} | L1293–1293 |
| {Binding IsSelected, Mode=OneWay} | L1314–1314 |
| {Binding BeamNo} | L1319–1319 |
| {Binding TextBrush} | L1320–1320 |
| {Binding TargetX} | L1323–1323 |
| {Binding TextBrush} | L1324–1324 |
| {Binding TargetY} | L1327–1327 |
| {Binding TextBrush} | L1328–1328 |
| {Binding CurrentScreen.Review.SelectAllInspectionBeamsCommand} | L1344–1344 |
| {Binding CurrentScreen.Review.ClearInspectionBeamsCommand} | L1348–1348 |
| {Binding CurrentScreen.Review.InspectionListCommitText} | L1351–1351 |
| {Binding CurrentScreen.Review.AddInspectionShotCommand} | L1352–1352 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1376–1376 |
| {Binding CurrentScreen.Review.IsAllShotReviewMode} | L1390–1390 |
| {Binding CurrentScreen.Review.IsOneLineReviewMode} | L1394–1394 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1398–1398 |
| {Binding CurrentScreen.Review.IsOneShotReviewMode} | L1402–1402 |
| {Binding CurrentScreen.Review.IsSingleBeamSelectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1415–1415 |
| {Binding CurrentScreen.Review.BeamSelectionSummary} | L1428–1428 |
| {Binding CurrentScreen.Review.IsInspectionExecutionViewVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L1434–1434 |
| {Binding CurrentScreen.Review.PreviousInspectionShotCommand} | L1441–1441 |
| {Binding CurrentScreen.Review.InspectionShotSummary} | L1442–1442 |
| {Binding CurrentScreen.Review.NextInspectionShotCommand} | L1445–1445 |
| {Binding CurrentScreen.Review.InspectionProgressText} | L1447–1447 |
| {Binding CurrentScreen.Review.InspectionProgressText} | L1449–1449 |
| {Binding CurrentScreen.Review.BeamOptions} | L1455–1455 |
| {Binding CurrentScreen.Review.SelectedBeam, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1456–1456 |
| {Binding CurrentScreen.Review.CanSelectBeam} | L1457–1457 |
| {Binding CurrentScreen.Review.IsSingleBeamSelectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1459–1459 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1465–1465 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1469–1469 |
| {Binding ActualWidth, RelativeSource={RelativeSource Self}} | L1470–1470 |
| {Binding CurrentScreen.Review.RunBeamRows} | L1475–1475 |
| {Binding CurrentScreen.Review.CanSelectBeam} | L1478–1478 |
| {Binding Beams} | L1486–1486 |
| {Binding SelectCommand} | L1496–1496 |
| {Binding BeamNo} | L1497–1497 |
| {Binding BackgroundBrush} | L1502–1502 |
| {Binding BorderBrush} | L1503–1503 |
| {Binding DataContext.CurrentScreen.Review.IsBeamInspectionMode, RelativeSource={RelativeSource AncestorType=UserControl}} | L1510–1510 |
| {Binding DataContext.CurrentScreen.Review.IsOneShotReviewMode, RelativeSource={RelativeSource AncestorType=UserControl}} | L1513–1513 |
| {Binding BeamName} | L1531–1531 |
| {Binding TextBrush} | L1532–1532 |
| {Binding DataContext.CurrentScreen.Review.IsBeamInspectionMode, RelativeSource={RelativeSource AncestorType=UserControl}} | L1540–1540 |
| {Binding DataContext.CurrentScreen.Review.IsOneShotReviewMode, RelativeSource={RelativeSource AncestorType=UserControl}} | L1543–1543 |
| {Binding DataContext.CurrentScreen.Review.IsOneShotReviewMode, RelativeSource={RelativeSource AncestorType=UserControl}, Converter={StaticResource BooleanToVisibilityConverter}} | L1552–1552 |
| {Binding TextBrush} | L1553–1553 |
| {Binding TargetX, Mode=OneWay} | L1554–1554 |
| {Binding TextBrush} | L1556–1556 |
| {Binding TargetY, Mode=OneWay} | L1557–1557 |
| {Binding DataContext.CurrentScreen.Review.IsInspectionExecutionViewVisible, RelativeSource={RelativeSource AncestorType=UserControl}, Converter={StaticResource BooleanToVisibilityConverter}} | L1560–1560 |
| {Binding InspectionStatus} | L1561–1561 |
| {Binding TextBrush} | L1561–1561 |
| {Binding InspectionResultText} | L1563–1563 |
| {Binding TextBrush} | L1563–1563 |
| {Binding CurrentScreen.Review.CanSelectBeam} | L1578–1578 |
| {Binding CurrentScreen.Review.IsInspectionSelectionControlsVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L1579–1579 |
| {Binding CurrentScreen.Review.SelectAllInspectionBeamsCommand} | L1581–1581 |
| {Binding CurrentScreen.Review.ClearInspectionBeamsCommand} | L1588–1588 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1600–1600 |
| {Binding CurrentScreen.Review.BeamInspectionAssignmentSummary} | L1622–1622 |
| {Binding CurrentScreen.Review.BeamInspectionShotAssignments} | L1631–1631 |
| {Binding CurrentScreen.Review.SelectedBeamInspectionAssignment, Mode=TwoWay} | L1632–1632 |
| {Binding IndexText} | L1647–1647 |
| {Binding CellText} | L1648–1648 |
| {Binding HeadText} | L1649–1649 |
| {Binding ShotName} | L1650–1650 |
| {Binding BeamText} | L1654–1654 |
| {Binding BeamText} | L1655–1655 |
| {Binding State} | L1664–1664 |
| {Binding StateBrush} | L1665–1665 |
| {Binding CurrentScreen.Review.DeleteInspectionShotCommand} | L1677–1677 |
| {Binding CurrentScreen.Review.ClearInspectionShotsCommand} | L1684–1684 |
| {Binding CurrentScreen.Review.InspectionShotSummary} | L1709–1709 |
| {Binding CurrentScreen.Review.InspectionShotSummary} | L1713–1713 |
| {Binding CurrentScreen.Review.InspectionProgressText} | L1719–1719 |
| {Binding CurrentScreen.Review.InspectionProgressText} | L1724–1724 |
| {Binding CurrentScreen.Review.InspectionBeamResultRows} | L1726–1726 |
| {Binding Beams} | L1736–1736 |
| {Binding BackgroundBrush} | L1751–1751 |
| {Binding BorderBrush} | L1752–1752 |
| {Binding IsCurrent} | L1755–1755 |
| {Binding BeamName} | L1779–1779 |
| {Binding TextBrush} | L1780–1780 |
| {Binding InspectionStatus} | L1783–1783 |
| {Binding StateBrush} | L1785–1785 |
| {Binding InspectionResultText} | L1790–1790 |
| {Binding TextBrush} | L1791–1791 |
| {Binding InspectionStatus} | L1803–1803 |
| {Binding InspectionStatus} | L1818–1818 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1856–1856 |
| {Binding CurrentScreen.Review.StartCommand} | L1858–1858 |
| {Binding CurrentScreen.Review.StopCommand} | L1861–1861 |
| {Binding CurrentScreen.Review.LoadLastBeamInspectionResultCommand} | L1872–1872 |
| {Binding CurrentScreen.Review.CanLoadBeamInspectionResult} | L1873–1873 |
| {Binding CurrentScreen.Review.ClearLoadedBeamInspectionResultCommand} | L1881–1881 |
| {Binding CurrentScreen.Review.CanClearLoadedBeamInspectionResult} | L1882–1882 |
| {Binding CurrentScreen.Review.IsAllShotStyleReviewMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1895–1895 |
| {Binding CurrentScreen.Review.SelectedInspectionMethod} | L1906–1906 |
| {Binding CurrentScreen.Review.InspectionMethodItems} | L1913–1913 |
| {Binding CurrentScreen.Review.CanSelectInspectionMethod} | L1914–1914 |
| {Binding SelectCommand} | L1924–1924 |
| {Binding Name} | L1925–1925 |
| {Binding BackgroundBrush} | L1929–1929 |
| {Binding BorderBrush} | L1930–1930 |
| {Binding DisplayName} | L1945–1945 |
| {Binding TextBrush} | L1946–1946 |
| {Binding CurrentScreen.Review.IsOneShotReviewMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1959–1959 |
| {Binding CurrentScreen.Review.OneShotSelection} | L1961–1961 |
| {Binding CurrentScreen.Review.OneShotMethods} | L1964–1964 |
| {Binding CurrentScreen.Review.SelectedOneShotMethod, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1965–1965 |
| {Binding CurrentScreen.Review.CanSelectBeam} | L1966–1966 |
| {Binding CurrentScreen.Review.OneShotActionCommand} | L1969–1969 |
| {Binding CurrentScreen.Review.OneShotActionCommand} | L1971–1971 |
| {Binding CurrentScreen.Review.OneShotActionCommand} | L1974–1974 |
| {Binding CurrentScreen.Review.StopCommand} | L1976–1976 |
| {Binding CurrentScreen.Review.CanStopOneShot} | L1977–1977 |
| {Binding CurrentScreen.Review.LoadLastRunReviewResultCommand} | L1987–1987 |
| {Binding CurrentScreen.Review.ClearLoadedRunReviewResultCommand} | L1995–1995 |
| {Binding CurrentScreen.Review.IsRunReviewResultLoading, Converter={StaticResource BooleanToVisibilityConverter}} | L2003–2003 |
| {Binding CurrentScreen.Review.RunResultLoadStatus} | L2012–2012 |
| {Binding CurrentScreen.Review.RunResultLoadStatus} | L2013–2013 |
| {Binding CurrentScreen.Review.IsAllShotStyleReviewMode, Converter={StaticResource BooleanToVisibilityConverter}} | L2025–2025 |
| {Binding CurrentScreen.Review.StartCommand} | L2028–2028 |
| {Binding CurrentScreen.Review.StopCommand} | L2031–2031 |
| {Binding CurrentScreen.Review.LoadLastRunReviewResultCommand} | L2042–2042 |
| {Binding CurrentScreen.Review.ClearLoadedRunReviewResultCommand} | L2050–2050 |
| {Binding CurrentScreen.Review.IsRunReviewResultLoading, Converter={StaticResource BooleanToVisibilityConverter}} | L2058–2058 |
| {Binding CurrentScreen.Review.RunResultLoadStatus} | L2067–2067 |
| {Binding CurrentScreen.Review.RunResultLoadStatus} | L2068–2068 |
| {Binding CurrentScreen.Correction.InspectionReviewData} | L2083–2083 |
| {Binding DataContext.CurrentScreen.Review.IsInspectionResultWorkspace, RelativeSource={RelativeSource AncestorType=views:CReviewView}, Converter={StaticResource BooleanToVisibilityConverter}} | L2084–2084 |
| {Binding CurrentScreen.Review.IsReviewResultDeferred, Converter={StaticResource BooleanToVisibilityConverter}} | L2098–2098 |
| {Binding CurrentScreen.Review.OneShotResultText} | L2099–2099 |
| {Binding CurrentScreen.Review.IsOneShotReviewMode, Converter={StaticResource BooleanToVisibilityConverter}} | L2101–2101 |
| {Binding CurrentScreen.Review.ResultMatrix} | L2106–2106 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CReviewView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
