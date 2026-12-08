# Drilling.UI/Views/CSettingView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 3aff95b275242a3eb9d9ad6ddc13ae722dece972ec5c14a094f2bfcca80fb2a1 |
| 파일 분류 | code |
| 원본 크기/행 | 67,613 bytes / 830 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CSettingView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/3988d40be91b2fb1636e.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CSettingView.xaml.cs |
| 이름 있는 요소 | ButtonChrome, ButtonContent, ItemBorder, ToggleButton, Shell, PART_Popup, SettingEditorPanel, ParameterGrid, InterfaceGrid, HistoryPanel, HistoryExpandButton, ChangeHistoryGrid |
| 이벤트 개수 | 17 |
| Binding 표현 개수 | 91 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| ButtonChrome | L100–100 |
| ButtonContent | L105–105 |
| ItemBorder | L151–151 |
| ToggleButton | L197–197 |
| Shell | L203–203 |
| PART_Popup | L254–254 |
| SettingEditorPanel | L303–303 |
| ParameterGrid | L532–532 |
| InterfaceGrid | L703–703 |
| HistoryPanel | L781–781 |
| HistoryExpandButton | L798–798 |
| ChangeHistoryGrid | L803–803 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| PreviewMouseDown | CommitSettingGridEdits | L461–461 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | CommitSettingGridEdits | L461–461 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseDown | CommitSettingGridEdits | L485–485 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | CommitSettingGridEdits | L485–485 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenParameterValueInput | L549–549 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenParameterValueInput | L579–579 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenParameterValueInput | L620–620 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenParameterValueInput | L650–650 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L761–761 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L762–762 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L763–763 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L766–766 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L767–767 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L768–768 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L769–769 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L770–770 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ToggleHistory_Click | L799–799 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding IsDropDownOpen, Mode=TwoWay, RelativeSource={RelativeSource TemplatedParent}} | L200–200 |
| {Binding SelectionBoxItem, RelativeSource={RelativeSource AncestorType=ComboBox}} | L214–214 |
| {Binding SelectionBoxItemTemplate, RelativeSource={RelativeSource AncestorType=ComboBox}} | L215–215 |
| {Binding SelectionBoxItemStringFormat, RelativeSource={RelativeSource AncestorType=ComboBox}} | L216–216 |
| {Binding ActualWidth, ElementName=ToggleButton} | L263–263 |
| {Binding CurrentScreen.IsSettingLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L291–291 |
| {Binding CurrentScreen.Setting.TabItems} | L310–310 |
| {Binding DisplayName} | L318–318 |
| {Binding DataContext.CurrentScreen.Setting.SelectTabCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L319–319 |
| {Binding Name} | L320–320 |
| {Binding IsSelected} | L325–325 |
| {Binding CurrentScreen.Setting.GroupItems} | L353–353 |
| {Binding DataContext.CurrentScreen.Setting.SelectGroupCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L356–356 |
| {Binding Name} | L357–357 |
| {Binding IsSelected} | L368–368 |
| {Binding IsSelected} | L386–386 |
| {Binding Name} | L393–393 |
| {Binding IsSelected} | L403–403 |
| {Binding IsSelected, Converter={StaticResource BooleanToVisibilityConverter}} | L419–419 |
| {Binding CurrentScreen.Setting.SelectedTab, StringFormat={}{0} Parameter} | L445–445 |
| {Binding CurrentScreen.Setting.SelectedTab} | L447–447 |
| {Binding CurrentScreen.Setting.ConnectAllInterfacesCommand} | L462–462 |
| {Binding CurrentScreen.Setting.IsInterfaceTab, Converter={StaticResource BooleanToVisibilityConverter}} | L463–463 |
| {Binding CurrentScreen.Setting.CanOperateSelectedInterface} | L469–469 |
| {Binding CurrentScreen.Setting.ConnectInterfaceCommand} | L470–470 |
| {Binding CurrentScreen.Setting.IsInterfaceTab, Converter={StaticResource BooleanToVisibilityConverter}} | L471–471 |
| {Binding CurrentScreen.Setting.CanOperateSelectedInterface} | L477–477 |
| {Binding CurrentScreen.Setting.DisconnectInterfaceCommand} | L478–478 |
| {Binding CurrentScreen.Setting.IsInterfaceTab, Converter={StaticResource BooleanToVisibilityConverter}} | L479–479 |
| {Binding CurrentScreen.Setting.SaveCommand} | L486–486 |
| {Binding CurrentScreen.Setting.ReloadCommand} | L490–490 |
| {Binding CurrentScreen.Setting.IsInterfaceTab, Converter={StaticResource BooleanToVisibilityConverter}} | L491–491 |
| {Binding CurrentScreen.Setting.HeadFilterItems} | L502–502 |
| {Binding CurrentScreen.Setting.IsHeadFilterVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L503–503 |
| {Binding Name} | L511–511 |
| {Binding DataContext.CurrentScreen.Setting.SelectHeadCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L514–514 |
| {Binding Name} | L515–515 |
| {Binding IsSelected} | L519–519 |
| {Binding CurrentScreen.Setting.ParameterRows} | L534–534 |
| {Binding CurrentScreen.Setting.IsParameterTab, Converter={StaticResource BooleanToVisibilityConverter}} | L540–540 |
| {Binding Group} | L542–542 |
| {Binding HeadFilter} | L543–543 |
| {Binding Parameter} | L544–544 |
| {Binding IsColorSetting} | L556–556 |
| {Binding ColorBrush} | L568–568 |
| {Binding Value} | L571–571 |
| {Binding Value} | L575–575 |
| {Binding UsesSelectionEditor} | L584–584 |
| {Binding IsColorSetting} | L587–587 |
| {Binding ValueOptions} | L594–594 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L595–595 |
| {Binding UsesSelectionEditor} | L607–607 |
| {Binding IsColorSetting} | L627–627 |
| {Binding ColorBrush} | L639–639 |
| {Binding Value} | L642–642 |
| {Binding Value} | L646–646 |
| {Binding UsesSelectionEditor} | L655–655 |
| {Binding IsColorSetting} | L658–658 |
| {Binding ValueOptions} | L665–665 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L666–666 |
| {Binding UsesSelectionEditor} | L678–678 |
| {Binding Unit} | L689–689 |
| {Binding Description} | L690–690 |
| {Binding CurrentScreen.Setting.IsInterfaceTab, Converter={StaticResource BooleanToVisibilityConverter}} | L697–697 |
| {Binding CurrentScreen.Setting.InterfaceRows} | L704–704 |
| {Binding CurrentScreen.Setting.SelectedInterfaceRow, Mode=TwoWay} | L705–705 |
| {Binding No, Mode=OneWay} | L754–754 |
| {Binding TypeOptions} | L758–758 |
| {Binding Type, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L758–758 |
| {Binding DeviceOptions} | L760–760 |
| {Binding Device, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L760–760 |
| {Binding Number} | L761–761 |
| {Binding NickName} | L762–762 |
| {Binding SystemSection} | L763–763 |
| {Binding AutoConnectionOptions} | L764–764 |
| {Binding AutoConnection, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L764–764 |
| {Binding AutoConnectionOptions} | L765–765 |
| {Binding Simul, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L765–765 |
| {Binding Arg1} | L766–766 |
| {Binding Arg2} | L767–767 |
| {Binding Arg3} | L768–768 |
| {Binding Arg4} | L769–769 |
| {Binding Arg5} | L770–770 |
| {Binding CurrentScreen.Setting.ChangeHistory} | L804–804 |
| {Binding Time} | L811–811 |
| {Binding User} | L812–812 |
| {Binding Tab} | L813–813 |
| {Binding Parameter} | L814–814 |
| {Binding Before} | L815–815 |
| {Binding After} | L816–816 |
| {Binding AfterBrush} | L819–819 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CSettingView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
