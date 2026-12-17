# Drilling.UI/Views/CManualPowerStageView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | 1f386deef010d2a84aa7307985f360bc06a778ff706ca0bea6893f2037597b36 |
| 파일 분류 | code |
| 원본 크기/행 | 17,617 bytes / 199 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualPowerStageView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/a7e4a521c72e5a68a964.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CManualPowerStageView.xaml.cs |
| 이름 있는 요소 | ButtonBorder, StageMotionContent |
| 이벤트 개수 | 19 |
| Binding 표현 개수 | 37 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| ButtonBorder | L38–38 |
| StageMotionContent | L67–67 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| Loaded | ViewLoaded | L4–4 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Unloaded | ViewUnloaded | L4–4 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| IsVisibleChanged | ViewVisibilityChanged | L4–4 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| DataContextChanged | ViewDataContextChanged | L5–5 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | JogMouseDown | L58–58 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | JogMouseUp | L59–59 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | JogLostCapture | L60–60 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewKeyDown | JogKeyDown | L61–61 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewKeyUp | JogKeyUp | L62–62 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostKeyboardFocus | JogLostKeyboardFocus | L63–63 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | JogClick | L64–64 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenPositionInput | L132–132 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenPositionInput | L134–134 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenPositionInput | L151–151 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenPositionInput | L153–153 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Checked | JogModeChanged | L165–165 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Unchecked | JogModeChanged | L165–165 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenJogStepInput | L176–176 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenJogStepInput | L183–183 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding CanJog} | L57–57 |
| {Binding ModeBackground} | L72–72 |
| {Binding ModeBackground} | L72–72 |
| {Binding Mode} | L73–73 |
| {Binding StatusText} | L77–77 |
| {Binding Axes} | L78–78 |
| {Binding Name} | L94–94 |
| {Binding Position} | L97–97 |
| {Binding PositionMessage} | L101–101 |
| {Binding FPosition} | L104–104 |
| {Binding FPositionMessage} | L108–108 |
| {Binding Speed} | L111–111 |
| {Binding SpeedMessage} | L115–115 |
| {Binding Axes} | L129–129 |
| {Binding Name} | L131–131 |
| {Binding Absolute} | L132–132 |
| {Binding DataContext.CanEdit, RelativeSource={RelativeSource AncestorType=UserControl}} | L133–133 |
| {Binding AbsoluteSpeed} | L134–134 |
| {Binding DataContext.CanEdit, RelativeSource={RelativeSource AncestorType=UserControl}} | L135–135 |
| {Binding AbsoluteCommand} | L136–136 |
| {Binding Axes} | L148–148 |
| {Binding Name} | L150–150 |
| {Binding Relative} | L151–151 |
| {Binding DataContext.CanEdit, RelativeSource={RelativeSource AncestorType=UserControl}} | L152–152 |
| {Binding RelativeSpeed} | L153–153 |
| {Binding DataContext.CanEdit, RelativeSource={RelativeSource AncestorType=UserControl}} | L154–154 |
| {Binding RelativeCommand} | L155–155 |
| {Binding IsStepJogEnabled, Mode=TwoWay} | L164–164 |
| {Binding CanEdit} | L164–164 |
| {Binding IsStepJogEnabled, Converter={StaticResource StepJogVisibility}} | L174–174 |
| {Binding JogStepDistance} | L176–176 |
| {Binding CanEdit} | L178–178 |
| {Binding IsStepJogEnabled, Converter={StaticResource StepJogVisibility}} | L181–181 |
| {Binding JogStepSpeed} | L183–183 |
| {Binding CanEdit} | L185–185 |
| {Binding JogHint} | L194–194 |
| {Binding StopCommand} | L197–197 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualPowerStageView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
