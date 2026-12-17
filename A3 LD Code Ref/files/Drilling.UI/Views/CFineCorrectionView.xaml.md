# Drilling.UI/Views/CFineCorrectionView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | df37029fef5f554490048a4762d249de8c7861e265e803ecedbdcb4158d899bc |
| 파일 분류 | code |
| 원본 크기/행 | 18,310 bytes / 162 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CFineCorrectionView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/a75274fee1af58f6dc96.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CFineCorrectionView.xaml.cs |
| 이름 있는 요소 | GlassPreview |
| 이벤트 개수 | 0 |
| Binding 표현 개수 | 53 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| GlassPreview | L56–56 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding RelativeSource={RelativeSource Self}, Path=Tag} | L18–18 |
| {Binding StateBrush} | L37–37 |
| {Binding RecipeName} | L62–62 |
| {Binding StageY} | L64–64 |
| {Binding StageYF} | L65–65 |
| {Binding ReviewX} | L66–66 |
| {Binding ReviewXF} | L67–67 |
| {Binding Mode} | L68–68 |
| {Binding CanConfigure} | L75–75 |
| {Binding IsOneLine} | L76–76 |
| {Binding SelectLineCountCommand} | L76–76 |
| {Binding IsThreeLine} | L77–77 |
| {Binding SelectLineCountCommand} | L77–77 |
| {Binding IsFiveLine} | L78–78 |
| {Binding SelectLineCountCommand} | L78–78 |
| {Binding IsSevenLine} | L79–79 |
| {Binding SelectLineCountCommand} | L79–79 |
| {Binding BeamNumbers} | L88–88 |
| {Binding SelectedBeam, Mode=TwoWay} | L88–88 |
| {Binding CanConfigure} | L89–89 |
| {Binding CanConfigure} | L91–91 |
| {Binding IsFlying} | L92–92 |
| {Binding SelectMethodCommand} | L92–92 |
| {Binding IsPtoP} | L93–93 |
| {Binding SelectMethodCommand} | L93–93 |
| {Binding ModelOrder} | L100–100 |
| {Binding Lines} | L102–102 |
| {Binding} | L103–103 |
| {Binding DataContext.OpenLineDetailsCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L104–104 |
| {Binding Title} | L107–107 |
| {Binding StateText} | L108–108 |
| {Binding StateBrush} | L108–108 |
| {Binding Detail} | L110–110 |
| {Binding StartStageY} | L119–119 |
| {Binding EndStageY} | L120–120 |
| {Binding StartReviewX} | L122–122 |
| {Binding EndReviewX} | L123–123 |
| {Binding ResultSummary} | L126–126 |
| {Binding NgBrush} | L126–126 |
| {Binding Statistics} | L133–133 |
| {Binding Axis} | L135–135 |
| {Binding Maximum} | L136–136 |
| {Binding Minimum} | L137–137 |
| {Binding Average} | L138–138 |
| {Binding Status} | L145–145 |
| {Binding ActionCommand} | L147–147 |
| {Binding ActionCommand} | L148–148 |
| {Binding ActionCommand} | L149–149 |
| {Binding OffsetStatus} | L151–151 |
| {Binding ActionCommand} | L153–153 |
| {Binding ActionCommand} | L154–154 |
| {Binding ActionCommand} | L155–155 |
| {Binding ActionCommand} | L157–157 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CFineCorrectionView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
