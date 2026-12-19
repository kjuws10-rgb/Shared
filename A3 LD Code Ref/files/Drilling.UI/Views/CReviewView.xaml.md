# Drilling.UI/Views/CReviewView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | a4edf5ab984b0cc6c65cd53fd57ee7afaf945e6dc8b107370c4d16d3bb4ac665 |
| 파일 분류 | code |
| 원본 크기/행 | 157,613 bytes / 2,131 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CReviewView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/9762c03574040d10af3e.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CReviewView.xaml.cs |
| 이름 있는 요소 | ButtonChrome, ButtonContent, ItemBorder, ToggleButton, Shell, PART_Popup, ReviewCurrentShotBlink, RunWorkspace, StandardInspectionRunWorkspace, OpenReviewCorrectionButton, ShotHeaderOngoingBlink, ReviewHeadCards, RunGlassPreviewViewport, RunGlassPreviewHoverTip, RunGlassPreviewHoverTipTranslateTransform, RunGlassPreviewHoverTipText, SelectedShotStatusBlink, ReviewBeamSelectionPanel, BeamInspectionSelectionPanel, BeamResultOngoingBlink, BeamInspectionRunCommands, BeamInspectionStartButton, BeamInspectionStopButton, BeamInspectionLoadCommands, OneShotActionPanel, OneShotSelectionText, OneShotMethodCombo, OneShotMoveButton, OneShotInspectionButton, OneShotMoveInspectionButton, OneShotStopButton, AllShotRunCommands, AllShotStartButton, AllShotStopButton, InspectionResultWorkspace, ReviewResultsPanel, OneShotResultText, ReviewResultGrid |
| 이벤트 개수 | 6 |
| Binding 표현 개수 | 243 |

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
| SelectedShotStatusBlink | L1166–1166 |
| ReviewBeamSelectionPanel | L1419–1419 |
| BeamInspectionSelectionPanel | L1605–1605 |
| BeamResultOngoingBlink | L1764–1764 |
| BeamInspectionRunCommands | L1861–1861 |
| BeamInspectionStartButton | L1865–1865 |
| BeamInspectionStopButton | L1868–1868 |
| BeamInspectionLoadCommands | L1872–1872 |
| OneShotActionPanel | L1965–1965 |
| OneShotSelectionText | L1968–1968 |
| OneShotMethodCombo | L1971–1971 |
| OneShotMoveButton | L1976–1976 |
| OneShotInspectionButton | L1978–1978 |
| OneShotMoveInspectionButton | L1981–1981 |
| OneShotStopButton | L1983–1983 |
| AllShotRunCommands | L2028–2028 |
| AllShotStartButton | L2035–2035 |
| AllShotStopButton | L2038–2038 |
| InspectionResultWorkspace | L2087–2087 |
| ReviewResultsPanel | L2093–2093 |
| OneShotResultText | L2106–2106 |
| ReviewResultGrid | L2110–2110 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| IsVisibleChanged | ReviewView_IsVisibleChanged | L10–10 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | ReviewPreview_SizeChanged | L861–861 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseMove | RunCellPreviewLabel_MouseMove | L888–888 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | RunCellPreviewLabel_MouseLeave | L889–889 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | CellPreviewLabel_PreviewMouseLeftButtonDown | L890–890 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| AutoGeneratingColumn | ReviewResultDataGrid_AutoGeneratingColumn | L2115–2115 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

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
| {Binding CurrentScreen.Review.Camera.Mode} | L960–960 |
| {Binding CurrentScreen.Review.Camera.StageY} | L965–965 |
| {Binding CurrentScreen.Review.Camera.StageYF} | L966–966 |
| {Binding CurrentScreen.Review.Camera.StageYSpeed} | L967–967 |
| {Binding CurrentScreen.Review.Camera.ReviewX} | L969–969 |
| {Binding CurrentScreen.Review.Camera.ReviewXF} | L970–970 |
| {Binding CurrentScreen.Review.Camera.ReviewXSpeed} | L971–971 |
| {Binding CurrentScreen.Review.IsRunCellDetailVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L977–977 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L985–985 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L997–997 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1020–1020 |
| {Binding CurrentScreen.Review.IsRunShotMapVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L1033–1033 |
| {Binding CurrentScreen.Review.RunCellShotMatrixRows} | L1035–1035 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1036–1036 |
| {Binding CurrentScreen.Review.ReviewLevelLegendItems} | L1058–1058 |
| {Binding ColorBrush} | L1078–1078 |
| {Binding Name} | L1081–1081 |
| {Binding RangeText} | L1086–1086 |
| {Binding RangeText} | L1087–1087 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1111–1111 |
| {Binding CurrentScreen.Review.SelectedShotInspection.Caption} | L1139–1139 |
| {Binding CurrentScreen.Review.SelectedShotInspection.ShotText} | L1146–1146 |
| {Binding CurrentScreen.Review.SelectedShotInspection.ShotText} | L1147–1147 |
| {Binding CurrentScreen.Review.SelectedShotInspection.StatusText} | L1155–1155 |
| {Binding CurrentScreen.Review.SelectedShotInspection.StatusBrush} | L1156–1156 |
| {Binding CurrentScreen.Review.SelectedShotInspection.IsInspecting} | L1164–1164 |
| {Binding CurrentScreen.Review.SelectedShotInspection.PositionXText} | L1215–1215 |
| {Binding CurrentScreen.Review.SelectedShotInspection.PositionYText} | L1216–1216 |
| {Binding CurrentScreen.Review.SelectedShotInspection.ResultXText} | L1217–1217 |
| {Binding CurrentScreen.Review.SelectedShotInspection.StatusBrush} | L1217–1217 |
| {Binding CurrentScreen.Review.SelectedShotInspection.ResultYText} | L1218–1218 |
| {Binding CurrentScreen.Review.SelectedShotInspection.StatusBrush} | L1218–1218 |
| {Binding CurrentScreen.Review.SelectedShotInspection.JudgeText} | L1220–1220 |
| {Binding CurrentScreen.Review.SelectedShotInspection.StatusBrush} | L1220–1220 |
| {Binding CurrentScreen.Review.SelectedShotInspection.LevelText} | L1221–1221 |
| {Binding CurrentScreen.Review.SelectedShotInspection.LevelBrush} | L1221–1221 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1232–1232 |
| {Binding CurrentScreen.Review.BeamSelectionSummary} | L1244–1244 |
| {Binding CurrentScreen.Review.ActiveInspectionShotText} | L1250–1250 |
| {Binding CurrentScreen.Review.ActiveInspectionShotText} | L1256–1256 |
| {Binding CurrentScreen.Review.RunBeamRows} | L1287–1287 |
| {Binding Beams} | L1291–1291 |
| {Binding SelectCommand} | L1295–1295 |
| {Binding BeamNo} | L1296–1296 |
| {Binding BackgroundBrush} | L1300–1300 |
| {Binding IsSelected, Mode=OneWay} | L1321–1321 |
| {Binding BeamNo} | L1326–1326 |
| {Binding TextBrush} | L1327–1327 |
| {Binding TargetX} | L1330–1330 |
| {Binding TextBrush} | L1331–1331 |
| {Binding TargetY} | L1334–1334 |
| {Binding TextBrush} | L1335–1335 |
| {Binding CurrentScreen.Review.SelectAllInspectionBeamsCommand} | L1351–1351 |
| {Binding CurrentScreen.Review.ClearInspectionBeamsCommand} | L1355–1355 |
| {Binding CurrentScreen.Review.InspectionListCommitText} | L1358–1358 |
| {Binding CurrentScreen.Review.AddInspectionShotCommand} | L1359–1359 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1383–1383 |
| {Binding CurrentScreen.Review.IsAllShotReviewMode} | L1397–1397 |
| {Binding CurrentScreen.Review.IsOneLineReviewMode} | L1401–1401 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1405–1405 |
| {Binding CurrentScreen.Review.IsOneShotReviewMode} | L1409–1409 |
| {Binding CurrentScreen.Review.IsSingleBeamSelectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1422–1422 |
| {Binding CurrentScreen.Review.BeamSelectionSummary} | L1435–1435 |
| {Binding CurrentScreen.Review.IsInspectionExecutionViewVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L1441–1441 |
| {Binding CurrentScreen.Review.PreviousInspectionShotCommand} | L1448–1448 |
| {Binding CurrentScreen.Review.InspectionShotSummary} | L1449–1449 |
| {Binding CurrentScreen.Review.NextInspectionShotCommand} | L1452–1452 |
| {Binding CurrentScreen.Review.InspectionProgressText} | L1454–1454 |
| {Binding CurrentScreen.Review.InspectionProgressText} | L1456–1456 |
| {Binding CurrentScreen.Review.BeamOptions} | L1462–1462 |
| {Binding CurrentScreen.Review.SelectedBeam, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1463–1463 |
| {Binding CurrentScreen.Review.CanSelectBeam} | L1464–1464 |
| {Binding CurrentScreen.Review.IsSingleBeamSelectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1466–1466 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1472–1472 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode} | L1476–1476 |
| {Binding ActualWidth, RelativeSource={RelativeSource Self}} | L1477–1477 |
| {Binding CurrentScreen.Review.RunBeamRows} | L1482–1482 |
| {Binding CurrentScreen.Review.CanSelectBeam} | L1485–1485 |
| {Binding Beams} | L1493–1493 |
| {Binding SelectCommand} | L1503–1503 |
| {Binding BeamNo} | L1504–1504 |
| {Binding BackgroundBrush} | L1509–1509 |
| {Binding BorderBrush} | L1510–1510 |
| {Binding DataContext.CurrentScreen.Review.IsBeamInspectionMode, RelativeSource={RelativeSource AncestorType=UserControl}} | L1517–1517 |
| {Binding DataContext.CurrentScreen.Review.IsOneShotReviewMode, RelativeSource={RelativeSource AncestorType=UserControl}} | L1520–1520 |
| {Binding BeamName} | L1538–1538 |
| {Binding TextBrush} | L1539–1539 |
| {Binding DataContext.CurrentScreen.Review.IsBeamInspectionMode, RelativeSource={RelativeSource AncestorType=UserControl}} | L1547–1547 |
| {Binding DataContext.CurrentScreen.Review.IsOneShotReviewMode, RelativeSource={RelativeSource AncestorType=UserControl}} | L1550–1550 |
| {Binding DataContext.CurrentScreen.Review.IsOneShotReviewMode, RelativeSource={RelativeSource AncestorType=UserControl}, Converter={StaticResource BooleanToVisibilityConverter}} | L1559–1559 |
| {Binding TextBrush} | L1560–1560 |
| {Binding TargetX, Mode=OneWay} | L1561–1561 |
| {Binding TextBrush} | L1563–1563 |
| {Binding TargetY, Mode=OneWay} | L1564–1564 |
| {Binding DataContext.CurrentScreen.Review.IsInspectionExecutionViewVisible, RelativeSource={RelativeSource AncestorType=UserControl}, Converter={StaticResource BooleanToVisibilityConverter}} | L1567–1567 |
| {Binding InspectionStatus} | L1568–1568 |
| {Binding TextBrush} | L1568–1568 |
| {Binding InspectionResultText} | L1570–1570 |
| {Binding TextBrush} | L1570–1570 |
| {Binding CurrentScreen.Review.CanSelectBeam} | L1585–1585 |
| {Binding CurrentScreen.Review.IsInspectionSelectionControlsVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L1586–1586 |
| {Binding CurrentScreen.Review.SelectAllInspectionBeamsCommand} | L1588–1588 |
| {Binding CurrentScreen.Review.ClearInspectionBeamsCommand} | L1595–1595 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1607–1607 |
| {Binding CurrentScreen.Review.BeamInspectionAssignmentSummary} | L1629–1629 |
| {Binding CurrentScreen.Review.BeamInspectionShotAssignments} | L1638–1638 |
| {Binding CurrentScreen.Review.SelectedBeamInspectionAssignment, Mode=TwoWay} | L1639–1639 |
| {Binding IndexText} | L1654–1654 |
| {Binding CellText} | L1655–1655 |
| {Binding HeadText} | L1656–1656 |
| {Binding ShotName} | L1657–1657 |
| {Binding BeamText} | L1661–1661 |
| {Binding BeamText} | L1662–1662 |
| {Binding State} | L1671–1671 |
| {Binding StateBrush} | L1672–1672 |
| {Binding CurrentScreen.Review.DeleteInspectionShotCommand} | L1684–1684 |
| {Binding CurrentScreen.Review.ClearInspectionShotsCommand} | L1691–1691 |
| {Binding CurrentScreen.Review.InspectionShotSummary} | L1716–1716 |
| {Binding CurrentScreen.Review.InspectionShotSummary} | L1720–1720 |
| {Binding CurrentScreen.Review.InspectionProgressText} | L1726–1726 |
| {Binding CurrentScreen.Review.InspectionProgressText} | L1731–1731 |
| {Binding CurrentScreen.Review.InspectionBeamResultRows} | L1733–1733 |
| {Binding Beams} | L1743–1743 |
| {Binding BackgroundBrush} | L1758–1758 |
| {Binding BorderBrush} | L1759–1759 |
| {Binding IsCurrent} | L1762–1762 |
| {Binding BeamName} | L1786–1786 |
| {Binding TextBrush} | L1787–1787 |
| {Binding InspectionStatus} | L1790–1790 |
| {Binding StateBrush} | L1792–1792 |
| {Binding InspectionResultText} | L1797–1797 |
| {Binding TextBrush} | L1798–1798 |
| {Binding InspectionStatus} | L1810–1810 |
| {Binding InspectionStatus} | L1825–1825 |
| {Binding CurrentScreen.Review.IsBeamInspectionMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1863–1863 |
| {Binding CurrentScreen.Review.StartCommand} | L1865–1865 |
| {Binding CurrentScreen.Review.StopCommand} | L1868–1868 |
| {Binding CurrentScreen.Review.LoadLastBeamInspectionResultCommand} | L1879–1879 |
| {Binding CurrentScreen.Review.CanLoadBeamInspectionResult} | L1880–1880 |
| {Binding CurrentScreen.Review.ClearLoadedBeamInspectionResultCommand} | L1888–1888 |
| {Binding CurrentScreen.Review.CanClearLoadedBeamInspectionResult} | L1889–1889 |
| {Binding CurrentScreen.Review.IsAllShotStyleReviewMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1902–1902 |
| {Binding CurrentScreen.Review.SelectedInspectionMethod} | L1913–1913 |
| {Binding CurrentScreen.Review.InspectionMethodItems} | L1920–1920 |
| {Binding CurrentScreen.Review.CanSelectInspectionMethod} | L1921–1921 |
| {Binding SelectCommand} | L1931–1931 |
| {Binding Name} | L1932–1932 |
| {Binding BackgroundBrush} | L1936–1936 |
| {Binding BorderBrush} | L1937–1937 |
| {Binding DisplayName} | L1952–1952 |
| {Binding TextBrush} | L1953–1953 |
| {Binding CurrentScreen.Review.IsOneShotReviewMode, Converter={StaticResource BooleanToVisibilityConverter}} | L1966–1966 |
| {Binding CurrentScreen.Review.OneShotSelection} | L1968–1968 |
| {Binding CurrentScreen.Review.OneShotMethods} | L1971–1971 |
| {Binding CurrentScreen.Review.SelectedOneShotMethod, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1972–1972 |
| {Binding CurrentScreen.Review.CanSelectBeam} | L1973–1973 |
| {Binding CurrentScreen.Review.OneShotActionCommand} | L1976–1976 |
| {Binding CurrentScreen.Review.OneShotActionCommand} | L1978–1978 |
| {Binding CurrentScreen.Review.OneShotActionCommand} | L1981–1981 |
| {Binding CurrentScreen.Review.StopCommand} | L1983–1983 |
| {Binding CurrentScreen.Review.CanStopOneShot} | L1984–1984 |
| {Binding CurrentScreen.Review.LoadLastRunReviewResultCommand} | L1994–1994 |
| {Binding CurrentScreen.Review.ClearLoadedRunReviewResultCommand} | L2002–2002 |
| {Binding CurrentScreen.Review.IsRunReviewResultLoading, Converter={StaticResource BooleanToVisibilityConverter}} | L2010–2010 |
| {Binding CurrentScreen.Review.RunResultLoadStatus} | L2019–2019 |
| {Binding CurrentScreen.Review.RunResultLoadStatus} | L2020–2020 |
| {Binding CurrentScreen.Review.IsAllShotStyleReviewMode, Converter={StaticResource BooleanToVisibilityConverter}} | L2032–2032 |
| {Binding CurrentScreen.Review.StartCommand} | L2035–2035 |
| {Binding CurrentScreen.Review.StopCommand} | L2038–2038 |
| {Binding CurrentScreen.Review.LoadLastRunReviewResultCommand} | L2049–2049 |
| {Binding CurrentScreen.Review.ClearLoadedRunReviewResultCommand} | L2057–2057 |
| {Binding CurrentScreen.Review.IsRunReviewResultLoading, Converter={StaticResource BooleanToVisibilityConverter}} | L2065–2065 |
| {Binding CurrentScreen.Review.RunResultLoadStatus} | L2074–2074 |
| {Binding CurrentScreen.Review.RunResultLoadStatus} | L2075–2075 |
| {Binding CurrentScreen.Correction.InspectionReviewData} | L2090–2090 |
| {Binding DataContext.CurrentScreen.Review.IsInspectionResultWorkspace, RelativeSource={RelativeSource AncestorType=views:CReviewView}, Converter={StaticResource BooleanToVisibilityConverter}} | L2091–2091 |
| {Binding CurrentScreen.Review.IsReviewResultDeferred, Converter={StaticResource BooleanToVisibilityConverter}} | L2105–2105 |
| {Binding CurrentScreen.Review.OneShotResultText} | L2106–2106 |
| {Binding CurrentScreen.Review.IsOneShotReviewMode, Converter={StaticResource BooleanToVisibilityConverter}} | L2108–2108 |
| {Binding CurrentScreen.Review.ResultMatrix} | L2113–2113 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CReviewView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
