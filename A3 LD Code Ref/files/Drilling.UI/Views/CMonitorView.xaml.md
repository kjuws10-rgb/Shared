# Drilling.UI/Views/CMonitorView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | a574a5e3b9da7fccc24719c939b787a49c27c2e82898a9206ffaeb8faae52823 |
| 파일 분류 | code |
| 원본 크기/행 | 288,166 bytes / 3,925 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CMonitorView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/18b5ab2347b6a1fe7896.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CMonitorView.xaml.cs |
| 이름 있는 요소 | TabBorder, InputBorder, ItemBorder, ToggleButton, Shell, SelectedText, PART_Popup, XpsOperationLockButton, XpsOperationScrollViewer, MelsecGroupPicker, MelsecReadGrid, MelsecWriteGrid, CoordinatePositionValuesToggle, ToggleBorder, CoordinateGlassPreviewViewport, CoordinateGlassPreviewHoverTip, CoordinateGlassPreviewHoverTipTranslateTransform, CoordinateGlassPreviewHoverTipText, CoordinateShotCoordinateGrid |
| 이벤트 개수 | 50 |
| Binding 표현 개수 | 432 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| TabBorder | L64–64 |
| InputBorder | L139–139 |
| ItemBorder | L168–168 |
| ToggleButton | L180–180 |
| Shell | L180–180 |
| SelectedText | L180–180 |
| PART_Popup | L180–180 |
| XpsOperationLockButton | L454–454 |
| XpsOperationScrollViewer | L500–500 |
| MelsecGroupPicker | L2952–2952 |
| MelsecReadGrid | L2980–2980 |
| MelsecWriteGrid | L3049–3049 |
| CoordinatePositionValuesToggle | L3279–3279 |
| ToggleBorder | L3300–3300 |
| CoordinateGlassPreviewViewport | L3368–3368 |
| CoordinateGlassPreviewHoverTip | L3428–3428 |
| CoordinateGlassPreviewHoverTipTranslateTransform | L3440–3440 |
| CoordinateGlassPreviewHoverTipText | L3442–3442 |
| CoordinateShotCoordinateGrid | L3787–3787 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| Loaded | MonitorViewLoaded | L10–10 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Unloaded | MonitorViewUnloaded | L11–11 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | XpsOperationLockClick | L455–455 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L572–572 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L592–592 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L612–612 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L684–684 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L704–704 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L724–724 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L774–774 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L794–794 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | StartXpsJogNegative | L809–809 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | StopXpsJog | L810–810 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | StopXpsJogOnMouseLeave | L811–811 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | StopXpsJogOnLostMouseCapture | L812–812 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostKeyboardFocus | StopXpsJogOnLostKeyboardFocus | L813–813 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | StartXpsJogPositive | L819–819 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | StopXpsJog | L820–820 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | StopXpsJogOnMouseLeave | L821–821 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | StopXpsJogOnLostMouseCapture | L822–822 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostKeyboardFocus | StopXpsJogOnLostKeyboardFocus | L823–823 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | XpsMultiMoveGrid_PreviewMouseWheel | L851–851 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenXpsMultiMoveTargetInput | L890–890 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L916–916 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMotorOperationInput | L937–937 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenLaserSettingInput | L1181–1181 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseDown | PowerMeterSettingSelection_PreviewMouseDown | L1409–1409 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewKeyDown | PowerMeterSettingSelection_PreviewKeyDown | L1410–1410 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | PowerMeterSettingSelection_PreviewMouseWheel | L1411–1411 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| DropDownOpened | PowerMeterSettingSelection_DropDownOpened | L1412–1412 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| ScrollChanged | AttenuatorScrollViewer_ScrollChanged | L1872–1872 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | OuterScrollViewer_PreviewMouseWheel | L1873–1873 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenAttenuatorPositionInput | L2196–2196 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | OuterScrollViewer_PreviewMouseWheel | L2363–2363 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetTableInput | L2484–2484 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetTableInput | L2488–2488 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetTableInput | L2492–2492 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetPositionInput | L2617–2617 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetPositionInput | L2651–2651 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MelsecGrid_SizeChanged | L2989–2989 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MelsecGrid_SizeChanged | L3058–3058 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMelsecWriteInput | L3089–3089 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseDown | MelsecWriteSelectionPreviewInput | L3105–3105 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | MelsecWriteSelectionPreviewInput | L3106–3106 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewKeyDown | MelsecWriteSelectionPreviewInput | L3107–3107 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewTextInput | MelsecWriteSelectionPreviewInput | L3108–3108 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseMove | CoordinateCellPreviewLabel_MouseMove | L3389–3389 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | CoordinateCellPreviewLabel_MouseLeave | L3390–3390 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeftButtonDown | CoordinateShotMap_MouseLeftButtonDown | L3530–3530 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | CoordinateShotCoordinateGrid_SelectionChanged | L3790–3790 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding CurrentScreen.Monitor.IsXpsOperationUnlocked, FallbackValue=False} | L15–15 |
| {Binding PlacementTarget.DataContext.Description, RelativeSource={RelativeSource AncestorType=ToolTip}} | L26–26 |
| {Binding Description} | L33–33 |
| {Binding IsDropDownOpen, Mode=TwoWay, RelativeSource={RelativeSource TemplatedParent}} | L180–180 |
| {Binding SelectionBoxItem, RelativeSource={RelativeSource AncestorType=ComboBox}} | L180–180 |
| {Binding ActualWidth, ElementName=ToggleButton} | L180–180 |
| {Binding CurrentScreen.IsMonitorLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L295–295 |
| {Binding CurrentScreen.Monitor.Tabs} | L303–303 |
| {Binding Name} | L312–312 |
| {Binding DataContext.CurrentScreen.Monitor.SelectTabCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L313–313 |
| {Binding Name} | L314–314 |
| {Binding IsSelected} | L318–318 |
| {Binding CurrentScreen.Monitor.IsMotor, Converter={StaticResource BooleanToVisibilityConverter}} | L332–332 |
| {Binding CurrentScreen.Monitor.AxisRows} | L347–347 |
| {Binding CurrentScreen.Monitor.SelectedAxisRow, Mode=TwoWay} | L348–348 |
| {Binding IsSelected} | L360–360 |
| {Binding Axis} | L368–368 |
| {Binding Name} | L369–369 |
| {Binding CurrentPosition} | L370–370 |
| {Binding FeedbackVelocity} | L371–371 |
| {Binding FeedbackAcceleration} | L372–372 |
| {Binding Servo} | L373–373 |
| {Binding ServoBrush} | L376–376 |
| {Binding HomeBrush} | L391–391 |
| {Binding Home} | L392–392 |
| {Binding LimitPlusBrush} | L410–410 |
| {Binding LimitMinusBrush} | L423–423 |
| {Binding AlarmBrush} | L436–436 |
| {Binding CurrentScreen.Monitor.TiltLockText} | L455–455 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L459–459 |
| {Binding CurrentScreen.Monitor.SelectedAxisRow.Name, StringFormat=XPS Axis · {0}} | L462–462 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L469–469 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L476–476 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L484–484 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L491–491 |
| {Binding RelativeSource={RelativeSource AncestorType=ScrollViewer}, Path=ViewportHeight} | L506–506 |
| {Binding CurrentScreen.Monitor.SelectedAxisRow.CurrentPosition} | L549–549 |
| {Binding CurrentScreen.Monitor.OperationFields[0].Value} | L570–570 |
| {Binding CurrentScreen.Monitor.OperationFields[0]} | L571–571 |
| {Binding CurrentScreen.Monitor.OperationFields[0].Unit} | L575–575 |
| {Binding CurrentScreen.Monitor.OperationFields[1].Value} | L590–590 |
| {Binding CurrentScreen.Monitor.OperationFields[1]} | L591–591 |
| {Binding CurrentScreen.Monitor.OperationFields[1].Unit} | L595–595 |
| {Binding CurrentScreen.Monitor.OperationFields[2].Value} | L610–610 |
| {Binding CurrentScreen.Monitor.OperationFields[2]} | L611–611 |
| {Binding CurrentScreen.Monitor.OperationFields[2].Unit} | L615–615 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L622–622 |
| {Binding CurrentScreen.Monitor.SelectedAxisRow.CurrentPosition} | L661–661 |
| {Binding CurrentScreen.Monitor.OperationFields[3].Value} | L682–682 |
| {Binding CurrentScreen.Monitor.OperationFields[3]} | L683–683 |
| {Binding CurrentScreen.Monitor.OperationFields[3].Unit} | L687–687 |
| {Binding CurrentScreen.Monitor.OperationFields[4].Value} | L702–702 |
| {Binding CurrentScreen.Monitor.OperationFields[4]} | L703–703 |
| {Binding CurrentScreen.Monitor.OperationFields[4].Unit} | L707–707 |
| {Binding CurrentScreen.Monitor.OperationFields[5].Value} | L722–722 |
| {Binding CurrentScreen.Monitor.OperationFields[5]} | L723–723 |
| {Binding CurrentScreen.Monitor.OperationFields[5].Unit} | L727–727 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L734–734 |
| {Binding CurrentScreen.Monitor.OperationFields[6].Value} | L772–772 |
| {Binding CurrentScreen.Monitor.OperationFields[6]} | L773–773 |
| {Binding CurrentScreen.Monitor.OperationFields[6].Unit} | L777–777 |
| {Binding CurrentScreen.Monitor.OperationFields[7].Value} | L792–792 |
| {Binding CurrentScreen.Monitor.OperationFields[7]} | L793–793 |
| {Binding CurrentScreen.Monitor.OperationFields[7].Unit} | L797–797 |
| {Binding CurrentScreen.Monitor.MultiMoveAxisRows} | L850–850 |
| {Binding IsSelected, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L865–865 |
| {Binding Axis} | L871–871 |
| {Binding Name} | L872–872 |
| {Binding CurrentPosition} | L873–873 |
| {Binding TargetPosition} | L884–884 |
| {Binding} | L885–885 |
| {Binding CurrentScreen.Monitor.OperationFields[8].Value} | L914–914 |
| {Binding CurrentScreen.Monitor.OperationFields[8]} | L915–915 |
| {Binding CurrentScreen.Monitor.OperationFields[8].Unit} | L919–919 |
| {Binding CurrentScreen.Monitor.OperationFields[9].Value} | L935–935 |
| {Binding CurrentScreen.Monitor.OperationFields[9]} | L936–936 |
| {Binding CurrentScreen.Monitor.OperationFields[9].Unit} | L940–940 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L949–949 |
| {Binding CurrentScreen.Monitor.IsLaser, Converter={StaticResource BooleanToVisibilityConverter}} | L966–966 |
| {Binding CurrentScreen.Monitor.HeadDeviceSelectorTitle} | L984–984 |
| {Binding CurrentScreen.Monitor.SelectedHeadDeviceName} | L991–991 |
| {Binding CurrentScreen.Monitor.HeadSelectRows} | L1000–1000 |
| {Binding DataContext.CurrentScreen.Monitor.SelectHeadDeviceCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1009–1009 |
| {Binding} | L1010–1010 |
| {Binding BackgroundBrush} | L1011–1011 |
| {Binding BorderBrush} | L1012–1012 |
| {Binding BorderThicknessValue} | L1013–1013 |
| {Binding ButtonOpacity} | L1017–1017 |
| {Binding HeadName} | L1040–1040 |
| {Binding TextBrush} | L1041–1041 |
| {Binding StateIndicatorBrush} | L1047–1047 |
| {Binding State} | L1051–1051 |
| {Binding StateTextBrush} | L1052–1052 |
| {Binding StateIndicatorBrush} | L1060–1060 |
| {Binding CurrentScreen.Monitor.OperationButtons} | L1084–1084 |
| {Binding BackgroundBrush} | L1093–1093 |
| {Binding BorderBrush} | L1094–1094 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1095–1095 |
| {Binding} | L1096–1096 |
| {Binding Label} | L1102–1102 |
| {Binding CurrentScreen.Monitor.LaserControlRows} | L1139–1139 |
| {Binding CurrentLabel} | L1161–1161 |
| {Binding CurrentValue} | L1165–1165 |
| {Binding CurrentValueBrush} | L1166–1166 |
| {Binding CurrentUnit} | L1169–1169 |
| {Binding Setting.Value} | L1180–1180 |
| {Binding CanCommand} | L1186–1186 |
| {Binding CanCommand} | L1201–1201 |
| {Binding SetUnit} | L1213–1213 |
| {Binding BackgroundBrush} | L1220–1220 |
| {Binding BorderBrush} | L1221–1221 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1222–1222 |
| {Binding CommandLabel} | L1223–1223 |
| {Binding CanCommand} | L1224–1224 |
| {Binding CommandOpacity} | L1225–1225 |
| {Binding CommandLabel} | L1228–1228 |
| {Binding CurrentScreen.Monitor.OperationButtons} | L1261–1261 |
| {Binding BackgroundBrush} | L1270–1270 |
| {Binding BorderBrush} | L1271–1271 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1272–1272 |
| {Binding} | L1273–1273 |
| {Binding IconGeometry} | L1281–1281 |
| {Binding Label} | L1290–1290 |
| {Binding CurrentScreen.Monitor.ParameterRows} | L1327–1327 |
| {Binding Parameter} | L1348–1348 |
| {Binding Value} | L1352–1352 |
| {Binding ValueBrush} | L1353–1353 |
| {Binding Unit} | L1356–1356 |
| {Binding CurrentScreen.Monitor.PwmSettingRows[0]} | L1394–1394 |
| {Binding ValueOptions} | L1403–1403 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1404–1404 |
| {Binding CurrentScreen.Monitor.PwmDeviceRows} | L1416–1416 |
| {Binding Item} | L1430–1430 |
| {Binding Value} | L1431–1431 |
| {Binding ValueBrush} | L1434–1434 |
| {Binding Unit} | L1440–1440 |
| {Binding Command} | L1451–1451 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1454–1454 |
| {Binding} | L1455–1455 |
| {Binding CurrentScreen.Monitor.IsControlDevice, Converter={StaticResource BooleanToVisibilityConverter}} | L1472–1472 |
| {Binding CurrentScreen.Monitor.StatusPanelTitle} | L1482–1482 |
| {Binding CurrentScreen.Monitor.StatusRows} | L1485–1485 |
| {Binding Item} | L1492–1492 |
| {Binding Value} | L1493–1493 |
| {Binding ValueBrush} | L1496–1496 |
| {Binding StateBrush} | L1504–1504 |
| {Binding State} | L1509–1509 |
| {Binding Unit} | L1519–1519 |
| {Binding Description} | L1520–1520 |
| {Binding CurrentScreen.Monitor.OperationPanelTitle} | L1541–1541 |
| {Binding CurrentScreen.Monitor.OperationButtons} | L1546–1546 |
| {Binding BackgroundBrush} | L1555–1555 |
| {Binding BorderBrush} | L1556–1556 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1557–1557 |
| {Binding} | L1558–1558 |
| {Binding IconGeometry} | L1566–1566 |
| {Binding Label} | L1575–1575 |
| {Binding CurrentScreen.Monitor.OperationFields} | L1588–1588 |
| {Binding Parameter} | L1603–1603 |
| {Binding Value} | L1607–1607 |
| {Binding Unit} | L1614–1614 |
| {Binding CurrentScreen.Monitor.ParameterPanelTitle} | L1645–1645 |
| {Binding CurrentScreen.Monitor.ParameterRows} | L1648–1648 |
| {Binding Parameter} | L1655–1655 |
| {Binding Value} | L1656–1656 |
| {Binding ValueBrush} | L1659–1659 |
| {Binding Unit} | L1664–1664 |
| {Binding CurrentScreen.Monitor.TrendPanelTitle} | L1689–1689 |
| {Binding CurrentScreen.Monitor.SummaryItems} | L1730–1730 |
| {Binding Name} | L1740–1740 |
| {Binding Value} | L1746–1746 |
| {Binding ValueBrush} | L1747–1747 |
| {Binding Unit} | L1750–1750 |
| {Binding CurrentScreen.Monitor.IsAttenuator, Converter={StaticResource BooleanToVisibilityConverter}} | L1765–1765 |
| {Binding CurrentScreen.Monitor.HeadDeviceSelectorTitle} | L1782–1782 |
| {Binding CurrentScreen.Monitor.SelectedHeadDeviceName} | L1789–1789 |
| {Binding CurrentScreen.Monitor.HeadSelectRows} | L1798–1798 |
| {Binding DataContext.CurrentScreen.Monitor.SelectHeadDeviceCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1807–1807 |
| {Binding} | L1808–1808 |
| {Binding BackgroundBrush} | L1809–1809 |
| {Binding BorderBrush} | L1810–1810 |
| {Binding BorderThicknessValue} | L1811–1811 |
| {Binding HeadName} | L1837–1837 |
| {Binding TextBrush} | L1838–1838 |
| {Binding StateIndicatorBrush} | L1844–1844 |
| {Binding State} | L1848–1848 |
| {Binding StateTextBrush} | L1849–1849 |
| {Binding StateIndicatorBrush} | L1857–1857 |
| {Binding RelativeSource={RelativeSource AncestorType=ScrollViewer}, Path=ViewportHeight} | L1874–1874 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[0]} | L1908–1908 |
| {Binding Name} | L1914–1914 |
| {Binding Value} | L1921–1921 |
| {Binding ValueBrush} | L1922–1922 |
| {Binding Unit} | L1928–1928 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[1]} | L1949–1949 |
| {Binding Name} | L1955–1955 |
| {Binding Value} | L1961–1961 |
| {Binding ValueBrush} | L1962–1962 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[2]} | L1977–1977 |
| {Binding Name} | L1983–1983 |
| {Binding Value} | L1989–1989 |
| {Binding ValueBrush} | L1990–1990 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[3]} | L2005–2005 |
| {Binding Name} | L2011–2011 |
| {Binding Value} | L2017–2017 |
| {Binding ValueBrush} | L2018–2018 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2040–2040 |
| {Binding CurrentScreen.Monitor.AttenuatorSettingItems} | L2057–2057 |
| {Binding Name} | L2076–2076 |
| {Binding Value} | L2083–2083 |
| {Binding ValueBrush} | L2084–2084 |
| {Binding Unit} | L2090–2090 |
| {Binding CurrentScreen.Monitor.OperationPanelTitle} | L2113–2113 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2124–2124 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2138–2138 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2152–2152 |
| {Binding CurrentScreen.Monitor.OperationFields} | L2177–2177 |
| {Binding Parameter} | L2189–2189 |
| {Binding Value} | L2193–2193 |
| {Binding} | L2194–2194 |
| {Binding UsesSelectionEditor} | L2201–2201 |
| {Binding ValueOptions} | L2208–2208 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L2209–2209 |
| {Binding UsesSelectionEditor} | L2215–2215 |
| {Binding Unit} | L2224–2224 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L2229–2229 |
| {Binding CommandLabel} | L2230–2230 |
| {Binding HasCommand} | L2231–2231 |
| {Binding CommandLabel} | L2237–2237 |
| {Binding CurrentScreen.Monitor.IsBet, Converter={StaticResource BooleanToVisibilityConverter}} | L2256–2256 |
| {Binding CurrentScreen.Monitor.HeadDeviceSelectorTitle} | L2273–2273 |
| {Binding CurrentScreen.Monitor.SelectedHeadDeviceName} | L2280–2280 |
| {Binding CurrentScreen.Monitor.HeadSelectRows} | L2289–2289 |
| {Binding DataContext.CurrentScreen.Monitor.SelectHeadDeviceCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L2298–2298 |
| {Binding} | L2299–2299 |
| {Binding BackgroundBrush} | L2300–2300 |
| {Binding BorderBrush} | L2301–2301 |
| {Binding BorderThicknessValue} | L2302–2302 |
| {Binding HeadName} | L2328–2328 |
| {Binding TextBrush} | L2329–2329 |
| {Binding StateIndicatorBrush} | L2335–2335 |
| {Binding State} | L2339–2339 |
| {Binding StateTextBrush} | L2340–2340 |
| {Binding StateIndicatorBrush} | L2348–2348 |
| {Binding RelativeSource={RelativeSource AncestorType=ScrollViewer}, Path=ViewportHeight} | L2364–2364 |
| {Binding CurrentScreen.Monitor.SummaryItems} | L2385–2385 |
| {Binding Name} | L2405–2405 |
| {Binding Value} | L2414–2414 |
| {Binding ValueBrush} | L2415–2415 |
| {Binding Unit} | L2419–2419 |
| {Binding CurrentScreen.Monitor.ParameterPanelTitle} | L2436–2436 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2441–2441 |
| {Binding CurrentScreen.Monitor.BetTableRows} | L2455–2455 |
| {Binding RowBrush} | L2466–2466 |
| {Binding No} | L2474–2474 |
| {Binding RowBrush} | L2475–2475 |
| {Binding Description} | L2484–2484 |
| {Binding Div} | L2488–2488 |
| {Binding Mag} | L2492–2492 |
| {Binding State} | L2497–2497 |
| {Binding StateBrush} | L2498–2498 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L2509–2509 |
| {Binding} | L2510–2510 |
| {Binding CurrentScreen.Monitor.TrendPanelTitle} | L2534–2534 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2545–2545 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2559–2559 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2573–2573 |
| {Binding CurrentScreen.Monitor.OperationFields[0].Value} | L2614–2614 |
| {Binding CurrentScreen.Monitor.OperationFields[0]} | L2615–2615 |
| {Binding CurrentScreen.Monitor.OperationFields[0].Unit} | L2621–2621 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2627–2627 |
| {Binding CurrentScreen.Monitor.OperationFields[1].Value} | L2648–2648 |
| {Binding CurrentScreen.Monitor.OperationFields[1]} | L2649–2649 |
| {Binding CurrentScreen.Monitor.OperationFields[1].Unit} | L2655–2655 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2661–2661 |
| {Binding CurrentScreen.Monitor.IsProduct, Converter={StaticResource BooleanToVisibilityConverter}} | L2682–2682 |
| {Binding CurrentScreen.Monitor.CreateGlassCommand} | L2704–2704 |
| {Binding CurrentScreen.Monitor.DeleteGlassCommand} | L2709–2709 |
| {Binding CurrentScreen.Monitor.ProductGlassItems} | L2711–2711 |
| {Binding Name} | L2720–2720 |
| {Binding Value} | L2721–2721 |
| {Binding ValueBrush} | L2724–2724 |
| {Binding Value} | L2728–2728 |
| {Binding CurrentScreen.Monitor.ProductHistoryRows} | L2743–2743 |
| {Binding Time} | L2750–2750 |
| {Binding GlassId} | L2751–2751 |
| {Binding RecipeId} | L2752–2752 |
| {Binding Action} | L2753–2753 |
| {Binding Result} | L2754–2754 |
| {Binding ResultBrush} | L2757–2757 |
| {Binding Detail} | L2763–2763 |
| {Binding CurrentScreen.Monitor.ProductAlignItems} | L2780–2780 |
| {Binding Name} | L2784–2784 |
| {Binding Value} | L2785–2785 |
| {Binding ValueBrush} | L2788–2788 |
| {Binding Value} | L2791–2791 |
| {Binding CurrentScreen.Monitor.ProductDistortionItems} | L2802–2802 |
| {Binding Name} | L2806–2806 |
| {Binding Value} | L2807–2807 |
| {Binding ValueBrush} | L2810–2810 |
| {Binding Value} | L2813–2813 |
| {Binding CurrentScreen.Monitor.ProductProcessItems} | L2833–2833 |
| {Binding Name} | L2837–2837 |
| {Binding Value} | L2838–2838 |
| {Binding ValueBrush} | L2841–2841 |
| {Binding Value} | L2844–2844 |
| {Binding CurrentScreen.Monitor.ProductRecipeItems} | L2855–2855 |
| {Binding Name} | L2859–2859 |
| {Binding Value} | L2860–2860 |
| {Binding CurrentScreen.Monitor.ProductReviewItems} | L2877–2877 |
| {Binding Name} | L2881–2881 |
| {Binding Value} | L2882–2882 |
| {Binding ValueBrush} | L2885–2885 |
| {Binding Value} | L2888–2888 |
| {Binding CurrentScreen.Monitor.ProductReviewRows} | L2899–2899 |
| {Binding Shot} | L2902–2902 |
| {Binding CellNo} | L2903–2903 |
| {Binding BeamNo} | L2904–2904 |
| {Binding ErrorX} | L2905–2905 |
| {Binding ErrorY} | L2906–2906 |
| {Binding Judge} | L2907–2907 |
| {Binding JudgeBrush} | L2910–2910 |
| {Binding CurrentScreen.Monitor.IsMelsec, Converter={StaticResource BooleanToVisibilityConverter}} | L2924–2924 |
| {Binding CurrentScreen.Monitor.MelsecGroups} | L2953–2953 |
| {Binding CurrentScreen.Monitor.SelectedMelsecGroupOption, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L2956–2956 |
| {Binding CurrentScreen.Monitor.SelectMelsecGroupCommand} | L2963–2963 |
| {Binding SelectedValue, ElementName=MelsecGroupPicker} | L2964–2964 |
| {Binding CurrentScreen.Monitor.MelsecReadRows} | L2981–2981 |
| {Binding Id} | L2995–2995 |
| {Binding Group} | L2996–2996 |
| {Binding Address} | L2997–2997 |
| {Binding DataType} | L2998–2998 |
| {Binding ReadValue} | L2999–2999 |
| {Binding ValueBrush} | L3002–3002 |
| {Binding PollMs} | L3007–3007 |
| {Binding CurrentScreen.Monitor.MelsecWriteLockText} | L3024–3024 |
| {Binding CurrentScreen.Monitor.ToggleMelsecWriteLockCommand} | L3025–3025 |
| {Binding CurrentScreen.Monitor.IsMelsecWriteLockVisible} | L3037–3037 |
| {Binding CurrentScreen.Monitor.IsMelsecWriteUnlocked} | L3040–3040 |
| {Binding CurrentScreen.Monitor.MelsecWriteRows} | L3050–3050 |
| {Binding Id} | L3064–3064 |
| {Binding Group} | L3065–3065 |
| {Binding Address} | L3066–3066 |
| {Binding DataType} | L3067–3067 |
| {Binding ReadValue} | L3068–3068 |
| {Binding ValueBrush} | L3071–3071 |
| {Binding WriteValue} | L3087–3087 |
| {Binding CanWrite} | L3088–3088 |
| {Binding UsesWriteSelection} | L3097–3097 |
| {Binding WriteValueOptions} | L3102–3102 |
| {Binding WriteValue, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L3103–3103 |
| {Binding CanWrite} | L3104–3104 |
| {Binding UsesWriteSelection} | L3118–3118 |
| {Binding CanWrite} | L3136–3136 |
| {Binding DataContext.CurrentScreen.Monitor.WriteMelsecCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3139–3139 |
| {Binding} | L3140–3140 |
| {Binding} | L3161–3161 |
| {Binding CurrentScreen.Monitor.IsPicoMotor, Converter={StaticResource BooleanToVisibilityConverter}} | L3162–3162 |
| {Binding CurrentScreen.Monitor.IsLogViewer, Converter={StaticResource BooleanToVisibilityConverter}} | L3164–3164 |
| {Binding CurrentScreen.Monitor.LogViewer} | L3165–3165 |
| {Binding CurrentScreen.Monitor.IsCoordinateViewer, Converter={StaticResource BooleanToVisibilityConverter}} | L3167–3167 |
| {Binding CurrentScreen.Monitor.CoordinateBasisOptions} | L3189–3189 |
| {Binding BackgroundBrush} | L3200–3200 |
| {Binding BorderBrush} | L3201–3201 |
| {Binding TextBrush} | L3202–3202 |
| {Binding DataContext.CurrentScreen.Monitor.SelectCoordinateBasisCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3204–3204 |
| {Binding} | L3205–3205 |
| {Binding Name} | L3206–3206 |
| {Binding IsChecked, ElementName=CoordinatePositionValuesToggle} | L3231–3231 |
| {Binding CurrentScreen.Monitor.CoordinateValueRows} | L3243–3243 |
| {Binding Source} | L3251–3251 |
| {Binding Parameter} | L3252–3252 |
| {Binding Value} | L3253–3253 |
| {Binding Unit} | L3254–3254 |
| {Binding CurrentScreen.Monitor.CoordinateGlassPreviewSummary} | L3361–3361 |
| {Binding CurrentScreen.Monitor.CoordinateGlassPreviewImage} | L3371–3371 |
| {Binding CurrentScreen.Monitor.CoordinateCellPreviewLabels} | L3375–3375 |
| {Binding CellNo} | L3380–3380 |
| {Binding Width} | L3381–3381 |
| {Binding Height} | L3382–3382 |
| {Binding DataContext.CurrentScreen.Monitor.SelectCoordinateCellCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3383–3383 |
| {Binding CellNo} | L3384–3384 |
| {Binding IsSelected} | L3413–3413 |
| {Binding CurrentScreen.Monitor.CoordinateSelectedCellName} | L3472–3472 |
| {Binding CurrentScreen.Monitor.CoordinateShotMapSurfaceWidth} | L3526–3526 |
| {Binding CurrentScreen.Monitor.CoordinateShotMapSurfaceHeight} | L3527–3527 |
| {Binding CurrentScreen.Monitor.CoordinateShotMapImage} | L3531–3531 |
| {Binding CurrentScreen.Monitor.CoordinateHasShotMap} | L3548–3548 |
| {Binding CurrentScreen.Monitor.CoordinateCalculationSummary} | L3580–3580 |
| {Binding CurrentScreen.Monitor.CoordinateReviewSavedInfoText} | L3587–3587 |
| {Binding CurrentScreen.Monitor.CoordinateReviewSavedInfoToolTip} | L3588–3588 |
| {Binding CurrentScreen.Monitor.CoordinateCalculationRows} | L3600–3600 |
| {Binding Description} | L3611–3611 |
| {Binding IsResult} | L3613–3613 |
| {Binding IsSelected, Mode=OneWay} | L3625–3625 |
| {Binding DataContext.CurrentScreen.Monitor.ToggleCoordinateOffsetCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3629–3629 |
| {Binding} | L3630–3630 |
| {Binding IsSelectable} | L3635–3635 |
| {Binding Step} | L3645–3645 |
| {Binding X} | L3646–3646 |
| {Binding Y} | L3647–3647 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewMinimumText, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L3684–3684 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewMaximumText, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L3701–3701 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewGridText} | L3707–3707 |
| {Binding DataContext.CurrentScreen.Monitor.ApplyCoordinateOffsetPreviewRangeCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3720–3720 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewImage} | L3723–3723 |
| {Binding CurrentScreen.Monitor.CoordinateHasCalculationRows} | L3735–3735 |
| {Binding CurrentScreen.Monitor.CoordinateShotCoordinateSummary} | L3780–3780 |
| {Binding CurrentScreen.Monitor.CoordinateShotCoordinateRows} | L3788–3788 |
| {Binding CurrentScreen.Monitor.CoordinateSelectedShotCoordinateRow, Mode=OneWay} | L3789–3789 |
| {Binding Shot} | L3805–3805 |
| {Binding IsSelected} | L3807–3807 |
| {Binding Shot} | L3816–3816 |
| {Binding Head} | L3817–3817 |
| {Binding X} | L3818–3818 |
| {Binding Y} | L3819–3819 |
| {Binding State} | L3823–3823 |
| {Binding State} | L3831–3831 |
| {Binding State} | L3834–3834 |
| {Binding CurrentScreen.Monitor.CoordinateHasShotCoordinateRows} | L3852–3852 |
| {Binding CurrentScreen.Monitor.IsGenericDevice, Converter={StaticResource BooleanToVisibilityConverter}} | L3875–3875 |
| {Binding CurrentScreen.Monitor.StatusPanelTitle} | L3884–3884 |
| {Binding CurrentScreen.Monitor.StatusRows} | L3887–3887 |
| {Binding Item} | L3893–3893 |
| {Binding Value} | L3894–3894 |
| {Binding State} | L3895–3895 |
| {Binding Description} | L3896–3896 |
| {Binding CurrentScreen.Monitor.ParameterPanelTitle} | L3905–3905 |
| {Binding CurrentScreen.Monitor.ParameterRows} | L3908–3908 |
| {Binding Parameter} | L3914–3914 |
| {Binding Value} | L3915–3915 |
| {Binding Unit} | L3916–3916 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CMonitorView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
