# Drilling.UI/Views/CPicoMotorMonitorView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | 7e3d629ffbe0547e955aae0e00265c6014df41df482b57f0d825ad6581c522b3 |
| 파일 분류 | code |
| 원본 크기/행 | 49,658 bytes / 763 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CPicoMotorMonitorView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/2b7905d31fb5d868edfe.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CPicoMotorMonitorView.xaml.cs |
| 이름 있는 요소 | InputBorder, DoeOperationLockButton |
| 이벤트 개수 | 12 |
| Binding 표현 개수 | 76 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| InputBorder | L171–171 |
| DoeOperationLockButton | L228–228 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| PreviewMouseLeftButtonDown | PicoMonitorPreviewMouseLeftButtonDown | L5–5 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostKeyboardFocus | PicoValueEditorLostKeyboardFocus | L149–149 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | DoeOperationLockClick | L229–229 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenPicoValueInput | L364–364 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenPicoValueInput | L408–408 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseDown | PicoJogButtonPreviewMouseDown | L509–509 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseUp | PicoJogButtonPreviewMouseUp | L510–510 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | PicoJogButtonMouseLeave | L511–511 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenPicoValueInput | L594–594 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenPicoValueInput | L611–611 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenPicoValueInput | L722–722 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenPicoValueInput | L730–730 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding CurrentScreen.Monitor.IsDoeOperationUnlocked, FallbackValue=False} | L9–9 |
| {Binding CurrentScreen.Monitor.IsPicoMotor, Converter={StaticResource BooleanToVisibilityConverter}} | L186–186 |
| {Binding CurrentScreen.Monitor.StatusRows} | L205–205 |
| {Binding Item} | L212–212 |
| {Binding Value} | L213–213 |
| {Binding Unit} | L214–214 |
| {Binding State} | L215–215 |
| {Binding CurrentScreen.Monitor.TiltLockText} | L229–229 |
| {Binding CurrentScreen.Monitor.PicoConnectionButtons} | L251–251 |
| {Binding BackgroundBrush} | L261–261 |
| {Binding BorderBrush} | L262–262 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L263–263 |
| {Binding} | L264–264 |
| {Binding Label} | L265–265 |
| {Binding CurrentScreen.Monitor.PicoMotorSelectButtons} | L284–284 |
| {Binding BackgroundBrush} | L295–295 |
| {Binding BorderBrush} | L296–296 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L297–297 |
| {Binding} | L298–298 |
| {Binding Label} | L299–299 |
| {Binding CurrentScreen.Monitor.OperationFields[0].Value} | L344–344 |
| {Binding CurrentScreen.Monitor.OperationFields[1].Value} | L362–362 |
| {Binding CurrentScreen.Monitor.OperationFields[1]} | L363–363 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L375–375 |
| {Binding CurrentScreen.Monitor.OperationFields[2].Value} | L388–388 |
| {Binding CurrentScreen.Monitor.OperationFields[3].Value} | L406–406 |
| {Binding CurrentScreen.Monitor.OperationFields[3]} | L407–407 |
| {Binding CurrentScreen.Monitor.ExecuteOperationCommand} | L418–418 |
| {Binding CurrentScreen.Monitor.PicoMotionStopButtons} | L460–460 |
| {Binding BackgroundBrush} | L465–465 |
| {Binding BorderBrush} | L466–466 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L467–467 |
| {Binding} | L468–468 |
| {Binding Label} | L469–469 |
| {Binding CurrentScreen.Monitor.PicoMotionMoveButtons} | L476–476 |
| {Binding BackgroundBrush} | L486–486 |
| {Binding BorderBrush} | L487–487 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L488–488 |
| {Binding} | L489–489 |
| {Binding Label} | L490–490 |
| {Binding CurrentScreen.Monitor.PicoMotionJogButtons} | L497–497 |
| {Binding BackgroundBrush} | L507–507 |
| {Binding BorderBrush} | L508–508 |
| {Binding Label} | L512–512 |
| {Binding CurrentScreen.Monitor.PicoMotionRelButtons} | L519–519 |
| {Binding BackgroundBrush} | L529–529 |
| {Binding BorderBrush} | L531–531 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L532–532 |
| {Binding} | L533–533 |
| {Binding Label} | L534–534 |
| {Binding CurrentScreen.Monitor.OperationFields[4].Value} | L574–574 |
| {Binding CurrentScreen.Monitor.OperationFields[6].Value} | L592–592 |
| {Binding CurrentScreen.Monitor.OperationFields[6]} | L593–593 |
| {Binding CurrentScreen.Monitor.OperationFields[5].Value} | L609–609 |
| {Binding CurrentScreen.Monitor.OperationFields[5]} | L610–610 |
| {Binding CurrentScreen.Monitor.ParameterRows} | L644–644 |
| {Binding Parameter} | L651–651 |
| {Binding Value} | L652–652 |
| {Binding State} | L653–653 |
| {Binding CurrentScreen.Monitor.PicoAllMotorSelectButtons} | L689–689 |
| {Binding BackgroundBrush} | L703–703 |
| {Binding BorderBrush} | L704–704 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L705–705 |
| {Binding} | L706–706 |
| {Binding Label} | L707–707 |
| {Binding CurrentScreen.Monitor.OperationFields[7].Value} | L715–715 |
| {Binding CurrentScreen.Monitor.OperationFields[8].Value} | L720–720 |
| {Binding CurrentScreen.Monitor.OperationFields[8]} | L721–721 |
| {Binding CurrentScreen.Monitor.OperationFields[9].Value} | L728–728 |
| {Binding CurrentScreen.Monitor.OperationFields[9]} | L729–729 |
| {Binding CurrentScreen.Monitor.PicoAllMotorCommandButtons} | L739–739 |
| {Binding BackgroundBrush} | L749–749 |
| {Binding BorderBrush} | L750–750 |
| {Binding DataContext.CurrentScreen.Monitor.ExecuteOperationCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L751–751 |
| {Binding} | L752–752 |
| {Binding Label} | L753–753 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CPicoMotorMonitorView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
