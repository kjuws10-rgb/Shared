# Drilling.UI/Views/CMonitorView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 4484da172d722829e87b30836465060426e76520ace45df23164f13e8f0f0dae |
| 파일 분류 | code |
| 원본 크기/행 | 288,709 bytes / 3,932 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CMonitorView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/18b5ab2347b6a1fe7896.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CMonitorView.xaml.cs |
| 이름 있는 요소 | TabBorder, InputBorder, ItemBorder, ToggleButton, Shell, SelectedText, PART_Popup, XpsOperationLockButton, XpsOperationScrollViewer, MelsecGroupPicker, MelsecReadGrid, MelsecWriteGrid, CoordinatePositionValuesToggle, ToggleBorder, CoordinateGlassPreviewViewport, CoordinateGlassPreviewHoverTip, CoordinateGlassPreviewHoverTipTranslateTransform, CoordinateGlassPreviewHoverTipText, CoordinateShotCoordinateGrid |
| 이벤트 개수 | 50 |
| Binding 표현 개수 | 434 |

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
| MelsecGroupPicker | L2959–2959 |
| MelsecReadGrid | L2987–2987 |
| MelsecWriteGrid | L3056–3056 |
| CoordinatePositionValuesToggle | L3286–3286 |
| ToggleBorder | L3307–3307 |
| CoordinateGlassPreviewViewport | L3375–3375 |
| CoordinateGlassPreviewHoverTip | L3435–3435 |
| CoordinateGlassPreviewHoverTipTranslateTransform | L3447–3447 |
| CoordinateGlassPreviewHoverTipText | L3449–3449 |
| CoordinateShotCoordinateGrid | L3794–3794 |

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
| Click | OpenLaserSettingInput | L1188–1188 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseDown | PowerMeterSettingSelection_PreviewMouseDown | L1416–1416 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewKeyDown | PowerMeterSettingSelection_PreviewKeyDown | L1417–1417 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | PowerMeterSettingSelection_PreviewMouseWheel | L1418–1418 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| DropDownOpened | PowerMeterSettingSelection_DropDownOpened | L1419–1419 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| ScrollChanged | AttenuatorScrollViewer_ScrollChanged | L1879–1879 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | OuterScrollViewer_PreviewMouseWheel | L1880–1880 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenAttenuatorPositionInput | L2203–2203 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | OuterScrollViewer_PreviewMouseWheel | L2370–2370 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetTableInput | L2491–2491 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetTableInput | L2495–2495 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetTableInput | L2499–2499 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetPositionInput | L2624–2624 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenBetPositionInput | L2658–2658 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MelsecGrid_SizeChanged | L2996–2996 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SizeChanged | MelsecGrid_SizeChanged | L3065–3065 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenMelsecWriteInput | L3096–3096 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseDown | MelsecWriteSelectionPreviewInput | L3112–3112 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | MelsecWriteSelectionPreviewInput | L3113–3113 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewKeyDown | MelsecWriteSelectionPreviewInput | L3114–3114 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewTextInput | MelsecWriteSelectionPreviewInput | L3115–3115 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseMove | CoordinateCellPreviewLabel_MouseMove | L3396–3396 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | CoordinateCellPreviewLabel_MouseLeave | L3397–3397 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeftButtonDown | CoordinateShotMap_MouseLeftButtonDown | L3537–3537 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | CoordinateShotCoordinateGrid_SelectionChanged | L3797–3797 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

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
| {Binding CurrentScreen.Monitor.LaserFeedbackText} | L1083–1083 |
| {Binding CurrentScreen.Monitor.LaserFeedbackText} | L1084–1084 |
| {Binding CurrentScreen.Monitor.OperationButtons} | L1091–1091 |
| {Binding BackgroundBrush} | L1100–1100 |
| {Binding BorderBrush} | L1101–1101 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1102–1102 |
| {Binding} | L1103–1103 |
| {Binding Label} | L1109–1109 |
| {Binding CurrentScreen.Monitor.LaserControlRows} | L1146–1146 |
| {Binding CurrentLabel} | L1168–1168 |
| {Binding CurrentValue} | L1172–1172 |
| {Binding CurrentValueBrush} | L1173–1173 |
| {Binding CurrentUnit} | L1176–1176 |
| {Binding Setting.Value} | L1187–1187 |
| {Binding CanCommand} | L1193–1193 |
| {Binding CanCommand} | L1208–1208 |
| {Binding SetUnit} | L1220–1220 |
| {Binding BackgroundBrush} | L1227–1227 |
| {Binding BorderBrush} | L1228–1228 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1229–1229 |
| {Binding CommandLabel} | L1230–1230 |
| {Binding CanCommand} | L1231–1231 |
| {Binding CommandOpacity} | L1232–1232 |
| {Binding CommandLabel} | L1235–1235 |
| {Binding CurrentScreen.Monitor.OperationButtons} | L1268–1268 |
| {Binding BackgroundBrush} | L1277–1277 |
| {Binding BorderBrush} | L1278–1278 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1279–1279 |
| {Binding} | L1280–1280 |
| {Binding IconGeometry} | L1288–1288 |
| {Binding Label} | L1297–1297 |
| {Binding CurrentScreen.Monitor.ParameterRows} | L1334–1334 |
| {Binding Parameter} | L1355–1355 |
| {Binding Value} | L1359–1359 |
| {Binding ValueBrush} | L1360–1360 |
| {Binding Unit} | L1363–1363 |
| {Binding CurrentScreen.Monitor.PwmSettingRows[0]} | L1401–1401 |
| {Binding ValueOptions} | L1410–1410 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1411–1411 |
| {Binding CurrentScreen.Monitor.PwmDeviceRows} | L1423–1423 |
| {Binding Item} | L1437–1437 |
| {Binding Value} | L1438–1438 |
| {Binding ValueBrush} | L1441–1441 |
| {Binding Unit} | L1447–1447 |
| {Binding Command} | L1458–1458 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1461–1461 |
| {Binding} | L1462–1462 |
| {Binding CurrentScreen.Monitor.IsControlDevice, Converter={StaticResource BooleanToVisibilityConverter}} | L1479–1479 |
| {Binding CurrentScreen.Monitor.StatusPanelTitle} | L1489–1489 |
| {Binding CurrentScreen.Monitor.StatusRows} | L1492–1492 |
| {Binding Item} | L1499–1499 |
| {Binding Value} | L1500–1500 |
| {Binding ValueBrush} | L1503–1503 |
| {Binding StateBrush} | L1511–1511 |
| {Binding State} | L1516–1516 |
| {Binding Unit} | L1526–1526 |
| {Binding Description} | L1527–1527 |
| {Binding CurrentScreen.Monitor.OperationPanelTitle} | L1548–1548 |
| {Binding CurrentScreen.Monitor.OperationButtons} | L1553–1553 |
| {Binding BackgroundBrush} | L1562–1562 |
| {Binding BorderBrush} | L1563–1563 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1564–1564 |
| {Binding} | L1565–1565 |
| {Binding IconGeometry} | L1573–1573 |
| {Binding Label} | L1582–1582 |
| {Binding CurrentScreen.Monitor.OperationFields} | L1595–1595 |
| {Binding Parameter} | L1610–1610 |
| {Binding Value} | L1614–1614 |
| {Binding Unit} | L1621–1621 |
| {Binding CurrentScreen.Monitor.ParameterPanelTitle} | L1652–1652 |
| {Binding CurrentScreen.Monitor.ParameterRows} | L1655–1655 |
| {Binding Parameter} | L1662–1662 |
| {Binding Value} | L1663–1663 |
| {Binding ValueBrush} | L1666–1666 |
| {Binding Unit} | L1671–1671 |
| {Binding CurrentScreen.Monitor.TrendPanelTitle} | L1696–1696 |
| {Binding CurrentScreen.Monitor.SummaryItems} | L1737–1737 |
| {Binding Name} | L1747–1747 |
| {Binding Value} | L1753–1753 |
| {Binding ValueBrush} | L1754–1754 |
| {Binding Unit} | L1757–1757 |
| {Binding CurrentScreen.Monitor.IsAttenuator, Converter={StaticResource BooleanToVisibilityConverter}} | L1772–1772 |
| {Binding CurrentScreen.Monitor.HeadDeviceSelectorTitle} | L1789–1789 |
| {Binding CurrentScreen.Monitor.SelectedHeadDeviceName} | L1796–1796 |
| {Binding CurrentScreen.Monitor.HeadSelectRows} | L1805–1805 |
| {Binding DataContext.CurrentScreen.Monitor.SelectHeadDeviceCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1814–1814 |
| {Binding} | L1815–1815 |
| {Binding BackgroundBrush} | L1816–1816 |
| {Binding BorderBrush} | L1817–1817 |
| {Binding BorderThicknessValue} | L1818–1818 |
| {Binding HeadName} | L1844–1844 |
| {Binding TextBrush} | L1845–1845 |
| {Binding StateIndicatorBrush} | L1851–1851 |
| {Binding State} | L1855–1855 |
| {Binding StateTextBrush} | L1856–1856 |
| {Binding StateIndicatorBrush} | L1864–1864 |
| {Binding RelativeSource={RelativeSource AncestorType=ScrollViewer}, Path=ViewportHeight} | L1881–1881 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[0]} | L1915–1915 |
| {Binding Name} | L1921–1921 |
| {Binding Value} | L1928–1928 |
| {Binding ValueBrush} | L1929–1929 |
| {Binding Unit} | L1935–1935 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[1]} | L1956–1956 |
| {Binding Name} | L1962–1962 |
| {Binding Value} | L1968–1968 |
| {Binding ValueBrush} | L1969–1969 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[2]} | L1984–1984 |
| {Binding Name} | L1990–1990 |
| {Binding Value} | L1996–1996 |
| {Binding ValueBrush} | L1997–1997 |
| {Binding CurrentScreen.Monitor.AttenuatorStatusItems[3]} | L2012–2012 |
| {Binding Name} | L2018–2018 |
| {Binding Value} | L2024–2024 |
| {Binding ValueBrush} | L2025–2025 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2047–2047 |
| {Binding CurrentScreen.Monitor.AttenuatorSettingItems} | L2064–2064 |
| {Binding Name} | L2083–2083 |
| {Binding Value} | L2090–2090 |
| {Binding ValueBrush} | L2091–2091 |
| {Binding Unit} | L2097–2097 |
| {Binding CurrentScreen.Monitor.OperationPanelTitle} | L2120–2120 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2131–2131 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2145–2145 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2159–2159 |
| {Binding CurrentScreen.Monitor.OperationFields} | L2184–2184 |
| {Binding Parameter} | L2196–2196 |
| {Binding Value} | L2200–2200 |
| {Binding} | L2201–2201 |
| {Binding UsesSelectionEditor} | L2208–2208 |
| {Binding ValueOptions} | L2215–2215 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L2216–2216 |
| {Binding UsesSelectionEditor} | L2222–2222 |
| {Binding Unit} | L2231–2231 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L2236–2236 |
| {Binding CommandLabel} | L2237–2237 |
| {Binding HasCommand} | L2238–2238 |
| {Binding CommandLabel} | L2244–2244 |
| {Binding CurrentScreen.Monitor.IsBet, Converter={StaticResource BooleanToVisibilityConverter}} | L2263–2263 |
| {Binding CurrentScreen.Monitor.HeadDeviceSelectorTitle} | L2280–2280 |
| {Binding CurrentScreen.Monitor.SelectedHeadDeviceName} | L2287–2287 |
| {Binding CurrentScreen.Monitor.HeadSelectRows} | L2296–2296 |
| {Binding DataContext.CurrentScreen.Monitor.SelectHeadDeviceCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L2305–2305 |
| {Binding} | L2306–2306 |
| {Binding BackgroundBrush} | L2307–2307 |
| {Binding BorderBrush} | L2308–2308 |
| {Binding BorderThicknessValue} | L2309–2309 |
| {Binding HeadName} | L2335–2335 |
| {Binding TextBrush} | L2336–2336 |
| {Binding StateIndicatorBrush} | L2342–2342 |
| {Binding State} | L2346–2346 |
| {Binding StateTextBrush} | L2347–2347 |
| {Binding StateIndicatorBrush} | L2355–2355 |
| {Binding RelativeSource={RelativeSource AncestorType=ScrollViewer}, Path=ViewportHeight} | L2371–2371 |
| {Binding CurrentScreen.Monitor.SummaryItems} | L2392–2392 |
| {Binding Name} | L2412–2412 |
| {Binding Value} | L2421–2421 |
| {Binding ValueBrush} | L2422–2422 |
| {Binding Unit} | L2426–2426 |
| {Binding CurrentScreen.Monitor.ParameterPanelTitle} | L2443–2443 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2448–2448 |
| {Binding CurrentScreen.Monitor.BetTableRows} | L2462–2462 |
| {Binding RowBrush} | L2473–2473 |
| {Binding No} | L2481–2481 |
| {Binding RowBrush} | L2482–2482 |
| {Binding Description} | L2491–2491 |
| {Binding Div} | L2495–2495 |
| {Binding Mag} | L2499–2499 |
| {Binding State} | L2504–2504 |
| {Binding StateBrush} | L2505–2505 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L2516–2516 |
| {Binding} | L2517–2517 |
| {Binding CurrentScreen.Monitor.TrendPanelTitle} | L2541–2541 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2552–2552 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2566–2566 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2580–2580 |
| {Binding CurrentScreen.Monitor.OperationFields[0].Value} | L2621–2621 |
| {Binding CurrentScreen.Monitor.OperationFields[0]} | L2622–2622 |
| {Binding CurrentScreen.Monitor.OperationFields[0].Unit} | L2628–2628 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2634–2634 |
| {Binding CurrentScreen.Monitor.OperationFields[1].Value} | L2655–2655 |
| {Binding CurrentScreen.Monitor.OperationFields[1]} | L2656–2656 |
| {Binding CurrentScreen.Monitor.OperationFields[1].Unit} | L2662–2662 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L2668–2668 |
| {Binding CurrentScreen.Monitor.IsProduct, Converter={StaticResource BooleanToVisibilityConverter}} | L2689–2689 |
| {Binding CurrentScreen.Monitor.CreateGlassCommand} | L2711–2711 |
| {Binding CurrentScreen.Monitor.DeleteGlassCommand} | L2716–2716 |
| {Binding CurrentScreen.Monitor.ProductGlassItems} | L2718–2718 |
| {Binding Name} | L2727–2727 |
| {Binding Value} | L2728–2728 |
| {Binding ValueBrush} | L2731–2731 |
| {Binding Value} | L2735–2735 |
| {Binding CurrentScreen.Monitor.ProductHistoryRows} | L2750–2750 |
| {Binding Time} | L2757–2757 |
| {Binding GlassId} | L2758–2758 |
| {Binding RecipeId} | L2759–2759 |
| {Binding Action} | L2760–2760 |
| {Binding Result} | L2761–2761 |
| {Binding ResultBrush} | L2764–2764 |
| {Binding Detail} | L2770–2770 |
| {Binding CurrentScreen.Monitor.ProductAlignItems} | L2787–2787 |
| {Binding Name} | L2791–2791 |
| {Binding Value} | L2792–2792 |
| {Binding ValueBrush} | L2795–2795 |
| {Binding Value} | L2798–2798 |
| {Binding CurrentScreen.Monitor.ProductDistortionItems} | L2809–2809 |
| {Binding Name} | L2813–2813 |
| {Binding Value} | L2814–2814 |
| {Binding ValueBrush} | L2817–2817 |
| {Binding Value} | L2820–2820 |
| {Binding CurrentScreen.Monitor.ProductProcessItems} | L2840–2840 |
| {Binding Name} | L2844–2844 |
| {Binding Value} | L2845–2845 |
| {Binding ValueBrush} | L2848–2848 |
| {Binding Value} | L2851–2851 |
| {Binding CurrentScreen.Monitor.ProductRecipeItems} | L2862–2862 |
| {Binding Name} | L2866–2866 |
| {Binding Value} | L2867–2867 |
| {Binding CurrentScreen.Monitor.ProductReviewItems} | L2884–2884 |
| {Binding Name} | L2888–2888 |
| {Binding Value} | L2889–2889 |
| {Binding ValueBrush} | L2892–2892 |
| {Binding Value} | L2895–2895 |
| {Binding CurrentScreen.Monitor.ProductReviewRows} | L2906–2906 |
| {Binding Shot} | L2909–2909 |
| {Binding CellNo} | L2910–2910 |
| {Binding BeamNo} | L2911–2911 |
| {Binding ErrorX} | L2912–2912 |
| {Binding ErrorY} | L2913–2913 |
| {Binding Judge} | L2914–2914 |
| {Binding JudgeBrush} | L2917–2917 |
| {Binding CurrentScreen.Monitor.IsMelsec, Converter={StaticResource BooleanToVisibilityConverter}} | L2931–2931 |
| {Binding CurrentScreen.Monitor.MelsecGroups} | L2960–2960 |
| {Binding CurrentScreen.Monitor.SelectedMelsecGroupOption, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L2963–2963 |
| {Binding CurrentScreen.Monitor.SelectMelsecGroupCommand} | L2970–2970 |
| {Binding SelectedValue, ElementName=MelsecGroupPicker} | L2971–2971 |
| {Binding CurrentScreen.Monitor.MelsecReadRows} | L2988–2988 |
| {Binding Id} | L3002–3002 |
| {Binding Group} | L3003–3003 |
| {Binding Address} | L3004–3004 |
| {Binding DataType} | L3005–3005 |
| {Binding ReadValue} | L3006–3006 |
| {Binding ValueBrush} | L3009–3009 |
| {Binding PollMs} | L3014–3014 |
| {Binding CurrentScreen.Monitor.MelsecWriteLockText} | L3031–3031 |
| {Binding CurrentScreen.Monitor.ToggleMelsecWriteLockCommand} | L3032–3032 |
| {Binding CurrentScreen.Monitor.IsMelsecWriteLockVisible} | L3044–3044 |
| {Binding CurrentScreen.Monitor.IsMelsecWriteUnlocked} | L3047–3047 |
| {Binding CurrentScreen.Monitor.MelsecWriteRows} | L3057–3057 |
| {Binding Id} | L3071–3071 |
| {Binding Group} | L3072–3072 |
| {Binding Address} | L3073–3073 |
| {Binding DataType} | L3074–3074 |
| {Binding ReadValue} | L3075–3075 |
| {Binding ValueBrush} | L3078–3078 |
| {Binding WriteValue} | L3094–3094 |
| {Binding CanWrite} | L3095–3095 |
| {Binding UsesWriteSelection} | L3104–3104 |
| {Binding WriteValueOptions} | L3109–3109 |
| {Binding WriteValue, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L3110–3110 |
| {Binding CanWrite} | L3111–3111 |
| {Binding UsesWriteSelection} | L3125–3125 |
| {Binding CanWrite} | L3143–3143 |
| {Binding DataContext.CurrentScreen.Monitor.WriteMelsecCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3146–3146 |
| {Binding} | L3147–3147 |
| {Binding} | L3168–3168 |
| {Binding CurrentScreen.Monitor.IsPicoMotor, Converter={StaticResource BooleanToVisibilityConverter}} | L3169–3169 |
| {Binding CurrentScreen.Monitor.IsLogViewer, Converter={StaticResource BooleanToVisibilityConverter}} | L3171–3171 |
| {Binding CurrentScreen.Monitor.LogViewer} | L3172–3172 |
| {Binding CurrentScreen.Monitor.IsCoordinateViewer, Converter={StaticResource BooleanToVisibilityConverter}} | L3174–3174 |
| {Binding CurrentScreen.Monitor.CoordinateBasisOptions} | L3196–3196 |
| {Binding BackgroundBrush} | L3207–3207 |
| {Binding BorderBrush} | L3208–3208 |
| {Binding TextBrush} | L3209–3209 |
| {Binding DataContext.CurrentScreen.Monitor.SelectCoordinateBasisCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3211–3211 |
| {Binding} | L3212–3212 |
| {Binding Name} | L3213–3213 |
| {Binding IsChecked, ElementName=CoordinatePositionValuesToggle} | L3238–3238 |
| {Binding CurrentScreen.Monitor.CoordinateValueRows} | L3250–3250 |
| {Binding Source} | L3258–3258 |
| {Binding Parameter} | L3259–3259 |
| {Binding Value} | L3260–3260 |
| {Binding Unit} | L3261–3261 |
| {Binding CurrentScreen.Monitor.CoordinateGlassPreviewSummary} | L3368–3368 |
| {Binding CurrentScreen.Monitor.CoordinateGlassPreviewImage} | L3378–3378 |
| {Binding CurrentScreen.Monitor.CoordinateCellPreviewLabels} | L3382–3382 |
| {Binding CellNo} | L3387–3387 |
| {Binding Width} | L3388–3388 |
| {Binding Height} | L3389–3389 |
| {Binding DataContext.CurrentScreen.Monitor.SelectCoordinateCellCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3390–3390 |
| {Binding CellNo} | L3391–3391 |
| {Binding IsSelected} | L3420–3420 |
| {Binding CurrentScreen.Monitor.CoordinateSelectedCellName} | L3479–3479 |
| {Binding CurrentScreen.Monitor.CoordinateShotMapSurfaceWidth} | L3533–3533 |
| {Binding CurrentScreen.Monitor.CoordinateShotMapSurfaceHeight} | L3534–3534 |
| {Binding CurrentScreen.Monitor.CoordinateShotMapImage} | L3538–3538 |
| {Binding CurrentScreen.Monitor.CoordinateHasShotMap} | L3555–3555 |
| {Binding CurrentScreen.Monitor.CoordinateCalculationSummary} | L3587–3587 |
| {Binding CurrentScreen.Monitor.CoordinateReviewSavedInfoText} | L3594–3594 |
| {Binding CurrentScreen.Monitor.CoordinateReviewSavedInfoToolTip} | L3595–3595 |
| {Binding CurrentScreen.Monitor.CoordinateCalculationRows} | L3607–3607 |
| {Binding Description} | L3618–3618 |
| {Binding IsResult} | L3620–3620 |
| {Binding IsSelected, Mode=OneWay} | L3632–3632 |
| {Binding DataContext.CurrentScreen.Monitor.ToggleCoordinateOffsetCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3636–3636 |
| {Binding} | L3637–3637 |
| {Binding IsSelectable} | L3642–3642 |
| {Binding Step} | L3652–3652 |
| {Binding X} | L3653–3653 |
| {Binding Y} | L3654–3654 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewMinimumText, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L3691–3691 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewMaximumText, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L3708–3708 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewGridText} | L3714–3714 |
| {Binding DataContext.CurrentScreen.Monitor.ApplyCoordinateOffsetPreviewRangeCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L3727–3727 |
| {Binding CurrentScreen.Monitor.CoordinateOffsetPreviewImage} | L3730–3730 |
| {Binding CurrentScreen.Monitor.CoordinateHasCalculationRows} | L3742–3742 |
| {Binding CurrentScreen.Monitor.CoordinateShotCoordinateSummary} | L3787–3787 |
| {Binding CurrentScreen.Monitor.CoordinateShotCoordinateRows} | L3795–3795 |
| {Binding CurrentScreen.Monitor.CoordinateSelectedShotCoordinateRow, Mode=OneWay} | L3796–3796 |
| {Binding Shot} | L3812–3812 |
| {Binding IsSelected} | L3814–3814 |
| {Binding Shot} | L3823–3823 |
| {Binding Head} | L3824–3824 |
| {Binding X} | L3825–3825 |
| {Binding Y} | L3826–3826 |
| {Binding State} | L3830–3830 |
| {Binding State} | L3838–3838 |
| {Binding State} | L3841–3841 |
| {Binding CurrentScreen.Monitor.CoordinateHasShotCoordinateRows} | L3859–3859 |
| {Binding CurrentScreen.Monitor.IsGenericDevice, Converter={StaticResource BooleanToVisibilityConverter}} | L3882–3882 |
| {Binding CurrentScreen.Monitor.StatusPanelTitle} | L3891–3891 |
| {Binding CurrentScreen.Monitor.StatusRows} | L3894–3894 |
| {Binding Item} | L3900–3900 |
| {Binding Value} | L3901–3901 |
| {Binding State} | L3902–3902 |
| {Binding Description} | L3903–3903 |
| {Binding CurrentScreen.Monitor.ParameterPanelTitle} | L3912–3912 |
| {Binding CurrentScreen.Monitor.ParameterRows} | L3915–3915 |
| {Binding Parameter} | L3921–3921 |
| {Binding Value} | L3922–3922 |
| {Binding Unit} | L3923–3923 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CMonitorView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
