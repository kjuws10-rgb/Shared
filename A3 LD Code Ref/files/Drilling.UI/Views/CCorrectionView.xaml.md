# Drilling.UI/Views/CCorrectionView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | fb3682e5c86346a552d53a34b7be131c9e8d23020f681c862bfa4060e8dfe945 |
| 파일 분류 | code |
| 원본 크기/행 | 59,816 bytes / 916 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CCorrectionView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/59eec96a730843d69ae5.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CCorrectionView.xaml.cs |
| 이름 있는 요소 | DefaultWorkspace, CorrectionReviewTabControl, OutputViewerPreviewViewport, OutputViewerPreviewHoverTip, OutputViewerPreviewHoverTipTranslateTransform, OutputViewerPreviewHoverTipText, OutputViewerCellShotMapSurface, OutputOffsetKinds, OutputOffsetGrid |
| 이벤트 개수 | 5 |
| Binding 표현 개수 | 107 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| DefaultWorkspace | L226–226 |
| CorrectionReviewTabControl | L237–237 |
| OutputViewerPreviewViewport | L544–544 |
| OutputViewerPreviewHoverTip | L600–600 |
| OutputViewerPreviewHoverTipTranslateTransform | L612–612 |
| OutputViewerPreviewHoverTipText | L614–614 |
| OutputViewerCellShotMapSurface | L669–669 |
| OutputOffsetKinds | L712–712 |
| OutputOffsetGrid | L780–780 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| SelectionChanged | CorrectionReviewTabControl_SelectionChanged | L238–238 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseMove | OutputViewerCellPreviewLabel_MouseMove | L563–563 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | OutputViewerCellPreviewLabel_MouseLeave | L564–564 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeftButtonDown | SelectOutputViewerShotFromMap | L674–674 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| SelectionChanged | OutputOffsetGrid_SelectionChanged | L798–798 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding RelativeSource={RelativeSource Self}, Path=Tag} | L29–29 |
| {Binding Name} | L47–47 |
| {Binding XState} | L53–53 |
| {Binding XFlip} | L53–53 |
| {Binding YState} | L55–55 |
| {Binding YFlip} | L55–55 |
| {Binding XyState} | L57–57 |
| {Binding XyFlip} | L57–57 |
| {Binding IsSelected} | L115–115 |
| {Binding CurrentScreen.IsCorrectionLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L132–132 |
| {Binding CurrentScreen.Subtitle} | L141–141 |
| {Binding CurrentScreen.Correction} | L147–147 |
| {Binding CurrentScreen.Correction.IsCorrectionCommandsVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L164–164 |
| {Binding CurrentScreen.Correction.ExecuteCommand} | L167–167 |
| {Binding CurrentScreen.Correction.ExecuteCommand} | L174–174 |
| {Binding CurrentScreen.Correction.ExecuteCommand} | L181–181 |
| {Binding CurrentScreen.Correction.ExecuteCommand} | L188–188 |
| {Binding CurrentScreen.Correction.Tabs} | L197–197 |
| {Binding Name} | L206–206 |
| {Binding DataContext.CurrentScreen.Correction.SelectTabCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L207–207 |
| {Binding Name} | L208–208 |
| {Binding IsSelected} | L212–212 |
| {Binding CurrentScreen.Correction.IsDefaultTab, Converter={StaticResource BooleanToVisibilityConverter}} | L227–227 |
| {Binding CurrentScreen.Correction.DefaultOffset} | L228–228 |
| {Binding CurrentScreen.Correction.IsAlignDistortionTab, Converter={StaticResource BooleanToVisibilityConverter}} | L232–232 |
| {Binding CurrentScreen.Correction.AlignDistortion} | L234–234 |
| {Binding CurrentScreen.Correction.SelectedReviewTabIndex, Mode=TwoWay} | L239–239 |
| {Binding CurrentScreen.Correction.IsReviewCorrectionTab, Converter={StaticResource BooleanToVisibilityConverter}} | L241–241 |
| {Binding CurrentScreen.Correction.Simple} | L269–269 |
| {Binding CurrentScreen.Correction.ManualInspection} | L276–276 |
| {Binding DataContext.CurrentScreen.Review, RelativeSource={RelativeSource AncestorType={x:Type views:CCorrectionView}}} | L277–277 |
| {Binding CurrentScreen.Correction.SummaryItems} | L282–282 |
| {Binding CurrentScreen.Correction.IsOtherCorrectionTab, Converter={StaticResource BooleanToVisibilityConverter}} | L283–283 |
| {Binding Name} | L300–300 |
| {Binding Value} | L303–303 |
| {Binding ValueBrush} | L304–304 |
| {Binding CurrentScreen.Correction.IsOtherCorrectionTab, Converter={StaticResource BooleanToVisibilityConverter}} | L316–316 |
| {Binding CurrentScreen.Correction.SourceRows} | L331–331 |
| {Binding Type} | L340–340 |
| {Binding Name} | L341–341 |
| {Binding Value} | L342–342 |
| {Binding State} | L343–343 |
| {Binding StateBrush} | L346–346 |
| {Binding Source} | L351–351 |
| {Binding CurrentScreen.Correction.CandidateRows} | L365–365 |
| {Binding Item} | L374–374 |
| {Binding Target} | L375–375 |
| {Binding Value} | L376–376 |
| {Binding ValueBrush} | L379–379 |
| {Binding Unit} | L384–384 |
| {Binding State} | L385–385 |
| {Binding StateBrush} | L388–388 |
| {Binding CurrentScreen.Correction.DetailItems} | L417–417 |
| {Binding Name} | L425–425 |
| {Binding Value} | L428–428 |
| {Binding CurrentScreen.Correction.ApplyRows} | L446–446 |
| {Binding Item} | L455–455 |
| {Binding Target} | L456–456 |
| {Binding Value} | L457–457 |
| {Binding ValueBrush} | L460–460 |
| {Binding Unit} | L465–465 |
| {Binding State} | L466–466 |
| {Binding CurrentScreen.Correction.IsOutputHistoryTab, Converter={StaticResource BooleanToVisibilityConverter}} | L476–476 |
| {Binding CurrentScreen.Correction.OutputViewerSummary} | L504–504 |
| {Binding CurrentScreen.Correction.OutputViewerHeadCards} | L513–513 |
| {Binding Background} | L524–524 |
| {Binding BorderBrush} | L525–525 |
| {Binding Name} | L528–528 |
| {Binding Foreground} | L529–529 |
| {Binding CurrentScreen.Correction.OutputViewerGlassPreviewImage} | L545–545 |
| {Binding CurrentScreen.Correction.OutputViewerCellPreviewLabels} | L549–549 |
| {Binding CellNo} | L554–554 |
| {Binding Width} | L555–555 |
| {Binding Height} | L556–556 |
| {Binding DataContext.CurrentScreen.Correction.SelectOutputViewerCellCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L557–557 |
| {Binding CellNo} | L558–558 |
| {Binding IsSelected} | L587–587 |
| {Binding CurrentScreen.Correction.OutputViewerSelectedShotName} | L642–642 |
| {Binding CurrentScreen.Correction.OutputViewerCellShotMapSurfaceWidth} | L670–670 |
| {Binding CurrentScreen.Correction.OutputViewerCellShotMapSurfaceHeight} | L671–671 |
| {Binding CurrentScreen.Correction.OutputViewerCellShotMapImage} | L675–675 |
| {Binding CurrentScreen.Correction.OutputViewerHasNoCellSelection, Converter={StaticResource BooleanToVisibilityConverter}} | L681–681 |
| {Binding CurrentScreen.Correction.OutputOffsets.Kinds} | L713–713 |
| {Binding Name} | L720–720 |
| {Binding Key} | L721–721 |
| {Binding DataContext.CurrentScreen.Correction.OutputOffsets.SelectKindCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L723–723 |
| {Binding CurrentScreen.Correction.OutputOffsets.Description} | L728–728 |
| {Binding CurrentScreen.Correction.OutputViewerSelectedCellName} | L746–746 |
| {Binding CurrentScreen.Correction.OutputViewerSelectedShotName} | L752–752 |
| {Binding CurrentScreen.Correction.OutputViewerSelectedShotDetail} | L760–760 |
| {Binding CurrentScreen.Correction.OutputViewerHasNoCellSelection, Converter={StaticResource BooleanToVisibilityConverter}} | L768–768 |
| {Binding CurrentScreen.Correction.OutputViewerIsCellDetailVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L781–781 |
| {Binding CurrentScreen.Correction.OutputOffsets.ShotItems} | L782–782 |
| {Binding CurrentScreen.Correction.OutputOffsets.SelectedShotItem, Mode=OneWay} | L783–783 |
| {Binding CoordinateDetail} | L805–805 |
| {Binding IsSelected} | L807–807 |
| {Binding RelativeSource={RelativeSource AncestorType=DataGridRow}, Path=Foreground} | L826–826 |
| {Binding ShotName} | L839–839 |
| {Binding RelativeSource={RelativeSource AncestorType=DataGridRow}, Path=Foreground} | L840–840 |
| {Binding Head} | L851–851 |
| {Binding RelativeSource={RelativeSource AncestorType=DataGridRow}, Path=Foreground} | L852–852 |
| {Binding DesignOffsetX} | L863–863 |
| {Binding RelativeSource={RelativeSource AncestorType=DataGridRow}, Path=Foreground} | L864–864 |
| {Binding DesignOffsetY} | L875–875 |
| {Binding RelativeSource={RelativeSource AncestorType=DataGridRow}, Path=Foreground} | L876–876 |
| {Binding ScannerOffsetGx} | L887–887 |
| {Binding ScannerOffsetGy} | L899–899 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CCorrectionView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
