# Drilling.UI/CRootView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 462e4eb58f76bf8d1eb08d4ab6cb2a6971b0dd629c20fac8e8b19f73066e8b0b |
| 파일 분류 | code |
| 원본 크기/행 | 27,038 bytes / 456 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/CRootView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../diagrams/files/63240e51bab2faaefc0a.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/CRootView.xaml.cs |
| 이름 있는 요소 | HeaderContextCard, HeaderContextName, HeaderCommunicationCard, StageSimulationButton |
| 이벤트 개수 | 0 |
| Binding 표현 개수 | 52 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| HeaderContextCard | L89–89 |
| HeaderContextName | L105–105 |
| HeaderCommunicationCard | L147–147 |
| StageSimulationButton | L302–302 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding CardBrush} | L94–94 |
| {Binding Open} | L98–98 |
| {Binding Name} | L106–106 |
| {Binding CardTextBrush} | L108–108 |
| {Binding CardTextBrush} | L114–114 |
| {Binding DisplayValue} | L117–117 |
| {Binding CardTextBrush} | L119–119 |
| {Binding Name} | L127–127 |
| {Binding Name} | L130–130 |
| {Binding Name} | L137–137 |
| {Binding IsMouseOver, ElementName=HeaderContextCard} | L138–138 |
| {Binding CardBrush} | L152–152 |
| {Binding Open} | L157–157 |
| {Binding CanNavigate, Converter={StaticResource BooleanToVisibilityConverter}} | L166–166 |
| {Binding Previous} | L167–167 |
| {Binding Name} | L172–172 |
| {Binding CardTextBrush} | L175–175 |
| {Binding PageText} | L180–180 |
| {Binding CardTextBrush} | L184–184 |
| {Binding CanNavigate, Converter={StaticResource BooleanToVisibilityConverter}} | L187–187 |
| {Binding CanNavigate, Converter={StaticResource BooleanToVisibilityConverter}} | L192–192 |
| {Binding Next} | L193–193 |
| {Binding SoftwareVersion, Mode=OneTime} | L237–237 |
| {Binding HeaderContextStatusItems} | L244–244 |
| {Binding HeaderCommunicationStatusItems} | L256–256 |
| {Binding ThemeToggleText} | L271–271 |
| {Binding ToggleThemeCommand} | L272–272 |
| {Binding ThemeModeText} | L276–276 |
| {Binding CurrentDateText} | L278–278 |
| {Binding CurrentTimeText} | L281–281 |
| {Binding MelsecSimulatorVisibility} | L303–303 |
| {Binding OpenMelsecStageSimulationCommand} | L308–308 |
| {Binding Menus} | L318–318 |
| {Binding NavigationSelectedMenu} | L319–319 |
| {Binding IsEnabled} | L334–334 |
| {Binding RelativeSource={RelativeSource AncestorType=ListBoxItem}, Path=Background} | L348–348 |
| {Binding RelativeSource={RelativeSource AncestorType=ListBoxItem}, Path=IsSelected} | L354–354 |
| {Binding RelativeSource={RelativeSource AncestorType=ListBoxItem}, Path=IsSelected} | L370–370 |
| {Binding Name} | L379–379 |
| {Binding RelativeSource={RelativeSource AncestorType=ListBoxItem}, Path=Foreground} | L382–382 |
| {Binding CurrentScreen.IsMainLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L394–394 |
| {Binding CurrentScreen.IsManualLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L395–395 |
| {Binding CurrentScreen.IsRecipeLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L396–396 |
| {Binding CurrentScreen.IsSettingLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L397–397 |
| {Binding CurrentScreen.IsAlarmLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L398–398 |
| {Binding CurrentScreen.IsMonitorLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L399–399 |
| {Binding CurrentScreen.IsCorrectionLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L400–400 |
| {Binding CurrentScreen.IsPmLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L401–401 |
| {Binding CurrentScreen.IsGenericLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L402–402 |
| {Binding FooterStatusItems} | L429–429 |
| {Binding Value} | L439–439 |
| {Binding AccentBrush} | L440–440 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../annotated/Drilling.UI/CRootView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
