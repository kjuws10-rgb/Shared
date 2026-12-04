# Drilling.UI/Views/CSettingView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 77ed2e4e8981ea37ccdfafd36498882c9f997bfd30850aaf794900691fbe7cfc |
| 파일 분류 | code |
| 원본 크기/행 | 72,076 bytes / 892 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CSettingView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/3988d40be91b2fb1636e.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CSettingView.xaml.cs |
| 이름 있는 요소 | ButtonChrome, ButtonContent, ItemBorder, ToggleButton, Shell, PART_Popup, SettingEditorPanel, ParameterGrid, InterfaceGrid, HistoryPanel, HistoryExpandButton, ChangeHistoryGrid |
| 이벤트 개수 | 15 |
| Binding 표현 개수 | 89 |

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
| ParameterGrid | L594–594 |
| InterfaceGrid | L765–765 |
| HistoryPanel | L843–843 |
| HistoryExpandButton | L860–860 |
| ChangeHistoryGrid | L865–865 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| PreviewMouseDown | CommitSettingGridEdits | L514–514 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | CommitSettingGridEdits | L515–515 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenParameterValueInput | L611–611 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenParameterValueInput | L641–641 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenParameterValueInput | L682–682 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenParameterValueInput | L712–712 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L823–823 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L824–824 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L825–825 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L828–828 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L829–829 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L830–830 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L831–831 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | OpenInterfaceValueInput | L832–832 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ToggleHistory_Click | L861–861 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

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
| {Binding CurrentScreen.Setting.CanOperateSelectedInterface} | L462–462 |
| {Binding CurrentScreen.Setting.ConnectInterfaceCommand} | L463–463 |
| {Binding CurrentScreen.Setting.IsInterfaceTab, Converter={StaticResource BooleanToVisibilityConverter}} | L464–464 |
| {Binding CurrentScreen.Setting.CanOperateSelectedInterface} | L488–488 |
| {Binding CurrentScreen.Setting.DisconnectInterfaceCommand} | L489–489 |
| {Binding CurrentScreen.Setting.IsInterfaceTab, Converter={StaticResource BooleanToVisibilityConverter}} | L490–490 |
| {Binding CurrentScreen.Setting.SaveCommand} | L516–516 |
| {Binding CurrentScreen.Setting.IsInterfaceTab, Converter={StaticResource BooleanToVisibilityConverter}} | L532–532 |
| {Binding CurrentScreen.Setting.ReloadCommand} | L536–536 |
| {Binding CurrentScreen.Setting.HeadFilterItems} | L564–564 |
| {Binding CurrentScreen.Setting.IsHeadFilterVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L565–565 |
| {Binding Name} | L573–573 |
| {Binding DataContext.CurrentScreen.Setting.SelectHeadCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L576–576 |
| {Binding Name} | L577–577 |
| {Binding IsSelected} | L581–581 |
| {Binding CurrentScreen.Setting.ParameterRows} | L596–596 |
| {Binding CurrentScreen.Setting.IsParameterTab, Converter={StaticResource BooleanToVisibilityConverter}} | L602–602 |
| {Binding Group} | L604–604 |
| {Binding HeadFilter} | L605–605 |
| {Binding Parameter} | L606–606 |
| {Binding IsColorSetting} | L618–618 |
| {Binding ColorBrush} | L630–630 |
| {Binding Value} | L633–633 |
| {Binding Value} | L637–637 |
| {Binding UsesSelectionEditor} | L646–646 |
| {Binding IsColorSetting} | L649–649 |
| {Binding ValueOptions} | L656–656 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L657–657 |
| {Binding UsesSelectionEditor} | L669–669 |
| {Binding IsColorSetting} | L689–689 |
| {Binding ColorBrush} | L701–701 |
| {Binding Value} | L704–704 |
| {Binding Value} | L708–708 |
| {Binding UsesSelectionEditor} | L717–717 |
| {Binding IsColorSetting} | L720–720 |
| {Binding ValueOptions} | L727–727 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L728–728 |
| {Binding UsesSelectionEditor} | L740–740 |
| {Binding Unit} | L751–751 |
| {Binding Description} | L752–752 |
| {Binding CurrentScreen.Setting.IsInterfaceTab, Converter={StaticResource BooleanToVisibilityConverter}} | L759–759 |
| {Binding CurrentScreen.Setting.InterfaceRows} | L766–766 |
| {Binding CurrentScreen.Setting.SelectedInterfaceRow, Mode=TwoWay} | L767–767 |
| {Binding No, Mode=OneWay} | L816–816 |
| {Binding TypeOptions} | L820–820 |
| {Binding Type, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L820–820 |
| {Binding DeviceOptions} | L822–822 |
| {Binding Device, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L822–822 |
| {Binding Number} | L823–823 |
| {Binding NickName} | L824–824 |
| {Binding SystemSection} | L825–825 |
| {Binding AutoConnectionOptions} | L826–826 |
| {Binding AutoConnection, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L826–826 |
| {Binding AutoConnectionOptions} | L827–827 |
| {Binding Simul, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L827–827 |
| {Binding Arg1} | L828–828 |
| {Binding Arg2} | L829–829 |
| {Binding Arg3} | L830–830 |
| {Binding Arg4} | L831–831 |
| {Binding Arg5} | L832–832 |
| {Binding CurrentScreen.Setting.ChangeHistory} | L866–866 |
| {Binding Time} | L873–873 |
| {Binding User} | L874–874 |
| {Binding Tab} | L875–875 |
| {Binding Parameter} | L876–876 |
| {Binding Before} | L877–877 |
| {Binding After} | L878–878 |
| {Binding AfterBrush} | L881–881 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CSettingView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
