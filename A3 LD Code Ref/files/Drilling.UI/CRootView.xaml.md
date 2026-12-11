# Drilling.UI/CRootView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 0e296c8c36f52d83394f7c7072538d5fbc2113b919af4fc1d20bb622a5f735ad |
| 파일 분류 | code |
| 원본 크기/행 | 23,720 bytes / 403 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/CRootView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../diagrams/files/63240e51bab2faaefc0a.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/CRootView.xaml.cs |
| 이름 있는 요소 | HeaderContextCard, HeaderContextName, HeaderCommunicationCard, StageSimulationButton |
| 이벤트 개수 | 0 |
| Binding 표현 개수 | 48 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| HeaderContextCard | L56–56 |
| HeaderContextName | L72–72 |
| HeaderCommunicationCard | L114–114 |
| StageSimulationButton | L249–249 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding CardBrush} | L61–61 |
| {Binding Open} | L65–65 |
| {Binding Name} | L73–73 |
| {Binding CardTextBrush} | L75–75 |
| {Binding CardTextBrush} | L81–81 |
| {Binding DisplayValue} | L84–84 |
| {Binding CardTextBrush} | L86–86 |
| {Binding Name} | L94–94 |
| {Binding Name} | L97–97 |
| {Binding Name} | L104–104 |
| {Binding IsMouseOver, ElementName=HeaderContextCard} | L105–105 |
| {Binding CardBrush} | L119–119 |
| {Binding Open} | L124–124 |
| {Binding Name} | L126–126 |
| {Binding CardTextBrush} | L129–129 |
| {Binding ClientConnectionText} | L134–134 |
| {Binding CardTextBrush} | L138–138 |
| {Binding HasClientConnectionText, Converter={StaticResource BooleanToVisibilityConverter}} | L141–141 |
| {Binding SoftwareVersion, Mode=OneTime} | L184–184 |
| {Binding HeaderContextStatusItems} | L191–191 |
| {Binding HeaderCommunicationStatusItems} | L203–203 |
| {Binding ThemeToggleText} | L218–218 |
| {Binding ToggleThemeCommand} | L219–219 |
| {Binding ThemeModeText} | L223–223 |
| {Binding CurrentDateText} | L225–225 |
| {Binding CurrentTimeText} | L228–228 |
| {Binding MelsecSimulatorVisibility} | L250–250 |
| {Binding OpenMelsecStageSimulationCommand} | L255–255 |
| {Binding Menus} | L265–265 |
| {Binding NavigationSelectedMenu} | L266–266 |
| {Binding IsEnabled} | L281–281 |
| {Binding RelativeSource={RelativeSource AncestorType=ListBoxItem}, Path=Background} | L295–295 |
| {Binding RelativeSource={RelativeSource AncestorType=ListBoxItem}, Path=IsSelected} | L301–301 |
| {Binding RelativeSource={RelativeSource AncestorType=ListBoxItem}, Path=IsSelected} | L317–317 |
| {Binding Name} | L326–326 |
| {Binding RelativeSource={RelativeSource AncestorType=ListBoxItem}, Path=Foreground} | L329–329 |
| {Binding CurrentScreen.IsMainLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L341–341 |
| {Binding CurrentScreen.IsManualLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L342–342 |
| {Binding CurrentScreen.IsRecipeLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L343–343 |
| {Binding CurrentScreen.IsSettingLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L344–344 |
| {Binding CurrentScreen.IsAlarmLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L345–345 |
| {Binding CurrentScreen.IsMonitorLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L346–346 |
| {Binding CurrentScreen.IsCorrectionLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L347–347 |
| {Binding CurrentScreen.IsPmLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L348–348 |
| {Binding CurrentScreen.IsGenericLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L349–349 |
| {Binding FooterStatusItems} | L376–376 |
| {Binding Value} | L386–386 |
| {Binding AccentBrush} | L387–387 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../annotated/Drilling.UI/CRootView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
