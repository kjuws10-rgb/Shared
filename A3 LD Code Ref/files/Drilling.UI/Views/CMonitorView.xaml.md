# Drilling.UI/Views/CMonitorView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | b635bb6a97f1f0f3afaf5518ff86bb23ec3d562a997ec640ddc940f921011d0c |
| 파일 분류 | code |
| 원본 크기/행 | 287,249 bytes / 3,916 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CMonitorView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/18b5ab2347b6a1fe7896.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CMonitorView.xaml.cs |
| 이름 있는 요소 | TabBorder, InputBorder, ItemBorder, ToggleButton, Shell, SelectedText, PART_Popup, XpsOperationScrollViewer, MelsecReadGrid, MelsecWriteGrid, CoordinatePositionValuesToggle, ToggleBorder, CoordinateGlassPreviewViewport, CoordinateGlassPreviewHoverTip, CoordinateGlassPreviewHoverTipTranslateTransform, CoordinateGlassPreviewHoverTipText, CoordinateShotCoordinateGrid |
| 이벤트 개수 | 49 |
| Binding 표현 개수 | 430 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| TabBorder | L56–56 |
| InputBorder | L131–131 |
| ItemBorder | L160–160 |
| ToggleButton | L172–172 |
| Shell | L172–172 |
| SelectedText | L172–172 |
| PART_Popup | L172–172 |
| XpsOperationScrollViewer | L482–482 |
| MelsecReadGrid | L2971–2971 |
| MelsecWriteGrid | L3040–3040 |
| CoordinatePositionValuesToggle | L3270–3270 |
| ToggleBorder | L3291–3291 |
| CoordinateGlassPreviewViewport | L3359–3359 |
| CoordinateGlassPreviewHoverTip | L3419–3419 |
| CoordinateGlassPreviewHoverTipTranslateTransform | L3431–3431 |
| CoordinateGlassPreviewHoverTipText | L3433–3433 |
| CoordinateShotCoordinateGrid | L3778–3778 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| Loaded | MonitorViewLoaded | L10–10 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Unloaded | MonitorViewUnloaded | L11–11 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L553–553 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L573–573 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L593–593 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L665–665 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L685–685 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L705–705 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L765–765 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L785–785 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | StartXpsJogNegative | L800–800 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | StopXpsJog | L801–801 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | StopXpsJogOnMouseLeave | L802–802 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | StopXpsJogOnLostMouseCapture | L803–803 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostKeyboardFocus | StopXpsJogOnLostKeyboardFocus | L804–804 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | StartXpsJogPositive | L810–810 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | StopXpsJog | L811–811 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | StopXpsJogOnMouseLeave | L812–812 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | StopXpsJogOnLostMouseCapture | L813–813 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostKeyboardFocus | StopXpsJogOnLostKeyboardFocus | L814–814 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | XpsMultiMoveGrid_PreviewMouseWheel | L842–842 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenXpsMultiMoveTargetInput | L881–881 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L907–907 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L928–928 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenLaserSettingInput | L1172–1172 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseDown | PowerMeterSettingSelection_PreviewMouseDown | L1400–1400 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewKeyDown | PowerMeterSettingSelection_PreviewKeyDown | L1401–1401 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | PowerMeterSettingSelection_PreviewMouseWheel | L1402–1402 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| DropDownOpened | PowerMeterSettingSelection_DropDownOpened | L1403–1403 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| ScrollChanged | AttenuatorScrollViewer_ScrollChanged | L1863–1863 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | OuterScrollViewer_PreviewMouseWheel | L1864–1864 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenAttenuatorPositionInput | L2187–2187 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | OuterScrollViewer_PreviewMouseWheel | L2354–2354 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetTableInput | L2475–2475 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetTableInput | L2479–2479 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetTableInput | L2483–2483 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetPositionInput | L2608–2608 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetPositionInput | L2642–2642 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MelsecGrid_SizeChanged | L2980–2980 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MelsecGrid_SizeChanged | L3049–3049 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMelsecWriteInput | L3080–3080 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseDown | MelsecWriteSelectionPreviewInput | L3096–3096 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | MelsecWriteSelectionPreviewInput | L3097–3097 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewKeyDown | MelsecWriteSelectionPreviewInput | L3098–3098 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewTextInput | MelsecWriteSelectionPreviewInput | L3099–3099 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseMove | CoordinateCellPreviewLabel_MouseMove | L3380–3380 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | CoordinateCellPreviewLabel_MouseLeave | L3381–3381 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeftButtonDown | CoordinateShotMap_MouseLeftButtonDown | L3521–3521 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | CoordinateShotCoordinateGrid_SelectionChanged | L3781–3781 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding PlacementTarget.DataContext.Description, RelativeSource={RelativeSource AncestorType=ToolTip}} | L18–18 |
| {Binding Description} | L25–25 |
| {Binding IsDropDownOpen, Mode=TwoWay, RelativeSource={RelativeSource TemplatedParent}} | L172–172 |
| {Binding SelectionBoxItem, RelativeSource={RelativeSource AncestorType=ComboBox}} | L172–172 |
| {Binding ActualWidth, ElementName=ToggleButton} | L172–172 |
| {Binding CurrentScreen.IsMonitorLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L287–287 |
| {Binding CurrentScreen.Monitor.Tabs} | L295–295 |
| {Binding Name} | L304–304 |
| {Binding DataContext.CurrentScreen.Monitor.SelectTabCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L305–305 |
| {Binding Name} | L306–306 |
| {Binding IsSelected} | L310–310 |
| {Binding CurrentScreen.Monitor.IsMotor, Converter={StaticResource BooleanToVisibilityConverter}} | L324–324 |
| {Binding CurrentScreen.Monitor.AxisRows} | L339–339 |
| {Binding CurrentScreen.Monitor.SelectedAxisRow, Mode=TwoWay} | L340–340 |
| {Binding IsSelected} | L352–352 |
| {Binding Axis} | L360–360 |
| {Binding Name} | L361–361 |
| {Binding CurrentPosition} | L362–362 |
| {Binding FeedbackVelocity} | L363–363 |
| {Binding FeedbackAcceleration} | L364–364 |
| {Binding Servo} | L365–365 |
| {Binding ServoBrush} | L368–368 |
| {Binding HomeBrush} | L383–383 |
| {Binding Home} | L384–384 |
| {Binding LimitPlusBrush} | L402–402 |
| {Binding LimitMinusBrush} | L415–415 |
| {Binding AlarmBrush} | L428–428 |
| {Binding CurrentScreen.Monitor.SelectedAxisRow.Name, StringFormat=XPS Axis Operation  (Selected Axis : {0})} | L445–445 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L451–451 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L458–458 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L466–466 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L473–473 |
| {Binding RelativeSource={RelativeSource AncestorType=ScrollViewer}, Path=ViewportHeight} | L487–487 |
| {Binding CurrentScreen.Monitor.SelectedAxisRow.CurrentPosition} | L530–530 |
| {Binding CurrentScreen.Monitor.OperationFields[0].Value} | L551–551 |
| {Binding CurrentScreen.Monitor.OperationFields[0]} | L552–552 |
| {Binding CurrentScreen.Monitor.OperationFields[0].Unit} | L556–556 |
| {Binding CurrentScreen.Monitor.OperationFields[1].Value} | L571–571 |
| {Binding CurrentScreen.Monitor.OperationFields[1]} | L572–572 |
| {Binding CurrentScreen.Monitor.OperationFields[1].Unit} | L576–576 |
| {Binding CurrentScreen.Monitor.OperationFields[2].Value} | L591–591 |
| {Binding CurrentScreen.Monitor.OperationFields[2]} | L592–592 |
| {Binding CurrentScreen.Monitor.OperationFields[2].Unit} | L596–596 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L603–603 |
| {Binding CurrentScreen.Monitor.SelectedAxisRow.CurrentPosition} | L642–642 |
| {Binding CurrentScreen.Monitor.OperationFields[3].Value} | L663–663 |
| {Binding CurrentScreen.Monitor.OperationFields[3]} | L664–664 |
| {Binding CurrentScreen.Monitor.OperationFields[3].Unit} | L668–668 |
| {Binding CurrentScreen.Monitor.OperationFields[4].Value} | L683–683 |
| {Binding CurrentScreen.Monitor.OperationFields[4]} | L684–684 |
| {Binding CurrentScreen.Monitor.OperationFields[4].Unit} | L688–688 |
| {Binding CurrentScreen.Monitor.OperationFields[5].Value} | L703–703 |
| {Binding CurrentScreen.Monitor.OperationFields[5]} | L704–704 |
| {Binding CurrentScreen.Monitor.OperationFields[5].Unit} | L708–708 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L715–715 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L728–728 |
| {Binding CurrentScreen.Monitor.OperationFields[6].Value} | L763–763 |
| {Binding CurrentScreen.Monitor.OperationFields[6]} | L764–764 |
| {Binding CurrentScreen.Monitor.OperationFields[6].Unit} | L768–768 |
| {Binding CurrentScreen.Monitor.OperationFields[7].Value} | L783–783 |
| {Binding CurrentScreen.Monitor.OperationFields[7]} | L784–784 |
| {Binding CurrentScreen.Monitor.OperationFields[7].Unit} | L788–788 |
| {Binding CurrentScreen.Monitor.MultiMoveAxisRows} | L841–841 |
| {Binding IsSelected, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L856–856 |
| {Binding Axis} | L862–862 |
| {Binding Name} | L863–863 |
| {Binding CurrentPosition} | L864–864 |
| {Binding TargetPosition} | L875–875 |
| {Binding} | L876–876 |
| {Binding CurrentScreen.Monitor.OperationFields[8].Value} | L905–905 |
| {Binding CurrentScreen.Monitor.OperationFields[8]} | L906–906 |
| {Binding CurrentScreen.Monitor.OperationFields[8].Unit} | L910–910 |
| {Binding CurrentScreen.Monitor.OperationFields[9].Value} | L926–926 |
| {Binding CurrentScreen.Monitor.OperationFields[9]} | L927–927 |
| {Binding CurrentScreen.Monitor.OperationFields[9].Unit} | L931–931 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L940–940 |
| {Binding CurrentScreen.Monitor.IsLaser, Converter={StaticResource BooleanToVisibilityConverter}} | L957–957 |
| {Binding CurrentScreen.Monitor.HeadDeviceSelectorTitle} | L975–975 |
| {Binding CurrentScreen.Monitor.SelectedHeadDeviceName} | L982–982 |
| {Binding CurrentScreen.Monitor.HeadSelectRows} | L991–991 |
| {Binding DataContext.CurrentScreen.Monitor.SelectHeadDeviceCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1000–1000 |
| {Binding} | L1001–1001 |
| {Binding BackgroundBrush} | L1002–1002 |
| {Binding BorderBrush} | L1003–1003 |
| {Binding BorderThicknessValue} | L1004–1004 |
| {Binding ButtonOpacity} | L1008–1008 |
| {Binding HeadName} | L1031–1031 |
| {Binding TextBrush} | L1032–1032 |
| {Binding StateIndicatorBrush} | L1038–1038 |
| {Binding State} | L1042–1042 |
| {Binding StateTextBrush} | L1043–1043 |
| {Binding StateIndicatorBrush} | L1051–1051 |
| {Binding CurrentScreen.Monitor.OperationButtons} | L1075–1075 |
| {Binding BackgroundBrush} | L1084–1084 |
| {Binding BorderBrush} | L1085–1085 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1086–1086 |
| {Binding} | L1087–1087 |
| {Binding Label} | L1093–1093 |
| {Binding CurrentScreen.Monitor.LaserControlRows} | L1130–1130 |
| {Binding CurrentLabel} | L1152–1152 |
| {Binding CurrentValue} | L1156–1156 |
| {Binding CurrentValueBrush} | L1157–1157 |
| {Binding CurrentUnit} | L1160–1160 |
| {Binding Setting.Value} | L1171–1171 |
| {Binding CanCommand} | L1177–1177 |
| {Binding CanCommand} | L1192–1192 |
| {Binding SetUnit} | L1204–1204 |
| {Binding BackgroundBrush} | L1211–1211 |
| {Binding BorderBrush} | L1212–1212 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1213–1213 |
| {Binding CommandLabel} | L1214–1214 |
| {Binding CanCommand} | L1215–1215 |
| {Binding CommandOpacity} | L1216–1216 |
| {Binding CommandLabel} | L1219–1219 |
| {Binding CurrentScreen.Monitor.OperationButtons} | L1252–1252 |
| {Binding BackgroundBrush} | L1261–1261 |
| {Binding BorderBrush} | L1262–1262 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1263–1263 |
| {Binding} | L1264–1264 |
| {Binding IconGeometry} | L1272–1272 |
| {Binding Label} | L1281–1281 |
| {Binding CurrentScreen.Monitor.ParameterRows} | L1318–1318 |
| {Binding Parameter} | L1339–1339 |
| {Binding Value} | L1343–1343 |
| {Binding ValueBrush} | L1344–1344 |
| {Binding Unit} | L1347–1347 |
| {Binding CurrentScreen.Monitor.PwmSettingRows[0]} | L1385–1385 |
| {Binding ValueOptions} | L1394–1394 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1395–1395 |
| {Binding CurrentScreen.Monitor.PwmDeviceRows} | L1407–1407 |
| {Binding Item} | L1421–1421 |
| {Binding Value} | L1422–1422 |
| {Binding ValueBrush} | L1425–1425 |
| {Binding Unit} | L1431–1431 |
| {Binding Command} | L1442–1442 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1445–1445 |
| {Binding} | L1446–1446 |
| {Binding CurrentScreen.Monitor.IsControlDevice, Converter={StaticResource BooleanToVisibilityConverter}} | L1463–1463 |
| {Binding CurrentScreen.Monitor.StatusPanelTitle} | L1473–1473 |
| {Binding CurrentScreen.Monitor.StatusRows} | L1476–1476 |
| {Binding Item} | L1483–1483 |
| {Binding Value} | L1484–1484 |
| {Binding ValueBrush} | L1487–1487 |
| {Binding StateBrush} | L1495–1495 |
| {Binding State} | L1500–1500 |
| {Binding Unit} | L1510–1510 |
| {Binding Description} | L1511–1511 |
| {Binding CurrentScreen.Monitor.OperationPanelTitle} | L1532–1532 |
| {Binding CurrentScreen.Monitor.OperationButtons} | L1537–1537 |
| {Binding BackgroundBrush} | L1546–1546 |
| {Binding BorderBrush} | L1547–1547 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1548–1548 |
| {Binding} | L1549–1549 |
| {Binding IconGeometry} | L1557–1557 |
| {Binding Label} | L1566–1566 |
| {Binding CurrentScreen.Monitor.OperationFields} | L1579–1579 |
| {Binding Parameter} | L1594–1594 |
| {Binding Value} | L1598–1598 |
| {Binding Unit} | L1605–1605 |
| {Binding CurrentScreen.Monitor.ParameterPanelTitle} | L1636–1636 |
| {Binding CurrentScreen.Monitor.ParameterRows} | L1639–1639 |
| {Binding Parameter} | L1646–1646 |
| {Binding Value} | L1647–1647 |
| {Binding ValueBrush} | L1650–1650 |
| {Binding Unit} | L1655–1655 |
| {Binding CurrentScreen.Monitor.TrendPanelTitle} | L1680–1680 |
| {Binding CurrentScreen.Monitor.SummaryItems} | L1721–1721 |
| {Binding Name} | L1731–1731 |
| {Binding Value} | L1737–1737 |
| {Binding ValueBrush} | L1738–1738 |
| {Binding Unit} | L1741–1741 |
| {Binding CurrentScreen.Monitor.IsAttenuator, Converter={StaticResource BooleanToVisibilityConverter}} | L1756–1756 |
| {Binding CurrentScreen.Monitor.HeadDeviceSelectorTitle} | L1773–1773 |
| {Binding CurrentScreen.Monitor.SelectedHeadDeviceName} | L1780–1780 |
| {Binding CurrentScreen.Monitor.HeadSelectRows} | L1789–1789 |
| {Binding DataContext.CurrentScreen.Monitor.SelectHeadDeviceCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1798–1798 |
| {Binding} | L1799–1799 |
| {Binding BackgroundBrush} | L1800–1800 |
| {Binding BorderBrush} | L1801–1801 |
| {Binding BorderThicknessValue} | L1802–1802 |
| {Binding HeadName} | L1828–1828 |
| {Binding TextBrush} | L1829–1829 |
| {Binding StateIndicatorBrush} | L1835–1835 |
| {Binding State} | L1839–1839 |
| {Binding StateTextBrush} | L1840–1840 |
| {Binding StateIndicatorBrush} | L1848–1848 |
| {Binding RelativeSource={RelativeSource AncestorType=ScrollViewer}, Path=ViewportHeight} | L1865–1865 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[0]} | L1899–1899 |
| {Binding Name} | L1905–1905 |
| {Binding Value} | L1912–1912 |
| {Binding ValueBrush} | L1913–1913 |
| {Binding Unit} | L1919–1919 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[1]} | L1940–1940 |
| {Binding Name} | L1946–1946 |
| {Binding Value} | L1952–1952 |
| {Binding ValueBrush} | L1953–1953 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[2]} | L1968–1968 |
| {Binding Name} | L1974–1974 |
| {Binding Value} | L1980–1980 |
| {Binding ValueBrush} | L1981–1981 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[3]} | L1996–1996 |
| {Binding Name} | L2002–2002 |
| {Binding Value} | L2008–2008 |
| {Binding ValueBrush} | L2009–2009 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2031–2031 |
| {Binding CurrentScreen.Monitor.AttenuatorSettingItems} | L2048–2048 |
| {Binding Name} | L2067–2067 |
| {Binding Value} | L2074–2074 |
| {Binding ValueBrush} | L2075–2075 |
| {Binding Unit} | L2081–2081 |
| {Binding CurrentScreen.Monitor.OperationPanelTitle} | L2104–2104 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2115–2115 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2129–2129 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2143–2143 |
| {Binding CurrentScreen.Monitor.OperationFields} | L2168–2168 |
| {Binding Parameter} | L2180–2180 |
| {Binding Value} | L2184–2184 |
| {Binding} | L2185–2185 |
| {Binding UsesSelectionEditor} | L2192–2192 |
| {Binding ValueOptions} | L2199–2199 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L2200–2200 |
| {Binding UsesSelectionEditor} | L2206–2206 |
| {Binding Unit} | L2215–2215 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L2220–2220 |
| {Binding CommandLabel} | L2221–2221 |
| {Binding HasCommand} | L2222–2222 |
| {Binding CommandLabel} | L2228–2228 |
| {Binding CurrentScreen.Monitor.IsBet, Converter={StaticResource BooleanToVisibilityConverter}} | L2247–2247 |
| {Binding CurrentScreen.Monitor.HeadDeviceSelectorTitle} | L2264–2264 |
| {Binding CurrentScreen.Monitor.SelectedHeadDeviceName} | L2271–2271 |
| {Binding CurrentScreen.Monitor.HeadSelectRows} | L2280–2280 |
| {Binding DataContext.CurrentScreen.Monitor.SelectHeadDeviceCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L2289–2289 |
| {Binding} | L2290–2290 |
| {Binding BackgroundBrush} | L2291–2291 |
| {Binding BorderBrush} | L2292–2292 |
| {Binding BorderThicknessValue} | L2293–2293 |
| {Binding HeadName} | L2319–2319 |
| {Binding TextBrush} | L2320–2320 |
| {Binding StateIndicatorBrush} | L2326–2326 |
| {Binding State} | L2330–2330 |
| {Binding StateTextBrush} | L2331–2331 |
| {Binding StateIndicatorBrush} | L2339–2339 |
| {Binding RelativeSource={RelativeSource AncestorType=ScrollViewer}, Path=ViewportHeight} | L2355–2355 |
| {Binding CurrentScreen.Monitor.SummaryItems} | L2376–2376 |
| {Binding Name} | L2396–2396 |
| {Binding Value} | L2405–2405 |
| {Binding ValueBrush} | L2406–2406 |
| {Binding Unit} | L2410–2410 |
| {Binding CurrentScreen.Monitor.ParameterPanelTitle} | L2427–2427 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2432–2432 |
| {Binding CurrentScreen.Monitor.BetTableRows} | L2446–2446 |
| {Binding RowBrush} | L2457–2457 |
| {Binding No} | L2465–2465 |
| {Binding RowBrush} | L2466–2466 |
| {Binding Description} | L2475–2475 |
| {Binding Div} | L2479–2479 |
| {Binding Mag} | L2483–2483 |
| {Binding State} | L2488–2488 |
| {Binding StateBrush} | L2489–2489 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L2500–2500 |
| {Binding} | L2501–2501 |
| {Binding CurrentScreen.Monitor.TrendPanelTitle} | L2525–2525 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2536–2536 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2550–2550 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2564–2564 |
| {Binding CurrentScreen.Monitor.OperationFields[0].Value} | L2605–2605 |
| {Binding CurrentScreen.Monitor.OperationFields[0]} | L2606–2606 |
| {Binding CurrentScreen.Monitor.OperationFields[0].Unit} | L2612–2612 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2618–2618 |
| {Binding CurrentScreen.Monitor.OperationFields[1].Value} | L2639–2639 |
| {Binding CurrentScreen.Monitor.OperationFields[1]} | L2640–2640 |
| {Binding CurrentScreen.Monitor.OperationFields[1].Unit} | L2646–2646 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2652–2652 |
| {Binding CurrentScreen.Monitor.IsProduct, Converter={StaticResource BooleanToVisibilityConverter}} | L2673–2673 |
| {Binding CurrentScreen.Monitor.CreateGlassCommand} | L2695–2695 |
| {Binding CurrentScreen.Monitor.DeleteGlassCommand} | L2700–2700 |
| {Binding CurrentScreen.Monitor.ProductGlassItems} | L2702–2702 |
| {Binding Name} | L2711–2711 |
| {Binding Value} | L2712–2712 |
| {Binding ValueBrush} | L2715–2715 |
| {Binding Value} | L2719–2719 |
| {Binding CurrentScreen.Monitor.ProductHistoryRows} | L2734–2734 |
| {Binding Time} | L2741–2741 |
| {Binding GlassId} | L2742–2742 |
| {Binding RecipeId} | L2743–2743 |
| {Binding Action} | L2744–2744 |
| {Binding Result} | L2745–2745 |
| {Binding ResultBrush} | L2748–2748 |
| {Binding Detail} | L2754–2754 |
| {Binding CurrentScreen.Monitor.ProductAlignItems} | L2771–2771 |
| {Binding Name} | L2775–2775 |
| {Binding Value} | L2776–2776 |
| {Binding ValueBrush} | L2779–2779 |
| {Binding Value} | L2782–2782 |
| {Binding CurrentScreen.Monitor.ProductDistortionItems} | L2793–2793 |
| {Binding Name} | L2797–2797 |
| {Binding Value} | L2798–2798 |
| {Binding ValueBrush} | L2801–2801 |
| {Binding Value} | L2804–2804 |
| {Binding CurrentScreen.Monitor.ProductProcessItems} | L2824–2824 |
| {Binding Name} | L2828–2828 |
| {Binding Value} | L2829–2829 |
| {Binding ValueBrush} | L2832–2832 |
| {Binding Value} | L2835–2835 |
| {Binding CurrentScreen.Monitor.ProductRecipeItems} | L2846–2846 |
| {Binding Name} | L2850–2850 |
| {Binding Value} | L2851–2851 |
| {Binding CurrentScreen.Monitor.ProductReviewItems} | L2868–2868 |
| {Binding Name} | L2872–2872 |
| {Binding Value} | L2873–2873 |
| {Binding ValueBrush} | L2876–2876 |
| {Binding Value} | L2879–2879 |
| {Binding CurrentScreen.Monitor.ProductReviewRows} | L2890–2890 |
| {Binding Shot} | L2893–2893 |
| {Binding CellNo} | L2894–2894 |
| {Binding BeamNo} | L2895–2895 |
| {Binding ErrorX} | L2896–2896 |
| {Binding ErrorY} | L2897–2897 |
| {Binding Judge} | L2898–2898 |
| {Binding JudgeBrush} | L2901–2901 |
| {Binding CurrentScreen.Monitor.IsMelsec, Converter={StaticResource BooleanToVisibilityConverter}} | L2915–2915 |
| {Binding CurrentScreen.Monitor.MelsecGroups} | L2944–2944 |
| {Binding CurrentScreen.Monitor.SelectedMelsecGroupOption, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L2947–2947 |
| {Binding CurrentScreen.Monitor.SelectMelsecGroupCommand} | L2954–2954 |
| {Binding CurrentScreen.Monitor.SelectedMelsecGroupOption} | L2955–2955 |
| {Binding CurrentScreen.Monitor.MelsecReadRows} | L2972–2972 |
| {Binding Id} | L2986–2986 |
| {Binding Group} | L2987–2987 |
| {Binding Address} | L2988–2988 |
| {Binding DataType} | L2989–2989 |
| {Binding ReadValue} | L2990–2990 |
| {Binding ValueBrush} | L2993–2993 |
| {Binding PollMs} | L2998–2998 |
| {Binding CurrentScreen.Monitor.MelsecWriteLockText} | L3015–3015 |
| {Binding CurrentScreen.Monitor.ToggleMelsecWriteLockCommand} | L3016–3016 |
| {Binding CurrentScreen.Monitor.IsMelsecWriteLockVisible} | L3028–3028 |
| {Binding CurrentScreen.Monitor.IsMelsecWriteUnlocked} | L3031–3031 |
| {Binding CurrentScreen.Monitor.MelsecWriteRows} | L3041–3041 |
| {Binding Id} | L3055–3055 |
| {Binding Group} | L3056–3056 |
| {Binding Address} | L3057–3057 |
| {Binding DataType} | L3058–3058 |
| {Binding ReadValue} | L3059–3059 |
| {Binding ValueBrush} | L3062–3062 |
| {Binding WriteValue} | L3078–3078 |
| {Binding CanWrite} | L3079–3079 |
| {Binding UsesWriteSelection} | L3088–3088 |
| {Binding WriteValueOptions} | L3093–3093 |
| {Binding WriteValue, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L3094–3094 |
| {Binding CanWrite} | L3095–3095 |
| {Binding UsesWriteSelection} | L3109–3109 |
| {Binding CanWrite} | L3127–3127 |
| {Binding DataContext.CurrentScreen.Monitor.WriteMelsecCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3130–3130 |
| {Binding} | L3131–3131 |
| {Binding} | L3152–3152 |
| {Binding CurrentScreen.Monitor.IsPicoMotor, Converter={StaticResource BooleanToVisibilityConverter}} | L3153–3153 |
| {Binding CurrentScreen.Monitor.IsLogViewer, Converter={StaticResource BooleanToVisibilityConverter}} | L3155–3155 |
| {Binding CurrentScreen.Monitor.LogViewer} | L3156–3156 |
| {Binding CurrentScreen.Monitor.IsCoordinateViewer, Converter={StaticResource BooleanToVisibilityConverter}} | L3158–3158 |
| {Binding CurrentScreen.Monitor.CoordinateBasisOptions} | L3180–3180 |
| {Binding BackgroundBrush} | L3191–3191 |
| {Binding BorderBrush} | L3192–3192 |
| {Binding TextBrush} | L3193–3193 |
| {Binding DataContext.CurrentScreen.Monitor.SelectCoordinateBasisCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3195–3195 |
| {Binding} | L3196–3196 |
| {Binding Name} | L3197–3197 |
| {Binding IsChecked, ElementName=CoordinatePositionValuesToggle} | L3222–3222 |
| {Binding CurrentScreen.Monitor.CoordinateValueRows} | L3234–3234 |
| {Binding Source} | L3242–3242 |
| {Binding Parameter} | L3243–3243 |
| {Binding Value} | L3244–3244 |
| {Binding Unit} | L3245–3245 |
| {Binding CurrentScreen.Monitor.CoordinateGlassPreviewSummary} | L3352–3352 |
| {Binding CurrentScreen.Monitor.CoordinateGlassPreviewImage} | L3362–3362 |
| {Binding CurrentScreen.Monitor.CoordinateCellPreviewLabels} | L3366–3366 |
| {Binding CellNo} | L3371–3371 |
| {Binding Width} | L3372–3372 |
| {Binding Height} | L3373–3373 |
| {Binding DataContext.CurrentScreen.Monitor.SelectCoordinateCellCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3374–3374 |
| {Binding CellNo} | L3375–3375 |
| {Binding IsSelected} | L3404–3404 |
| {Binding CurrentScreen.Monitor.CoordinateSelectedCellName} | L3463–3463 |
| {Binding CurrentScreen.Monitor.CoordinateShotMapSurfaceWidth} | L3517–3517 |
| {Binding CurrentScreen.Monitor.CoordinateShotMapSurfaceHeight} | L3518–3518 |
| {Binding CurrentScreen.Monitor.CoordinateShotMapImage} | L3522–3522 |
| {Binding CurrentScreen.Monitor.CoordinateHasShotMap} | L3539–3539 |
| {Binding CurrentScreen.Monitor.CoordinateCalculationSummary} | L3571–3571 |
| {Binding CurrentScreen.Monitor.CoordinateReviewSavedInfoText} | L3578–3578 |
| {Binding CurrentScreen.Monitor.CoordinateReviewSavedInfoToolTip} | L3579–3579 |
| {Binding CurrentScreen.Monitor.CoordinateCalculationRows} | L3591–3591 |
| {Binding Description} | L3602–3602 |
| {Binding IsResult} | L3604–3604 |
| {Binding IsSelected, Mode=OneWay} | L3616–3616 |
| {Binding DataContext.CurrentScreen.Monitor.ToggleCoordinateOffsetCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3620–3620 |
| {Binding} | L3621–3621 |
| {Binding IsSelectable} | L3626–3626 |
| {Binding Step} | L3636–3636 |
| {Binding X} | L3637–3637 |
| {Binding Y} | L3638–3638 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewMinimumText, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L3675–3675 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewMaximumText, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L3692–3692 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewGridText} | L3698–3698 |
| {Binding DataContext.CurrentScreen.Monitor.ApplyCoordinateOffsetPreviewRangeCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3711–3711 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewImage} | L3714–3714 |
| {Binding CurrentScreen.Monitor.CoordinateHasCalculationRows} | L3726–3726 |
| {Binding CurrentScreen.Monitor.CoordinateShotCoordinateSummary} | L3771–3771 |
| {Binding CurrentScreen.Monitor.CoordinateShotCoordinateRows} | L3779–3779 |
| {Binding CurrentScreen.Monitor.CoordinateSelectedShotCoordinateRow, Mode=OneWay} | L3780–3780 |
| {Binding Shot} | L3796–3796 |
| {Binding IsSelected} | L3798–3798 |
| {Binding Shot} | L3807–3807 |
| {Binding Head} | L3808–3808 |
| {Binding X} | L3809–3809 |
| {Binding Y} | L3810–3810 |
| {Binding State} | L3814–3814 |
| {Binding State} | L3822–3822 |
| {Binding State} | L3825–3825 |
| {Binding CurrentScreen.Monitor.CoordinateHasShotCoordinateRows} | L3843–3843 |
| {Binding CurrentScreen.Monitor.IsGenericDevice, Converter={StaticResource BooleanToVisibilityConverter}} | L3866–3866 |
| {Binding CurrentScreen.Monitor.StatusPanelTitle} | L3875–3875 |
| {Binding CurrentScreen.Monitor.StatusRows} | L3878–3878 |
| {Binding Item} | L3884–3884 |
| {Binding Value} | L3885–3885 |
| {Binding State} | L3886–3886 |
| {Binding Description} | L3887–3887 |
| {Binding CurrentScreen.Monitor.ParameterPanelTitle} | L3896–3896 |
| {Binding CurrentScreen.Monitor.ParameterRows} | L3899–3899 |
| {Binding Parameter} | L3905–3905 |
| {Binding Value} | L3906–3906 |
| {Binding Unit} | L3907–3907 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CMonitorView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
