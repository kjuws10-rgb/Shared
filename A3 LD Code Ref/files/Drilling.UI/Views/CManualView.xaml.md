# Drilling.UI/Views/CManualView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | fa5747a5043975b2547f4cb6b88415c048a764a542f0abc2cf40b1593eb1d9e0 |
| 파일 분류 | code |
| 원본 크기/행 | 140,668 bytes / 1,774 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CManualView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/d7f25f5041f735cec52f.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CManualView.xaml.cs |
| 이름 있는 요소 | ToggleButton, Shell, Popup, ManualMofAutomationStatusPanel, ManualMofActionPanel, ManualMofActionBody, ManualMofAlignAvailableBox, ManualMofAlignCompleteBox, ManualMofAlignRequestBox, ManualMofAlignRequestButton, ManualMofAlignCancelButton, ManualMofReadyMoveSection, ManualMofRunSection, ManualMofInterlockState, ManualMofInterlockListButton, ManualMofRunButton, ManualMofStopButton, ManualMofShiftOffsetButton, ManualMofProgress, MofActionBlink, ManualControllerPanel, ManualControllerActions, ManualControllerStatusGrid, ManualMotionPanel, MotionAuxZeroAllButton, MotionHeadTable, RowBackground, MotionAuxZeroButton, ManualScanPanel, ManualScanActionPanel, ManualScanAutomationStatusPanel, ManualStageReviewPanel |
| 이벤트 개수 | 14 |
| Binding 표현 개수 | 231 |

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
| ManualMofProgress | L718–718 |
| MofActionBlink | L729–729 |
| ManualControllerPanel | L759–759 |
| ManualControllerActions | L766–766 |
| ManualControllerStatusGrid | L818–818 |
| ManualMotionPanel | L916–916 |
| MotionAuxZeroAllButton | L939–939 |
| MotionHeadTable | L945–945 |
| RowBackground | L953–953 |
| MotionAuxZeroButton | L980–980 |
| ManualScanPanel | L1063–1063 |
| ManualScanActionPanel | L1348–1348 |
| ManualScanAutomationStatusPanel | L1437–1437 |
| ManualStageReviewPanel | L1444–1444 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| Click | OpenShiftOffsetDialog | L699–699 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| IsVisibleChanged | MotionVisibilityChanged | L916–916 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenTextInput | L1010–1010 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenTextInput | L1024–1024 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | JogPressed | L1039–1039 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | JogReleased | L1039–1039 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | JogCaptureLost | L1039–1039 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | JogPressed | L1041–1041 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | JogReleased | L1041–1041 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | JogCaptureLost | L1041–1041 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Loaded | FitManualParameterRows | L1198–1198 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | FitManualParameterRows | L1199–1199 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| TargetUpdated | FitManualParameterRows | L1200–1200 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManualParameterInput | L1228–1228 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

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
| {Binding CanEditManualShiftOffset} | L702–702 |
| {Binding ShiftOffsetNextText} | L703–703 |
| {Binding IsManualShiftOffsetVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L704–704 |
| {Binding ShiftOffsetModeText, Mode=OneWay} | L707–707 |
| {Binding ShiftOffsetX, Mode=OneWay} | L710–710 |
| {Binding ShiftOffsetY, Mode=OneWay} | L712–712 |
| {Binding ShiftOffsetNextText} | L714–714 |
| {Binding CurrentScreen.Manual.MofRun} | L718–718 |
| {Binding Message} | L718–718 |
| {Binding Actions} | L719–719 |
| {Binding Background} | L723–723 |
| {Binding Detail} | L723–723 |
| {Binding IsRunning} | L727–727 |
| {Binding Title} | L740–740 |
| {Binding State} | L741–741 |
| {Binding CurrentScreen.Manual.IsManualPowerMeasureTab, Converter={StaticResource BooleanToVisibilityConverter}} | L755–755 |
| {Binding CurrentScreen.Manual.PowerMeasurePanel} | L756–756 |
| {Binding CurrentScreen.Manual.IsManualControllerTab, Converter={StaticResource BooleanToVisibilityConverter}} | L760–760 |
| {Binding CurrentScreen.Manual.HeadGroups} | L766–766 |
| {Binding Title} | L776–776 |
| {Binding DataContext.CurrentScreen.Manual.ResetAutomationControllerCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L788–788 |
| {Binding} | L789–789 |
| {Binding DataContext.CurrentScreen.Manual.HomeAutomationControllerAxesCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L793–793 |
| {Binding} | L794–794 |
| {Binding DataContext.CurrentScreen.Manual.DisableControllerMofCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L798–798 |
| {Binding} | L799–799 |
| {Binding DataContext.CurrentScreen.Manual.OpenHomeSpeedSettingsCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L802–802 |
| {Binding} | L803–803 |
| {Binding CurrentScreen.Manual.ManualControllerHeads.Count} | L814–814 |
| {Binding CurrentScreen.Manual.ManualControllerHeads} | L821–821 |
| {Binding HeadName} | L850–850 |
| {Binding Axes} | L862–862 |
| {Binding IsControlEnabled} | L869–869 |
| {Binding AxisReference} | L874–874 |
| {Binding Enable} | L875–875 |
| {Binding EnableBrush} | L875–875 |
| {Binding Home} | L876–876 |
| {Binding HomeBrush} | L876–876 |
| {Binding FaultBrush} | L877–877 |
| {Binding FaultDetail} | L877–877 |
| {Binding FaultState} | L880–880 |
| {Binding FaultState} | L881–881 |
| {Binding DataContext.CurrentScreen.Manual.ScannerAxisHomeCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L885–885 |
| {Binding} | L885–885 |
| {Binding DataContext.CurrentScreen.Manual.ScannerAxisEnableCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L886–886 |
| {Binding} | L886–886 |
| {Binding DataContext.CurrentScreen.Manual.ScannerAxisDisableCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L887–887 |
| {Binding} | L887–887 |
| {Binding CanClearFault} | L888–888 |
| {Binding DataContext.CurrentScreen.Manual.ScannerAxisClearFaultCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L888–888 |
| {Binding} | L888–888 |
| {Binding DioBackground} | L900–900 |
| {Binding DioState} | L901–901 |
| {Binding ReadDioCommand} | L903–903 |
| {Binding CanControlDio} | L903–903 |
| {Binding DioOnCommand} | L904–904 |
| {Binding CanControlDio} | L904–904 |
| {Binding DioOffCommand} | L905–905 |
| {Binding CanControlDio} | L905–905 |
| {Binding CurrentScreen.Manual.MotionPanel} | L916–916 |
| {Binding CurrentScreen.Manual.IsManualMotionTab, Converter={StaticResource BooleanToVisibilityConverter}} | L918–918 |
| {Binding CurrentScreen.Manual.MotionAuxZeroCommand} | L942–942 |
| {Binding CurrentScreen.Manual.ManualControllerHeads} | L945–945 |
| {Binding CurrentScreen.Manual.MotionPanel.SelectedHead, Mode=TwoWay} | L946–946 |
| {Binding HeadName} | L972–972 |
| {Binding XAxis.AxisReference, TargetNullValue=-, FallbackValue=-} | L973–973 |
| {Binding XAxis.Detail} | L973–973 |
| {Binding XCurrentPosition} | L974–974 |
| {Binding XAxis.Detail} | L974–974 |
| {Binding YAxis.AxisReference, TargetNullValue=-, FallbackValue=-} | L975–975 |
| {Binding YAxis.Detail} | L975–975 |
| {Binding YCurrentPosition} | L976–976 |
| {Binding YAxis.Detail} | L976–976 |
| {Binding ZAxis.AxisReference, TargetNullValue=-, FallbackValue=-} | L977–977 |
| {Binding ZAxis.Detail} | L977–977 |
| {Binding ZCurrentPosition} | L978–978 |
| {Binding ZAxis.Detail} | L978–978 |
| {Binding MotionAuxFeedback} | L979–979 |
| {Binding MotionAuxAxis} | L979–979 |
| {Binding} | L981–981 |
| {Binding DataContext.CurrentScreen.Manual.MotionAuxZeroCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L982–982 |
| {Binding CurrentScreen.Manual.ManualControllerHeads.Count} | L992–992 |
| {Binding CurrentScreen.Manual.MotionPanel} | L998–998 |
| {Binding Title} | L1000–1000 |
| {Binding Axes} | L1006–1006 |
| {Binding CanMove} | L1007–1007 |
| {Binding AxisName, StringFormat=ABS {0}} | L1009–1009 |
| {Binding AxisName} | L1009–1009 |
| {Binding Absolute, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1010–1010 |
| {Binding AbsoluteCommand} | L1011–1011 |
| {Binding Axes} | L1020–1020 |
| {Binding CanMove} | L1021–1021 |
| {Binding AxisName, StringFormat=REL {0}} | L1023–1023 |
| {Binding AxisName} | L1023–1023 |
| {Binding Relative, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1024–1024 |
| {Binding RelativeCommand} | L1025–1025 |
| {Binding Axes} | L1034–1034 |
| {Binding CanMove} | L1035–1035 |
| {Binding AxisName, StringFormat=JOG {0}} | L1037–1037 |
| {Binding AxisName} | L1037–1037 |
| {Binding CenterCommand} | L1048–1048 |
| {Binding RecipeCommand} | L1049–1049 |
| {Binding StopCommand} | L1050–1050 |
| {Binding CurrentScreen.Manual.IsManualScanTab, Converter={StaticResource BooleanToVisibilityConverter}} | L1058–1058 |
| {Binding CurrentScreen.Manual.SettingFiles} | L1098–1098 |
| {Binding DataContext.CurrentScreen.Manual.SelectSettingCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1101–1101 |
| {Binding Name} | L1102–1102 |
| {Binding IsSelected} | L1110–1110 |
| {Binding Name} | L1116–1116 |
| {Binding IsSelected} | L1120–1120 |
| {Binding CurrentScreen.Manual.PreviousSettingPageCommand} | L1144–1144 |
| {Binding CurrentScreen.Manual.SettingFilesPageText} | L1150–1150 |
| {Binding CurrentScreen.Manual.NextSettingPageCommand} | L1158–1158 |
| {Binding CurrentScreen.Manual.CreateCommand} | L1170–1170 |
| {Binding CurrentScreen.Manual.DeleteCommand} | L1175–1175 |
| {Binding CurrentScreen.Manual.RenameCommand} | L1180–1180 |
| {Binding CurrentScreen.Manual.SaveCommand} | L1185–1185 |
| {Binding CurrentScreen.Manual.SettingParameters, NotifyOnTargetUpdated=True} | L1197–1197 |
| {Binding Parameter} | L1214–1214 |
| {Binding Value} | L1227–1227 |
| {Binding UsesSelectionEditor} | L1240–1240 |
| {Binding ValueOptions} | L1247–1247 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1248–1248 |
| {Binding} | L1257–1257 |
| {Binding UsesSelectionEditor} | L1264–1264 |
| {Binding Unit} | L1275–1275 |
| {Binding CurrentScreen.Manual.ScanAssignments.Heads} | L1297–1297 |
| {Binding HeadName} | L1310–1310 |
| {Binding SettingNames} | L1316–1316 |
| {Binding SelectedSettingName, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1317–1317 |
| {Binding} | L1324–1324 |
| {Binding CurrentScreen.Manual.ScanAssignments.Heads.Count} | L1339–1339 |
| {Binding CurrentScreen.Manual.LaserOnCommand} | L1367–1367 |
| {Binding CurrentScreen.Manual.LaserOnCommand} | L1377–1377 |
| {Binding CurrentScreen.Manual.LaserOffCommand} | L1387–1387 |
| {Binding CurrentScreen.Manual.ShapeStartCommand} | L1408–1408 |
| {Binding CurrentScreen.Manual.ShapeStartCommand} | L1418–1418 |
| {Binding CurrentScreen.Manual.ShapeStopCommand} | L1428–1428 |
| {Binding CurrentScreen.Manual.AutomationControllerStatusItems} | L1439–1439 |
| {Binding CurrentScreen.Manual.IsManualStageReviewTab, Converter={StaticResource BooleanToVisibilityConverter}} | L1445–1445 |
| {Binding CurrentScreen.Manual.PowerMeasurePanel.StageMotion} | L1448–1448 |
| {Binding CurrentScreen.Manual.IsStageVisionWorkspace, Converter={StaticResource BooleanToVisibilityConverter}} | L1454–1454 |
| {Binding CurrentScreen.Manual.VisionProtocolEndpoint} | L1500–1500 |
| {Binding CurrentScreen.Manual.VisionProtocolRefreshCommand} | L1507–1507 |
| {Binding CurrentScreen.Manual.VisionProtocolStatus} | L1515–1515 |
| {Binding CurrentScreen.Manual.VisionProtocolKeepAlive} | L1526–1526 |
| {Binding CurrentScreen.Manual.VisionProtocolCommands} | L1550–1550 |
| {Binding CurrentScreen.Manual.SelectedVisionProtocolCommand, Mode=TwoWay} | L1551–1551 |
| {Binding CurrentScreen.Manual.VisionProtocolCommandDescription} | L1562–1562 |
| {Binding CurrentScreen.Manual.VisionProtocolIsFlyingReady, Converter={StaticResource BooleanToVisibilityConverter}} | L1570–1570 |
| {Binding CurrentScreen.Manual.VisionProtocolInspectionType, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1581–1581 |
| {Binding CurrentScreen.Manual.VisionProtocolUsesMarkRows, Converter={StaticResource BooleanToVisibilityConverter}} | L1595–1595 |
| {Binding CurrentScreen.Manual.VisionProtocolIsFlyingReady, Converter={StaticResource BooleanToVisibilityConverter}} | L1613–1613 |
| {Binding CurrentScreen.Manual.VisionProtocolMarkRowCountText} | L1614–1614 |
| {Binding CurrentScreen.Manual.VisionProtocolAddMarkCommand} | L1619–1619 |
| {Binding CurrentScreen.Manual.VisionProtocolRemoveMarkCommand} | L1626–1626 |
| {Binding CurrentScreen.Manual.VisionProtocolMarkRows} | L1655–1655 |
| {Binding CellNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1667–1667 |
| {Binding DoeNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1668–1668 |
| {Binding LineNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1669–1669 |
| {Binding IndexX, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1670–1670 |
| {Binding IndexY, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1671–1671 |
| {Binding HeadNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1672–1672 |
| {Binding CurrentScreen.Manual.VisionProtocolHasNoArguments, Converter={StaticResource BooleanToVisibilityConverter}} | L1691–1691 |
| {Binding CurrentScreen.Manual.VisionProtocolRequestPreview} | L1712–1712 |
| {Binding CurrentScreen.Manual.VisionProtocolRequestPreview} | L1718–1718 |
| {Binding CurrentScreen.Manual.VisionProtocolSendCommand} | L1722–1722 |
| {Binding CurrentScreen.Manual.VisionProtocolClearLogCommand} | L1740–1740 |
| {Binding CurrentScreen.Manual.VisionProtocolLogs} | L1751–1751 |
| {Binding} | L1761–1761 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
