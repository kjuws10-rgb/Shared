# Drilling.UI/Views/CManualView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | ce237a0716f513dee533310abdaf2a7cedec9a58e286e7a10c261bef8267f8c0 |
| 파일 분류 | code |
| 원본 크기/행 | 138,062 bytes / 1,754 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/d7f25f5041f735cec52f.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CManualView.xaml.cs |
| 이름 있는 요소 | ToggleButton, Shell, Popup, ManualMofAutomationStatusPanel, ManualMofActionPanel, ManualMofActionBody, ManualMofAlignAvailableBox, ManualMofAlignCompleteBox, ManualMofAlignRequestBox, ManualMofAlignRequestButton, ManualMofAlignCancelButton, ManualMofReadyMoveSection, ManualMofRunSection, ManualMofInterlockState, ManualMofInterlockListButton, ManualMofRunButton, ManualMofStopButton, ManualMofShiftOffsetButton, ManualMofProgress, MofActionBlink, ManualControllerPanel, ManualControllerActions, ManualControllerStatusGrid, ManualMotionPanel, MotionHeadTable, RowBackground, ManualScanPanel, ManualScanActionPanel, ManualScanAutomationStatusPanel, ManualStageReviewPanel |
| 이벤트 개수 | 14 |
| Binding 표현 개수 | 222 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| ToggleButton | L242–242 |
| Shell | L248–248 |
| Popup | L282–282 |
| ManualMofAutomationStatusPanel | L582–582 |
| ManualMofActionPanel | L587–587 |
| ManualMofActionBody | L598–598 |
| ManualMofAlignAvailableBox | L621–621 |
| ManualMofAlignCompleteBox | L628–628 |
| ManualMofAlignRequestBox | L635–635 |
| ManualMofAlignRequestButton | L648–648 |
| ManualMofAlignCancelButton | L650–650 |
| ManualMofReadyMoveSection | L657–657 |
| ManualMofRunSection | L667–667 |
| ManualMofInterlockState | L683–683 |
| ManualMofInterlockListButton | L690–690 |
| ManualMofRunButton | L694–694 |
| ManualMofStopButton | L696–696 |
| ManualMofShiftOffsetButton | L699–699 |
| ManualMofProgress | L713–713 |
| MofActionBlink | L724–724 |
| ManualControllerPanel | L754–754 |
| ManualControllerActions | L761–761 |
| ManualControllerStatusGrid | L813–813 |
| ManualMotionPanel | L911–911 |
| MotionHeadTable | L930–930 |
| RowBackground | L938–938 |
| ManualScanPanel | L1043–1043 |
| ManualScanActionPanel | L1328–1328 |
| ManualScanAutomationStatusPanel | L1417–1417 |
| ManualStageReviewPanel | L1424–1424 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| Click | OpenShiftOffsetDialog | L699–699 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| IsVisibleChanged | MotionVisibilityChanged | L911–911 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenTextInput | L990–990 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenTextInput | L1004–1004 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | JogPressed | L1019–1019 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | JogReleased | L1019–1019 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | JogCaptureLost | L1019–1019 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | JogPressed | L1021–1021 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | JogReleased | L1021–1021 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | JogCaptureLost | L1021–1021 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Loaded | FitManualParameterRows | L1178–1178 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | FitManualParameterRows | L1179–1179 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| TargetUpdated | FitManualParameterRows | L1180–1180 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManualParameterInput | L1208–1208 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding Message} | L124–124 |
| {Binding IsActive} | L126–126 |
| {Binding IsDropDownOpen, Mode=TwoWay, RelativeSource={RelativeSource TemplatedParent}} | L245–245 |
| {Binding SelectionBoxItem, RelativeSource={RelativeSource AncestorType=ComboBox}} | L261–261 |
| {Binding SelectionBoxItemTemplate, RelativeSource={RelativeSource AncestorType=ComboBox}} | L262–262 |
| {Binding SelectionBoxItemStringFormat, RelativeSource={RelativeSource AncestorType=ComboBox}} | L263–263 |
| {Binding CurrentScreen.IsManualLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L310–310 |
| {Binding CurrentScreen.Manual.SelectManualWorkspaceCommand} | L327–327 |
| {Binding CurrentScreen.Manual.IsScannerWorkspace} | L333–333 |
| {Binding CurrentScreen.Manual.SelectManualWorkspaceCommand} | L345–345 |
| {Binding CurrentScreen.Manual.IsStageVisionWorkspace} | L350–350 |
| {Binding CurrentScreen.Manual.IsScannerWorkspace, Converter={StaticResource BooleanToVisibilityConverter}} | L365–365 |
| {Binding CurrentScreen.Manual.ShowResetSequenceCommand} | L366–366 |
| {Binding CurrentScreen.Manual.IsScannerWorkspace, Converter={StaticResource BooleanToVisibilityConverter}} | L373–373 |
| {Binding CurrentScreen.Manual.SelectManualHeadsCommand} | L386–386 |
| {Binding CurrentScreen.Manual.SelectManualHeadsCommand} | L387–387 |
| {Binding CurrentScreen.Manual.SelectManualHeadsCommand} | L388–388 |
| {Binding CurrentScreen.Manual.SelectManualHeadsCommand} | L389–389 |
| {Binding CurrentScreen.Manual.HeadGroups} | L393–393 |
| {Binding Title} | L414–414 |
| {Binding Heads} | L422–422 |
| {Binding DataContext.CurrentScreen.Manual.SelectHeadCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L430–430 |
| {Binding HeadNo} | L431–431 |
| {Binding IsSelected} | L442–442 |
| {Binding IsSelected} | L465–465 |
| {Binding HeadName} | L472–472 |
| {Binding TextBrush} | L474–474 |
| {Binding CurrentScreen.Manual.IsScannerWorkspace, Converter={StaticResource BooleanToVisibilityConverter}} | L495–495 |
| {Binding CurrentScreen.Manual.SelectManualControlTabCommand} | L502–502 |
| {Binding CurrentScreen.Manual.IsManualControllerTab} | L506–506 |
| {Binding CurrentScreen.Manual.SelectManualControlTabCommand} | L516–516 |
| {Binding CurrentScreen.Manual.IsManualMotionTab} | L520–520 |
| {Binding CurrentScreen.Manual.SelectManualControlTabCommand} | L530–530 |
| {Binding CurrentScreen.Manual.IsManualScanTab} | L534–534 |
| {Binding CurrentScreen.Manual.SelectManualControlTabCommand} | L544–544 |
| {Binding CurrentScreen.Manual.IsManualPowerMeasureTab} | L548–548 |
| {Binding CurrentScreen.Manual.SelectManualControlTabCommand} | L558–558 |
| {Binding CurrentScreen.Manual.IsManualMofTab} | L562–562 |
| {Binding CurrentScreen.Manual.IsManualMofTab, Converter={StaticResource BooleanToVisibilityConverter}} | L573–573 |
| {Binding CurrentScreen.Manual.MofPreview} | L581–581 |
| {Binding CurrentScreen.Manual.AutomationControllerStatusItems} | L584–584 |
| {Binding CurrentScreen.Manual.MofAlign} | L610–610 |
| {Binding Availability} | L621–621 |
| {Binding Text} | L625–625 |
| {Binding Completion} | L628–628 |
| {Binding Text} | L632–632 |
| {Binding Request} | L635–635 |
| {Binding Text} | L639–639 |
| {Binding RequestCommand} | L649–649 |
| {Binding CancelRequestCommand} | L651–651 |
| {Binding CurrentScreen.Manual.MofStage} | L664–664 |
| {Binding CurrentScreen.Manual.MofRun} | L673–673 |
| {Binding StateBackground} | L683–683 |
| {Binding SelectionText} | L684–684 |
| {Binding State} | L687–687 |
| {Binding InterlockListCommand} | L691–691 |
| {Binding SelectionText} | L692–692 |
| {Binding RunCommand} | L695–695 |
| {Binding ScriptDirectory} | L695–695 |
| {Binding StopCommand} | L697–697 |
| {Binding DataContext, RelativeSource={RelativeSource AncestorType=views:CManualView}} | L700–700 |
| {Binding IsManualShiftOffsetVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L702–702 |
| {Binding ShiftOffsetX, Mode=OneWay} | L706–706 |
| {Binding ShiftOffsetY, Mode=OneWay} | L708–708 |
| {Binding CurrentScreen.Manual.MofRun} | L713–713 |
| {Binding Message} | L713–713 |
| {Binding Actions} | L714–714 |
| {Binding Background} | L718–718 |
| {Binding Detail} | L718–718 |
| {Binding IsRunning} | L722–722 |
| {Binding Title} | L735–735 |
| {Binding State} | L736–736 |
| {Binding CurrentScreen.Manual.IsManualPowerMeasureTab, Converter={StaticResource BooleanToVisibilityConverter}} | L750–750 |
| {Binding CurrentScreen.Manual.PowerMeasurePanel} | L751–751 |
| {Binding CurrentScreen.Manual.IsManualControllerTab, Converter={StaticResource BooleanToVisibilityConverter}} | L755–755 |
| {Binding CurrentScreen.Manual.HeadGroups} | L761–761 |
| {Binding Title} | L771–771 |
| {Binding DataContext.CurrentScreen.Manual.ResetAutomationControllerCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L783–783 |
| {Binding} | L784–784 |
| {Binding DataContext.CurrentScreen.Manual.HomeAutomationControllerAxesCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L788–788 |
| {Binding} | L789–789 |
| {Binding DataContext.CurrentScreen.Manual.DisableControllerMofCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L793–793 |
| {Binding} | L794–794 |
| {Binding DataContext.CurrentScreen.Manual.OpenHomeSpeedSettingsCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L797–797 |
| {Binding} | L798–798 |
| {Binding CurrentScreen.Manual.ManualControllerHeads.Count} | L809–809 |
| {Binding CurrentScreen.Manual.ManualControllerHeads} | L816–816 |
| {Binding HeadName} | L845–845 |
| {Binding Axes} | L857–857 |
| {Binding IsControlEnabled} | L864–864 |
| {Binding AxisReference} | L869–869 |
| {Binding Enable} | L870–870 |
| {Binding EnableBrush} | L870–870 |
| {Binding Home} | L871–871 |
| {Binding HomeBrush} | L871–871 |
| {Binding FaultBrush} | L872–872 |
| {Binding FaultDetail} | L872–872 |
| {Binding FaultState} | L875–875 |
| {Binding FaultState} | L876–876 |
| {Binding DataContext.CurrentScreen.Manual.ScannerAxisHomeCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L880–880 |
| {Binding} | L880–880 |
| {Binding DataContext.CurrentScreen.Manual.ScannerAxisEnableCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L881–881 |
| {Binding} | L881–881 |
| {Binding DataContext.CurrentScreen.Manual.ScannerAxisDisableCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L882–882 |
| {Binding} | L882–882 |
| {Binding CanClearFault} | L883–883 |
| {Binding DataContext.CurrentScreen.Manual.ScannerAxisClearFaultCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L883–883 |
| {Binding} | L883–883 |
| {Binding DioBackground} | L895–895 |
| {Binding DioState} | L896–896 |
| {Binding ReadDioCommand} | L898–898 |
| {Binding CanControlDio} | L898–898 |
| {Binding DioOnCommand} | L899–899 |
| {Binding CanControlDio} | L899–899 |
| {Binding DioOffCommand} | L900–900 |
| {Binding CanControlDio} | L900–900 |
| {Binding CurrentScreen.Manual.MotionPanel} | L911–911 |
| {Binding CurrentScreen.Manual.IsManualMotionTab, Converter={StaticResource BooleanToVisibilityConverter}} | L913–913 |
| {Binding CurrentScreen.Manual.ManualControllerHeads} | L930–930 |
| {Binding CurrentScreen.Manual.MotionPanel.SelectedHead, Mode=TwoWay} | L931–931 |
| {Binding HeadName} | L956–956 |
| {Binding XAxis.AxisReference, TargetNullValue=-, FallbackValue=-} | L957–957 |
| {Binding XAxis.Detail} | L957–957 |
| {Binding XCurrentPosition} | L958–958 |
| {Binding XAxis.Detail} | L958–958 |
| {Binding YAxis.AxisReference, TargetNullValue=-, FallbackValue=-} | L959–959 |
| {Binding YAxis.Detail} | L959–959 |
| {Binding YCurrentPosition} | L960–960 |
| {Binding YAxis.Detail} | L960–960 |
| {Binding ZAxis.AxisReference, TargetNullValue=-, FallbackValue=-} | L961–961 |
| {Binding ZAxis.Detail} | L961–961 |
| {Binding ZCurrentPosition} | L962–962 |
| {Binding ZAxis.Detail} | L962–962 |
| {Binding CurrentScreen.Manual.ManualControllerHeads.Count} | L972–972 |
| {Binding CurrentScreen.Manual.MotionPanel} | L978–978 |
| {Binding Title} | L980–980 |
| {Binding Axes} | L986–986 |
| {Binding CanMove} | L987–987 |
| {Binding AxisName, StringFormat=ABS {0}} | L989–989 |
| {Binding AxisName} | L989–989 |
| {Binding Absolute, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L990–990 |
| {Binding AbsoluteCommand} | L991–991 |
| {Binding Axes} | L1000–1000 |
| {Binding CanMove} | L1001–1001 |
| {Binding AxisName, StringFormat=REL {0}} | L1003–1003 |
| {Binding AxisName} | L1003–1003 |
| {Binding Relative, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1004–1004 |
| {Binding RelativeCommand} | L1005–1005 |
| {Binding Axes} | L1014–1014 |
| {Binding CanMove} | L1015–1015 |
| {Binding AxisName, StringFormat=JOG {0}} | L1017–1017 |
| {Binding AxisName} | L1017–1017 |
| {Binding CenterCommand} | L1028–1028 |
| {Binding RecipeCommand} | L1029–1029 |
| {Binding StopCommand} | L1030–1030 |
| {Binding CurrentScreen.Manual.IsManualScanTab, Converter={StaticResource BooleanToVisibilityConverter}} | L1038–1038 |
| {Binding CurrentScreen.Manual.SettingFiles} | L1078–1078 |
| {Binding DataContext.CurrentScreen.Manual.SelectSettingCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1081–1081 |
| {Binding Name} | L1082–1082 |
| {Binding IsSelected} | L1090–1090 |
| {Binding Name} | L1096–1096 |
| {Binding IsSelected} | L1100–1100 |
| {Binding CurrentScreen.Manual.PreviousSettingPageCommand} | L1124–1124 |
| {Binding CurrentScreen.Manual.SettingFilesPageText} | L1130–1130 |
| {Binding CurrentScreen.Manual.NextSettingPageCommand} | L1138–1138 |
| {Binding CurrentScreen.Manual.CreateCommand} | L1150–1150 |
| {Binding CurrentScreen.Manual.DeleteCommand} | L1155–1155 |
| {Binding CurrentScreen.Manual.RenameCommand} | L1160–1160 |
| {Binding CurrentScreen.Manual.SaveCommand} | L1165–1165 |
| {Binding CurrentScreen.Manual.SettingParameters, NotifyOnTargetUpdated=True} | L1177–1177 |
| {Binding Parameter} | L1194–1194 |
| {Binding Value} | L1207–1207 |
| {Binding UsesSelectionEditor} | L1220–1220 |
| {Binding ValueOptions} | L1227–1227 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1228–1228 |
| {Binding} | L1237–1237 |
| {Binding UsesSelectionEditor} | L1244–1244 |
| {Binding Unit} | L1255–1255 |
| {Binding CurrentScreen.Manual.ScanAssignments.Heads} | L1277–1277 |
| {Binding HeadName} | L1290–1290 |
| {Binding SettingNames} | L1296–1296 |
| {Binding SelectedSettingName, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1297–1297 |
| {Binding} | L1304–1304 |
| {Binding CurrentScreen.Manual.ScanAssignments.Heads.Count} | L1319–1319 |
| {Binding CurrentScreen.Manual.LaserOnCommand} | L1347–1347 |
| {Binding CurrentScreen.Manual.LaserOnCommand} | L1357–1357 |
| {Binding CurrentScreen.Manual.LaserOffCommand} | L1367–1367 |
| {Binding CurrentScreen.Manual.ShapeStartCommand} | L1388–1388 |
| {Binding CurrentScreen.Manual.ShapeStartCommand} | L1398–1398 |
| {Binding CurrentScreen.Manual.ShapeStopCommand} | L1408–1408 |
| {Binding CurrentScreen.Manual.AutomationControllerStatusItems} | L1419–1419 |
| {Binding CurrentScreen.Manual.IsManualStageReviewTab, Converter={StaticResource BooleanToVisibilityConverter}} | L1425–1425 |
| {Binding CurrentScreen.Manual.PowerMeasurePanel.StageMotion} | L1428–1428 |
| {Binding CurrentScreen.Manual.IsStageVisionWorkspace, Converter={StaticResource BooleanToVisibilityConverter}} | L1434–1434 |
| {Binding CurrentScreen.Manual.VisionProtocolEndpoint} | L1480–1480 |
| {Binding CurrentScreen.Manual.VisionProtocolRefreshCommand} | L1487–1487 |
| {Binding CurrentScreen.Manual.VisionProtocolStatus} | L1495–1495 |
| {Binding CurrentScreen.Manual.VisionProtocolKeepAlive} | L1506–1506 |
| {Binding CurrentScreen.Manual.VisionProtocolCommands} | L1530–1530 |
| {Binding CurrentScreen.Manual.SelectedVisionProtocolCommand, Mode=TwoWay} | L1531–1531 |
| {Binding CurrentScreen.Manual.VisionProtocolCommandDescription} | L1542–1542 |
| {Binding CurrentScreen.Manual.VisionProtocolIsFlyingReady, Converter={StaticResource BooleanToVisibilityConverter}} | L1550–1550 |
| {Binding CurrentScreen.Manual.VisionProtocolInspectionType, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1561–1561 |
| {Binding CurrentScreen.Manual.VisionProtocolUsesMarkRows, Converter={StaticResource BooleanToVisibilityConverter}} | L1575–1575 |
| {Binding CurrentScreen.Manual.VisionProtocolIsFlyingReady, Converter={StaticResource BooleanToVisibilityConverter}} | L1593–1593 |
| {Binding CurrentScreen.Manual.VisionProtocolMarkRowCountText} | L1594–1594 |
| {Binding CurrentScreen.Manual.VisionProtocolAddMarkCommand} | L1599–1599 |
| {Binding CurrentScreen.Manual.VisionProtocolRemoveMarkCommand} | L1606–1606 |
| {Binding CurrentScreen.Manual.VisionProtocolMarkRows} | L1635–1635 |
| {Binding CellNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1647–1647 |
| {Binding DoeNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1648–1648 |
| {Binding LineNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1649–1649 |
| {Binding IndexX, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1650–1650 |
| {Binding IndexY, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1651–1651 |
| {Binding HeadNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1652–1652 |
| {Binding CurrentScreen.Manual.VisionProtocolHasNoArguments, Converter={StaticResource BooleanToVisibilityConverter}} | L1671–1671 |
| {Binding CurrentScreen.Manual.VisionProtocolRequestPreview} | L1692–1692 |
| {Binding CurrentScreen.Manual.VisionProtocolRequestPreview} | L1698–1698 |
| {Binding CurrentScreen.Manual.VisionProtocolSendCommand} | L1702–1702 |
| {Binding CurrentScreen.Manual.VisionProtocolClearLogCommand} | L1720–1720 |
| {Binding CurrentScreen.Manual.VisionProtocolLogs} | L1731–1731 |
| {Binding} | L1741–1741 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
