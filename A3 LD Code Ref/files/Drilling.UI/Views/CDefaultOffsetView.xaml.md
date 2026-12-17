# Drilling.UI/Views/CDefaultOffsetView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | 4ed875904ff30cbb6b09f7ea030cdc7bb753fab8964e2153738b62e94bf1daa3 |
| 파일 분류 | code |
| 원본 크기/행 | 27,734 bytes / 248 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CDefaultOffsetView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/d5f0698c9e2e9b6d9d78.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CDefaultOffsetView.xaml.cs |
| 이름 있는 요소 | DefaultLayoutRoot, RecipeRow, ProgressRow, DefaultRecipeName, DefaultPreviewPanel, DefaultHeadSelector, DefaultGlassPreview, DefaultBeamPreview, PositionRow, ActionRow, ApplyRow, DefaultActionPanel, DefaultExecutionMode, DefaultResultPanel, ResultTitleRow, DefaultHeadResults |
| 이벤트 개수 | 0 |
| Binding 표현 개수 | 70 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| DefaultLayoutRoot | L59–59 |
| RecipeRow | L60–60 |
| ProgressRow | L60–60 |
| DefaultRecipeName | L65–65 |
| DefaultPreviewPanel | L74–74 |
| DefaultHeadSelector | L78–78 |
| DefaultGlassPreview | L100–100 |
| DefaultBeamPreview | L114–114 |
| PositionRow | L143–143 |
| ActionRow | L143–143 |
| ApplyRow | L143–143 |
| DefaultActionPanel | L162–162 |
| DefaultExecutionMode | L169–169 |
| DefaultResultPanel | L182–182 |
| ResultTitleRow | L184–184 |
| DefaultHeadResults | L189–189 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding IsCompact, RelativeSource={RelativeSource AncestorType=UserControl}} | L19–19 |
| {Binding ActionCommand} | L34–34 |
| {Binding IsCompact, RelativeSource={RelativeSource AncestorType=UserControl}} | L41–41 |
| {Binding IsCompact, RelativeSource={RelativeSource AncestorType=UserControl}} | L48–48 |
| {Binding EmptyXY} | L51–51 |
| {Binding IsCompact, RelativeSource={RelativeSource AncestorType=UserControl}} | L52–52 |
| {Binding Measured} | L54–54 |
| {Binding IsCompact, RelativeSource={RelativeSource AncestorType=UserControl}} | L54–54 |
| {Binding CompactMeasured} | L54–54 |
| {Binding Target} | L55–55 |
| {Binding IsCompact, RelativeSource={RelativeSource AncestorType=UserControl}} | L55–55 |
| {Binding CompactTarget} | L55–55 |
| {Binding Recommended} | L56–56 |
| {Binding IsCompact, RelativeSource={RelativeSource AncestorType=UserControl}} | L56–56 |
| {Binding CompactRecommended} | L56–56 |
| {Binding Delta} | L57–57 |
| {Binding IsCompact, RelativeSource={RelativeSource AncestorType=UserControl}} | L57–57 |
| {Binding CompactDelta} | L57–57 |
| {Binding RecipeName} | L65–65 |
| {Binding State} | L67–67 |
| {Binding Heads} | L78–78 |
| {Binding Name} | L81–81 |
| {Binding Background} | L81–81 |
| {Binding Foreground} | L81–81 |
| {Binding DataContext.SelectHeadCommand, RelativeSource={RelativeSource AncestorType=ItemsControl}} | L83–83 |
| {Binding HeadNo} | L83–83 |
| {Binding Detail} | L83–83 |
| {Binding SelectedHeadTitle} | L88–88 |
| {Binding MachiningPositionText} | L89–89 |
| {Binding MachiningPositionBrush} | L89–89 |
| {Binding MachiningPositionDetail} | L89–89 |
| {Binding GlassImage} | L102–102 |
| {Binding Camera} | L103–103 |
| {Binding BeamImage} | L114–114 |
| {Binding GeometryText} | L117–117 |
| {Binding GeometryText} | L117–117 |
| {Binding BeamSummary} | L128–128 |
| {Binding PatternCaption} | L129–129 |
| {Binding MeasuredCenter} | L133–133 |
| {Binding CenterError} | L134–134 |
| {Binding ModeBrush} | L149–149 |
| {Binding Mode} | L150–150 |
| {Binding BoardReference} | L154–154 |
| {Binding StageY} | L155–155 |
| {Binding StageYF} | L156–156 |
| {Binding ReviewX} | L157–157 |
| {Binding ReviewXF} | L158–158 |
| {Binding ExecutionModes} | L169–169 |
| {Binding ExecutionMode, Mode=TwoWay} | L169–169 |
| {Binding CanSelect} | L169–169 |
| {Binding HeadMeasurementSummary} | L187–187 |
| {Binding Heads} | L189–189 |
| {Binding SelectedHead, Mode=TwoWay} | L189–189 |
| {Binding Detail} | L201–201 |
| {Binding Name} | L206–206 |
| {Binding State} | L207–207 |
| {Binding StateBrush} | L207–207 |
| {Binding Current} | L211–211 |
| {Binding IsCompact, RelativeSource={RelativeSource AncestorType=UserControl}} | L212–212 |
| {Binding CompactCurrent} | L212–212 |
| {Binding Steps} | L233–233 |
| {Binding Background} | L236–236 |
| {Binding Order} | L238–238 |
| {Binding Foreground} | L238–238 |
| {Binding Name} | L239–239 |
| {Binding Foreground} | L239–239 |
| {Binding State} | L240–240 |
| {Binding Foreground} | L240–240 |
| {Binding StatusText} | L245–245 |
| {Binding StatusText} | L245–245 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CDefaultOffsetView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
