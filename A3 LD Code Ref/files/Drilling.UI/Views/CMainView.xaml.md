# Drilling.UI/Views/CMainView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 83ab997b8bfd8eaf8fdc5d263ed3af8a3f140ef5fa66320235db21319814ec2f |
| 파일 분류 | code |
| 원본 크기/행 | 62,905 bytes / 824 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CMainView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/222934e72ed1e28d4044.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CMainView.xaml.cs |
| 이름 있는 요소 | TopStatusRow, HeadStatusPanel, SequenceStatusPanel, SequenceStatusView, InterlockStatusPanel, InterlockGrid, BottomStatusRow, ParameterStatusPanel, MainParameterTabs, RunOptionView, ProtectWindowView, ScannerStatusWorkspace, ScannerHeadSelector, ScannerAxisCards, AutomationStatusPanel |
| 이벤트 개수 | 1 |
| Binding 표현 개수 | 106 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| TopStatusRow | L218–218 |
| HeadStatusPanel | L224–224 |
| SequenceStatusPanel | L239–239 |
| SequenceStatusView | L240–240 |
| InterlockStatusPanel | L242–242 |
| InterlockGrid | L245–245 |
| BottomStatusRow | L289–289 |
| ParameterStatusPanel | L294–294 |
| MainParameterTabs | L301–301 |
| RunOptionView | L323–323 |
| ProtectWindowView | L325–325 |
| ScannerStatusWorkspace | L712–712 |
| ScannerHeadSelector | L734–734 |
| ScannerAxisCards | L749–749 |
| AutomationStatusPanel | L819–819 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| Click | OpenInterlockDetailsDialog | L254–254 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding StatusDetail} | L57–57 |
| {Binding HeadName} | L72–72 |
| {Binding ShotCountText} | L77–77 |
| {Binding StatusBrush} | L84–84 |
| {Binding Status} | L88–88 |
| {Binding StatusTextBrush} | L91–91 |
| {Binding CurrentScreen.MainOperating.HeadPreviews} | L231–231 |
| {Binding CurrentScreen.MainOperating.SequenceStatus} | L240–240 |
| {Binding CurrentScreen.MainOperating.InterlockItems} | L245–245 |
| {Binding Item} | L254–254 |
| {Binding State} | L279–279 |
| {Binding StateBrush} | L279–279 |
| {Binding CurrentScreen.MainOperating.ParameterTabs} | L302–302 |
| {Binding Name} | L311–311 |
| {Binding DataContext.CurrentScreen.MainOperating.SelectParameterTabCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L312–312 |
| {Binding Key} | L313–313 |
| {Binding BackgroundBrush} | L314–314 |
| {Binding BorderBrush} | L315–315 |
| {Binding TextBrush} | L316–316 |
| {Binding CurrentScreen.MainOperating.RunOptions} | L323–323 |
| {Binding PanelVisibility} | L324–324 |
| {Binding CurrentScreen.MainOperating.ProtectWindow} | L325–325 |
| {Binding PanelVisibility, FallbackValue=Collapsed, TargetNullValue=Collapsed} | L326–326 |
| {Binding CurrentScreen.MainOperating.HeadParameters} | L327–327 |
| {Binding CurrentScreen.MainOperating.HeadParameterVisibility} | L328–328 |
| {Binding Head} | L334–334 |
| {Binding Power, StringFormat=F2} | L335–335 |
| {Binding Frequency, StringFormat=F1} | L336–336 |
| {Binding Shot} | L337–337 |
| {Binding JumpSpeed, StringFormat=F0} | L338–338 |
| {Binding DoeZPosition, StringFormat=F3} | L339–339 |
| {Binding CurrentScreen.MainOperating.OpticParameterVisibility} | L343–343 |
| {Binding CurrentScreen.MainOperating.OpticStatusTabs} | L350–350 |
| {Binding Name} | L358–358 |
| {Binding DataContext.CurrentScreen.MainOperating.SelectOpticStatusCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L359–359 |
| {Binding Key} | L360–360 |
| {Binding BackgroundBrush} | L361–361 |
| {Binding BorderBrush} | L362–362 |
| {Binding TextBrush} | L363–363 |
| {Binding CurrentScreen.MainOperating.OpticParameterGroups} | L371–371 |
| {Binding Device} | L382–382 |
| {Binding Items} | L393–393 |
| {Binding Item} | L404–404 |
| {Binding Current} | L407–407 |
| {Binding RecipeTarget} | L410–410 |
| {Binding StateBrush} | L421–421 |
| {Binding State} | L422–422 |
| {Binding CurrentScreen.MainOperating.OpticLaserVisibility} | L444–444 |
| {Binding CurrentScreen.MainOperating.OpticHeadParameters} | L456–456 |
| {Binding Head} | L470–470 |
| {Binding LaserPower} | L491–491 |
| {Binding LaserPowerBrush} | L492–492 |
| {Binding LaserShutter} | L499–499 |
| {Binding LaserShutterBrush} | L500–500 |
| {Binding LaserGate} | L507–507 |
| {Binding LaserGateBrush} | L508–508 |
| {Binding CurrentScreen.MainOperating.OpticAttenuatorVisibility} | L521–521 |
| {Binding CurrentScreen.MainOperating.OpticHeadParameters} | L533–533 |
| {Binding Head} | L547–547 |
| {Binding AttenuatorCurrent} | L567–567 |
| {Binding AttenuatorStateBrush} | L569–569 |
| {Binding AttenuatorTarget} | L575–575 |
| {Binding CurrentScreen.MainOperating.OpticBetVisibility} | L590–590 |
| {Binding CurrentScreen.MainOperating.OpticHeadParameters} | L602–602 |
| {Binding Head} | L616–616 |
| {Binding BetMagnificationCurrentStep} | L646–646 |
| {Binding BetStateBrush} | L648–648 |
| {Binding BetMagnificationTargetStep} | L651–651 |
| {Binding BetDivergenceCurrentStep} | L659–659 |
| {Binding BetStateBrush} | L661–661 |
| {Binding BetDivergenceTargetStep} | L664–664 |
| {Binding CurrentScreen.MainOperating.MotorStatusVisibility} | L679–679 |
| {Binding CurrentScreen.MainOperating.MotorStatusItems} | L680–680 |
| {Binding Name} | L688–688 |
| {Binding Position} | L689–689 |
| {Binding PositionMessage} | L692–692 |
| {Binding FPosition} | L696–696 |
| {Binding FPositionMessage} | L699–699 |
| {Binding Speed} | L703–703 |
| {Binding SpeedMessage} | L706–706 |
| {Binding CurrentScreen.MainOperating.ScannerStatusVisibility} | L712–712 |
| {Binding Text, RelativeSource={RelativeSource Self}} | L727–727 |
| {Binding CurrentScreen.MainOperating.ScannerStatusHeadTabs} | L735–735 |
| {Binding Name} | L741–741 |
| {Binding DataContext.CurrentScreen.MainOperating.SelectScannerStatusHeadCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L742–742 |
| {Binding Key} | L743–743 |
| {Binding BackgroundBrush} | L744–744 |
| {Binding BorderBrush} | L744–744 |
| {Binding TextBrush} | L744–744 |
| {Binding CurrentScreen.MainOperating.ScannerStatusItems} | L750–750 |
| {Binding Axis} | L779–779 |
| {Binding AxisNo} | L780–780 |
| {Binding Position} | L784–784 |
| {Binding AuxFeedback} | L787–787 |
| {Binding CurrentFeedback} | L790–790 |
| {Binding GalvoTemperature} | L793–793 |
| {Binding GalvoLaserOutputRaw} | L796–796 |
| {Binding Able} | L799–799 |
| {Binding AbleBrush} | L799–799 |
| {Binding Home} | L802–802 |
| {Binding HomeBrush} | L802–802 |
| {Binding Fault} | L805–805 |
| {Binding FaultBrush} | L805–805 |
| {Binding Error} | L808–808 |
| {Binding ErrorBrush} | L808–808 |
| {Binding CurrentScreen.MainOperating.AutomationControllerStatusItems} | L820–820 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CMainView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
