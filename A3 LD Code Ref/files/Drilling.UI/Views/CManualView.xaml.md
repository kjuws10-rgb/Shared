# Drilling.UI/Views/CManualView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | 7266f07351ffd4b45d04cf47a7a7be3beef14674fdbbf15ebfa6c372b20b64ad |
| 파일 분류 | code |
| 원본 크기/행 | 138,571 bytes / 1,759 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/d7f25f5041f735cec52f.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CManualView.xaml.cs |
| 이름 있는 요소 | ToggleButton, Shell, Popup, ManualMofAutomationStatusPanel, ManualMofActionPanel, ManualMofActionBody, ManualMofAlignAvailableBox, ManualMofAlignCompleteBox, ManualMofAlignRequestBox, ManualMofAlignRequestButton, ManualMofAlignCancelButton, ManualMofReadyMoveSection, ManualMofRunSection, ManualMofInterlockState, ManualMofInterlockListButton, ManualMofRunButton, ManualMofStopButton, ManualMofShiftOffsetButton, ManualMofProgress, MofActionBlink, ManualControllerPanel, ManualControllerActions, ManualControllerStatusGrid, ManualMotionPanel, MotionHeadTable, RowBackground, ManualScanPanel, ManualScanActionPanel, ManualScanAutomationStatusPanel, ManualStageReviewPanel |
| 이벤트 개수 | 14 |
| Binding 표현 개수 | 226 |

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
| MotionHeadTable | L935–935 |
| RowBackground | L943–943 |
| ManualScanPanel | L1048–1048 |
| ManualScanActionPanel | L1333–1333 |
| ManualScanAutomationStatusPanel | L1422–1422 |
| ManualStageReviewPanel | L1429–1429 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| Click | OpenShiftOffsetDialog | L699–699 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| IsVisibleChanged | MotionVisibilityChanged | L916–916 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenTextInput | L995–995 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenTextInput | L1009–1009 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | JogPressed | L1024–1024 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | JogReleased | L1024–1024 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | JogCaptureLost | L1024–1024 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | JogPressed | L1026–1026 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | JogReleased | L1026–1026 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | JogCaptureLost | L1026–1026 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Loaded | FitManualParameterRows | L1183–1183 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | FitManualParameterRows | L1184–1184 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| TargetUpdated | FitManualParameterRows | L1185–1185 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManualParameterInput | L1213–1213 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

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
| {Binding CurrentScreen.Manual.ManualControllerHeads} | L935–935 |
| {Binding CurrentScreen.Manual.MotionPanel.SelectedHead, Mode=TwoWay} | L936–936 |
| {Binding HeadName} | L961–961 |
| {Binding XAxis.AxisReference, TargetNullValue=-, FallbackValue=-} | L962–962 |
| {Binding XAxis.Detail} | L962–962 |
| {Binding XCurrentPosition} | L963–963 |
| {Binding XAxis.Detail} | L963–963 |
| {Binding YAxis.AxisReference, TargetNullValue=-, FallbackValue=-} | L964–964 |
| {Binding YAxis.Detail} | L964–964 |
| {Binding YCurrentPosition} | L965–965 |
| {Binding YAxis.Detail} | L965–965 |
| {Binding ZAxis.AxisReference, TargetNullValue=-, FallbackValue=-} | L966–966 |
| {Binding ZAxis.Detail} | L966–966 |
| {Binding ZCurrentPosition} | L967–967 |
| {Binding ZAxis.Detail} | L967–967 |
| {Binding CurrentScreen.Manual.ManualControllerHeads.Count} | L977–977 |
| {Binding CurrentScreen.Manual.MotionPanel} | L983–983 |
| {Binding Title} | L985–985 |
| {Binding Axes} | L991–991 |
| {Binding CanMove} | L992–992 |
| {Binding AxisName, StringFormat=ABS {0}} | L994–994 |
| {Binding AxisName} | L994–994 |
| {Binding Absolute, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L995–995 |
| {Binding AbsoluteCommand} | L996–996 |
| {Binding Axes} | L1005–1005 |
| {Binding CanMove} | L1006–1006 |
| {Binding AxisName, StringFormat=REL {0}} | L1008–1008 |
| {Binding AxisName} | L1008–1008 |
| {Binding Relative, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1009–1009 |
| {Binding RelativeCommand} | L1010–1010 |
| {Binding Axes} | L1019–1019 |
| {Binding CanMove} | L1020–1020 |
| {Binding AxisName, StringFormat=JOG {0}} | L1022–1022 |
| {Binding AxisName} | L1022–1022 |
| {Binding CenterCommand} | L1033–1033 |
| {Binding RecipeCommand} | L1034–1034 |
| {Binding StopCommand} | L1035–1035 |
| {Binding CurrentScreen.Manual.IsManualScanTab, Converter={StaticResource BooleanToVisibilityConverter}} | L1043–1043 |
| {Binding CurrentScreen.Manual.SettingFiles} | L1083–1083 |
| {Binding DataContext.CurrentScreen.Manual.SelectSettingCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1086–1086 |
| {Binding Name} | L1087–1087 |
| {Binding IsSelected} | L1095–1095 |
| {Binding Name} | L1101–1101 |
| {Binding IsSelected} | L1105–1105 |
| {Binding CurrentScreen.Manual.PreviousSettingPageCommand} | L1129–1129 |
| {Binding CurrentScreen.Manual.SettingFilesPageText} | L1135–1135 |
| {Binding CurrentScreen.Manual.NextSettingPageCommand} | L1143–1143 |
| {Binding CurrentScreen.Manual.CreateCommand} | L1155–1155 |
| {Binding CurrentScreen.Manual.DeleteCommand} | L1160–1160 |
| {Binding CurrentScreen.Manual.RenameCommand} | L1165–1165 |
| {Binding CurrentScreen.Manual.SaveCommand} | L1170–1170 |
| {Binding CurrentScreen.Manual.SettingParameters, NotifyOnTargetUpdated=True} | L1182–1182 |
| {Binding Parameter} | L1199–1199 |
| {Binding Value} | L1212–1212 |
| {Binding UsesSelectionEditor} | L1225–1225 |
| {Binding ValueOptions} | L1232–1232 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1233–1233 |
| {Binding} | L1242–1242 |
| {Binding UsesSelectionEditor} | L1249–1249 |
| {Binding Unit} | L1260–1260 |
| {Binding CurrentScreen.Manual.ScanAssignments.Heads} | L1282–1282 |
| {Binding HeadName} | L1295–1295 |
| {Binding SettingNames} | L1301–1301 |
| {Binding SelectedSettingName, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1302–1302 |
| {Binding} | L1309–1309 |
| {Binding CurrentScreen.Manual.ScanAssignments.Heads.Count} | L1324–1324 |
| {Binding CurrentScreen.Manual.LaserOnCommand} | L1352–1352 |
| {Binding CurrentScreen.Manual.LaserOnCommand} | L1362–1362 |
| {Binding CurrentScreen.Manual.LaserOffCommand} | L1372–1372 |
| {Binding CurrentScreen.Manual.ShapeStartCommand} | L1393–1393 |
| {Binding CurrentScreen.Manual.ShapeStartCommand} | L1403–1403 |
| {Binding CurrentScreen.Manual.ShapeStopCommand} | L1413–1413 |
| {Binding CurrentScreen.Manual.AutomationControllerStatusItems} | L1424–1424 |
| {Binding CurrentScreen.Manual.IsManualStageReviewTab, Converter={StaticResource BooleanToVisibilityConverter}} | L1430–1430 |
| {Binding CurrentScreen.Manual.PowerMeasurePanel.StageMotion} | L1433–1433 |
| {Binding CurrentScreen.Manual.IsStageVisionWorkspace, Converter={StaticResource BooleanToVisibilityConverter}} | L1439–1439 |
| {Binding CurrentScreen.Manual.VisionProtocolEndpoint} | L1485–1485 |
| {Binding CurrentScreen.Manual.VisionProtocolRefreshCommand} | L1492–1492 |
| {Binding CurrentScreen.Manual.VisionProtocolStatus} | L1500–1500 |
| {Binding CurrentScreen.Manual.VisionProtocolKeepAlive} | L1511–1511 |
| {Binding CurrentScreen.Manual.VisionProtocolCommands} | L1535–1535 |
| {Binding CurrentScreen.Manual.SelectedVisionProtocolCommand, Mode=TwoWay} | L1536–1536 |
| {Binding CurrentScreen.Manual.VisionProtocolCommandDescription} | L1547–1547 |
| {Binding CurrentScreen.Manual.VisionProtocolIsFlyingReady, Converter={StaticResource BooleanToVisibilityConverter}} | L1555–1555 |
| {Binding CurrentScreen.Manual.VisionProtocolInspectionType, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1566–1566 |
| {Binding CurrentScreen.Manual.VisionProtocolUsesMarkRows, Converter={StaticResource BooleanToVisibilityConverter}} | L1580–1580 |
| {Binding CurrentScreen.Manual.VisionProtocolIsFlyingReady, Converter={StaticResource BooleanToVisibilityConverter}} | L1598–1598 |
| {Binding CurrentScreen.Manual.VisionProtocolMarkRowCountText} | L1599–1599 |
| {Binding CurrentScreen.Manual.VisionProtocolAddMarkCommand} | L1604–1604 |
| {Binding CurrentScreen.Manual.VisionProtocolRemoveMarkCommand} | L1611–1611 |
| {Binding CurrentScreen.Manual.VisionProtocolMarkRows} | L1640–1640 |
| {Binding CellNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1652–1652 |
| {Binding DoeNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1653–1653 |
| {Binding LineNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1654–1654 |
| {Binding IndexX, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1655–1655 |
| {Binding IndexY, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1656–1656 |
| {Binding HeadNo, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1657–1657 |
| {Binding CurrentScreen.Manual.VisionProtocolHasNoArguments, Converter={StaticResource BooleanToVisibilityConverter}} | L1676–1676 |
| {Binding CurrentScreen.Manual.VisionProtocolRequestPreview} | L1697–1697 |
| {Binding CurrentScreen.Manual.VisionProtocolRequestPreview} | L1703–1703 |
| {Binding CurrentScreen.Manual.VisionProtocolSendCommand} | L1707–1707 |
| {Binding CurrentScreen.Manual.VisionProtocolClearLogCommand} | L1725–1725 |
| {Binding CurrentScreen.Manual.VisionProtocolLogs} | L1736–1736 |
| {Binding} | L1746–1746 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
